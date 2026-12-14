# hexagonal-modular-skill

Skill de arquitectura de software diseñada para ayudar a agentes de IA y equipos de desarrollo a diseñar, estructurar y refactorizar backends bajo un enfoque de **monolito modular con arquitectura hexagonal por módulo**.

## Qué resuelve esta skill

Establece reglas claras y accionables para mantener el negocio desacoplado del framework HTTP, del ORM y de la base de datos:

- **Estructura estricta de 3 capas por módulo o submódulo:** `domain/`, `application/` e `infrastructure/`.
- **Agnóstico de ORM y base de datos:** funciona con Drizzle, Prisma, TypeORM, MikroORM, Knex, Mongoose o SQL nativo sin filtrar modelos de persistencia al dominio ni a aplicación.
- **Guards por módulo con Responsabilidad Única (SRP):** sin guards globales implícitos; cada módulo o submódulo declara explícitamente sus guards en `infrastructure/http/guards/`.
- **Middlewares, filtros e interceptores:** separación clara entre middlewares transversales de transporte y middlewares específicos por módulo.
- **Crons y tareas programadas:** adaptadores de entrada por tiempo en `infrastructure/cron/` con contexto de sistema/worker, lotes acotados, timeouts e idempotencia.
- **Comunicación desacoplada entre módulos:** prohibidos los imports cruzados y `JOIN`s entre módulos; la interacción ocurre solo mediante contratos síncronos o eventos asíncronos.
- **Submódulos y Bounded Contexts:** criterios para dividir módulos grandes en una jerarquía máxima de 2 niveles sin caer en *God Modules*.
- **Transactional Outbox:** patrón completo con *lease*, *backoff* exponencial, *jitter*, idempotencia por `dedupe_key` y manejo de eventos agotados.

## Estructura incluida

```text
hexagonal-modular-architecture/
├── SKILL.md                          # Reglas principales, estructura base, checklist y matriz de dependencias
└── references/
    ├── layer-rules.md                # Detalle por capa (guards, middlewares, crons, OpenAPI, mappers, YAGNI)
    ├── communication.md              # Contratos síncronos, eventos asíncronos y propiedad de datos
    ├── submodules.md                 # Disparadores y organización de submódulos (máx. 2 niveles)
    ├── bounded-contexts.md           # Cómo delimitar dominios, fronteras acopladas y settings
    └── outbox.md                     # Especificación de Transactional Outbox
```

## Instalación

Copia la carpeta `hexagonal-modular-architecture/` en una de las rutas de descubrimiento de skills:

- **Por proyecto (compartido con el equipo vía Git):**

  ```bash
  .agents/skills/hexagonal-modular-architecture/
  ```

- **Global (disponible en todos tus proyectos locales):**

  ```bash
  ~/.agents/skills/hexagonal-modular-architecture/
  ```

### Si descargaste el archivo `.tar.gz`

```bash
# Instalación en el proyecto actual
mkdir -p .agents/skills
tar -xzf hexagonal-modular-architecture.tar.gz -C .agents/skills/

# O instalación global
mkdir -p ~/.agents/skills
tar -xzf hexagonal-modular-architecture.tar.gz -C ~/.agents/skills/
```

### Si clonaste este repositorio

Si el repositorio contiene la carpeta `hexagonal-modular-architecture/` (o `SKILL.md` en la raíz):

```bash
git clone https://github.com/<tu-usuario>/hexagonal-modular-skill.git ~/.agents/skills/hexagonal-modular-architecture
```

## Cómo usarla

Una vez instalada, el agente detectará la skill automáticamente por su descripción cuando pidas tareas como:

- *"Crea un nuevo módulo `billing` siguiendo arquitectura hexagonal"*
- *"Agrega un endpoint con guard de roles y un cron de expiración en el módulo `orders`"*
- *"Refactoriza este módulo para desacoplarlo del ORM"*
- *"Implementa un outbox transaccional para eventos críticos"*

## Reglas clave resumidas

1. **Dependencias hacia adentro:** `infrastructure` → `application` → `domain`.
2. **Aislamiento entre módulos:** `modules/a` nunca importa `modules/b`, ni siquiera tipos.
3. **Guards explícitos (SRP):** cada guard valida una sola condición y se declara en el módulo/submódulo dueño de la ruta.
4. **Cero I/O en `domain/`:** sin frameworks, sin ORM, sin SDKs y sin variables de entorno.
5. **Un servicio por recurso en `application/`:** evita fragmentar en un archivo `.use-case.ts` por verbo.

## Licencia

MIT
