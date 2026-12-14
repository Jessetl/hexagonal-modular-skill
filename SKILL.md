---
name: hexagonal-modular-architecture
description: >-
  Guide for designing, scaffolding, and refactoring backend projects using a
  Modular Monolith with Hexagonal Architecture per module (domain, application,
  infrastructure), ORM-agnostic persistence, inter-module contracts and events,
  guards, middlewares, crons, submodules, and transactional outbox. Use when
  creating modules, defining layer boundaries, adding endpoints/guards/crons,
  or decoupling business logic from frameworks and databases.
---

# Arquitectura Hexagonal Modular

Guía general para construir backends bajo un esquema de **monolito modular con arquitectura hexagonal por módulo y comunicación desacoplada por contratos y eventos**.

**Objetivo:** que la lógica de negocio viva aislada de frameworks, ORMs, bases de datos y SDKs externos, de modo que cualquier módulo pueda evolucionar, probarse sin I/O o extraerse a un servicio independiente cambiando solo sus adaptadores.

## Estructura base del proyecto

```text
src/
  shared/                      # Infraestructura transversal y contratos; cero lógica de negocio
    contracts/                 # Interfaces síncronas entre módulos, tokens DI y tipos de eventos
    context/                   # RequestContext / ExecutionContext genérico (actor, correlationId, etc.)
    events/                    # Puerto EventBus + adaptador en proceso (o broker)
    errors/                    # Jerarquía base AppError + filtro/middleware global de errores
    http/                      # Paginación común, middlewares transversales, interceptores y DTOs de error
  modules/
    <module>/
      domain/                  # Reglas puras, tipos, algoritmos, errores de dominio. Cero I/O y cero frameworks
      application/             # Servicios de aplicación por recurso (<recurso>.service.ts) y sus specs
        ports/                 # Interfaces (puertos de salida): repositorios, Unit of Work, clientes externos
      infrastructure/          # Adaptadores de entrada (driving) y salida (driven)
        http/                  # Controllers, DTOs, guards de módulo, middlewares de módulo
        events/                # Subscribers / listeners de eventos (entrada asíncrona)
        cron/                  # Tareas programadas (entrada por tiempo)
        persistence/           # Implementaciones de repositorios, schemas/modelos del ORM y mappers
        external/              # Adaptadores hacia SDKs o APIs de terceros (storage, email, colas, etc.)
      <module>.module.ts       # Composition/wiring del módulo: conecta ports con adapters y exporta contratos
  app.module.ts                # Composition root: registra módulos, middlewares y filtros globales de transporte
  database/                    # Solo tooling (migraciones, seeds, config CLI del ORM); nunca importado por app
```

> **Nota sobre tooling de base de datos:** La carpeta `database/` (o equivalente según el ORM elegido) existe únicamente para ejecutar migraciones, seeds o generar esquemas desde CLI. El código de negocio y aplicación nunca importa desde allí.

## Reglas estructurales innegociables

