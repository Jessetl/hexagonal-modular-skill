# Reglas por capa

Parte de [SKILL.md](../SKILL.md). Reglas granulares para `domain/`, `application/` e `infrastructure/` —incluyendo **guards, middlewares, crons y persistencia agnóstica de ORM**— más principios YAGNI.

## Subagrupación temática (límite de 8–10 archivos por carpeta)

Ninguna carpeta de ninguna capa debe convertirse en una lista plana interminable.

- **Disparador:** Si una carpeta acumula **más de 8 a 10 archivos**, o varios archivos comparten un prefijo temático (`auto-assign-*`, `*-mapper`, `*-dto`), se agrupan en una subcarpeta temática coherente.
- **Por capa cuando crece:**
  1. `domain/`: si los algoritmos, cálculos o motores de decisión superan ~3 archivos, van a `domain/engine/` o `domain/rules/` sin prefijos redundantes (`engine/evaluation.ts`, `engine/decide.ts`).
  2. `application/`: si los puertos superan ~6 archivos, se agrupan en `ports/repositories/` y `ports/external/` (o por recurso). Si los servicios de un módulo grande crecen, se agrupan por contexto temático.
  3. `infrastructure/`: los mappers de persistencia complejos van a `infrastructure/persistence/mappers/`; los controllers/DTOs extensos se agrupan por feature dentro de `infrastructure/http/` (`http/orders/`, `http/rules/`).
- **Nombres limpios:** Al mover archivos a una subcarpeta se elimina el prefijo repetido; el contexto lo aporta la carpeta (dentro de `engine/` se llama `compare.ts`, no `auto-assign-compare.ts`).

---

## Dominio (`domain/`)

Es el núcleo del negocio: **código 100 % puro**, sin framework web/DI, sin ORM, sin SDKs, sin bases de datos ni I/O.

- **Regla de oro (cero I/O):** El dominio nunca hace queries, nunca llama a APIs, nunca lee variables de entorno globales ni publica eventos. Si un algoritmo necesita datos, el servicio de aplicación los consulta por un puerto y se los pasa como argumento.
- **Tipos (`<recurso>.types.ts`):** Un solo archivo de tipos por recurso (entidades de dominio e inputs; ej. `orders.types.ts`). Prohibido crear un archivo por interfaz (`create-order-input.ts`, `order-view.ts`). El tipo base se define primero y los inputs se derivan con `Omit<T, 'id'>`, `Pick`, `Partial<T>`, etc., en el mismo archivo.
- **Algoritmos y servicios de dominio (`<recurso>-evaluation.ts`, `<recurso>-decide.ts`):** Motores de cálculo, evaluación de reglas y máquinas de estado. Son funciones o clases planas que reciben datos en memoria y devuelven un resultado o decisión determinista.
- **Validaciones y reglas de negocio (`<recurso>-access.ts`, `<recurso>-rules.ts`):** Invariantes que definen si una operación es válida según el estado del dominio (ej. transición permitida, límites, estado activo). Si se viola una regla, lanzan un error de dominio.
- **Errores (`errors.ts`):** Todos los errores de negocio del módulo, extendiendo la clase base `AppError` de `shared/errors/`.
- **Imports permitidos:** Únicamente otros archivos `domain/` del mismo módulo y `shared/errors/`.

---

## Aplicación (`application/`)

Es el director de orquesta: no contiene algoritmos de negocio (pertenecen a `domain/`) ni conoce cómo se guardan los datos o llegan las peticiones (pertenece a `infrastructure/`). Coordina el flujo completo de cada caso de uso.

### Contenido permitido y prohibido

- **Permitido:**
  1. Servicios de aplicación `<recurso>.service.ts` (ej. `orders.service.ts`, `invoices.service.ts`).
  2. Sus tests unitarios `<recurso>.service.spec.ts` (ejecutables sin BD ni red mediante puertos en memoria/fakes).
  3. La subcarpeta `ports/` con las interfaces `*.port.ts`.
- **Prohibido:**
  - Fragmentar en un archivo `.use-case.ts` por verbo (`create-order.use-case.ts`, `cancel-order.use-case.ts`). Todas las operaciones del recurso viven en su `<recurso>.service.ts`.
  - Archivos de tipos o vistas (`*-views.ts`, `*-types.ts`): pertenecen a `domain/` o `shared/contracts/`.
  - Algoritmos o motores de evaluación (`*-evaluation.ts`): pertenecen a `domain/`.
  - Validaciones o assertions de negocio (`require-*.ts`, `assert-*.ts`): pertenecen a `domain/`.
