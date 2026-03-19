# OpenCode, Agents, Skills, my HowTo

Estado del Arte, link curados - Copyleft 2026 Sergio Alonso - <sergio@eim.esc.edu.ar>

Fuente

Básico, para el que recién empieza, o para el programador que solo promptea.:

- <https://www.youtube.com/watch?v=S9g76vQA1bU> - Esto es lo que hace un programador moderno en 2026

Avanzado, enfocado en lo que trata esta guía

- <https://www.youtube.com/watch?v=SOxuW5K2FFY> - Cómo ser TONY STARK con IA: Agentes, Subagentes, Memoria y Skills | Curso Completo

Problemas principales a resolver:

- Las IA **no son deterministas** - decirle a una IA que programe de vuelta, no significa que corrija solo el problema: puede introducir toda clase de errores nuevos.
- Si se cambia de modelo para ahorrar dinero, aún peor. Hay que explicar todo de vuelta, compactar, mostrar el plan de nuevo.
- Si se llena la ventana de contexto, la IA comenzará a alucinar. Los planes muy caros resuelven eso, pero también en parte, porque no son infinitos.

Aquí tenemos una mejor solución.

OpenCode is an open-source agentic coding tool in the style of

- Continue, plugin for VS Code, or more precisely, its Continue-cli - see <https://docs.continue.dev/cli/overview#key-capabilities>
- Claude Code
- OpenAI Codex
- Google:
  - Gemini-cli
  - Antigravity (local agent), un VSCode toqueteado, y menos mal, porque el plugin Gemini Code Assist para VSCode es muy mañoso.
  - [Google AI Studio](https://aistudio.google.com/) (in the cloud)
  - See differences between each at <https://rodrigoolivares.com/prototipa-google-ai-studio-antigravity-tutorial/>

... but it's not tied to any specific model or model provider.

Opencode se puede instalar en la terminal, hay una versión desktop, e incluso puede correr en modo web - <https://opencode.ai/docs/web/>

Propuesta: trabajar por Model Router, con cambio de motor por fase según DAG

> Ver <https://youtu.be/SOxuW5K2FFY?t=3887>

Lo que quiere decir: Opencode, agnóstico del modelo de IA, entrega, vía AGENTS.md, a cada modelo le entrega solo lo que tiene que hacer, las skills que necesita, controla la ruta con especificaciones basadas en Openspec y/o sdd-agent-team, y persiste ciertos pasos en Engram.

Todo este DAG, switcheando, mediante, ver abajo, el comando `/models`

- Gemini Pro para Arquitectura, también Opus
- Sonnet, Kimi: para implementación
- Codex: Testing, bugs hunting
- Claude pelado: para review, pr

## Login

    opencode auth login

Even if you use only free models, check out everything available at <https://opencode.ai/docs/zen/#pricing>

## If you want to use their own recommended models

If you are new to using LLM providers, we recommend using OpenCode Zen. It’s a curated list of models that have been tested and verified by the OpenCode team.

See <https://opencode.ai/zen>

> Sin embargo Alan menciona que se paga Codex, Claude y Gemini PRO (y de seguro mete las API en OpenCode)
> Por qué? Porque posiblemente le es más redituable pagar "tarifa plana por mes" en lugar de usar Opencode Zen como pasarela, "por token".
> Y por eso debe estar considerando Opencode Black

1. Run the /connect command in the TUI, select opencode, and head to opencode.ai/auth.

   /connect - provider selector

2. Sign in, add your billing details, and copy your API key.
3. Paste your API key.

   /models to switch the provider models. In the Zen case, these are the ones they certify.

   Quick shortcut for everything: Ctrl + p → Switch model to go ask another model

Some are free while they train their model: from the list <https://opencode.ai/docs/zen/#pricing>

- -> Big Pickle, and MiniMax M2.1 gratis por ahora, entrenando sus modelos.
- -> Kimi K2.5 Free
- -> GLM 4.7 Free
- -> GPT 5 Nano

Also with /connect you can link to whatever you have. The list is huge. For example,

- For Github Copilot (not M365 Copilot, unfortunately), as stated at <https://opencode.ai/docs/providers/#github-copilot>, run `/connect`, and go to <https://github.com/login/device>
- The usefulness of Github Copilot is that it acts as a proxy to a lot of models: <https://docs.github.com/en/copilot/reference/ai-models/supported-models>, including Claude, Gemini, etc.
- **To try for free, what works fast**: from the Copilot list they at least answered me for free after switching model with ctrl + p
  - -> claude-haiku-4.5
  - -> grok-code-fast-1, they should also:

In any case, after a short while giving commands to those agents, I got "Too Many Requests: quota exceeded [retrying in ~4 weeks attempt #1]", and indeed, in Usage of <https://github.com/settings/copilot/features>, I had exceeded the "chat messages" limit

- While connecting to Gemini with my free API key directly (the free version is quite broken, it says "gemini is way too hot right now [retrying in 1s attempt #2]"), you can try again:
  - Go to <https://aistudio.google.com>
  - Get the API key, associated to any project, "Project to use from OpenCode"
  - Choose Gemini 2.5 Flash, which is unlimited. But it "excludes spreadsheet and code files". :(
  - You can choose Gemini 2.5 Pro if you go through; it responds with Flash. Or does it stop serving for programming?
    According to <https://www.infobae.com/tecno/2025/12/02/descubre-las-principales-diferencias-entre-la-version-gratuita-y-la-de-pago-de-gemini>
    - Google AI Pro plan users can perform up to 100 queries daily with Gemini 2.5 Pro, while AI Ultra users enjoy almost unrestricted access to this model.
    - One of the most differentiating points is the context window, i.e., the amount of text, files, prompts, that the AI can process and remember. The size of the context window is measured in tokens: words, punctuation, symbols, etc. Once this limit is reached, the IA forgets everything, and a new context window takes place. Which means, over time, attention of AIs, like humans "decay", and new outputs are worse.

Mith: more context is better for AIs. Is not. More specific is better, no more noise.

And another difference is the _system prompt_, a prompt that we don't control. Suppose Claude models: the system prompt vary if comes from claude-cli, and opencode (<https://youtu.be/SOxuW5K2FFY?t=687>)

- More models: See the YouTube links to learn how to certify with more things for free.

## Compacting

One solution to exhausted context: compacting. If IA don't do that when is near to reach its limit, force it, and verify how is going on, to not contaminate next window context.

Following this Gemini example, Gemini's free plan accepts up to 32,000 tokens (about 50 pages of text), while Google AI Pro and Ultra raise this limit to one million tokens (about 1,500 pages). Premium models offer 1M of token. But the noise (the long chat session) is still there, consuming and confusing everything. Other -partial- solutions: RAG and DB Vector, Model retraining (slow, expensive), memory layers (Experimental), Engram (<https://github.com/Gentleman-Programming/engram>)

## Add a Plan

Yo creo que no está mal, si el propósito tras algo de charla de darle imágenes, se vuelca como un PRD.md, ver abajo.

> Ivan's tip: if you are paying for Gemini or Claude, use Gemini Pro or Claude Opus for a well-made, well-built plan.
> Also to avoid issues if Gemini Flash or cheaper plans get stuck.

[TAB] to switch to Plan mode, a Read Only type:

_A restricted mode designed for planning and analysis. In plan mode, the following tools are disabled by default:_

- write - Cannot create new files
- edit - Cannot modify existing files, except for files located at .opencode/plans/\*.md to detail the plan itself
- patch - Cannot apply patches
- bash - Cannot execute shell commands

This mode is useful when you want the AI to analyze code, suggest changes, or create plans without making any actual modifications to your codebase.

You can tell it to use a simpler model for the plan, and a more expensive or slower one for the build, if you plan to leave it running.

Now let’s describe what we want it to do.

    When a user deletes a note, we'd like to flag it as deleted in the database.
    Then create a screen that shows all the recently deleted notes.
    From this screen, the user can undelete a note or permanently delete it.

You want to give OpenCode enough details to understand what you want. It helps to talk to it like you are talking to a junior developer on your team.

> Give OpenCode plenty of context and examples to help it understand what you want.

Iterate on the plan

Once it gives you a plan, you can give it feedback or add more details.

    We'd like to design this new screen using a design I've used before.

[Image #1] Take a look at this image and use it as a reference.

> Drag and drop images into the terminal to add them to the prompt.

OpenCode can scan any images you give it and add them to the prompt. You can do this by dragging and dropping an image into the terminal.

If it does not work in Terminator, use one of these

- WezTerm, cross-platform
- Alacritty, cross-platform
- Ghostty, Linux and macOS
- Kitty, Linux and macOS

Or, the Desktop App, <https://opencode.ai/download>, and remember to install its plugins for VS Code as shown there
Or, the Opencode Web mode, ver abajo.

## OpenSpec

> Antes de proseguir, Gentleman menciona que está bueno, pero que es mejorable, como con su <https://github.com/Gentleman-Programming/sdd-agent-team>
> Ver <https://youtu.be/SOxuW5K2FFY?t=2437>

See <https://youtu.be/SOxuW5K2FFY?t=1923>

Another solution, when compact file is inexact, or more bigger than context, is to divide:
follow SDD, and understand how openspec works, by checking openspec.dev -they have even they
own script, see <https://github.com/Fission-AI/OpenSpec/blob/main/docs/supported-tools.md>

Example from <https://github.com/Fission-AI/OpenSpec/> - Requires Node.js 20.19.0 or higher.

Install OpenSpec globally:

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
└── config.yaml
```

## Orchestator

Es una mejora de lo anterior, como se puede ver en <https://youtu.be/SOxuW5K2FFY?t=2170>

An agent "Orchestator" would, read that, and delegate to subgagents, receiving reports and
using less tokens and context.

> However, this skeletons should not be in the repo "and" where the true comes: the tickets system: Notion, Jira, Trello,, etc, and should run through an MCP, a protocol between agents. Thanks to MCP, a service, a page can expose what "you can do" with them.

Como funciona el Orquestador: <https://youtu.be/SOxuW5K2FFY?t=2102>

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

Si lo presentamos como **DAG**, <https://youtu.be/SOxuW5K2FFY?t=2180>, el flujo sería

- Proposal → Specs y/o Design → Tasks a realizar → Apply → Verify → Archive

Ejemplo de SDD Orchestator: <https://youtu.be/SOxuW5K2FFY?t=2204> - crear endpoints de usuarios

- `/sdd:new create-users-endpoint` → Es una skill (medio agente, dirá en el otro video)
  - _Abajo están los demas comandos_
- Explora lo que hay
  - Detecta React, ej: un stack Prisma, etc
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

## El SDD Orchestator de Gentleman

Para lograr lo anterior, Agents Team Lite

Inspirado en el Agent Teams de Claude, de agentes colaborativos, pero más liviano.

Repasemos

- Engram, que no pierde contexto entre sesiones
- Pero ademas, este un orquestador llamado SDD Agent Team Lite que busca "solo delegar".
- Usa DAG de dependencias.
- Maneja sub agentes con skills, se integra con su Engram.

```shell
git clone https://github.com/Gentleman-Programming/agent-teams-lite
cd agents-teams-lite
./scripts/install.sh
```

Luego se instala sobre nuestra tool (Opencode, Claude cli, Gemini-cli, VSCode + Copilot, Antigravity, etc):

- <https://github.com/Gentleman-Programming/agent-teams-lite#installation>

Se instala como una skill, no como un agente, para hacerse agnóstico (<https://www.youtube.com/watch?v=c5Gwx0RcxNE&t=959s>)

Y se usa así:

- <https://www.youtube.com/watch?v=c5Gwx0&t=959s> (Explicado básico), y
- <https://youtu.be/SOxuW5K2FFY?t=2406>

Comandos: <https://github.com/Gentleman-Programming/agent-teams-lite?tab=readme-ov-file#commands>

| Command                | What It Does                                                                         |
| ---------------------- | ------------------------------------------------------------------------------------ |
| `/sdd-init`            | Initialize SDD context. Detects stack and bootstraps the active persistence backend. |
| `/sdd-explore <topic>` | Investigate an idea. Reads codebase, compares approaches. No files created.          |
| `/sdd-new <name>`      | Start a new change by delegating exploration + proposal to sub-agents.               |
| `/sdd-continue`        | Run the next dependency-ready phase via sub-agent(s).                                |
| `/sdd-ff <name>`       | Fast-forward planning with sub-agents (proposal → specs → design → tasks).           |
| `/sdd-apply`           | Implement tasks in batches. Checks off items as it goes.                             |
| `/sdd-verify`          | Validate implementation against specs. Reports CRITICAL / WARNING / SUGGESTION.      |
| `/sdd-archive`         | Close a change and persist final state in the active artifact store.                 |

## Conexión con Engram

- <https://youtu.be/SOxuW5K2FFY?t=2462> - es para resolver el problema de la ventana de contexto, muy propio de claude code
  en la cual, para cuando empiece a programar, ya se haya olvidado de la arquitectura que definió al principio. Por ejemplo que
  queríamos trabajar con el patrón Clean Architecture con DI (inyección de dependencias, con capas y baja acoplación) y de golpe
  se pone a compactar. Hasta que ya no puede compactar más.

A menos, supongo, que te pagues el plan del millon de tokens, que es a lo que juegan ellos.
→ Confirmado por Alan en <https://youtu.be/SOxuW5K2FFY?t=3141>

> Arquitectura previa: para situarlo, sería como RAG/Vector o Fine tuning, pero no requiere instalación, es gratis, y no pide un server

Instalarlo desde <https://github.com/Gentleman-Programming/engram>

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
> Opencode busca el AGENTS.md que se definió durante el `/init`, como prioridad, luego `~/.config/opencode/AGENTS.md`,
> también `~/.config/opencode/opencode.json`, e incluso `~/.claude/CLAUDE.md`

## Engram funcionando

Impresionante demo en vivo <https://youtu.be/SOxuW5K2FFY?t=3283>

## Costs

To check how much endpoints cost, <https://opencode.ai/docs/zen/#pricing>

## Switch more models

Alternatively, with `/connect`, you can select one of the other providers <https://opencode.ai/docs/providers#directory>

## Ollama

### Step-by-Step Setup

Install Ollama: Download and install Ollama from the official website (ollama.com) and ensure it is running in the background (ollama serve).

Pull a Model: Use the Ollama CLI to pull a compatible model that supports tool calling. Models like gpt-oss, qwen3-coder, and deepseek-coder-v2 are recommended.

    ollama pull qwen3-coder:30b

Increase Context Window (Optional but Recommended): For better performance with codebase analysis, create a custom model variant with a larger context window using a Modelfile or the interactive session commands.

    ollama run qwen3-coder:30b

> Here they themselves say that it works with OpenCode, <https://ollama.com/library/qwen3-coder>

Or in our case

    ubuntu@prodgpu01:~$ OLLAMA_HOST=10.245.96.1 ollama run qwen3-coder:latest

> Or do it inside the open-webui, <https://chat.sensar.nl/admin/settings/models>

### Inside the interactive session (with Ollama)

```
/set parameter num_ctx 16384
/save qwen3-coder:latest
/bye
```

## Install OpenCode

Install the OpenCode CLI, TUI, or VS Code extension as per the OpenCode documentation.

    paru opencode-bin o opencode

and

    paru opencode-desktop-bin

If opencode-desktop-bin is not updated, check the release at <https://github.com/anomalyco/opencode/releases>

Then for an installation without curl, more archway,

    wget https://aur.archlinux.org/cgit/aur.git/snapshot/opencode-desktop-bin.tar.gz
    tar xvzf opencode-desktop-bin.tar.gz
    cd opencode-desktop-bin

Modify the PKGBUILD, and in the line `pkgver=1.1.40` change to the latest release, e.g. `pkgver=1.1.42`

    makepkg -i --skipinteg

If opencode-bin is not updated, wait a bit, or download and touch its PKGBUILD

## Configure OpenCode

Create a configuration file at ~/.config/opencode/opencode.json and add an Ollama provider entry. This tells OpenCode where to find the local Ollama service.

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

Create a project or join one. It needs git, e.g., ~/Downloads/Economato, with `git init`

## To avoid interfering with VS Code configuration, and go for others like vim

<https://opencode.ai/docs/tui/#editor-setup>

### Editor setup

Both the /editor and /export commands use the editor specified in your EDITOR environment variable.

Example for nano or vim

- export EDITOR=nano
- export EDITOR=vim

For GUI editors, VS Code, Cursor, VSCodium, Windsurf, Zed, etc, include --wait

    export EDITOR="code --wait"

To make it permanent, add this to your shell profile; ~/.bashrc, ~/.zshrc, etc.

Popular editor options include:

- code - Visual Studio Code
- cursor - Cursor
- windsurf - Windsurf
- nvim - Neovim editor
- vim - Vim editor
- nano - Nano editor
- notepad - Windows Notepad
- subl - Sublime Text

Some editors like VS Code need to be started with the --wait flag.
Some editors need command-line arguments to run in blocking mode. The --wait flag makes the editor process block until closed.

Also with Antigravity, and more AI providers, beware bans and see if those AIs are certified

- <https://github.com/NoeFabris/opencode-antigravity-auth>
- <https://www.youtube.com/watch?v=H9HMenb9LTk>
- <https://www.youtube.com/watch?v=wvmMfu_2xac>

To integrate it into more things, for example nvim, see <https://opencode.ai/docs/ecosystem/>

## Use Fuzzy Search to explicitly include files in the project

For example, if I dont understand this library:

    How is authentication handled in @packages/functions/src/api/index.ts

## Generate or analyze AGENTS.md

Once inside the project, and with the OpenCode or OpenCode Desktop running:

    initialize OpenCode for the project by running the following command.

    /init

This will get OpenCode to analyze your project and create an AGENTS.md file in the project root.

You should commit your project's AGENTS.md file to Git.

This helps OpenCode understand the project structure and the coding patterns used.

Example AGENTS.md, at <https://opencode.ai/docs/rules/#example>

```markdown
# SST v3 Monorepo Project

This is an SST v3 monorepo with TypeScript. The project uses bun workspaces for package management.

## Project Structure

- `packages/` - Contains all workspace packages (functions, core, web, etc.)
- `infra/` - Infrastructure definitions split by service (storage.ts, api.ts, web.ts)
- `sst.config.ts` - Main SST configuration with dynamic imports

## Code Standards

- Use TypeScript with strict mode enabled
- Shared code goes in `packages/core/` with proper exports configuration
- Functions go in `packages/functions/`
- Infrastructure should be split into logical files in `infra/`

## Monorepo Conventions

- Import shared modules using workspace names: `@my-app/core/example`
```

Tip: generate one at <https://agents.md>. This takes you to GitHub's search where you can find gems such as

- For Opencode:
  → <https://github.com/search?q=path%3AAGENTS.md+NOT+is%3Afork+NOT+is%3Aarchived+opencode&type=code>
- For Rails
  -→ <https://github.com/diasjorge/following-agent/blob/main/PLAN.md>

I am not sure how to use: Ctrl x to show available agents. Implicitly, Plan and Agent

Consejo de Gentleman: <https://youtu.be/SOxuW5K2FFY?t=3523>

El AGENTS.md tampoco tiene que ser gigante. Debe ser liviano, que mapee intenciones a skills. Cada SKILL.md
tiene patrones, antipatrones y templates. Solo agrega lo que nececitas.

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

En el caso de antigravity, se usan, globalmente y por proyecto, así: <https://antigravity.google/docs/skills>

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

📁 2. A nivel proyecto

Dentro del repo:

    ./.opencode/skills/

Ejemplo:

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

You can download

- from <https://agentskills.io>
- from <https://skills.sh>, it has its own command npx that installs them, Npx skills find
  - of which, the first to install would be this, <https://skills.sh/vercel-labs/skills/find-skills>

### Si se usa el skill-creator de Alan

> <https://youtu.be/SOxuW5K2FFY?t=3545>

Cada persona del equipo tiene su juego de skills, ej:

- SKILL.md Dev Frontend → CONVENCIONES: estilos, naming
- SKILL.md Tech Lead: → PATRONES: arquitectura, DDD, SOLID
- SKILL.md QA Engineer: → Checklists: Testing, PR reviews

El jefe de proyecto, o los seniors deberían crear skills también para los módulos, o para tareas repetitivas (ver más abajo)
Por ejemplo para deployar? Revisar calidad, escanear vulnerabilidas antes que el CI/CD?
Si, al menos para empaquetar un deb, un PKGBUILD para AUR, o para homebrew: <https://youtu.be/SOxuW5K2FFY?t=3594>

Para eso, se debería tener un **Skills Registry** donde están todos, elegidos en grupo, mantenidos, votados.
En el caso de Gentleman, entiendo que sería este repo de _skills modulares_, que funciona parecido a skills.sh (ver mas abajo)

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

### Si en cambio se sigue el camino de <https://skills.sh/docs>

Hay algo parecido: un registry general, de donde se puede copiar, si son varios repos separados con los
que estoy trabajando en la computadora, o links hacia ~.agents/skills/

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

## SDD

Ver como los usa para SDD el Gentleman Programming, <https://www.youtube.com/watch?v=aKF1JHNDCkY>

En su repo muestra que maneja Opencode con montones de Skills SDD: <https://github.com/Gentleman-Programming/Gentleman.Dots/tree/main/GentlemanOpenCode/skill>

## Build the feature

Once you feel comfortable with the plan, switch back to Build mode by hitting the Tab key again.

<TAB> o /agents

And asking it to make the changes. Example: start implementing the plan

Sounds good! Go ahead and make the changes.

## Reuse a plan - aunque probablemente Gentleman con Engram y Agents Team Lite lo hagan mejor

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

## Gentleman Guardian Angel

Herramienta de revisión de código, gratis: <https://github.com/Gentleman-Programming/gentleman-guardian-angel>

Explicado en <https://www.youtube.com/watch?v=c5Gwx0RcxNE&t=959s>

## PRD.md

TODO: Me quedé en <https://www.youtube.com/watch?v=c5Gwx0RcxNE&t=959s>

- Como hace en <https://youtu.be/SOxuW5K2FFY?t=3424> para tener una ventana en Opencode a la derecha con un estado?

TODO: Revisar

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

# PRD vs. Plan de Implementación (IA Workflow)

En el desarrollo asistido por IA (Cursor, Windsurf, Agentes), la separación de responsabilidades entre
el **"Qué"** y el **"Cómo"** es vital para evitar alucinaciones y código redundante.

---

## 📊 Comparativa de Documentos

| Característica  | `prd.md` (Product Requirements)                             | `plan.md` (Implementation Plan)                                    |
| :-------------- | :---------------------------------------------------------- | :----------------------------------------------------------------- |
| **Enfoque**     | El **Qué** y el **Por qué**.                                | El **Cómo** y el **Cuándo**.                                       |
| **Audiencia**   | Visión estratégica (Usuario + IA).                          | Ejecución técnica (Dev + IA).                                      |
| **Estabilidad** | Estático (cambia con la idea).                              | Dinámico (cambia con el código).                                   |
| Contenido       | Visión, objetivos, historias de usuario, reglas de negocio. | Arquitectura técnica, pasos de código, archivos a crear/modificar. |
| **Propósito**   | Define el destino final.                                    | Define la ruta paso a paso.                                        |

---

## 📄 1. prd.md (Documento de Requisitos)

Es la "Constitución" de tu proyecto. Sirve para que la IA no pierda de vista el objetivo de negocio mientras escribe funciones técnicas.

- **User Stories:** "Como administrador, quiero generar reportes de stock automáticamente".
- **Funcionalidades Core (MVP):** Lista de lo mínimo indispensable.
- **Restricciones:** Stack tecnológico, límites de seguridad o rendimiento.
- **Flujos de Usuario:** Descripción del camino que recorre quien usa la app.

## 📝 2. plan.md (Plan de Implementación)

Es la hoja de ruta táctica. Divide el desarrollo en tareas atómicas para que la IA no intente hacer todo de una vez y sature su contexto.

- **Arquitectura:** Definición de modelos de base de datos y endpoints.
- **Fases de Desarrollo:** - _Fase 1:_ Setup de entorno y DB.
  - _Fase 2:_ Backend y Lógica.
  - _Fase 3:_ Frontend y UI.
- **Checklist de Tareas:** Lista granular con `[ ]` para marcar progreso.
- **Estructura de Archivos:** Mapa visual de dónde irá cada componente.

---

## 💡 Flujo de Trabajo Recomendado

1. **Creación del PRD:** Define la visión con la IA.
2. **Generación del Plan:** Pide a la IA que cree el `plan.md` basándose estrictamente en el `prd.md`.
3. **Ejecución Dirigida:** Indica a la IA: _"Lee el plan.md, ejecuta la tarea 1.2 y actualiza el archivo al terminar"_.

> **Tip:** Mantener el `plan.md` con las tareas completadas permite que, si abres un nuevo chat o cambias de modelo, la IA "recupere la memoria" del proyecto instantáneamente.

Evidentemente, si los PRD.md son un standard, hay que seguir lo que dice Alan, "lo armas con la IA al principio del proyecto".

Ejemplo de PRD.md de uno de sus proyectos: <https://github.com/Gentleman-Programming/gentle-ai/blob/main/PRD.md>

Luego contesta en los comentarios:

El flujo es así:

1. Vos creás el `agent.md` en tu proyecto definiendo qué skills tiene disponibles el orquestador y cómo routear cada tarea
2. Le das el PRD al orquestador
3. El orquestador lee el PRD, consulta el `agent.md` para saber qué agentes/skills tiene disponibles, y distribuye las tareas

El `agent.md` es básicamente el menú de capacidades que le das al orquestador. Sin él, el orquestador no sabe qué sub-agentes puede invocar ni para qué sirve cada uno.

Es así de simple: vos definís la arquitectura del equipo, el orquestador la ejecuta. ¿Se entiende?
