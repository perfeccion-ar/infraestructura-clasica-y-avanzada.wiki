## SKILL.md

El [[AGENTS.md]] dijimos que es el menu, el manual de uso de skills.

> En el caso de antigravity, se usan, globalmente y por proyecto, así: <https://antigravity.google/docs/skills>

En el caso de Opencode, se usan:

1. A nivel global (usuario)

Para skills reutilizables en todos los proyectos:

    ~/.config/opencode/skills/

o alternativamente:

    ~/.opencode/skills/

Cada skill en su carpeta:

```shell
~/.config/opencode/skills/
├── kubernetes/
│   └── SKILL.md
├── bash/
│   └── SKILL.md
├── devops/
│   └── SKILL.md
```

💡 Esto te sirve para:

- buenas prácticas generales
- snippets reutilizables
- conocimiento transversal (Linux, redes, k8s, etc.)

Si es por proyecto:

```shell
mi-proyecto/
├── .opencode/
│   └── skills/
│       ├── despliegue/
│       │   └── SKILL.md
│       ├── arquitectura/
│       │   └── SKILL.md
│       └── debugging/
│           └── SKILL.md
```

### De donde saco SKILL.md ?

Me las hago en base a partes de mi código que ya andan bien. [[Engram]] también persiste hitos exitosos del proyecto.

Y puedo bajarlos desde

- <https://agentskills.io>
- <https://skills.sh>
  Aquí tienen incluso, su propio comando con npx (el pipx de Node), ver mas abajo, en El camino de skills.sh

### Si se usa el skill-creator de Alan

> <https://youtu.be/SOxuW5K2FFY?t=3545>

Cada persona del equipo tiene su juego de skills, ej:

- [[SKILL.md]] Dev Frontend → CONVENCIONES: estilos, naming
- [[SKILL.md]] Tech Lead: → PATRONES: arquitectura, DDD, SOLID
- [[SKILL.md]] QA Engineer: → Checklists: Testing, PR reviews

El jefe de proyecto, o los seniors deberían crear skills también para los módulos, o para tareas repetitivas (ver más abajo).

Por ejemplo para deployar? Revisar calidad, escanear vulnerabilidas antes que el CI/CD?
Si, al menos para empaquetar un deb, un PKGBUILD para AUR, o para homebrew: <https://youtu.be/SOxuW5K2FFY?t=3594>

Para eso, se debería tener un **Skills Registry** donde están todos, elegidos en grupo, mantenidos, votados.
En el caso de Gentleman, entiendo que sería este repo de _skills modulares_, que funciona parecido a skills.sh (ver mas abajo, en El camino de skills.sh)

- <https://github.com/Gentleman-Programming/Gentleman-Skills#for-claude-code--opencode>

Estos skills quedarían a disposición, en el repositorio, para soltarlos en un proyecto madre, con convenciones.

"Madre" es incorrecto, sería un "monorepo": "estrategia de gestión de código donde múltiples proyectos, aplicaciones, librerías o microservicios se almacenan en un único repositorio de control de versiones (ej. Git). Facilita la colaboración, permite compartir dependencias y código fácilmente, y centraliza el control de versiones, mejorando la coherencia entre equipos."
No está mal, si todos usan por ejemplo

- Mismas versiones, librerías
- Uno o varios docker-compose.yml, cada proyecto su Dockerfile cuestión que un equipo afectado por mis cambios pueda ver rápidamente lo que hice
- Uno o varios README.md, en carpetas para adentro
- Si quieren levantar de forma bastante estable back, test, front, etc. Es parecido a levantar un monolito, pero con microservicios,
  con todos los scripts/, manifiestos k8s, descripción de roles, a mano, etc.
- Es como un clock sincronizado por commits, en una rama dada, de todos los sub sistemas de la empresa.

**Caso de uso con monorepo, muy grande, pero preparado para no agotar el contexto**

