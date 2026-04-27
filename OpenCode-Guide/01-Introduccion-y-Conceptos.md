# OpenCode, Agents, Skills, my HowTo

Estado del Arte, link curados - Copyleft 2026 Sergio Alonso - <sergio@eim.esc.edu.ar>

Fuentes

- Básico, para el que recién empieza, o para el programador que solo promptea.:
  - <https://www.youtube.com/watch?v=S9g76vQA1bU> - Esto es lo que hace un programador moderno en 2026

- Avanzado, enfocado en lo que trata esta guía:
  - <https://www.youtube.com/watch?v=SOxuW5K2FFY> - Cómo ser TONY STARK con IA: Agentes, Subagentes, Memoria y Skills | Curso Completo

## Problemas principales a resolver

- Las IA **no son deterministas** - decirle a una IA que programe de vuelta, no significa que corrija solo el problema: puede introducir toda clase de errores nuevos.
- Si se cambia de modelo para ahorrar dinero, aún peor. Hay que explicar todo de vuelta, compactar, mostrar el plan de nuevo.
- Si se llena la ventana de contexto, la IA comenzará a alucinar. Los planes muy caros resuelven eso, pero también en parte, porque no son infinitos.
- Mith: more context is better for AIs. Is not. More specific is better, no more noise.

Aquí proponemos un flujo de trabajo basado en [[Spec-Driven-Development ([[Spec-Driven-Development (SDD)]])]] ([[Spec-Driven-Development (SDD)]]), usando [[OpenCode]] como agente principal.

Opencode es un agente de terminal de linux, cmd, powershell, llamadas todas, "CLI" o "Command Line Interface".

Alternativas:

- Claude Code - atado a los modelos de Antrophic
- OpenAI Codex - atado a ChatGPT, valores bastante mejores que los de Claudio: <https://developers.openai.com/codex/pricing>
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
  Su utilidad mas importante, es que se enlaza con [[Ollama]]
- Antigravity, como ya se dijo, atado a Gemini, que tambien revende Antrophic
- ProxyIA, es un plugin para el editor PyCharm, agnóstico. Hace lo mismo que Continue.
- Muchos otros editores.

Opencode es también agnóstico, y aunque pacta (hace de broker) en su versión Zen, con los modelos grandes, no está atado a ninguno. Acepta [[Ollama]], OpenRouter... es el que brinda mas opciones.


---
**Etiquetas:** #opencode #sdd #agentes #ia