- **Dependencias:** No importa `infrastructure/`, ORM, SDKs ni drivers. Depende solo de `domain/`, `shared/` y sus `ports/`. (Excepción pragmática: decoradores mínimos de DI como `@Injectable` / `@Inject` si el contenedor lo requiere).

### Servicios por recurso (`<recurso>.service.ts`)

- **Un servicio por recurso:** Agrupa las operaciones cohesivas de una entidad o agregado (`create`, `update`, `cancel`, `list`, etc.).
- **Flujo estándar de un método:**
  1. Recibe `RequestContext` (o contexto de ejecución) y tipos planos definidos en `domain/<recurso>.types.ts`.
  2. Ejecuta reglas puras o validaciones de acceso del dominio (`domain/<recurso>-rules.ts`).
  3. Lee o persiste datos únicamente a través de las interfaces de `ports/` (o contratos síncronos en `shared/contracts/`).
  4. Delega cálculos o decisiones complejas a funciones/servicios de `domain/`.
  5. Si hubo cambios de estado exitosos, publica eventos con `EventBus` (o los escribe en el puerto outbox dentro de la misma transacción).
  6. Retorna tipos planos (nunca filas/modelos del ORM ni respuestas HTTP).
- **Prohibido el God Service:** Cada servicio maneja su propio concepto. No mezclar recursos distintos en un mismo servicio.

### Puertos de salida (`application/ports/`)

- **Repositorios:** `<recurso>-repository.port.ts`.
- **Unit of Work:** `<modulo>-unit-of-work.port.ts`, cuando una operación requiere atomicidad sobre múltiples tablas/repositorios.
- **Servicios externos:** `<servicio>-sender.port.ts`, `storage.port.ts`, `mailer.port.ts`, etc.
- **Token de inyección e interfaz:** Cada puerto exporta su token DI y su contrato:

  ```typescript
  export const ORDERS_REPOSITORY = Symbol('ORDERS_REPOSITORY');

  export interface OrdersRepository {
    findById(id: string): Promise<Order | null>;
    save(order: CreateOrderInput): Promise<Order>;
  }
  ```

### Insumos y errores

- **Cero archivos de DTOs o Inputs en `application/`:** Parámetros simples (1 o 2 valores) se reciben directamente (`id: string, active: boolean`); payloads complejos se tipan con interfaces de `domain/<recurso>.types.ts`.
- **Errores:** Los servicios no atrapan errores de dominio para silenciarlos ni devuelven códigos HTTP. Dejan fluir `AppError` hacia el borde HTTP/worker, donde el filtro global los traduce.

---

## Infraestructura (`infrastructure/`)

Contiene **exclusivamente** el código que interactúa con el exterior (framework HTTP, middlewares, guards, crons, subscribers, ORM/BD, SDKs).

- **Sin archivos sueltos** en la raíz de `infrastructure/`.
- **Lista blanca estricta de subcarpetas:** `http/`, `events/`, `cron/`, `persistence/` y `external/`. Prohibido crear `services/`, `helpers/`, `clients/` o `config/`.
- Puede importar `application/`, `domain/` y `shared/`.

### 1. Entrada (Inbound / Driving Adapters)

Reciben estímulos externos y delegan de inmediato a un servicio de `application/`. Son delgados y **no contienen lógica de negocio**.

#### HTTP (`infrastructure/http/`)

- **Controllers:** `http/<recurso>.controller.ts` (o agrupados por sub-feature si crece).
- **DTOs:** `http/dto/<recurso>.dto.ts`. El mapeo de salida va en un método estático del DTO (`OrderResponseDto.from(item)`) o en un método privado del controller (`private toResponse(...)`); prohibido declarar funciones `toResponse` sueltas a nivel de módulo.
- **Paginación consistente:** Todo listado paginado reutiliza las utilidades comunes de `shared/http/` (ej. `PaginationQuery`, `toPage`).
- **Documentación OpenAPI / Esquema de API:**
  - Documentar cada controller (`@ApiTags`) y endpoint (`@ApiOperation` con `summary` y `description` claros).
  - Declarar explícitamente la respuesta de éxito (`type: <Nombre>ResultDto`) y cada estado de error posible (`BAD_REQUEST`, `UNAUTHORIZED`, `FORBIDDEN`, `NOT_FOUND`, `CONFLICT`, etc.) con `type: ErrorResponse`, indicando en la descripción los códigos de `AppError` que puede lanzar el caso de uso.
  - Anotar todas las propiedades de entrada y salida de los DTOs.

