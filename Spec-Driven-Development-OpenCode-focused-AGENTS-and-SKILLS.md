# OpenCode, Agents, Skills, my HowTo

Curated link of resources, by Sergio Alonso - sergio@eim.esc.edu.ar

Before processing this entire Markdown, it is worth placing each part of it in this State of the Art of what exists, as of February 2026.

Spanish links:

- https://www.youtube.com/watch?v=SOxuW5K2FFY
- https://www.youtube.com/watch?v=S9g76vQA1bU

OpenCode is an open-source agentic coding tool in the style of

- Continue plugin for VS Code, or more precisely, its Continue-cli - see https://docs.continue.dev/cli/overview#key-capabilities
- Claude Code
- OpenAI Codex
- Google:
  - Antigravity (local agent)
  - [Google AI Studio](https://aistudio.google.com/) (in the cloud)
- See differences between each at https://rodrigoolivares.com/prototipa-google-ai-studio-antigravity-tutorial/

... but it's not tied to any specific model or model provider.

## Login

    opencode auth login

Even if you use only free models, check out everything available at https://opencode.ai/docs/zen/#pricing

## If you want to use their own recommended models

If you are new to using LLM providers, we recommend using OpenCode Zen. It’s a curated list of models that have been tested and verified by the OpenCode team.

See https://opencode.ai/zen

1. Run the /connect command in the TUI, select opencode, and head to opencode.ai/auth.

    /connect - provider selector

2. Sign in, add your billing details, and copy your API key.
3. Paste your API key.

    /models to switch the provider models. In the Zen case, these are the ones they certify.

    Quick shortcut for everything: Ctrl + p → Switch model to go ask another model

Some are free while they train their model: from the list https://opencode.ai/docs/zen/#pricing

  - -> Big Pickle, for now  - -> MiniMax M2.1 Free
  - -> Kimi K2.5 Free
  - -> GLM 4.7 Free
  - -> GPT 5 Nano

Also with /connect you can link to whatever you have. The list is huge. For example,

- For Github Copilot (not M365 Copilot, unfortunately), as stated at https://opencode.ai/docs/providers/#github-copilot, run `/connect`, and go to https://github.com/login/device
- The usefulness of Github Copilot is that it acts as a proxy to a lot of models: https://docs.github.com/en/copilot/reference/ai-models/supported-models, including Claude, Gemini, etc.
- **To try for free, what works fast**: from the Copilot list they at least answered me for free after switching model with ctrl + p
- -> claude-haiku-4.5
- -> grok-code-fast-1, they should also:

In any case, after a short while giving commands to those agents, I got "Too Many Requests: quota exceeded [retrying in ~4 weeks attempt #1]", and indeed, in Usage of https://github.com/settings/copilot/features, I had exceeded the "chat messages" limit

- While connecting to Gemini with my free API key directly (the free version is quite broken, it says "gemini is way too hot right now [retrying in 1s attempt #2]"), you can try again:
  - Go to https://aistudio.google.com
  - Get the API key, associated to any project, "Project to use from OpenCode"
  - Choose Gemini 2.5 Flash, which is unlimited. But it "excludes spreadsheet and code files". :(
  - You can choose Gemini 2.5 Pro if you go through; it responds with Flash. Or does it stop serving for programming?
  According to https://www.infobae.com/tecno/2025/12/02/descubre-las-principales-diferencias-entre-la-version-gratuita-y-la-de-pago-de-gemini
    - Google AI Pro plan users can perform up to 100 queries daily with Gemini 2.5 Pro, while AI Ultra users enjoy almost unrestricted access to this model.
    - One of the most differentiating points is the context window, i.e., the amount of text, files, prompts, that the AI can process and remember. The size of the context window is measured in tokens: words, punctuation, symbols, etc. Once this limit is reached, the IA forgets everything, and a new context window takes place. Which means, over time, attention of AIs, like humans "decay", and new outputs are worse.

Mith: more context is better for AIs. Is not. More specific is better, no more noise.

And another difference is the *system prompt*, a prompt that we don't control. Suppose Claude models: the system prompt vary if comes from claude-cli, and opencode (https://youtu.be/SOxuW5K2FFY?t=687)

- More models: See the YouTube links to learn how to certify with more things for free.

## Compacting

One solution to exhausted context: compacting. If IA don't do that when is near to reach its limit, force it, and verify how is going on, to not contaminate next window context.

Following this Gemini example, Gemini's free plan accepts up to 32,000 tokens (about 50 pages of text), while Google AI Pro and Ultra raise this limit to one million tokens (about 1,500 pages). Premium models offer 1M of token. But the noise (the long chat session) is still there, consuming and confusing everything. Other -partial- solutions: RAG and DB Vector, Model retraining (slow, expensive), memory layers (Experimental), Engram (https://github.com/Gentleman-Programming/engram)

## OpenSpec

See https://youtu.be/SOxuW5K2FFY?t=1923

Another solution, when compact file is inexact, or more bigger than context, is to divide: follow SDD, and understand how openspec works, by checking openspec.dev -they have even they own script, see https://github.com/Fission-AI/OpenSpec/blob/main/docs/supported-tools.md

Example from https://github.com/Fission-AI/OpenSpec/ - Requires Node.js 20.19.0 or higher.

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

That produces (see again https://github.com/Fission-AI/OpenSpec/blob/main/docs/getting-started.md)

``` shell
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

An agent "Orchestator" would, read that, and delegate to subgagents, receiving reports and
using less tokens and context. 

> However, this skeletons should not be in the repo "and" where the true comes: the tickets system: Notion, Jira, Trello,, etc, and should run through an MCP, a protocol between agents. Thanks to MCP, a service, a page can expose what "you can do" with them. 

Como funciona el Orquestador: https://youtu.be/SOxuW5K2FFY?t=2102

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

Si lo presentamos como **DAG**, https://youtu.be/SOxuW5K2FFY?t=2180, el flujo sería

- Proposal → Specs y/o Design → Tasks a realizar → Apply → Verify → Archive

Ejemplo de SDD Orchestator: https://youtu.be/SOxuW5K2FFY?t=2204 - crear endpoints de usuarios

- `/sdd:new create-users-endpoint` → Es una skill (medio agente, dirá en el otro video)
- Explora lo que hay 
  - Detecta React, un stack Prisma, etc
- Proposer: define alcance. 
  - IA propone POST /api/users/etc
  - Propone también validación con Zod
- Spec: genera requerimientos y escenarios, al mismo tiempo Design trabaja arquitectura técnica
- Tasks: divide entre tareas, ejemplo
  - Hacer Modelos
  - Crear la API
  - Validaciones
  - Testing
- Implementador: codea siguiendo spec + design
- Verificador: valida contra specs

Por qué todo esto escala ↑ https://youtu.be/SOxuW5K2FFY?t=2293

1. Aislamiento de Contexto: porque cada agente solo ve lo que necesita. Sin ruido acumulado.
2. Checkpoints de calidad: el Verifier rechaza si no se cumplen los specs
3. Memoria "Institucional": se guarda en Engram, Openspec las decisiones, y la próxima sesión sigue donde se quedó la otra.

## El SDD Orchestator de Gentleman

Para lograr lo anterior, hay un orquestador llamado SDD Agent Team que busca "solo delegar". Usa DAG de dependencias. Maneja sub agentes con skills, se integra con su Engram.

```shell
git clone https://github.com/Gentleman-Programming/agent-teams-lite
cd agents-teams-lite
./scripts/install.sh
```

Ver 




TODO: Me quedé en 
- https://youtu.be/SOxuW5K2FFY?t=2258
- https://www.youtube.com/watch?v=c5Gwx0RcxNE&t=959s

## Costs 

To check how much endpoints cost, https://opencode.ai/docs/zen/#pricing

## Switch more models

Alternatively, with `/connect`, you can select one of the other providers https://opencode.ai/docs/providers#directory

## Ollama

### Step-by-Step Setup

Install Ollama: Download and install Ollama from the official website (ollama.com) and ensure it is running in the background (ollama serve).

Pull a Model: Use the Ollama CLI to pull a compatible model that supports tool calling. Models like gpt-oss, qwen3-coder, and deepseek-coder-v2 are recommended.

    ollama pull qwen3-coder:30b

Increase Context Window (Optional but Recommended): For better performance with codebase analysis, create a custom model variant with a larger context window using a Modelfile or the interactive session commands.

    ollama run qwen3-coder:30b

> Here they themselves say that it works with OpenCode, https://ollama.com/library/qwen3-coder

Or in our case

    ubuntu@prodgpu01:~$ OLLAMA_HOST=10.245.96.1 ollama run qwen3-coder:latest

> Or do it inside the open-webui, https://chat.sensar.nl/admin/settings/models

### Inside the interactive session (with Ollama):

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

If opencode-desktop-bin is not updated, check the release at https://github.com/anomalyco/opencode/releases

Then for an installation without curl, more archway,

    wget https://aur.archlinux.org/cgit/aur.git/snapshot/opencode-desktop-bin.tar.gz
    tar xvzf opencode-desktop-bin.tar.gz 
    cd opencode-desktop-bin

Modify the PKGBUILD, and in the line `pkgver=1.1.40` change to the latest release, e.g. `pkgver=1.1.42`

    makepkg -i --skipinteg

If opencode-bin is not updated, wait a bit, or download and touch its PKGBUILD

## Configure OpenCode

Create a configuration file at ~/.config/opencode/opencode.json and add an Ollama provider entry. This tells OpenCode where to find the local Ollama service.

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

https://opencode.ai/docs/tui/#editor-setup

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

- https://github.com/NoeFabris/opencode-antigravity-auth
- https://www.youtube.com/watch?v=H9HMenb9LTk
- https://www.youtube.com/watch?v=wvmMfu_2xac

To integrate it into more things, for example nvim, see https://opencode.ai/docs/ecosystem/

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

Example AGENTS.md, at https://opencode.ai/docs/rules/#example

Tip: generate one at https://agents.md. This takes you to GitHub's search where you can find gems such as

- For Opencode:
  → https://github.com/search?q=path%3AAGENTS.md+NOT+is%3Afork+NOT+is%3Aarchived+opencode&type=code
- For Rails
  -→ https://github.com/diasjorge/following-agent/blob/main/PLAN.md

I am not sure how to use: Ctrl x to show available agents. Implicitly, Plan and Agent

## Add a Plan

> Ivan's tip: if you are paying for Gemini or Claude, use Gemini Pro or Claude Opus for a well-made, well-built plan.
> Also to avoid issues if Gemini Flash or cheaper plans get stuck.

[TAB] to switch to Plan mode, a Read Only type:

*A restricted mode designed for planning and analysis. In plan mode, the following tools are disabled by default:*

- write - Cannot create new files
- edit - Cannot modify existing files, except for files located at .opencode/plans/*.md to detail the plan itself
- patch - Cannot apply patches
- bash - Cannot execute shell commands

This mode is useful when you want the AI to analyze code, suggest changes, or create plans without making any actual modifications to your codebase.

You can tell it to use a simpler model for the plan, and a more expensive or slower one for the build, if you plan to leave it running.

Example of `opencode.json` in the project root or in ~/.config/opencode/opencode.json

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mode": {
    "build": {
      "model": "anthropic/claude-sonnet-4-20250514",
      "prompt": "{file:./prompts/build.txt}",
      "tools": {
        "write": true,
        "edit": true,
        "bash": true
      }
    },
    "plan": {
      "model": "anthropic/claude-haiku-4-20250514",
      "tools": {
        "write": false,
        "edit": false,
        "bash": false
      }
    }
  }
}
```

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

Or, the Desktop App, https://opencode.ai/download, and remember to install its plugins for VS Code as shown there

## SKILLS.md

You can create a folder named skills at the root of the project and put a skill there.

I also saw that they are placed (generally?) in .opencode/skills/

You can download
- from https://agentskills.io
- from https://skills.sh, it has its own command npx that installs them, Npx skills find
  - of which, the first to install would be this, https://skills.sh/vercel-labs/skills/find-skills

Example from https://skills.sh/docs

```shell

npx skills add vercel-labs/agent-skills

eed to install the following packages:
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

◇  Installation Summary ───────────────────────────────────────────────────────╮
│                                                                              │
│  ~/.agents/skills/web-design-guidelines                                      │
│    universal: Amp, Codex, Cursor, Gemini CLI, GitHub Copilot +2 more         │
│    symlink → Claude Code, OpenClaw, Antigravity, Continue, Zencoder +1 more  │
│                                                                              │
├──────────────────────────────────────────────────────────────────────────────╯

◆  Proceed with installation?
│  ● Yes / ○ No

◇  Installation complete
◇  Installed 1 skill ───────────────────────────────────────────────────────────╮
│                                                                               │
│  ✓ ~/.agents/skills/web-design-guidelines                                     │
│    universal: Amp, Codex, Cursor, Gemini CLI, GitHub Copilot +2 more          │
│    symlinked: Claude Code, OpenClaw, Antigravity, Continue, Zencoder, +1 more  │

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

Ver como los usa para SDD el Gentleman Programming, https://www.youtube.com/watch?v=aKF1JHNDCkY

En su repo muestra que maneja Opencode con montones de Skills SDD: https://github.com/Gentleman-Programming/Gentleman.Dots/tree/main/GentlemanOpenCode/skill

## Build the feature

Once you feel comfortable with the plan, switch back to Build mode by hitting the Tab key again.

<TAB> o /agents

And asking it to make the changes. Example: start implementing the plan

Sounds good! Go ahead and make the changes.

## Reuse a plan

Here there would be a plugin to pass it, and reuse a .md as a plan.

https://github.com/IgorWarzocha/opencode-planning-toolkit

Summary: I created a plugins folder in ~/.config/opencode/

Inside,

    git clone https://github.com/IgorWarzocha/opencode-planning-toolkit

And then in `~/.config/opencode/opencode.json` I added, between  "$schema" and "provider"

```json
"plugin": [
    "/home/s/.config/opencode/plugins/opencode-planning-toolkit/index.ts"
  ],
```

Now yes, you can create a reusable plan, as described in https://github.com/IgorWarzocha/opencode-planning-toolkit

    Create a plan for Inventory Control system for restaurants, formally known as economato

It creates it in a subfolder docs inside the project

To reuse it after modifying, there would be something like a read plan

## Summarize the session to reduce context size

    /compact

## Invoke the editor to write a long prompt

Like Ctrl x Ctrl + e in Bash, but Ctrl x here is the Leader

That is, Ctrl + x e

See more key combos at https://gist.github.com/johnlindquist/e2a9c28e8dd6c6434a635507b5a32540

## Explore the project, in case it is new or not mine

@explore and then Ctrl x →

Gives a pretty good sense of the project, what it does, its status, what it understands about it