1. **Exactamente 3 carpetas por módulo o submódulo:** En la raíz de cualquier módulo (o submódulo) existen únicamente `domain/`, `application/` e `infrastructure/`. Prohibido crear carpetas hermanas (`http/`, `persistence/`, `services/`, `handlers/`, `helpers/`, `config/`): todo contacto con el exterior vive dentro de `infrastructure/`.
2. **`infrastructure/` sin archivos sueltos:** Su raíz no contiene archivos. Solo admite las subcarpetas `http/`, `events/`, `cron/`, `persistence/` y `external/`.
3. **Agrupación en `application/`:** Un servicio cohesivo por recurso (`<recurso>.service.ts`), sus tests unitarios (`<recurso>.service.spec.ts`) y `ports/`. Prohibido fragmentar en un archivo `.use-case.ts` por verbo, y prohibido poner tipos, algoritmos o assertions en esta capa (pertenecen a `domain/`).
4. **`domain/` 100 % puro:** Solo lenguaje base (ej. TypeScript puro). Cero I/O, cero importaciones de framework web/DI, cero ORM, cero drivers y cero SDKs.
5. **Jerarquía máxima de 2 niveles:** Solo existen `modules/<modulo>/` y `modules/<modulo>/<submodulo>/`. Prohibido un nivel 3 y prohibido crear sub-hexágonos dentro de un submódulo.
6. **Módulo padre como agregador:** Cuando un módulo se divide en submódulos, `<modulo>.module.ts` únicamente importa y agrupa esos submódulos; no registra servicios ni repositorios propios.
7. **Límite de carpetas planas:** Si cualquier carpeta supera **8–10 archivos** o comparte un prefijo temático repetido, se agrupa en subcarpetas temáticas eliminando el prefijo redundante en los nombres.
8. **Aislamiento total entre módulos:** Un módulo nunca importa archivos internos de otro módulo (ni siquiera tipos). Toda interacción ocurre mediante contratos síncronos o eventos definidos en `shared/contracts/`. Cada tabla o colección tiene un único módulo dueño.
9. **Documentación de API en `infrastructure/http/`:** Todo endpoint y DTO de entrada/salida debe declarar su contrato (OpenAPI/Swagger o esquema equivalente) con respuestas de éxito y códigos de error documentados.

## Reglas de dependencias

Dentro de cada módulo las dependencias siempre apuntan hacia adentro: `infrastructure` → `application` → `domain`.

| De → A                                                   | ¿Permitido? | Detalle                                                      |
| -------------------------------------------------------- | ----------- | ------------------------------------------------------------ |
| `modules/a` → `modules/b`                                | **Nunca**   | Ni siquiera tipos. Usar `shared/contracts/`                  |
| `modules/*` → `shared/*`                                 | Sí          | Contratos, errores base, contexto, utilidades de transporte  |
| `shared/*` → `modules/*`                                 | **Nunca**   | `shared/` no conoce ningún módulo de negocio                 |
| `domain` → cualquier otra capa o librería externa        | **Nunca**   | Solo otros archivos `domain` del mismo módulo y `shared/errors` |
| `application` → `infrastructure`, ORM, drivers o SDKs    | **Nunca**   | Depende solo de `domain`, `shared/` y sus `ports/`           |
| `infrastructure` → `application`, `domain`               | Sí          | Implementa puertos y adapta entrada/salida hacia `application` |

*Excepción pragmática:* Si usas un contenedor DI basado en decoradores (como NestJS o TSyringe), `application/` puede importar únicamente los decoradores mínimos de inyección (`@Injectable`, `@Inject`) manteniendo sus clases testables por constructor sin contenedor.

Se recomienda hacer cumplir esta matriz mediante reglas de lint (`no-restricted-imports`, `eslint-plugin-boundaries` o `dependency-cruiser`).

## Guards, Middlewares y Crons

Estas tres piezas pertenecen siempre al borde de transporte o tiempo (**adaptadores de entrada**), nunca a `domain/` ni a `application/`:

| Pieza | Ubicación transversal (global) | Ubicación específica de módulo | Responsabilidad permitida | Prohibido |
| --- | --- | --- | --- | --- |
| **Guards** | — *(no existen guards globales)* | `infrastructure/http/guards/<nombre>.guard.ts` | **Principio de Responsabilidad Única (SRP):** una sola verificación explícita por guard (validar token, verificar rol, validar ownership o API key), declarada directamente en el controller o endpoint. Si necesita datos, invoca un servicio o contrato. | Guards globales implícitos, guards multipropósito, lógica de negocio del agregado, queries directas a BD/ORM o mutar estado de dominio. |
| **Middlewares** (y Filters/Interceptors) | `src/shared/http/middlewares/` (y `filters/`, `interceptors/`) | `infrastructure/http/middlewares/<nombre>.middleware.ts` | Pre-procesamiento HTTP puro (correlation ID, logging, headers, verificación HMAC de webhook, parseo) y traducción global de `AppError` a HTTP. | Ejecutar casos de uso, importar `domain/` o `persistence/`, tomar decisiones de negocio. |
| **Crons** | — *(no existe carpeta global `src/crons/`)* | `infrastructure/cron/<tarea>.cron.ts` | Disparar ejecución por horario, construir contexto de sistema/worker, llamar a `<recurso>.service.ts` en lotes acotados y capturar errores del job. | Lógica de negocio, queries ORM directas o llamadas a SDKs dentro del archivo `.cron.ts`. |

