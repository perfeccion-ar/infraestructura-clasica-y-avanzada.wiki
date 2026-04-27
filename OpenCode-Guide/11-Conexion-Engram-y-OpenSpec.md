## Conexión con Engram

> Fuente: <https://youtu.be/SOxuW5K2FFY?t=2462>

Se usa para resolver el problema de la ventana de contexto, muy propio de claude code
en la cual, para cuando empiece a programar, ya se haya olvidado de la arquitectura que definió al principio.

Por ejemplo que, queríamos trabajar con el patrón Clean Architecture con DI (inyección de dependencias, con capas y baja acoplación) y de golpe se pone a compactar. Todo bien... hasta que ya no puede compactar más, y reduce
a la manera cientifica, recortando.

A menos, supongo, que te pagues el plan del millon de tokens, que es a lo que juegan ellos.
→ Confirmado por Alan! en <https://youtu.be/SOxuW5K2FFY?t=3141>

> Arquitectura previa: para situarlo, sería como RAG/Vector o Fine tuning, pero no requiere instalación, es gratis, y no pide un server

Instalarlo desde <https://github.com/Gentleman-Programming/engram> o con [[gentle-ai]] (ver abajo)

Enlazarlo con opencode, `engram setup opencode` - Como dice en el README.md de [[Engram]], aunque desde adentro del tui también se puede hacer <https://youtu.be/SOxuW5K2FFY?t=3408>

_This does two things:_

- _Copies the plugin to `~/.config/opencode/plugins/engram.ts` (session tracking, Memory Protocol, compaction recovery)_
- _Adds the engram MCP server entry to your opencode.json (the 13 memory tools)_

The plugin also needs the HTTP server running for session tracking:\*

    engram serve &

Éstas son las "memory tools" que integra [[Engram]] en nuestro [[OpenCode]], Claude, etc. Ver <https://github.com/Gentleman-Programming/engram#13-mcp-tools>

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
  → Ejemplo de como Opencode dejó todo anotado en [[Engram]], tras reparar justamente, a [[Engram]], aquí <https://youtu.be/SOxuW5K2FFY?t=3342>

En que secuencia? <https://youtu.be/SOxuW5K2FFY?t=2760> - [[Engram]] Loop

- Sesión 1: Diseñar → mem_save, guarda **decisión**
- Sesión 2: en paralelo, Implementar → mem_search para recuperar **decisión**

La idea es que a futuro, si viene el modelo a arreglar algo, _recupere_ las razones por las cuales eso que estaba
aparentemente roto, estaba así hecho. Quizas era una feature, no un bug.

[[Engram]] tiene UI! → engram tui

Dónde guarda [[Engram]]? <https://youtu.be/SOxuW5K2FFY?t=2919>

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

Ademas, [[Engram]] se auto inyecta en el system prompt de Claude, de [[OpenCode]] cuando arrancan - ver <https://youtu.be/SOxuW5K2FFY?t=2974>

> Recordemos que Claude busca un CLAUDE.md cuando arranca
> Opencode busca el [[AGENTS.md]] que se definió durante el `/init`, como prioridad, luego `~/.config/opencode/AGENTS.md`
> Si es así, estaría cargando a nuestro [[Orquestador]] cuando arranca.
> También carga `~/.config/opencode/opencode.json`, e incluso `~/.claude/CLAUDE.md`

## Engram funcionando

Impresionante demo en vivo <https://youtu.be/SOxuW5K2FFY?t=3283>

## Extras: Gentleman Guardian Angel

Herramienta de revisión de código, gratis: <https://github.com/Gentleman-Programming/gentleman-guardian-angel>

Explicado en <https://www.youtube.com/watch?v=c5Gwx0RcxNE&t=959s>

## Extra: OpenSpec

Es la solución en la que se basa [[Engram]] y [[Spec-Driven-Development (SDD)]]

Lo dejo aquí como referencia, para entender de donde viene la idea.

Es la solución original a cuando el archivo compactado es inexacto o más grande que el contexto: dividirlo en "skills" (habilidades), siguiendo el Spec Driven Development ([[Spec-Driven-Development (SDD)]]), ver openspec.dev.

Tienen incluso sus propios scripts de instalación de skills, ver <https://github.com/Fission-AI/[[OpenSpec]]/blob/main/docs/supported-tools.md>.

> Gentleman menciona que [[OpenSpec]] está bueno, pero que es mejorable, como con su <https://github.com/Gentleman-Programming/sdd-agent-team>
> Ver <https://youtu.be/SOxuW5K2FFY?t=2437> y <https://youtu.be/SOxuW5K2FFY?t=1923>

Ejemplo de <https://github.com/Fission-AI/[[OpenSpec]]/> - Requiere Node.js 20.19.0 o superior.

Instala [[OpenSpec]] globalmente:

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

That produces (see again <https://github.com/Fission-AI/[[OpenSpec]]/blob/main/docs/getting-started.md>)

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

Sería la versión super básica del [[Engram]] y del Agents Team Lite de Gentleman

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


---
**Etiquetas:** #engram #openspec #memoria #persistencia