# Submódulos

Parte de [SKILL.md](../SKILL.md). Un módulo nace plano por defecto, pero debe dividirse en submódulos internos cuando crece para evitar el antipatrón de *God Module*.

## Disparadores obligatorios

Divide un módulo en submódulos si se cumple **cualquiera** de estas condiciones:

- **Volumen de casos de uso:** El módulo supera los **8 casos de uso**.
- **Sub-recursos distintos:** Gestiona **más de 2 sub-recursos conceptualmente independientes** (ej. en un módulo `billing`: `invoices`, `subscriptions`, `payment-methods`).
- **Tamaño del módulo de wiring:** Su archivo `<modulo>.module.ts` supera las **60 líneas** entre imports, controllers, crons y providers.

## Jerarquía rígida de 2 niveles (prohibido el nivel 3)

En toda la aplicación solo existen dos niveles de profundidad bajo `src/modules/`:

- **Nivel 1 (módulo):** `src/modules/<modulo>/` (ej. `src/modules/orders/`)
- **Nivel 2 (submódulo):** `src/modules/<modulo>/<submodulo>/` (ej. `src/modules/orders/fulfillment/`)

Reglas:

- **Nivel 3 prohibido:** Un submódulo nunca contiene submódulos (`modules/<modulo>/<submodulo>/<sub>/` no existe).
- **Sin sub-hexágonos dentro de submódulos:** Las capas (`domain/`, `application/`, `infrastructure/`) existen en un único nivel de profundidad. Un submódulo nunca crea carpetas internas que a su vez repitan `domain/`, `application/`, `infrastructure/`.
- Si un submódulo crece en operaciones, se organizan sus servicios por recurso dentro de `application/` (`orders.service.ts`, `returns.service.ts`) y se aplican las reglas de subagrupación de [layer-rules.md](./layer-rules.md#subagrupación-temática-límite-de-810-archivos-por-carpeta).

## Cómo estructurar los submódulos

1. **Un slice hexagonal por feature:** Cada submódulo contiene sus tres capas completas y su propio módulo de wiring:

   ```text
   src/modules/<modulo>/
     <submodulo-a>/
       domain/
       application/
         ports/
       infrastructure/             # http/ (controllers, dto, guards, middlewares), persistence/, cron/, etc.
       <submodulo-a>.module.ts     # conecta ports con adapters del submódulo
     <submodulo-b>/
       domain/
       application/
         ports/
       infrastructure/
       <submodulo-b>.module.ts
     <modulo>.module.ts            # módulo agregador únicamente
   ```

2. **El módulo padre es solo un agregador:** `<modulo>.module.ts` **no registra** servicios, controllers, crons ni repositorios directamente. Únicamente declara `imports: [SubmoduloAModule, SubmoduloBModule]` (y reexporta contratos si aplica).
3. **Fronteras entre submódulos hermanos:** Un submódulo no importa `infrastructure/` ni internals de otro submódulo hermano. Si necesitan colaborar, lo hacen por contratos en `shared/contracts/` o eventos (o, si comparten exactamente el mismo agregado y transacción, probablemente deben permanecer en el mismo submódulo).
4. **Mismas reglas de capas:** Cada submódulo cumple exactamente las reglas de las 3 carpetas definidas en [SKILL.md](../SKILL.md) y [layer-rules.md](./layer-rules.md).