#### Guards (`infrastructure/http/guards/`)

Los guards deciden **si una petición puede entrar al controller o handler** antes de ejecutar el caso de uso. Se declaran **por módulo o submódulo** (nunca de forma global) y siguen estrictamente el **Principio de Responsabilidad Única (SRP)**.

- **Ubicación:** Exclusivamente en `modules/<modulo>/infrastructure/http/guards/<nombre>.guard.ts` (o dentro del submódulo correspondiente: `modules/<modulo>/<submodulo>/infrastructure/http/guards/<nombre>.guard.ts`). No existen guards globales en `app.module.ts` ni en `shared/`.
- **Reglas estrictas:**
  1. **Responsabilidad única (SRP):** Cada guard valida **una única condición** y se aplica explícitamente mediante composición en el controller o endpoint (ej. `@UseGuards(SessionAuthGuard, RolesGuard)` o middlewares/guards encadenados). Prohibido crear un guard monolítico que mezcle autenticación, permisos por rol, ownership y reglas de negocio.
  2. **Explícito sobre implícito:** Cada módulo declara y registra los guards que protegen sus propios endpoints, haciendo visible en el propio controller qué protección exige cada ruta y facilitando extraer el módulo sin dependencias ocultas del composition root.
  3. **Sin acceso directo a persistencia:** Un guard lee metadata de ruta (`@Roles`, `@Permissions`) y datos del request (headers, cookies, params) para construir o verificar el `RequestContext`. Si necesita consultar datos (por ejemplo validar una sesión o verificar ownership), invoca un servicio de `application/` del mismo módulo o un **contrato síncrono** en `shared/contracts/` (ej. `TOKEN_VERIFIER`) — **nunca** inyecta repositorios internos ni queries del ORM directamente.
  4. **Sin lógica de dominio:** No muta estado de negocio ni reemplaza las reglas del dominio: el guard valida **pre-condiciones de acceso a la ruta**; las invariantes del recurso ("no se puede cancelar una orden ya enviada") viven en `domain/`.

#### Middlewares, Error Filters e Interceptors (`shared/http/` o `infrastructure/http/middlewares/`)

Manejan aspectos transversales del protocolo HTTP fuera de los casos de uso.

- **Ubicación:**
  - **Middlewares HTTP globales** (correlation ID / trace ID, logging de requests, parsing de cookies, cabeceras de seguridad): viven en `src/shared/http/middlewares/` y se aplican en `app.module.ts` o en el bootstrap HTTP.
  - **Middlewares específicos de un módulo** (ej. validar firma HMAC/raw-body de un webhook externo antes del controller): viven en `modules/<modulo>/infrastructure/http/middlewares/<nombre>.middleware.ts` y se aplican únicamente a las rutas de ese módulo.
  - **Filtro global de errores (`shared/errors/` o `shared/http/filters/`):** Captura cualquier `AppError` lanzado por `domain/` o `application/` y lo serializa a `ErrorResponse` con su `HttpStatus` correspondiente, evitando que el dominio conozca HTTP.
  - **Interceptores globales (`shared/http/interceptors/`):** Transformación uniforme de respuestas, timeouts HTTP o métricas de latencia.
- **Reglas estrictas:**
  1. Un middleware **solo opera sobre el transporte** (`req`, `res`, `next`).
  2. Prohibido importar `domain/` o `persistence/` desde un middleware o ejecutar casos de uso en él.
  3. Los errores inesperados no deben exponer stack traces, detalles internos del ORM ni payloads sensibles en la respuesta HTTP.

#### Eventos entrantes (`infrastructure/events/`)

- Suscriptores al `EventBus` en `events/<evento>.subscriber.ts` (o `.listener.ts`).
- Reciben el evento tipado de `shared/contracts/events/`, construyen un contexto de ejecución interno/sistema, extraen el payload y llaman al servicio de `application/` correspondiente.
- Deben ser **idempotentes** (especialmente si consumen eventos de un outbox o broker externo con entrega *at-least-once*).

