# Bounded Contexts (Fronteras entre módulos)

Parte de [SKILL.md](../SKILL.md). Criterios generales para decidir cómo dividir el sistema en módulos, trazar fronteras claras entre dominios acoplados y evitar módulos monolíticos o cruzados.

## Cómo definir un módulo (Bounded Context)

Un módulo representa una **capacidad de negocio cohesionada** que posee sus propios datos y reglas. Al decidir si algo es un módulo propio o un submódulo, evalúa cuatro criterios:

1. **Propiedad exclusiva de datos:** ¿Qué tablas o colecciones nacen y cambian juntas bajo la misma transacción?
2. **Lenguaje ubicuo:** ¿El mismo término significa cosas distintas? (Ej. "Usuario" en `identity` es credenciales/roles; en `billing` es un pagador con método de cobro; en `support` es un solicitante). Cada contexto modela solo lo que necesita.
3. **Razón de cambio:** ¿Cambia por reglas de negocio distintas o integraciones distintas?
4. **Autonomía:** Si extrajeras este módulo a un servicio independiente mañana, ¿podría funcionar usando solo contratos síncronos y eventos?

---

## Frontera entre dominios naturalmente acoplados

En todo sistema existen pares de dominios donde una entidad cuelga conceptualmente de otra (por ejemplo: `orders` ↔ `shipments`, `catalog` ↔ `checkout`, o `accounts` ↔ `invoices`). Para no acoplarlos en un solo módulo ni romper el encapsulamiento:

- **ID plano sin joins:** El dominio dependiente (`shipments`) guarda `orderId` como un campo/columna de ID plano. Nunca hace `JOIN`, navegación por foreign key del ORM ni queries sobre tablas de `orders`.
- **Lectura por contrato o proyección:** Si `shipments` necesita datos de la orden (dirección, estado, cliente), los obtiene por un **contrato síncrono** en `shared/contracts/` o mantiene un **read model local** alimentado por eventos de `orders`.
- **Dirección de conocimiento:** El dominio raíz (`orders`) no debe conocer los detalles del dominio hijo (`shipments`). Si `orders` necesita reaccionar cuando un envío se completa, se suscribe a un evento (`ShipmentDelivered`), no invoca un servicio interno de `shipments`.
- **Transacciones compartidas:** Si dos conceptos **siempre** requieren bloquearse y modificarse juntos en la misma transacción ACID (ej. `order` y `order_items`), pertenecen al **mismo módulo** (o submódulo), no a módulos separados.

---

## Configuraciones y "Settings" compartidos

Un error frecuente es crear un módulo global `system-settings` o `config` que termina siendo dueño de todas las tablas de configuración de la app (un *God Module* acoplado a todo).

- **Regla:** No existe un módulo `settings` genérico para toda la app. Cada configuración vive como un submódulo directo dentro del dominio dueño de su comportamiento (`<dominio>/<setting>/`, nivel 2).
- **Consumo cruzado:** Si otro dominio necesita leer esa configuración, la consulta mediante un contrato síncrono definido en `shared/contracts/`, nunca leyendo su tabla directamente.
- **Catálogos realmente globales:** Solo si una configuración es puramente transversal y no pertenece a ningún dominio de negocio (ej. festivos globales o feature flags globales), puede vivir en un módulo dedicado pequeño (`platform-config` o `shared` si es estático), con contrato de solo lectura hacia los demás módulos.

---

## Reglas para módulos de soporte comunes

- **Módulo de integraciones externas (`integrations`):** Actúa como anti-corruption layer hacia APIs/webhooks de terceros. Normaliza datos externos, gestiona tokens/reintentos y **publica eventos o invoca contratos** hacia los módulos de negocio; no contiene lógica de decisión del dominio principal.
- **Módulo de notificaciones (`notifications`):** Solo **reacciona a eventos** (emails, push, SMS, webhooks salientes). Ningún módulo de negocio debería depender síncronamente de él para decidir su flujo principal.
- **Módulo de identidad/acceso (`identity` / `auth`):** Posee credenciales, roles y sesiones, y expone contratos síncronos en `shared/contracts/` (ej. verificación de tokens/sesiones) para que cada módulo los consuma desde sus propios guards en `infrastructure/http/guards/`; no absorbe perfiles de negocio completos pertenecientes a otros módulos.

---

## Regla de decisión ante ambigüedad

Antes de crear un módulo nuevo o ubicar una feature en uno existente cuando la frontera no es evidente:

1. No crees carpetas ni código todavía.
2. Analiza qué datos crea o modifica y qué otros módulos los consumen.
3. Si encaja dentro de un dominio existente con menos de 8 casos de uso o como submódulo de nivel 2, intégralo allí.
4. Si introduce un ciclo de vida propio, tablas independientes y reglas de negocio separadas, créalo como módulo de nivel 1 siguiendo el checklist de [SKILL.md](../SKILL.md#checklist-al-crear-un-módulo-nuevo).
