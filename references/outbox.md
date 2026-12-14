# Transactional Outbox

Parte de [comunicación entre módulos](./communication.md#eventos-asíncronos). Define cómo publicar de forma confiable un evento **crítico**: uno que debe sobrevivir a caídas del proceso y cuyo efecto (envío de correo, webhook externo, sincronización con terceros, auditoría) no puede perderse ni duplicarse silenciosamente.

## Cuándo usarlo

- **Con outbox:** El evento dispara un efecto externo o registro obligatorio que debe ocurrir si y solo si la transacción de negocio tuvo éxito.
- **Sin outbox:** Efectos laterales descartables o puramente locales en proceso; viajan por el `EventBus` en memoria ([communication.md](./communication.md#eventos-asíncronos)).
- **Regla de oro:** Nunca llames a un servicio externo (HTTP, SMTP, SDK de storage) dentro de una transacción de base de datos. Guarda el cambio de estado y el evento juntos en la misma transacción; ejecuta el efecto externo después, de forma asíncrona en un worker/cron.

---

## Modelo conceptual de `outbox_events`

Cada módulo que publica eventos críticos es dueño de su tabla/colección de outbox (con prefijo del módulo si comparten base de datos, ej. `<modulo>_outbox_events`).

| Campo | Tipo lógico | Regla |
| --- | --- | --- |
| `id` | entero autoincremental / UUIDv7 | Orden de despacho. |
| `aggregate_type` | string (50) | Recurso que cambió (ej. `order`). |
| `aggregate_id` | string / entero | ID plano del recurso. |
| `event_type` | string (100) | Hecho en pasado (`OrderConfirmed`). |
| `payload` | JSON | Datos planos necesarios. **Nunca** secrets ni tokens. |
| `dedupe_key` | string (255) | **Único** (`UNIQUE`), ej. `order:{id}:confirmed:v1`. Garantiza idempotencia al escribir. |
| `status` | enum/string (20) | `PENDING` · `DISPATCHED` · `FAILED`. |
| `attempts` | entero | Intentos de despacho iniciados. Lo incrementa el *claim*; inicia en `0`. |
| `next_attempt_at` | timestamp | Cuándo puede procesarse/reintentarse. Actúa también como *lease* mientras se despacha. |
| `last_error` | texto | Último error resumido (máximo 1000 caracteres; ver [captura de errores](#captura-de-errores)). |
| `created_at` | timestamp | Fecha de creación (`now()`). |
| `dispatched_at` | timestamp (nullable) | Fecha en que pasó a `DISPATCHED`. |

**Índice recomendado:** Índice parcial sobre `(next_attempt_at, id) WHERE status = 'PENDING'` (o equivalente en el motor de BD usado) para mantener rápido el *polling*.

---

## Escritura atómica

1. El servicio de `application/` modifica la entidad y registra el evento a través de un puerto (`application/ports/<modulo>-outbox.port.ts`) dentro del **mismo Unit of Work / transacción**. Si la transacción falla o hace rollback, el evento nunca queda guardado.
2. La clave `dedupe_key` hace idempotente la inserción (ej. `ON CONFLICT DO NOTHING` / manejo de unique violation) para que reintentos de la petición original no dupliquen eventos.
3. El adaptador de persistencia en `infrastructure/persistence/` implementa el puerto usando el ORM o driver elegido.

---

## Despacho (Worker / Cron)

Un proceso periódico (cron o worker sin contexto HTTP) recorre los eventos pendientes en tres fases:

1. **Claim (transacción corta):**
   - Primero marca como `FAILED` los eventos `PENDING` cuyo lease venció (`next_attempt_at <= now()`) y ya alcanzaron `attempts >= OUTBOX_MAX_ATTEMPTS` (el worker anterior murió en el último intento). Aplica las reglas de [eventos agotados](#eventos-agotados-failed--outbox_event_exhausted).
   - Luego toma un lote pequeño `PENDING` con `next_attempt_at <= now()`, ordenado por `id`, adquiriendo bloqueo exclusivo sin bloquear a otros workers (en SQL: `FOR UPDATE SKIP LOCKED`, o mecanismo atómico equivalente). En el mismo paso actualiza `attempts = attempts + 1` y `next_attempt_at = now() + OUTBOX_LEASE_SECONDS`. Hace commit inmediato.
2. **Efecto (fuera de transacción):**
   - Publica al `EventBus` o invoca al puerto externo correspondiente, siempre con un **timeout explícito**.
3. **Resultado (transacción corta, condicionada a `status = 'PENDING'`):**
   - **Éxito:** actualiza `status = 'DISPATCHED'` y `dispatched_at = now()`.
   - **Fallo:** guarda `last_error` y reprograma `next_attempt_at` con backoff (o marca `FAILED` si `attempts >= OUTBOX_MAX_ATTEMPTS`).
   - Ninguno de estos dos pasos modifica `attempts`, pues ya fue incrementado en el *claim*.

> **Por qué incrementar `attempts` en el claim:** Si un evento provoca que el worker muera (OOM, crash, timeout de proceso), consume un intento aunque nunca llegue al paso 3. Así se evita un ciclo infinito de reinicios tras `OUTBOX_MAX_ATTEMPTS`.

### Lease y timeout del efecto

- Constantes definidas en `domain/<modulo>-outbox.ts` (valores orientativos):
  - `OUTBOX_LEASE_SECONDS = 300` (5 min)
  - `OUTBOX_EFFECT_TIMEOUT_SECONDS = 60` (1 min)
- **Regla crítica:** El timeout del efecto debe ser estrictamente menor que el *lease* (ej. ≤ 60 s frente a 5 min). Si el efecto tarda más que el *lease*, otro worker podría reclamar el mismo evento y ejecutarlo dos veces en paralelo.
- **Consecuencias de diseño:**
  - La entrega es **at-least-once**: los consumidores y APIs externas deben ser idempotentes usando `dedupe_key` o `eventId`.
  - Un worker lento que perdió el lease no sobrescribe el estado si el paso 3 exige `WHERE status = 'PENDING'`.
  - Múltiples réplicas del worker pueden correr en paralelo sin colisionar gracias al bloqueo exclusivo (`SKIP LOCKED`).
  - El fallo de un evento no detiene el resto del lote: cada uno se procesa en su propio `try/catch`.

---

## Captura de errores

- Cada evento del lote se ejecuta dentro de su propio `try/catch`.
- Los errores de SDKs o red se traducen antes en `infrastructure/external/` (no se guardan stack traces crudos, headers, cookies ni payloads).
- **Límite de `last_error`:** Máximo **1000 caracteres** en el valor almacenado, preservando íntegro el prefijo `OUTBOX_EVENT_EXHAUSTED: ` cuando aplique (truncando el mensaje, nunca el prefijo).
- Emitir un log estructurado por cada fallo con `eventId`, `eventType`, `attempts` y `durationMs`.

---

## Reintentos con backoff exponencial

Tras fallar el intento `n` (`attempts` actual):

```text
delay = OUTBOX_BASE_DELAY_SECONDS * 2^(n - 1) ± 20% jitter
next_attempt_at = now() + delay
```

Con `OUTBOX_MAX_ATTEMPTS = 5` y `OUTBOX_BASE_DELAY_SECONDS = 30`:

| Intento fallido | Espera aproximada | Estado resultante |
| --- | --- | --- |
| 1 | ~30 s | `PENDING` |
| 2 | ~1 min | `PENDING` |
| 3 | ~2 min | `PENDING` |
| 4 | ~4 min | `PENDING` |
| 5 | — | `FAILED` |

El cálculo del delay es una **función pura en `domain/`** (recibe `attempts` y devuelve segundos, sin depender del reloj del sistema) cubierta por test unitario.

---

## Eventos agotados (`FAILED` / `OUTBOX_EVENT_EXHAUSTED`)

Un evento queda agotado cuando falla en el intento `OUTBOX_MAX_ATTEMPTS` o cuando expira su *lease* con `attempts >= OUTBOX_MAX_ATTEMPTS` (`OUTBOX_EVENT_EXHAUSTED: lease expired without result`).

1. Pasa a `status = 'FAILED'` (el poller solo consulta `PENDING`).
2. Se registra un log de nivel `error` con código `OUTBOX_EVENT_EXHAUSTED`, `eventId`, `eventType`, `aggregateType`, `aggregateId` y `attempts` (sin payload sensible).
3. **Nunca se borra ni se ignora en silencio:** Se expone visibilidad operativa (ej. métricas o consulta de conteo `pending`, `oldestPendingAgeSeconds`, `failed`).
4. **Reproceso manual:** Tras corregir la causa raíz, una acción operativa devuelve el registro a `PENDING` con `attempts = 0` y `next_attempt_at = now()`.

---

## Dónde vive cada pieza del Outbox

| Pieza | Ubicación en el módulo |
| --- | --- |
| Constantes (`MAX_ATTEMPTS`, `BASE_DELAY`, `LEASE`, `TIMEOUT`) y cálculo puro de backoff | `domain/<modulo>-outbox.ts` |
| Puertos de escritura (insert) y despacho (claim / markDispatched / markFailed) | `application/ports/<modulo>-outbox.port.ts` |
| Servicio orquestador del despacho | `application/<modulo>-outbox.service.ts` |
| Repositorio ORM/SQL de `outbox_events` | `infrastructure/persistence/<modulo>-outbox.repository.ts` |
| Disparador periódico (cron o worker loop) | `infrastructure/cron/<modulo>-outbox.cron.ts` |
| Ejecución de efectos externos (email, webhook, storage) | `infrastructure/external/`, detrás de un puerto |