#### Crons y Tareas Programadas (`infrastructure/cron/`)

Disparan procesos de negocio por tiempo (limpieza, expiraciones, sincronizaciones periódicas, despacho de outbox).

- **Ubicación:** Exclusivamente en `modules/<modulo>/infrastructure/cron/<tarea>.cron.ts` (o dentro del submódulo dueño). No existe una carpeta global `src/crons/` fuera de los módulos.
- **Reglas estrictas:**
  1. **Delgadez:** El archivo `.cron.ts` solo declara la programación (`@Cron(...)`, intervalo o expresión), crea un `ExecutionContext` de sistema/worker (sin usuario HTTP), invoca un método de `<recurso>.service.ts` en `application/` y registra el resultado o fallo del job.
  2. **Prohibido en `.cron.ts`:** Lógica de negocio, queries directas al ORM o llamadas directas a SDKs externos.
  3. **Concurrencia e idempotencia:** Todo cron debe tolerar múltiples instancias ejecutándose en paralelo o reintentos sin duplicar efectos (mediante lock distribuido, lease en BD, `SKIP LOCKED` o verificación idempotente).
  4. **Lotes acotados y timeouts:** Procesar en lotes pequeños (`batchSize`) con timeouts explícitos por operación; nunca cargar colecciones completas sin límite en memoria.
  5. **Separación de procesos (opcional al escalar):** Al aislar los crons en `infrastructure/cron/`, puedes desactivar su ejecución en instancias API y correrlos en un proceso `worker` dedicado mediante flags de configuración, sin tocar `application/` ni `domain/`.

---

### 2. Salida (Outbound / Driven Adapters)

Implementan los puertos definidos en `application/ports/`.

#### Persistencia (`infrastructure/persistence/`) — Agnóstica de ORM

Funciona igual con **Drizzle, Prisma, TypeORM, MikroORM, Knex, Mongoose o SQL nativo**:

- **Definición de schemas/modelos/tablas:** Viven dentro de `persistence/` del módulo dueño (ej. `persistence/<modulo>.schema.ts` o `persistence/entities/`). Ningún otro módulo los importa.
- **Repositorios:** `persistence/<recurso>.repository.ts` (o `<orm>-<recurso>.repository.ts`), implementando la interfaz de `application/ports/<recurso>-repository.port.ts`.
- **Unit of Work:** `persistence/<modulo>.unit-of-work.ts`, implementando transacciones atómicas sin filtrar el tipo de transacción del ORM hacia `application/`.
- **Mappers:** Toda conversión de fila/documento/entidad del ORM hacia tipos de dominio (`domain/<recurso>.types.ts`) se realiza en un método privado del repositorio (`private toDomain(row)`) o, si supera ~15 líneas, en `persistence/mappers/<modelo>.mapper.ts`. Prohibido dejar funciones de mapeo sueltas a nivel de archivo o devolver entidades del ORM fuera del repositorio.

#### Servicios externos (`infrastructure/external/`)

- Adaptadores hacia proveedores terceros (storage S3/GCS, email, colas, pagos, Auth/IdP, APIs externas): `<proveedor>-<puerto>.adapter.ts`.
- Implementan un puerto de salida de `application/ports/`.
- **Traducción de errores:** Capturan los errores nativos de red/SDK y los traducen a errores de dominio (`AppError`) o del puerto; un error crudo de un SDK nunca debe filtrarse hacia `application/`.

---

## Principios YAGNI (qué evitar a propósito)

- **Sin clases de entidad pesadas ni ActiveRecord en `application/`:** Los servicios operan con tipos planos de `domain/`; el mapeo desde/hacia modelos de persistencia ocurre solo en `infrastructure/persistence/`.
- **Sin buses de CQRS ni objetos Command/Query ceremoniales:** Los métodos de `<recurso>.service.ts` son suficientes salvo que una necesidad real justifique desacoplar lecturas complejas.
- **Sin Event Sourcing por defecto:** El estado vive en el modelo relacional/documental del módulo. El **Transactional Outbox** se usa únicamente para eventos críticos que no pueden perderse (ver [outbox.md](./outbox.md)); el resto viaja por el `EventBus` en memoria.
