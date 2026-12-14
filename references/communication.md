# Comunicación entre módulos

Parte de [SKILL.md](../SKILL.md). Define cómo interactúan los módulos manteniendo bajo acoplamiento y quién es dueño de cada dato.

## Mecanismos permitidos

Los módulos se comunican **exclusivamente** de dos maneras, ambas declaradas en `src/shared/contracts/`, nunca dentro de un módulo productor ni consumidor:

| Mecanismo | Cuándo usarlo | En monolito modular | Al extraer a microservicio |
| --- | --- | --- | --- |
| **Contrato síncrono** | El módulo llamador necesita una respuesta inmediata para continuar su flujo (ej. "¿el cliente X está activo?"). | Implementado por el módulo dueño e inyectado mediante un token DI. | Adaptador cliente HTTP / gRPC implementando la misma interfaz. |
| **Evento asíncrono** | Ocurrió un hecho relevante y otros módulos pueden reaccionar sin bloquear al emisor. | Adaptador en proceso de `EventBus` (o worker de outbox para eventos críticos). | Broker externo (SQS/SNS, RabbitMQ, Kafka, EventBridge). |

---

### Contratos síncronos

- Un contrato consta de una **interfaz** y un **token de inyección** en `src/shared/contracts/<nombre>.contract.ts`:

  ```typescript
  export const CUSTOMER_DIRECTORY = Symbol('CUSTOMER_DIRECTORY');

  export interface CustomerSummary {
    id: string;
    active: boolean;
    tier: string;
  }

  export interface CustomerDirectory {
    findSummaryById(customerId: string): Promise<CustomerSummary | null>;
  }
  ```

- El módulo dueño implementa el contrato (en `application/` o mediante un adapter facade), lo provee y lo exporta en `<modulo>.module.ts`.
- Los módulos consumidores inyectan únicamente el **token** (`@Inject(CUSTOMER_DIRECTORY)`), nunca la clase concreta ni el módulo dueño completo (o bien el módulo proveedor se exporta de forma controlada sin exponer repositorios internos).
- **Datos planos:** Los contratos devuelven exclusivamente primitivos, IDs o DTOs/objetos planos definidos en `shared/contracts/`. **Nunca** devuelven modelos/filas del ORM ni clases internas del módulo dueño.
- Usa contratos síncronos solo cuando la respuesta es indispensable para continuar; para efectos secundarios, prefiere eventos.

---

### Eventos asíncronos

- Representan hechos consumados en tiempo pasado (`UserRegistered`, `OrderConfirmed`, `InvoicePaid`) con:
  - `type`: identificador único del evento
  - `occurredAt`: marca temporal ISO / `Date`
  - `payload`: objeto plano serializable. **Nunca** incluyas secretos, contraseñas, tokens ni credenciales en el payload.
- Viven en `src/shared/contracts/events/`:
  - `domain-event.ts`: tipo base y helper constructor `event(...)`.
  - `<modelo>.events.ts`: eventos agrupados por entidad/agregado (`order.events.ts`, `user.events.ts`). Cada módulo importa solo los archivos de eventos que consume o emite.
- Se publican mediante el puerto `EventBus` (`src/shared/events/`).
- **Desacoplamiento:** Publicar un evento nunca depende de quién escucha; que no haya suscriptores registrados no es un error.
- **Eventos críticos:** Si perder un evento ante un reinicio o fallo causaría inconsistencia (envío de correos, webhooks a terceros, pagos, auditoría obligatoria), no se publica directo en memoria: se persiste en una tabla/colección de **outbox** dentro de la misma transacción de negocio y se despacha con reintentos (ver [outbox.md](./outbox.md)).
- Quien reacciona a un evento implementa un suscriptor en `infrastructure/events/<evento>.subscriber.ts` que delega a un servicio de `application/`.

---

## Propiedad de los datos

- **Un único dueño por tabla o colección:** Cada entidad persistida pertenece a un solo módulo. Ningún otro módulo puede leerla ni escribirla directamente (ni con queries directas ni importando su modelo del ORM).
- **Cero `JOIN`s entre módulos:** Si un módulo necesita datos de otro:
  - O llama a su **contrato síncrono** en `shared/contracts/`,
  - O mantiene un **read model local** (proyección propia) actualizado mediante eventos asíncronos del módulo dueño.
- **Referencias por ID plano:** Se permiten referencias lógicas mediante columnas/campos de ID plano (`orders.customer_id`), pero nunca navegación automática por relaciones del ORM hacia tablas de otro módulo.
- **Tooling de base de datos:** Si el ORM requiere un punto central para generar migraciones o ejecutar seeds (`src/database/`), esa carpeta actúa solo como tooling de CLI; ningún código en `src/modules/` o `src/shared/` puede importarla.