Ver reglas detalladas de implementación en [layer-rules.md](./references/layer-rules.md).

## Persistencia agnóstica de ORM

- `domain/` y `application/` trabajan únicamente con **tipos planos** (`domain/<recurso>.types.ts`) e interfaces de repositorio (`application/ports/<recurso>-repository.port.ts`).
- Los modelos/schemas del ORM (Drizzle, Prisma, TypeORM, MikroORM, Knex o SQL crudo) viven exclusivamente en `infrastructure/persistence/`.
- Cada repositorio convierte las filas o entidades del ORM a tipos de dominio mediante un método privado (`private toDomain(row)`) o un mapper en `infrastructure/persistence/mappers/` si supera ~15 líneas.
- Si una operación modifica múltiples agregados o tablas de forma atómica, se define un puerto `<modulo>-unit-of-work.port.ts` en `application/ports/` y su adaptador en `infrastructure/persistence/`.

## Guías de referencia (cargar según la tarea)

| Documento | Cuándo leerlo |
| --- | --- |
| [layer-rules.md](./references/layer-rules.md) | Al escribir código en `domain/`, `application/` o `infrastructure/` (incluyendo **guards, middlewares, crons, OpenAPI y mappers**). |
| [communication.md](./references/communication.md) | Cuando un módulo necesita datos de otro o reaccionar a cambios: contratos síncronos, eventos asíncronos y propiedad de datos. |
| [submodules.md](./references/submodules.md) | Cuando un módulo supera 8 casos de uso, +2 sub-recursos distintos o ~60 líneas en su archivo `.module.ts`. |
| [bounded-contexts.md](./references/bounded-contexts.md) | Al diseñar módulos nuevos, trazar fronteras entre dominios o decidir dónde viven configuraciones compartidas. |
| [outbox.md](./references/outbox.md) | Cuando un evento crítico (emails, webhooks externos, auditoría, storage) no puede perderse ante caídas: patrón Transactional Outbox. |

## Checklist al crear un módulo nuevo

- [ ] Existe `src/modules/<name>/` con exactamente 3 carpetas raíz: `domain/`, `application/` (con `ports/`) e `infrastructure/` (solo con las subcarpetas necesarias de `http/`, `events/`, `cron/`, `persistence/`, `external/`).
- [ ] Es dueño exclusivo de sus tablas/colecciones; ningún otro módulo las consulta directamente.
- [ ] Lo que otros módulos necesiten de forma síncrona se define como interfaz + token DI en `shared/contracts/`, implementado y exportado por `<name>.module.ts`.
- [ ] Solo es importado desde el composition root (`app.module.ts`), nunca desde otro módulo.
- [ ] Casos de uso agrupados por recurso en `<recurso>.service.ts` (no un archivo por verbo).
- [ ] Tests unitarios en `<recurso>.service.spec.ts` usando ports falsos/en memoria (sin BD ni red).
- [ ] Guards declarados por módulo o submódulo en `infrastructure/http/guards/` bajo responsabilidad única (sin guards globales), sin lógica de negocio ni acceso directo a BD; middlewares en `infrastructure/http/middlewares/` (o `shared/http/middlewares/` si son transversales de transporte).
- [ ] Tareas programadas ubicadas en `infrastructure/cron/`, delegando inmediatamente a `application/` con control de idempotencia/lotes.
- [ ] Mappers aislados en métodos privados del repositorio o en `infrastructure/persistence/mappers/`.
- [ ] Si supera 8 casos de uso o 2 sub-recursos conceptuales, está dividido en submódulos de nivel 2 y `<name>.module.ts` solo actúa como agregador.
