## Agent Teams Lite: el SDD Orquestador de Gentleman

Fuentes:

- <https://www.youtube.com/watch?v=aKF1JHNDCkY>
- <https://github.com/Gentleman-Programming/Gentleman.Dots/tree/main/GentlemanOpenCode/skill>

Para lograr lo anterior, Agents Team Lite

Inspirado en el Agent Teams de Claude, de agentes colaborativos, pero más liviano.

Repasemos

- [[Engram]], que no pierde contexto entre sesiones
- Pero ademas, este un [[Orquestador]] llamado [[Spec-Driven-Development (SDD)]] Agent Team Lite que busca "solo delegar".
- Usa DAG de dependencias.
- Maneja sub agentes con skills, se integra con su [[Engram]].

**Se puede instalar todo esto con [[gentle-ai]] (ver abajo)** - pero si se quiere una instalación separada:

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
| `/sdd-init`           | Inicializa el contexto [[Spec-Driven-Development (SDD)]]. Detecta stack y arranca el backend de persistencia activo. |
| `/sdd-explore <tema>` | Investiga una idea. Lee el código fuente y compara enfoques. No se crean archivos.     |
| `/sdd-new <nombre>`   | Inicia un nuevo cambio delegando la exploración + propuesta a sub-agentes.             |
| `/sdd-continue`       | Ejecuta la siguiente fase lista por dependencias a través de sub-agente(s).            |
| `/sdd-ff <nombre>`    | Adelanta la planificación con sub-agentes (propuesta → specs → diseño → tareas).       |
| `/sdd-apply`          | Implementa tareas en lotes. Va marcando los ítems a medida que avanza.                 |
| `/sdd-verify`         | Valida la implementación contra los specs. Informa CRITICAL / WARNING / SUGGESTION.    |
| `/sdd-archive`        | Cierra un cambio y persiste el estado final en el almacén de artefactos activo.        |


---
**Etiquetas:** #agent-teams-lite #agentes #gentleman