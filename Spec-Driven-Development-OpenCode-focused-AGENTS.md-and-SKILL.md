# OpenCode, Agents, Skills, my HowTo

Estado del Arte, link curados - Copyleft 2026 Sergio Alonso - <sergio@eim.esc.edu.ar>

Fuentes

- Básico, para el que recién empieza, o para el programador que solo promptea.:
  - <https://www.youtube.com/watch?v=S9g76vQA1bU> - Esto es lo que hace un programador moderno en 2026

- Avanzado, enfocado en lo que trata esta guía:
  - <https://www.youtube.com/watch?v=SOxuW5K2FFY> - Cómo ser TONY STARK con IA: Agentes, Subagentes, Memoria y Skills | Curso Completo

Problemas principales a resolver:

- Las IA **no son deterministas** - decirle a una IA que programe de vuelta, no significa que corrija solo el problema: puede introducir toda clase de errores nuevos.
- Si se cambia de modelo para ahorrar dinero, aún peor. Hay que explicar todo de vuelta, compactar, mostrar el plan de nuevo.
- Si se llena la ventana de contexto, la IA comenzará a alucinar. Los planes muy caros resuelven eso, pero también en parte, porque no son infinitos.
- Mith: more context is better for AIs. Is not. More specific is better, no more noise.

Aquí proponemos un flujo de trabajo basado en Spec-Driven-Development (SDD), usando OpenCode como agente principal.

Opencode es un agente de terminal de linux, cmd, powershell, llamadas todas, "CLI" o "Command Line Interface".

Alternativas:

- Claude Code - atado a los modelos de Antrophic
- OpenAI Codex - atado a ChatGPT
- Google:
  - Gemini-cli - atado a los modelos de Google
    ↓
    No confundir con otras cosas que tiene Google:

  - IDE: Antigravity (local agent), un VSCode toqueteado, bastante mejor que el plugin **Gemini Code Assist** para VSCode es muy mañoso.
  - IDE en Cloud [Google AI Studio](https://aistudio.google.com/) lo mismo que jules.google.com
  - Ver las diferencias entre cada uno en <https://rodrigoolivares.com/prototipa-google-ai-studio-antigravity-tutorial/>

No confundir tampoco con los siguientes editores, o "IDEs":

- Visual Code Editor, atado a Github Copilot, un broker de OpenAI, Antrophic y Google
- Continue, plugin para VS Code, para los que no quieren atarse a Github Copilot
  Ver <https://docs.continue.dev/cli/overview#key-capabilities>
  Su utilidad mas importante, es que se enlaza con Ollama
- Antigravity, como ya se dijo, atado a Gemini, que tambien revende Antrophic
- ProxyIA, es un plugin para el editor PyCharm, agnóstico. Hace lo mismo que Continue.
- Muchos otros editores.

Opencode es también agnóstico, y aunque pacta (hace de broker) en su versión Zen, con los modelos grandes, no está atado a ninguno. Acepta Ollama, OpenRouter... es el que brinda mas opciones.

## Instalar OpenCode

Opencode se puede instalar

- En la terminal
- Hay una versión desktop
- E incluso puede correr en modo web - <https://opencode.ai/docs/web/>

Instala la CLI de OpenCode, la TUI o la extensión de VS Code según la documentación de OpenCode.

### En Arch

    paru opencode-desktop-bin

Si `opencode-desktop-bin` no está actualizado en paru o en yay, consultar las últimas versiones en <https://github.com/anomalyco/opencode/releases> e instalar manualmente desde AUR

    wget https://aur.archlinux.org/cgit/aur.git/snapshot/opencode-desktop-bin.tar.gz
    tar xvzf opencode-desktop-bin.tar.gz
    cd opencode-desktop-bin

Allí, se modifica el archivo `PKGBUILD`, y en la línea `pkgver=1.1.40` se cambia a la última versión, ej. `pkgver=1.1.42`.

    makepkg -i --skipinteg

Ya se lo puede llamar por `opencode-cli` o como `opencode-desktop`

### En Ubuntu / Ubuntu bajo WSL

    cd /tmp
    wget https://opencode.ai/download/stable/linux-x64-deb
    mv linux-x64-deb opencode-desktop-linux-amd64.deb
    sudo dpkg -i opencode-desktop-linux-amd64.deb
    
    # Si diera error el comando anterior, por falta de librerias
    # Luego el dpkg -i
    sudo apt-get -f install

    cd -

Se puede llamar incluso de WSL, al modo desktop

    OpenCode

Y al modo consola, que sirve para lanzarlo adentro de servers remotos, o adentro de
la terminal de Visual Code Editor, Antigravity, etc

    opencode-cli

Y recuerde instalar sus complementos (plugins). 

## Login

    opencode auth login

Se puede usar sin loguearse, pero no pasa nada si uno se loguea y no carga crédito.

También un jefe, un amigo, puede darte su token API. Compra un monto específico, ej 20 usd
y todos usan de ahí.

Y puede usar Ollama (ver mas abajo)

## Modelos homologados por OpenCode "Zen"

Según sus palabras: "Si eres nuevo en el uso de proveedores de LLM, te recomendamos usar OpenCode Zen por USD 20. Tiene detras una lista curada de modelos que han sido probados y verificados por el equipo de OpenCode".

See <https://opencode.ai/zen>

> Sin embargo Alan menciona que él se paga también Codex, Claude y Gemini PRO (y de seguro mete las API en OpenCode)
> Por qué? Porque posiblemente le es más redituable pagar "tarifa plana por mes" en lugar de usar Opencode Zen como pasarela, "por token".
> Y por eso debe estar considerando Opencode Black
> Pero para un newbe, Zen está mejor.

1. Correr el comando /connect en la TUI, seleccionar opencode, e ir a <https://opencode.ai/auth>.

   /connect - provider selector

2. Sign in, add your billing details, and copy your API key.
3. Paste your API key.

   /models → switch the provider models. In the Opencode Zen case, there are the ones they certify.

   Quick shortcut for everything: Ctrl + p → Switch model to go ask another model

Some are free while they train their model: from the list <https://opencode.ai/docs/zen/#pricing>

- -> Big Pickle, and MiniMax M2.1 gratis por ahora, entrenando sus modelos.
- -> Kimi K2.5 Free
- -> GLM 4.7 Free
- -> GPT 5 Nano

También con /connect puedes vincular cualquier cosa que tengas. La lista es enorme. Por ejemplo,

- Todos los proveedores: <https://opencode.ai/docs/providers#directory>

y entre los mas conocidos:

- Para Github Copilot (no M365 Copilot, desafortunadamente), como se indica en <https://opencode.ai/docs/providers/#github-copilot>, ejecuta `/connect`, y ve a <https://github.com/login/device>
  - La utilidad de Github Copilot es que actúa como un proxy para muchos modelos: <https://docs.github.com/en/copilot/reference/ai-models/supported-models>, incluyendo Claude, Gemini, etc.
  - **Para probar gratis, lo que funciona rápido**: de la lista de Copilot, al menos me respondieron gratis después de cambiar de modelo con ctrl + p
  - -> claude-haiku-4.5
  - -> grok-code-fast-1, también deberían:

  En cualquier caso, después de un corto tiempo dando comandos a esos agentes, recibí un "Too Many Requests: quota exceeded [retrying in ~4 weeks attempt #1]", y de hecho, en el Uso de <https://github.com/settings/copilot/features>, había excedido el límite de "chat messages"

- Gemini, si no se paga, no se puede usar en Opencode el modelo Pro: por lo tanto
  - defaultear en Flash,
  - o usar del crédito de Zen, en /models → Zen → buscar ahí Gemini
  - rebuscarselas con algún plugin, pero podrían banearnos de Gemini, o
  - Si queremos mas de Gemini Pro, gratis, y que sean más generosos, conviene usar sus propios agentes:
    - AntiGravity (VSCode de Google),
    - Google AI Studio (Cloud),
    - Gemini-Cli

## Costos de los modelos

Para consultar cuánto cuestan los endpoints detrás de Zen: <https://opencode.ai/docs/zen/#pricing>

## Ollama: cuando tengo mi propia GPU

> Alternativa no estudiada aquí: cuando no tengo una GPU,en vez de Ollama podría usar mi CPU, con Llama.cpp

### Configuración paso a paso

Instalar Ollama: Descarga e instala Ollama desde el sitio web oficial (ollama.com) y asegúrate de que se esté ejecutando en segundo plano (`ollama serve`).

Descargar un modelo: Usa la CLI de Ollama para descargar un modelo compatible con llamadas a herramientas (tool calling). Se recomiendan modelos como `gpt-oss`, `qwen3-coder` y `deepseek-coder-v2`.

    ollama pull qwen3-coder:30b

Aumentar la ventana de contexto (opcional pero recomendado): Para un mejor rendimiento en el análisis de código, crea una variante de modelo personalizada con una ventana de contexto más grande usando un `Modelfile` o los comandos de la sesión interactiva.

    ollama run qwen3-coder:30b

> Aquí ellos mismos dicen que funciona con OpenCode: <https://ollama.com/library/qwen3-coder>

O en nuestro caso:

    ubuntu@prodgpu01:~$ OLLAMA_HOST=10.245.96.1 ollama run qwen3-coder:latest

> O hazlo dentro de open-webui: <https://chat.sensar.nl/admin/settings/models>

### Setear modelo de la sesión interactiva de Ollama

```
/set parameter num_ctx 16384
/save qwen3-coder:latest
/bye
```

Sin embargo, para trabajar cómodamente con Qwen3, lo ideal es  tener 256K de contexto. Para mover eso hace falta 40 GB de VRAM, dos GPUs en la misma máquina. En ese caso, quizás convenga utilizar planes gratis en Ollama Cloud. Ver más abajo, en https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/Spec-Driven-Development-OpenCode-focused-AGENTS.md-and-SKILL#m%C3%A1s-bananas-gratis
## Configurar OpenCode con Ollama

Crea un archivo de configuración en `~/.config/opencode/opencode.json` y añade una entrada para el proveedor Ollama. Esto le indica a OpenCode dónde encontrar el servicio local de Ollama.

Puede ser una simple, como la siguiente, o una super completa, como la de Alan

<https://github.com/Gentleman-Programming/Gentleman.Dots/blob/main/GentlemanOpenCode/opencode.json>

```json
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "ollama": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Ollama (local)",
      "options": {
        "baseURL": "http://localhost:50010/v1"
      },
      "models": {
        "qwen3-coder:latest": {
          "name": "Qwen3 Coder Latest (16k ctx)",
          "tools": true
        }
      }
    }
  }
}
```

Open the tunnel to Ollama, in GSTM, or run

    ssh my-machine-with-a-gpu.my-domain.nl -nN -p 22 -i /home/s/.ssh/id_ed25519 -l sergio -o ConnectTimeout=5 -o NumberOfPasswordPrompts=1 -L127.0.0.1:50010:10.245.96.1:11434

## Compactación con /compact

Mi GPU no tiene infinita ram para contextos. Una solución al contexto agotado: compactar. Si la IA no lo hace cuando está cerca de su límite, fuérzala y verifica cómo va para no contaminar el contexto de la siguiente ventana.

Siguiendo este ejemplo de Gemini, el plan gratuito de Gemini acepta hasta 32.000 tokens (unas 50 páginas de texto), mientras que Google AI Pro y Ultra elevan este límite a un millón de tokens (unas 1.500 páginas). Los modelos premium ofrecen 1M de tokens. Pero el ruido (la sesión larga de chat) sigue ahí, consumiéndolo y confundiéndolo todo.

Otras soluciones -parciales-: RAG y DB Vector, reentrenamiento de modelos (lento, costoso), capas de memoria (experimental), Engram (<https://github.com/Gentleman-Programming/engram>) que lo veremos mas abajo.

## Plan Mode

[TAB] para cambiar al modo Plan (Plan mode), de tipo solo lectura (Read Only):

_Un modo restringido diseñado para la planificación y el análisis. En el modo plan, las siguientes herramientas están deshabilitadas por defecto:_

- write - No se pueden crear archivos nuevos
- edit - No se pueden modificar archivos existentes, excepto los ubicados en .opencode/plans/\*.md para detallar el plan mismo
- patch - No se pueden aplicar parches
- bash - No se pueden ejecutar comandos de shell

Este modo es útil cuando quieres que la IA analice el código, sugiera cambios o cree planes sin realizar ninguna modificación real en tu base de código.

## Build the feature

Once you feel comfortable with the plan, switch back to Build mode by hitting the Tab key again.

<TAB> o /agents

And asking it to make the changes. Example: start implementing the plan

_Sounds good! Go ahead and make the changes._

## Usa búsqueda difusa (Fuzzy Search) para incluir archivos explícitamente en el proyecto

Por ejemplo, si no entiendo esta librería:

    ¿Cómo se maneja la autenticación en @packages/functions/src/api/index.ts?

---

## 💡 Flujo de Trabajo Recomendado

---

En tanto que para proyectos chicos, un pequeño PLAN.md sería suficiente, para un proyecto a largo plazo, conviene que se organice así:

Parafraseando a The Gentleman Programmer

1. Instalas Agent Teams Lite, y Engram
2. Alternativamente, Openspec
3. Sería momento de inyectar el Agent Teams Lite
4. Ver abajo: Creas el `AGENT.md` en tu proyecto definiendo qué skills tiene disponibles el Orquestador y cómo routear cada tarea. El `AGENT.md` es básicamente el **Menú de Capacidades** que le das al Orquestador. Sin él, el Orquestador no sabe qué sub-agentes puede invocar ni para qué sirve cada uno.
5. Te bajas, le copias, le linkeas skills o usas alguna de Gentleman. Ver la sección de skills.
6. Entrevistas a tus usuarios. Generas un PRD.md para el Orquestador, con la visión de lo que queremos tener. Ejemplo abajo y también en <https://github.com/Gentleman-Programming/gentle-ai/blob/main/PRD.md>
7. El Orquestador lee el PRD, consulta el `AGENT.md` para saber qué agentes/skills tiene disponibles, y distribuye las tareas
8. Y si entiendo bien, luego pedir la generación del PLAN.md,que serán los pasos.

- **Ejecución Dirigida:** Indica a la IA: _"Lee el PLAN.md, ejecuta la tarea 1.2 y actualiza el archivo al terminar"_.
  > - **Tip:** Mantener el `PLAN.md` con las tareas completadas permite que, si abres un nuevo chat o cambias de modelo, la IA "recupere la memoria" del proyecto instantáneamente.

## Generar o analizar el archivo AGENTS.md

Opciones

- Usar el /init de Opencode
- Usar el /sdd-init del Agents Teams Lite,
- Ver los ejemplos de <https://opencode.ai/docs/rules/#example>
- Generate one at <https://agents.md>. This takes you to GitHub's search where you can find gems such as
- Ejemplos para
  - Opencode: <https://github.com/search?q=path%3AAGENTS.md+NOT+is%3Afork+NOT+is%3Aarchived+opencode&type=code>
  - Rails: <https://github.com/diasjorge/following-agent/blob/main/PLAN.md>

```markdown
# Proyecto Monorepo SST v3

Este es un monorepo SST v3 con TypeScript. El proyecto utiliza con `bun workspaces` para la gestión de paquetes.

## Estructura del Proyecto

- `packages/` - Contiene todos los paquetes del espacio de trabajo (funciones, núcleo, web, etc.)
- `infra/` - Definiciones de infraestructura divididas por servicio (storage.ts, api.ts, web.ts)
- `sst.config.ts` - Configuración principal de SST con importaciones dinámicas

## Estándares de Código

- Utiliza TypeScript con el modo estricto habilitado
- El código compartido va en `packages/core/` con la configuración de exportaciones adecuada
- Las funciones van en `packages/functions/`
- La infraestructura debe dividirse en archivos lógicos dentro de `infra/`

## Convenciones de Monorepo

- Importa módulos compartidos usando nombres de espacios de trabajo: `@my-app/core/example`
```

Consejo de Gentleman: <https://youtu.be/SOxuW5K2FFY?t=3523>

El AGENTS.md tampoco tiene que ser gigante. Debe ser liviano, que mapee intenciones a skills. Cada SKILL.md
tiene patrones, antipatrones y templates. Solo agrega lo que nececitas. Ejemplo:

```
  AGENTS.md (lighweight router)
- React → react-19  ---------------------→ SKILL.md - react-19
- Testing → playwright                     - Patterns
- Styling → tailwind-4                       - Server components by default
- State → zustand-5                          - No useMemo/useCallback needed
- etc                                      - Anti-patterns
(~30 líneas)                                 - "Use client" everywhere
                                             - useEffects for data fetching
                                           - Templates
                                             - Component scaffold
                                             - Hook patterns and examples
                                           ~200 lineas de contexto específico
```

## SKILL.md

El AGENTS.md dijimos que es el menu, el manual de uso de skills.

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

Me las hago en base a partes de mi código que ya andan bien. Engram también persiste hitos exitosos del proyecto.

Y puedo bajarlos desde

- <https://agentskills.io>
- <https://skills.sh>
  Aquí tienen incluso, su propio comando con npx (el pipx de Node), ver mas abajo, en El camino de skills.sh

### Si se usa el skill-creator de Alan

> <https://youtu.be/SOxuW5K2FFY?t=3545>

Cada persona del equipo tiene su juego de skills, ej:

- SKILL.md Dev Frontend → CONVENCIONES: estilos, naming
- SKILL.md Tech Lead: → PATRONES: arquitectura, DDD, SOLID
- SKILL.md QA Engineer: → Checklists: Testing, PR reviews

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
- Un AGENTS.md _madre_ en la _raiz de la aplicación_, donde cuando la IA se lo encuentre, le va decir _donde_
  están los skills para cada caso, _como_ y _cuando_ usarlos
- AGENTS.md en cada subcarpeta. Ver más abajo.

→ Cuando: on demand!

Extracto del AGENTS.MD madre, en <https://github.com/prowler-cloud/prowler/blob/master/AGENTS.md>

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

    Each component has an AGENTS.md file with specific guidelines (e.g., api/AGENTS.md, ui/AGENTS.md).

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
definida en [SKILL.md](skills/prowler-ui/SKILL.md

Ademas, en <https://youtu.be/SOxuW5K2FFY?t=3719> es a lo que se refiere Alan respecto de su script, ubicado en
<https://github.com/prowler-cloud/prowler/blob/master/skills/setup.sh>
(ver como se usa con Opencode en <https://github.com/prowler-cloud/prowler/tree/master#setup>)
que lo que hace es sincronizar todo nuevo trigger que se agregue, como estos dos ejemplos:

"Cada vez que hacemos pr en mi empresa"

    | Fill .github/pull_request_template.md (Context/Description/Steps to review/Checklist) | `prowler-pr` |
    | Review PR requirements: template, title conventions, changelog gate | `prowler-pr` |

van a

    | `prowler-pr` | Pull request conventions | [SKILL.md](skills/prowler-pr/SKILL.md) |

O también "la forma en la que usamos la ui",

`| Creating/modifying Prowler UI components |`prowler-ui`|`)

va a

    | `prowler-ui` | Next.js + shadcn conventions | [SKILL.md](skills/prowler-ui/SKILL.md) |

Un AGENTS.md así definido en nel proyecto daría (sin tocar el system prompt en opencode.json???,
según <https://youtu.be/SOxuW5K2FFY?t=3800>, un llamado así de bonito en la tui !!

    /prowler-ui haceme tal cosa

---

→ Y la separación? - <https://youtu.be/SOxuW5K2FFY?t=3655> - ejemplo si soy el programador que trabaja solo en la carpeta de la ui

Pero como backend, entiendo mejor el ejemplo de este sub agente: <https://github.com/prowler-cloud/prowler/blob/master/api/AGENTS.md>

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

Y como es un Django based, o usa el ORM de Django, ademas dice en el prowler/api/AGENTS.md:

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

etc, ese AGENTS.md es imperdible. Alan lo ejemplifica en <https://youtu.be/SOxuW5K2FFY?t=3756> cuando la ui necesita skills
y buenas practicas de next-js

Y a lo que apunta, está aún mejor, por ejemplo cuando se referencia en esta línea

| Creating/modifying models, views, serializers | `prowler-api` |

ya el agente sabe donde encontrarla, porque lo dice en

    | `prowler-api` | Django + RLS + JSON:API patterns | [SKILL.md](skills/prowler-api/SKILL.md) |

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

Le dice, o le diría, que al formar parte (del scope) ui, vaya al [root] AGENTS.md de la raiz y cargue
la carpeta api/, y a su vez el AGENTS.md que haya ahí. Sería... un agente llamando a otros agentes,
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

# PRD vs. Plan de Implementación (IA Workflow)

En el desarrollo asistido por IA (Cursor, Windsurf, Agentes), la separación de responsabilidades entre
el **"Qué"** y el **"Cómo"** es vital para evitar alucinaciones y código redundante.

---

## 📊 Comparativa de Documentos

| Característica  | `PRD.md` (Product Requirements)                             | `PLAN.md` (Implementation Plan)                                    |
| :-------------- | :---------------------------------------------------------- | :----------------------------------------------------------------- |
| **Enfoque**     | El **Qué** y el **Por qué**.                                | El **Cómo** y el **Cuándo**.                                       |
| **Audiencia**   | Visión estratégica (Usuario + IA).                          | Ejecución técnica (Dev + IA).                                      |
| **Estabilidad** | Estático (cambia con la idea).                              | Dinámico (cambia con el código).                                   |
| Contenido       | Visión, objetivos, historias de usuario, reglas de negocio. | Arquitectura técnica, pasos de código, archivos a crear/modificar. |
| **Propósito**   | Define el destino final.                                    | Define la ruta paso a paso.                                        |

---

## 📄 1. PRD.md (Documento de Requisitos)

Es la "Constitución" de tu proyecto. Sirve para que la IA no pierda de vista el objetivo de negocio mientras escribe funciones técnicas.

- **User Stories:** "Como administrador, quiero generar reportes de stock automáticamente".
- **Funcionalidades Core (MVP):** Lista de lo mínimo indispensable.
- **Restricciones:** Stack tecnológico, límites de seguridad o rendimiento.
- **Flujos de Usuario:** Descripción del camino que recorre quien usa la app.

## 📝 2. PLAN.md (Plan de Implementación)

Es la hoja de ruta táctica. Divide el desarrollo en tareas atómicas para que la IA no intente hacer todo de una vez y sature su contexto.

Para crearlo, describamos lo que queremos que haga.

    Cuando un usuario elimina una nota, nos gustaría marcarla como eliminada en la base de datos.
    Luego crea una pantalla que muestre todas las notas eliminadas recientemente.
    Desde esta pantalla, el usuario puede recuperar una nota o eliminarla permanentemente.

Debes darle a OpenCode suficientes detalles para que entienda lo que quieres. Ayuda hablarle como si estuvieras hablando con un desarrollador junior de tu equipo.

> Dale a OpenCode suficiente contexto y ejemplos para ayudarlo a entender lo que quieres.

Iterar sobre el plan

Una vez que te dé un plan, puedes darle feedback o añadir más detalles.

    Me gustaría diseñar esta nueva pantalla usando un diseño que he usado antes.

[Imagen #1] Mira esta imagen y úsala como referencia.

> Arrastra y suelta imágenes en la terminal para añadirlas al prompt.

OpenCode puede escanear cualquier imagen que le des y añadirla al prompt. Puedes hacerlo arrastrando y soltando una imagen en la terminal.

Si no funciona en Terminator, usa uno de estas terminales:

- WezTerm, multiplataforma
- Alacritty, multiplataforma
- Ghostty, Linux y macOS
- Kitty, Linux y macOS

Como quedaría armado el plan? Algo así:

- **Arquitectura:** Definición de modelos de base de datos y endpoints.
- **Fases de Desarrollo:** - _Fase 1:_ Setup de entorno y DB.
  - _Fase 2:_ Backend y Lógica.
  - _Fase 3:_ Frontend y UI.
- **Checklist de Tareas:** Lista granular con `[ ]` para marcar progreso.
- **Estructura de Archivos:** Mapa visual de dónde irá cada componente.

---

## Orquestador

Es una mejora de Openspec - como se puede ver en <https://youtu.be/SOxuW5K2FFY?t=2170>

> Ver ademas
>
> - <https://youtu.be/SOxuW5K2FFY?t=2180>
> - <https://youtu.be/SOxuW5K2FFY?t=3887>

La propuesta consiste en que el AGENTS.md deja de planificar y programar todo. Es algo así como un CEO o un CTO, convirtiéndose en un "Orquestador" que delega en subagentes, recibiendo informes y utilizando menos tokens y contexto.

> Idea de Gentleman: todo ese esqueleto no debería estar en el repositorio, sino de donde proviene la verdad: el sistema de tickets: Notion, Jira, Trello, etc., y deberían ejecutarse a través de un MCP, un protocolo entre agentes. Gracias al MCP, un servicio o una página puede exponer lo que "se puede hacer" con ellos. Mi duda es,y como se versiona?

Ahora si: como funciona el Orquestador: <https://youtu.be/SOxuW5K2FFY?t=2102>

1. Explora, mira que hay en todas sus subcarpetas
2. Revisa los requisitos, los specs
3. Aplica

Para esas etapas, hay que implementar nuestros propios agentes:

- Explorer (lee código, analiza el contexto)
- Proposer (define que cambiar y por que)
- Pueden ser en paralelo, como un en DAG, gráfico Acíclico Dirigido:
  - Spec Writer (Requisitos y escenarios)
  - Designer (Arquitectura y decisiones técnicas)
- Task Planner (Divide en tareas implementables)
- Implementar (Escribe código siguiendo el plan)
- Verifier (Valida contra specs y diseño)

Si lo enmarcamos en algúna teoría, lo podemos presentar como **DAG**, el flujo sería trabajar por Model Router, con cambio de motor por fase. Según DAG (y Alan Buscaglia)

- Proposal → Specs y/o Design → Tasks a realizar → Apply → Verify → Archive

E incluso, switcheando en cada fase, con el comando `/models`, podemos hacer que ciertos
modelos se encarguen de ciertas cosas, para las cuales trabajan mejor:

- Gemini Pro para Arquitectura, también Opus
- Sonnet, Kimi: para implementación
- Codex: Testing, bugs hunting
- Claude pelado: para review, pr

Ejemplo de SDD Orquestador: <https://youtu.be/SOxuW5K2FFY?t=2204> - crear endpoints de usuarios

- Init

- Explora lo que hay
  - Detecta React, ej: un stack Prisma, etc

- `/sdd:new create-users-endpoint` → Inicia un nuevo cambio delegando la exploración + propuesta a sub-agentes.
  - _Abajo están los demas comandos_

- Proposer: define alcance.
  - IA propone POST /api/users/etc
  - Propone también validación con Zod

- Spec: genera requerimientos y escenarios, al mismo tiempo Design trabaja arquitectura técnica
  - Ahora, ya ambos empiezan a persistir en OpenSpec y en Engram

- Tasks: No persiste, solo divide entre tareas, ejemplo
  - Hacer Modelos
  - Crear la API
  - Validaciones
  - Testing

- Implementador: codea siguiendo spec + design. Y persiste en OpenSpec / Engram

- Verificador: valida contra specs

Por qué todo esto escala ↑ <https://youtu.be/SOxuW5K2FFY?t=2293>

1. Aislamiento de Contexto: porque cada agente solo ve lo que necesita. Sin ruido acumulado.
2. Checkpoints de calidad: el Verifier rechaza si no se cumplen los specs
3. Memoria "Institucional": se guarda en Engram, Openspec las decisiones, y la próxima sesión sigue donde se quedó la otra.

## Agent Teams Lite: el SDD Orquestador de Gentleman

Fuentes:

- <https://www.youtube.com/watch?v=aKF1JHNDCkY>
- <https://github.com/Gentleman-Programming/Gentleman.Dots/tree/main/GentlemanOpenCode/skill>

Para lograr lo anterior, Agents Team Lite

Inspirado en el Agent Teams de Claude, de agentes colaborativos, pero más liviano.

Repasemos

- Engram, que no pierde contexto entre sesiones
- Pero ademas, este un Orquestador llamado SDD Agent Team Lite que busca "solo delegar".
- Usa DAG de dependencias.
- Maneja sub agentes con skills, se integra con su Engram.

**Se puede instalar todo esto con gentle-ai (ver abajo)** - pero si se quiere una instalación separada:

```shell
git clone https://github.com/Gentleman-Programming/agent-teams-lite
cd agents-teams-lite
./scripts/install.sh
```

Luego se instala sobre nuestra tool (Opencode, Claude cli, Gemini-cli, VSCode + Copilot, Antigravity, etc):

- <https://github.com/Gentleman-Programming/agent-teams-lite#installation>

Como es esto? Pues se instalaría en el _system prompt_ (indicación del sistema), que es un prompt de la herramienta cuando arranca,
algo que no controlamos, y que varía según si es claude-cli, opencode (<https://youtu.be/SOxuW5K2FFY?t=687>), etc.

Se instala como una skill, no como un agente, para hacerse agnóstico (<https://www.youtube.com/watch?v=c5Gwx0RcxNE&t=959s>)

Y se usa así:

- <https://www.youtube.com/watch?v=c5Gwx0&t=959s> (Explicado básico), y
- <https://youtu.be/SOxuW5K2FFY?t=2406>

Comandos: <https://github.com/Gentleman-Programming/agent-teams-lite?tab=readme-ov-file#commands>

| Comando               | Qué hace                                                                               |
| --------------------- | -------------------------------------------------------------------------------------- |
| `/sdd-init`           | Inicializa el contexto SDD. Detecta stack y arranca el backend de persistencia activo. |
| `/sdd-explore <tema>` | Investiga una idea. Lee el código fuente y compara enfoques. No se crean archivos.     |
| `/sdd-new <nombre>`   | Inicia un nuevo cambio delegando la exploración + propuesta a sub-agentes.             |
| `/sdd-continue`       | Ejecuta la siguiente fase lista por dependencias a través de sub-agente(s).            |
| `/sdd-ff <nombre>`    | Adelanta la planificación con sub-agentes (propuesta → specs → diseño → tareas).       |
| `/sdd-apply`          | Implementa tareas en lotes. Va marcando los ítems a medida que avanza.                 |
| `/sdd-verify`         | Valida la implementación contra los specs. Informa CRITICAL / WARNING / SUGGESTION.    |
| `/sdd-archive`        | Cierra un cambio y persiste el estado final en el almacén de artefactos activo.        |

## Conexión con Engram

> Fuente: <https://youtu.be/SOxuW5K2FFY?t=2462>

Se usa para resolver el problema de la ventana de contexto, muy propio de claude code
en la cual, para cuando empiece a programar, ya se haya olvidado de la arquitectura que definió al principio.

Por ejemplo que, queríamos trabajar con el patrón Clean Architecture con DI (inyección de dependencias, con capas y baja acoplación) y de golpe se pone a compactar. Todo bien... hasta que ya no puede compactar más, y reduce
a la manera cientifica, recortando.

A menos, supongo, que te pagues el plan del millon de tokens, que es a lo que juegan ellos.
→ Confirmado por Alan! en <https://youtu.be/SOxuW5K2FFY?t=3141>

> Arquitectura previa: para situarlo, sería como RAG/Vector o Fine tuning, pero no requiere instalación, es gratis, y no pide un server

Instalarlo desde <https://github.com/Gentleman-Programming/engram> o con gentle-ai (ver abajo)

Enlazarlo con opencode, `engram setup opencode` - Como dice en el README.md de Engram, aunque desde adentro del tui también se puede hacer <https://youtu.be/SOxuW5K2FFY?t=3408>

_This does two things:_

- _Copies the plugin to `~/.config/opencode/plugins/engram.ts` (session tracking, Memory Protocol, compaction recovery)_
- _Adds the engram MCP server entry to your opencode.json (the 13 memory tools)_

The plugin also needs the HTTP server running for session tracking:\*

    engram serve &

Éstas son las "memory tools" que integra Engram en nuestro OpenCode, Claude, etc. Ver <https://github.com/Gentleman-Programming/engram#13-mcp-tools>

> Algúnas se auto disparan proactivamente:

| Tool                    | Purpose                                                                                          |
| ----------------------- | ------------------------------------------------------------------------------------------------ |
| `mem_save`              | Guarda una decision o descubrimiento, a structured observation (decision, bugfix, pattern, etc.) |
| `mem_update`            | Update an existing observation by ID                                                             |
| `mem_delete`            | Delete an observation (soft-delete by default, hard-delete optional)                             |
| `mem_suggest_topic_key` | Suggest a stable `topic_key` for evolving topics before saving                                   |
| `mem_search`            | Full-text search across all memories of all previous sessions                                    |
| `mem_session_summary`   | Save end-of-session summary - Resume para el futuro                                              |
| `mem_context`           | Get recent context from previous sessions                                                        |
| `mem_timeline`          | Chronological context around a specific observation                                              |
| `mem_get_observation`   | Get full content of a specific memory                                                            |
| `mem_save_prompt`       | Save a user prompt for future context                                                            |
| `mem_stats`             | Memory system statistics                                                                         |
| `mem_session_start`     | Register a session start                                                                         |
| `mem_session_end`       | Mark a session as completed                                                                      |

Qué se guarda? Ver <https://youtu.be/SOxuW5K2FFY?t=2656>

Astutamente, el enfoque de Alan es no recordar código, importaciones a librerias, comandos usados, sino "señales" y "observaciones"

- Decisiones
- Errores resueltos
- Patrones
- Observaciones estructuradas con What, Why, Where, Learned
  → Ejemplo de como Opencode dejó todo anotado en Engram, tras reparar justamente, a Engram, aquí <https://youtu.be/SOxuW5K2FFY?t=3342>

En que secuencia? <https://youtu.be/SOxuW5K2FFY?t=2760> - Engram Loop

- Sesión 1: Diseñar → mem_save, guarda **decisión**
- Sesión 2: en paralelo, Implementar → mem_search para recuperar **decisión**

La idea es que a futuro, si viene el modelo a arreglar algo, _recupere_ las razones por las cuales eso que estaba
aparentemente roto, estaba así hecho. Quizas era una feature, no un bug.

Engram tiene UI! → engram tui

Dónde guarda Engram? <https://youtu.be/SOxuW5K2FFY?t=2919>

- Guarda por Proyecto
- Se puede modificar, borrar **decisiones** que se hayan tomado en el pasado, e incluso por proyecto.
- Se puede compartir con compañeros de trabajo. Ellos puede hacer `engram sync import` en sus máquinas
  - Puede compactar (`engram sync`) para no ocupar tanto, y tenerse en una carpeta .engram/ del proyecto.
    Si esto es así, pues se debería hacer antes de cada git commit al que le siga un push
  - O puede compactar globalmente (`engram sync --all`) para todos los proyectos actuales
  - Ver bien como se usa compartido en <https://github.com/Gentleman-Programming/engram#git-sync>

How it works:

```
.engram/
├── manifest.json          ← small index (git diffs this)
├── chunks/
│   ├── a3f8c1d2.jsonl.gz ← chunk by Alan (compressed, ~2KB)
│   ├── b7d2e4f1.jsonl.gz ← chunk by Juan
│   └── c9f1a2b3.jsonl.gz ← chunk by Alan (next day)
└── engram.db              ← gitignored (local working DB)
```

Ademas, Engram se auto inyecta en el system prompt de Claude, de OpenCode cuando arrancan - ver <https://youtu.be/SOxuW5K2FFY?t=2974>

> Recordemos que Claude busca un CLAUDE.md cuando arranca
> Opencode busca el AGENTS.md que se definió durante el `/init`, como prioridad, luego `~/.config/opencode/AGENTS.md`
> Si es así, estaría cargando a nuestro Orquestador cuando arranca.
> También carga `~/.config/opencode/opencode.json`, e incluso `~/.claude/CLAUDE.md`

## Engram funcionando

Impresionante demo en vivo <https://youtu.be/SOxuW5K2FFY?t=3283>

## Extras: Gentleman Guardian Angel

Herramienta de revisión de código, gratis: <https://github.com/Gentleman-Programming/gentleman-guardian-angel>

Explicado en <https://www.youtube.com/watch?v=c5Gwx0RcxNE&t=959s>

## Extra: OpenSpec

Es la solución en la que se basa Engram y SDD

Lo dejo aquí como referencia, para entender de donde viene la idea.

Es la solución original a cuando el archivo compactado es inexacto o más grande que el contexto: dividirlo en "skills" (habilidades), siguiendo el Spec Driven Development (SDD), ver openspec.dev.

Tienen incluso sus propios scripts de instalación de skills, ver <https://github.com/Fission-AI/OpenSpec/blob/main/docs/supported-tools.md>.

> Gentleman menciona que OpenSpec está bueno, pero que es mejorable, como con su <https://github.com/Gentleman-Programming/sdd-agent-team>
> Ver <https://youtu.be/SOxuW5K2FFY?t=2437> y <https://youtu.be/SOxuW5K2FFY?t=1923>

Ejemplo de <https://github.com/Fission-AI/OpenSpec/> - Requiere Node.js 20.19.0 o superior.

Instala OpenSpec globalmente:

```shell
npm install -g @fission-ai/openspec@latest
```

Then navigate to your project directory and initialize:

```shell
cd your-project
openspec init --tools opencode,claude,cursor, etc
```

Now tell your AI:

```
/opsx:propose <what-you-want-to-build>
```

... it will prepare a skeleton

```shell
You: /opsx:propose add-dark-mode
AI:  Created openspec/changes/add-dark-mode/
     ✓ proposal.md — why we're doing this, what's changing
     ✓ specs/       — requirements and scenarios
     ✓ design.md    — technical approach
     ✓ tasks.md     — implementation checklist
     Ready for implementation!

You: /opsx:apply
AI:  Implementing tasks...
     ✓ 1.1 Add theme context provider
     ✓ 1.2 Create toggle component
     ✓ 2.1 Add CSS variables
     ✓ 2.2 Wire up localStorage
     All tasks complete!

You: /opsx:archive
AI:  Archived to openspec/changes/archive/2025-01-23-add-dark-mode/
     Specs updated. Ready for the next feature.
```

That produces (see again <https://github.com/Fission-AI/OpenSpec/blob/main/docs/getting-started.md>)

```shell
openspec/
├── specs/              # Source of truth (your system's behavior)
│   └── <domain>/
│       └── spec.md
├── changes/            # Proposed updates (one folder per change)
│   └── <change-name>/
│       ├── proposal.md
│       ├── design.md
│       ├── tasks.md
│       └── specs/      # Delta specs (what's changing)
│           └── <domain>/
│               └── spec.md
└── config.
yaml
```


## Extras: Reuse a plan

Sería la versión super básica del Engram y del Agents Team Lite de Gentleman

Here there would be a plugin to pass it, and reuse a .md as a plan.

<https://github.com/IgorWarzocha/opencode-planning-toolkit>

Summary: I created a plugins folder in ~/.config/opencode/

Inside,

    git clone https://github.com/IgorWarzocha/opencode-planning-toolkit

And then in `~/.config/opencode/opencode.json` I added, between "$schema" and "provider"

```json
"plugin": [
    "/home/s/.config/opencode/plugins/opencode-planning-toolkit/index.ts"
  ],
```

Now yes, you can create a reusable plan, as described in <https://github.com/IgorWarzocha/opencode-planning-toolkit>

    Create a plan for Inventory Control system for restaurants, formally known as economato

It creates it in a subfolder docs inside the project

To reuse it after modifying, there would be something like a read plan

## Summarize the session to reduce context size

    /compact

## Invoke the editor to write a long prompt

Like Ctrl x Ctrl + e in Bash, but Ctrl x here is the Leader

That is, Ctrl + x e

See more key combos at <https://gist.github.com/johnlindquist/e2a9c28e8dd6c6434a635507b5a32540>

## Explore the project, in case it is new or not mine

@explore and then Ctrl x →

Gives a pretty good sense of the project, what it does, its status, what it understands about it

## gentle-ai

Permite integrar todo lo que hemos mencionado anteriormente. Setea SDD, Engram, GGA y otras cosas en el system prompt de OpenCode, Vsual Code Editor, y toda otra herramientas compatible.

Ver <https://www.youtube.com/watch?v=UoS_LP-PCG8&t=801s>

Instalar primero Opencode, ver arriba en "Instalar OpenCode"

A continuación, instalación del ecosistema de Gentle-ai

### Windows: nativo (no WSL)

Dependencias:

- GGA no tiene instalador para Windows nativo:, solo en WSL - https://github.com/Gentleman-Programming/gentleman-guardian-angel/blob/main/README.md#windows-git-bash

  De modo que los PR Reviews los haga alguien que tenga Linux / Mac / WSL

- Instalar antes Visual Code Editor, no desde la Tienda, sino desde https://code.visualstudio.com - poner en el PATH.
Arrancarlo al menos una vez y habilitar alabo a la derecho las funciones de AI. Haga el paso de loguearse a Github, etc. Necesitamos esa secuencia para que gentle-ai detecte un .copilot en el home del usuario.

- Evitar instalar con curl (linux) o irm (Windows): usar un manejador de paquetes, para que hagan updates automáticos o triggereados por gentle-ai

Windows, usar Scoop, o Chocolatey. Si no se tiene scoop, en Powershell:

    Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser

    Invoke-RestMethod -Uri https://get.scoop.sh | Invoke-Expression

Si no se tiene Chocolatey, instalarlo como dice en https://chocolatey.org/install, en un powershell elevado

    Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))

Luego, con scoop

    scoop install nodejs
    scoop install go
    scoop install gh

Si fallan, instalarlos con chocolatey

    choco install nodejs
    choco install go
    scoop install gh

GIT necesita estar en el PATH: revisar, escribiendo `git`: de otra forma, instalar en forma clásica, bajándolo de la página, o usar scoop o chocolatey (no probado)

Engram también conviene que esté disponible: hay varias formas de instalarlo: aquí se la opción C de ellas. Ver los otros métodos en https://github.com/Gentleman-Programming/engram/blob/main/docs/INSTALLATION.md#windows

Bajar en Descargas/Downloads la ultima release, `engram_<version>_windows_amd64.zip` desde https://github.com/Gentleman-Programming/engram/releases

```powershell

cd Downloads

# Example: extract and add to PATH (PowerShell)
Expand-Archive engram_*_windows_amd64.zip -DestinationPath "$env:USERPROFILE\bin"

# Add to PATH permanently (run once):
[Environment]::SetEnvironmentVariable("Path", "$env:USERPROFILE\bin;" + [Environment]::GetEnvironmentVariable("Path", "User"), "User")
```

Reiniciar Powershell

Probar:

    engram tui

Python: el método recomendado es utilizar Miniconda

1. Desinstale desde **Programas y Características** todo otro Python
2. Descargue el instalador de Miniconda, de https://repo.anaconda.com/miniconda/Miniconda3-latest-Windows-x86_64.exe
3. Active opciones: "Just me", y aunque aparezca desaconsejado, active todas las opciones:

<img width="376" height="290" alt="image" src="https://github.com/user-attachments/assets/27a06f58-ab6c-4dc5-bcb4-fe521e37263d" />

<img width="374" height="287" alt="image" src="https://github.com/user-attachments/assets/287a0bf4-3be8-4861-b43e-cc0990280efd" />

4. Reinicie toda terminal. En una nueva, corra

    conda update conda
    conda update --all

5. Lea https://docs.conda.io/projects/conda/en/latest/user-guide/getting-started.html
6. Fabrique un entorno con un python actualizado, al menos 3.12 - ejmplo

```shell
conda create -n py3.12 python=3.12
```
7. Instale todo lo que quiera ahí.
8. Los agentes de Opencode deben tener como instrucción que cada vez que hagan referencia a python, **deben primero activar esos entornos**, con

```shell
conda activate py3.12
```

Lo mismo antes de levantar cualquier proyecto.

9. Deje instalada algunas cosas que la IA agradecerá, y agregue ipdb para debuggear por consola:

```shell
pip install ipdb pytest pylint ruff black
```

---

Ahora si, cumplidas las dependencias de Gentle-ai, reiniciamos la terminal para que tome los nuevos PATHs, e instalamos así:

    scoop bucket add gentleman https://github.com/Gentleman-Programming/scoop-bucket
    scoop install gentle-ai

Para actualizar: cierre gentle-ai, y corra

    scoop install gentle-ai

Ya tiene Opencode instalado? Ahora en la parte de Providers (/connect, /models) "alimente" OpenCode con todas las APIs. De las pagas: 

- OpenCode Zen
- OpenCode Go (es la misma), 

y si ya tiene APIs pagadas, póngalas también

- OpenAI
- Kimi (moonshot)
- Nvidia,
- etc

Respecto de Claude o Gemini, vea ciertas precauciones en los videos de Gentleman, sobre usar sus API sin pasar por por sus "-cli": claude-cli, gemini-cli, antigravity, etc.

En cualquier caso, puede contratar esos modelos mediante cualquier broker de IAs, como OpenCode Zen, Copilot, OpenRouter, etc.

Agregue **toda otra alternativa**. Las siguientes por ejemplo, no requieren tarjeta de crédito, y tienen muchos modelos gratis en la nube, muy poderosos, como QWen 3.6, Mimo, etc: Ollama Cloud, OpenRouter, e incluso Ollama Local, si lo ha instalado.

Baje ahora hasta la sección donde gentle-ai corre por primera vez.

### Instalar Gentle-ai en Archlinux

Se instala primero linuxbrew. Fuente: <https://linuxconfig.org/how-to-install-brew-on-linux#:~:text=How%20to%20Install%20and%20Use,official%20website%20and%20installation%20instructions>.

```shell
sudo pacman -Sy base-devel curl git nodejs npm go github-cli
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Correr las instrucciones que dice alli, sobre poner brew en el PATH. En el caso especial de zsh, usar estas intrucciones:

```shell
echo >> /home/s/.zshrc
echo 'eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv zsh)"' >> /home/s/.zshrc
eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv zsh)"
```

En el caso de Ubuntu: mismo caso, instalar linuxbrew primero para poder actualizar luego fácil, sin curl

```shell
sudo apt update

sudo apt install build-essential procps curl file git nodejs npm golang-go software-properties-common -y

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

echo 'eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv)"' >> $HOME/.bashrc

eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv)"
```

Probar si brew anda bien:

```shell
brew doctor
brew install btop # para testear
btop # se sale con letra q
whereis btop
```

Gentle-ai además usará gh (el cli de Github) para entender mejor lo que está pasando "arriba" antes de pushear, sobre todo durante los releases. De modo que agregaremos a github-cli. En Ubuntu:

```shell
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-key C99B11DEB97541F0

sudo apt-add-repository https://cli.github.com/packages

sudo apt install gh
```

### Instalar Gentle-ai en Ubuntu y en WSL

Si se está en Ubuntu bajo WSL, y se quiere permitir que gentle-ai configure al vscode, 
instale vscode adentro del WSL, siguiendo la opción "To automatically install the apt repository" de https://code.visualstudio.com/docs/setup/linux#_install-vs-code-on-linux

Luego, gentle-ai necesitará acceso al ~/.copilot para sincronizar ahí sus skills con opencode, codex, etc, de modo que debe interceptar al comando `code` que llama e instala al VSCode para Windows.

Eso se hace llamando a `/usr/share/code/bin/code`. Si se quiere dejar más fácil:

    mv /usr/bin/code /usr/bin/code.windows
    ln -s /usr/share/code/bin/code /usr/bin/code
    code # Code para linux pedirá "yes" para continuar

Luego, puede usar opencode-cli en una terminal de de VSCode, o enlazarlo con Ollama Cloud y algún modelo barato y potente como Kimi. Ver la sección *Mas Bananas gratis*

## Ahora si: instalación de todo el ecosistema de Gentleman

Caso Linux:

```shell
brew tap Gentleman-Programming/homebrew-tap
brew install gentle-ai
brew install engram
```

y hacer seguido

```shell
brew upgrade gentle-ai
brew update && brew upgrade
brew upgrade engram
```

Ambos SO: correr `gh auth login`

Probar si engram anda, con `engram tui`, salir

Correr el comando

    gentle-ai

Ver el el resto de la instalación en

> Video: <https://www.youtube.com/watch?v=UoS_LP-PCG8&t=801s>

Caso Windows:

Por fin: Ahora Gente-ai tiene dependencias cumplidas, y varios agentes para el paso (multi):

**Cerramos Opencode, Visual Code Editor, claude-cli, antigravity, etc*, cuestión que gentle-ai les modifique los system prompt. Y ejecutamos

    gentle-ai

En **Start installation**, las dependencias se deberían ver asi:

<img width="388" height="1083" alt="image" src="https://github.com/user-attachments/assets/45d10761-259a-41b1-840f-1c4465dae3c0" />



Ademas de instalar todo, seleccionar multi agente, si se quiere personalizar el ahorro

```
sdd-orchestrator (coordinator) OpenCode Zen / Claude Opus 4.6
  Set all phases       (OpenCode Zen / Claude Sonnet 4.5)
  sdd-init             OpenCode Zen / Claude Sonnet 4.5
  sdd-explore          OpenCode Zen / Claude Sonnet 4.6
  sdd-propose          OpenCode Zen / Gemini 3.1 Pro Preview
  sdd-spec             OpenCode Zen / Gemini 3.1 Pro Preview
  sdd-design           OpenCode Zen / Claude Opus 4.6
  sdd-tasks            OpenCode Zen / GPT-5.4
  sdd-apply            OpenCode Zen / Claude Sonnet 4.6
  sdd-verify           OpenCode Zen / GPT-5.4
▸ sdd-archive          OpenCode Zen / Claude Sonnet 4.6
```

En prueba Low Cost (29/03/2026) - https://github.com/perfeccion-ar/DM-Encounters

Ver mas en https://www.kimi.com/share/19d3c3b7-dbd2-8370-8000-0000304325a9

```
sdd-orchestrator (coordinator) OpenCode Zen / GPT-5.4
  Set all phases       (OpenCode Zen / MiMo V2 Pro Free)
  sdd-init             OpenCode Zen / MiMo V2 Pro Free
  sdd-explore          OpenCode Zen / MiMo V2 Pro Free
  sdd-propose          OpenCode Zen / MiMo V2 Pro Free
  sdd-spec             OpenCode Zen / MiMo V2 Pro Free
  sdd-design           OpenCode Zen / GPT-5.4
  sdd-tasks            OpenCode Zen / GPT-5.4
  sdd-apply            OpenCode Zen / MiMo V2 Pro Free
▸ sdd-verify           OpenCode Zen / GPT-5.4
  sdd-archive          OpenCode Zen / MiMo V2 Pro Free
```

En prueba 3/4/2026:

```text
Assign Models to SDD Phases

Current assignments:

  sdd-orchestrator (coordinator) OpenRouter / Qwen3.6 Plus (free)
  Set all phases       (OpenCode Zen / MiMo V2 Pro Free)
  sdd-init             OpenCode Zen / MiMo V2 Pro Free
  sdd-explore          OpenCode Zen / MiMo V2 Pro Free
  sdd-propose          OpenCode Zen / MiMo V2 Pro Free
  sdd-spec             OpenCode Zen / MiMo V2 Pro Free
  sdd-design           OpenCode Zen / Qwen3.6 Plus Free
  sdd-tasks            OpenCode Zen / Qwen3.6 Plus Free
  sdd-apply            OpenCode Zen / MiMo V2 Pro Free
  sdd-verify           OpenCode Zen / Qwen3.6 Plus Free
  sdd-archive          OpenCode Zen / MiMo V2 Pro Free

▸ Continue
```

Además, aportes de la comunidad de discord, en https://discord.com/channels/769863833996754944/1488462617524703252/1488462617524703252

![alt text](imagenes/MEJORES_SDD_OPENCODE_2026_001.jpg "Title")
![alt text](imagenes/MEJORES_SDD_OPENCODE_2026_002.jpg "Title")
![alt text](imagenes/MEJORES_SDD_OPENCODE_2026_003.jpg "Title")
![alt text](imagenes/MEJORES_SDD_OPENCODE_2026_004.jpg "Title")
![alt text](imagenes/MEJORES_SDD_OPENCODE_2026_005.jpg "Title")
![alt text](imagenes/MEJORES_SDD_OPENCODE_2026_006.jpg "Title")
![alt text](imagenes/MEJORES_SDD_OPENCODE_2026_007.jpg "Title")
![alt text](imagenes/MEJORES_SDD_OPENCODE_2026_008.jpg "Title")

## Más bananas gratis

Por ejemplo, si necesitamos afinar el código generado por Opencode,
se puede conectar a Ollama Cloud y usar el model Kimi 2.5 cloud dentro de Opencode, e incluso VSCode

Solo hace falta la API de Ollama:

    ollama login

Para probar nomas: se baja unos pocos k, y manda todo a la nube. Es privado... dicen en el disclaimer.

    ollama run kimi-k2.5:cloud

Se puede escoger más modelos en Ollama, ver aquellos que dicen "cloud" para que se ejecuten arriba, contenidos: https://ollama.com/search?c=cloud

> Consumo: 250.000 token horas. Loguearse y ver quota restante en <https://ollama.com/settings>

Luego correr local:

    ollama serve

### Para enlazar Opencode con Ollama Cloud

Escribir `/connect` y buscar Ollama Cloud

<img width="710" height="783" alt="image" src="https://github.com/user-attachments/assets/1c5595a3-c010-478f-9531-915fdd9c3050" />

Pegar la API que nos ha dado (no requiere tarjeta de crédito), y ya podemos acceder a los modelos

<img width="710" height="783" alt="image" src="https://github.com/user-attachments/assets/33ec46aa-b6f4-41c3-a293-ace2167c098a" />

<img width="710" height="783" alt="image" src="https://github.com/user-attachments/assets/64967d65-7901-46a7-8749-58e90484066d" />

En este ejemplo, se puede ver que el agente elegido es solo "Build", no Gentleman, ni Sdd-Orchestator, a los que normalmente se le pone planes pagos, para tener al menos 1 M de tokens. De esa forma no te auto switchea de proveedor, y no ocasiona gastos sorpresivos.

<img width="1090" height="999" alt="image" src="https://github.com/user-attachments/assets/ba62407c-3327-44d1-927b-866371196597" />


### Para enlazar VSCode con Ollama cloud

VSCode puede tunelearse gratis por adentro de ollama. Ver las siguientes capturas

<img width="659" height="383" alt="image" src="https://github.com/user-attachments/assets/dbc5e6bb-729d-4f18-ac38-d56ce29f1e71" />

<img width="659" height="383" alt="image" src="https://github.com/user-attachments/assets/232a46aa-e93b-41b0-9a27-e4a9c6c0f400" />

<img width="868" height="580" alt="image" src="https://github.com/user-attachments/assets/827fd826-27b0-4d1d-a5c4-525bba414b20" />

<img width="874" height="465" alt="image" src="https://github.com/user-attachments/assets/dc24ff55-2f02-4176-9e02-436234b2097b" />

<img width="410" height="225" alt="image" src="https://github.com/user-attachments/assets/e10a13d8-edb4-498e-a7d7-9d04cb729d50" />

Mas tarde, en https://ollama.com/settings

<img width="800" height="446" alt="image" src="https://github.com/user-attachments/assets/a7ffa38b-9b0c-44aa-a9e2-18c4cf34dc71" />