- <https://youtu.be/SOxuW5K2FFY?t=3634> - <https://github.com/prowler-cloud/prowler>

Ver lo bien ordenado que está ese proyecto ↑↑↑ :

- La carpeta llena de skills/, como dijimos
- Un [[AGENTS.md]] _madre_ en la _raiz de la aplicación_, donde cuando la IA se lo encuentre, le va decir _donde_
  están los skills para cada caso, _como_ y _cuando_ usarlos
- [[AGENTS.md]] en cada subcarpeta. Ver más abajo.

→ Cuando: on demand!

Extracto del AGENTS.MD madre, en <https://github.com/prowler-cloud/prowler/blob/master/[[AGENTS.md]]>

```
## Available Skills                    ↓↓↓↓↓↓↓↓↓↓
Use these skills for detailed patterns on-demand:
                                       ↑↑↑↑↑↑↑↑↑↑
```

→ Cuando (segundo ejemplo, misma url)

Ejemplo de _Before creating a PR:_

```
## Commit & Pull Request Guidelines

Follow conventional-commit style: `<type>[scope]: <description>`

**Types:** `feat`, `fix`, `docs`, `chore`, `perf`, `refactor`, `style`, `test`

Before creating a PR:
1. Complete checklist in `.github/pull_request_template.md`
2. Run all relevant tests and linters
3. Link screenshots for UI changes
```

→ Donde:

    Each component has an [[AGENTS.md]] file with specific guidelines (e.g., api/[[AGENTS.md]], ui/[[AGENTS.md]]).

> Atención: ver que acá dice claramente **como** va separar.
> Y además, ya dijo arriba "Use these skills for detailed patterns on-demand"

```
### Generic Skills (Any Project)
| Skill | Description | URL |
|-------|-------------|-----|
| `typescript` | Const types, flat interfaces, utility types | [SKILL.md](skills/typescript/SKILL.md) |
| `react-19` | No useMemo/useCallback, React Compiler | [SKILL.md](skills/react-19/SKILL.md) |
| `nextjs-15` | App Router, Server Actions, streaming | [SKILL.md](skills/nextjs-15/SKILL.md) |
| etc
```

> Ver que usa urls relativas ↑↑↑↑↑↑

También para módulos

```
### Prowler-Specific Skills
| Skill | Description | URL |
|-------|-------------|-----|
| `prowler` | Project overview, component navigation | [SKILL.md](skills/prowler/SKILL.md) |
| `prowler-api` | Django + RLS + JSON:API patterns | [SKILL.md](skills/prowler-api/SKILL.md) |
| `prowler-ui` | Next.js + shadcn conventions | [SKILL.md](skills/prowler-ui/SKILL.md) |
| `prowler-pr` | Pull request conventions | [SKILL.md](skills/prowler-pr/SKILL.md) |
```

Otros que se disparen automáticamente. Fijarse que no aclara el PATH

```
### Auto-invoke ("trigger") Skills

When performing these actions, ALWAYS invoke the corresponding skill FIRST:

| Action | Skill |
|--------|-------|
| Add changelog entry for a PR or feature | `prowler-changelog` |
| Adding DRF pagination or permissions | `django-drf` |
| After creating/modifying a skill | `skill-sync` |
| App Router / Server Actions | `nextjs-15` |
| Committing changes | `prowler-commit` |
| Creating/modifying Prowler UI components | `prowler-ui` |
```

En el caso de prowler-ui, en Auto-invoke ("trigger") ↑↑↑, la IA ya tendría que saber que está
definida en [SKILL.md](skills/prowler-ui/[[SKILL.md]]

Ademas, en <https://youtu.be/SOxuW5K2FFY?t=3719> es a lo que se refiere Alan respecto de su script, ubicado en
<https://github.com/prowler-cloud/prowler/blob/master/skills/setup.sh>
(ver como se usa con Opencode en <https://github.com/prowler-cloud/prowler/tree/master#setup>)
que lo que hace es sincronizar todo nuevo trigger que se agregue, como estos dos ejemplos:

"Cada vez que hacemos pr en mi empresa"

    | Fill .github/pull_request_template.md (Context/Description/Steps to review/Checklist) | `prowler-pr` |
    | Review PR requirements: template, title conventions, changelog gate | `prowler-pr` |

van a

    | `prowler-pr` | Pull request conventions | [SKILL.md](skills/prowler-pr/[[SKILL.md]]) |

O también "la forma en la que usamos la ui",

`| Creating/modifying Prowler UI components |`prowler-ui`|`)

va a

    | `prowler-ui` | Next.js + shadcn conventions | [SKILL.md](skills/prowler-ui/[[SKILL.md]]) |

Un [[AGENTS.md]] así definido en nel proyecto daría (sin tocar el system prompt en opencode.json???,
según <https://youtu.be/SOxuW5K2FFY?t=3800>, un llamado así de bonito en la tui !!

    /prowler-ui haceme tal cosa

---

→ Y la separación? - <https://youtu.be/SOxuW5K2FFY?t=3655> - ejemplo si soy el programador que trabaja solo en la carpeta de la ui

Pero como backend, entiendo mejor el ejemplo de este sub agente: <https://github.com/prowler-cloud/prowler/blob/master/api/[[AGENTS.md]]>

Extracto, genial:

```markdown
# Prowler API - AI Agent Ruleset

> **Skills Reference**: For detailed patterns, use these skills:
>
> - [`prowler-api`](../skills/prowler-api/SKILL.md) - Models, Serializers, Views, RLS patterns
> - [`prowler-test-api`](../skills/prowler-test-api/SKILL.md) - Testing patterns (pytest-django)
> - [`prowler-attack-paths-query`](../skills/prowler-attack-paths-query/SKILL.md) - Attack Paths openCypher queries

### Auto-invoke ("trigger") Skills

When performing these actions, ALWAYS invoke the corresponding skill FIRST:

| Action                                        | Skill                        |
| --------------------------------------------- | ---------------------------- |
| Creating/modifying models, views, serializers | `prowler-api`                |
| Testing RLS tenant isolation                  | `prowler-test-api`           |
| Adding privilege escalation detection queries | `prowler-attack-paths-query` |
```

Y como es un Django based, o usa el ORM de Django, ademas dice en el prowler/api/[[AGENTS.md]]:

```markdown
PROJECT STRUCTURE

api/src/backend/
├── api/ # Main Django app
│ ├── v1/ # API version 1 (views, serializers, urls)
│ ├── models.py # Django models
│ ├── filters.py # FilterSet classes
│ ├── base_views.py # Base ViewSet classes
│ ├── rls.py # Row-Level Security
│ └── tests/ # Unit tests
├── config/ # Django configuration
└── tasks/ # Celery tasks

COMMANDS

Development
poetry run python src/backend/manage.py runserver
poetry run celery -A config.celery worker -l INFO

Database
poetry run python src/backend/manage.py makemigrations
poetry run python src/backend/manage.py migrate

Testing & Linting
poetry run pytest -x --tb=short
poetry run make lint

QA CHECKLIST

- [ ] `poetry run pytest` passes
- [ ] `poetry run make lint` passes
```

etc, ese [[AGENTS.md]] es imperdible. Alan lo ejemplifica en <https://youtu.be/SOxuW5K2FFY?t=3756> cuando la ui necesita skills
y buenas practicas de next-js

Y a lo que apunta, está aún mejor, por ejemplo cuando se referencia en esta línea

| Creating/modifying models, views, serializers | `prowler-api` |

ya el agente sabe donde encontrarla, porque lo dice en

    | `prowler-api` | Django + RLS + JSON:API patterns | [SKILL.md](skills/prowler-api/[[SKILL.md]]) |

a su vez, el agente se encuentra con un precioso encabezado:

```markdown
name: prowler-api
description: >
Prowler API patterns: RLS, RBAC, providers, Celery tasks.
Trigger: When working in api/ on models/serializers/viewsets/filters/tasks involving tenant isolation (RLS), RBAC, or provider lifecycle.
license: Apache-2.0
metadata:
author: prowler-cloud
version: "1.2.0"
scope: [root, api]
auto_invoke: "Creating/modifying models, views, serializers"
allowed-tools: Read, Edit, Write, Glob, Grep, Bash, WebFetch, WebSearch, Task

When to Use

Use this skill for **Prowler-specific** patterns:

- Row-Level Security (RLS) / tenant isolation
- RBAC permissions and role checks, etc
```

Y esa linea

    scope: [root, api]

Le dice, o le diría, que al formar parte (del scope) ui, vaya al [root] [[AGENTS.md]] de la raiz y cargue
la carpeta api/, y a su vez el [[AGENTS.md]] que haya ahí. Sería... un agente llamando a otros agentes,
y esos agentes cargando sus skills.

### El camino de skills.sh

Entrar a <https://skills.sh/docs> - es un "Registry" general, de donde se puede copiar o linkear hacia ~/.agents/skills/

```shell

npx skills add vercel-labs/agent-skills

Need to install the following packages:
skills@1.4.1
Ok to proceed? (y)

████████╗██╗  ██╗██╗██╗     ██╗     ███████╗
██╔════╝██║ ██╔╝██║██║     ██║     ██╔════╝
███████╗█████╔╝ ██║██║     ████╗    ███████╗
╚════██║██╔═██╗ ██║██║     ██║     ╚════██║
██████╔╝██║  ██╗██║███████╗███████║
╚══════╝╚═╝  ╚═╝╚═╝╚══════╝╚══════╝╚══════╝

┌   skills
│
◇  Source: https://github.com/vercel-labs/agent-skills.git
│
◇  Repository cloned
│
◇  Found 4 skills
│
◆  Select skills to install (space to toggle)
│  ◻ vercel-composition-patterns
│  ◻ vercel-react-best-practices
│  ◻ vercel-react-native-skills
│  ◻ web-design-guidelines (Review UI code for Web Interface Guidelines compliance. U...) <<<<<------
│  web-design-guidelines
│
◇  41 agents
◆  Which agents do you want to install to?
```

The universal ones install by default

```shell
│  ── Universal (.agents/skills) ── always included ────────────
│    • Amp
│    • Codex
│    • Cursor
│    • Gemini CLI
│    • GitHub Copilot
│    • Kimi Code CLI
│    • OpenCode ←←←←←←←←←←←←←←←←←←←←←←←←←←
│
│  ── Additional agents ─────────────────────────────
│  Search:
│  ↑↓ move, space select, enter confirm
│
│ ❯ ○ Antigravity (.agent/skills)
│   ○ Augment (.augment/skills)
│   ○ Claude Code (.claude/skills)
│   ○ OpenClaw (skills)
│   ○ Cline (.cline/skills)
│   ○ CodeBuddy (.codebuddy/skills)
│   ○ Command Code (.commandcode/skills)
│   ○ Continue (.continue/skills) ←←←←←←←←←←←←←←←←←←←←←←←← elegirt tambien este
│  ↓ 24 more
```

Elegí extras, por si los instalo, Zencoder, Windsurf, Openclaw, Claude Code, Antigravity, y Continue

```shell
◆  Installation scope
│  ● Project (Install in current directory (committed with your project))
│  ○ Global
```

Funciona así: si se dice Global, lo pone en ~/.agents

Si se dice Project, lo pone en .agent de la carpeta donde hayamos ejecutado el comando
y lo linkea hacia ~/.agents

```shell
Installation method
│  ● Symlink (Recommended) (Single source of truth, easy updates)
│  ○ Copy to all agents
└
```

◇ Installation Summary ───────────────────────────────────────────────────────╮
│ │
│ ~/.agents/skills/web-design-guidelines │
│ universal: Amp, Codex, Cursor, Gemini CLI, GitHub Copilot +2 more │
│ symlink → Claude Code, OpenClaw, Antigravity, Continue, Zencoder +1 more │
│ │
├──────────────────────────────────────────────────────────────────────────────╯

◆ Proceed with installation?
│ ● Yes / ○ No

◇ Installation complete
◇ Installed 1 skill ───────────────────────────────────────────────────────────╮
│ │
│ ✓ ~/.agents/skills/web-design-guidelines │
│ universal: Amp, Codex, Cursor, Gemini CLI, GitHub Copilot +2 more │
│ symlinked: Claude Code, OpenClaw, Antigravity, Continue, Zencoder, +1 more │

```

Se clona desde https://github.com/vercel-labs/skills.git y ya puedes tener

    npx skills find docker

y otros como (ver uso en https://skills.sh/vercel-labs/skills/find-skills)

    npx skills add <package> - Install a skill from GitHub or other sources
    npx skills check - Check for skill updates
    npx skills update
```

También puedes seguir instalando copiando y pegando desde skills.sh

Leer los skills por dentro, algunos, como este que instalé global
(y no se si tengo que vincularlo a mano si se me ocurre usarlo en algún proyecto)
por si tienen disparadores, como creo haber visto por ahí

    npx skills add sickn33/antigravity-awesome-skills@docker-expert

Now that will be available by typing `/docker-expert` or `/skills`

<img width="544" height="518" alt="image" src="https://github.com/user-attachments/assets/1f0915f3-e5ca-4bfb-be91-9098d1b55702" />

## PRD.md

TODO: Me quedé en <https://www.youtube.com/watch?v=c5Gwx0RcxNE&t=959s>

- Como hace en <https://youtu.be/SOxuW5K2FFY?t=3424> para tener una ventana en Opencode a la derecha con un estado?

Extracto de <https://medium.com/@takafumi.endo/prompt-requirements-document-prd-a-new-concept-for-the-vibe-coding-era-0fb7bf339400>

En el desarrollo de productos convencional, el enfoque establecido ha sido la creación de un Documento de
Requisitos del Producto (PRD) para definir claramente los requisitos del producto para el equipo de desarrollo.

Con la creciente popularidad del desarrollo ágil, la importancia de los PRD no ha hecho más que crecer.
Históricamente, el PRD servía como modelo para alinear a las partes interesadas, desarrolladores y diseñadores bajo una visión unificada. Esta alineación ayudaba a los equipos a abordar problemas como especificaciones cambiantes y expectativas desalineadas.

Sin embargo, en lo que llamo la era de la Vibe Coding —donde la IA y los humanos trabajan codo con codo—
creo que es necesario un nuevo concepto: el Documento de Requisitos de Prompt (PRD).

Mientras que los PRD tradicionales se ocupan principalmente de información no estructurada para la alineación entre humanos, este nuevo PRD se centra en la generación, edición y gestión de prompts estructurados (incluyendo texto, imágenes, vídeos, etc.) que tanto la IA como los humanos pueden comprender y utilizar eficazmente. Este cambio refleja nuestra transición de una era donde la documentación precedía al desarrollo a una donde primero implementamos prototipos y luego los utilizamos para definir especificaciones o como información para que la IA guíe el desarrollo posterior de funciones.

<https://www.youtube.com/watch?v=c5Gwx0RcxNE&t=2717s>

Gemini: <https://gemini.google.com/app/c914ab046298a225>

Puedes decirle que use un modelo más simple para el plan, y uno más caro o lento para la construcción (build), si planeas dejarlo funcionando.


---
**Etiquetas:** #skill #habilidades #registry #mejores-practicas