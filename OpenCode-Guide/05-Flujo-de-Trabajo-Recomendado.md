## 💡 Flujo de Trabajo Recomendado

---

En tanto que para proyectos chicos, un pequeño [[PLAN.md]] sería suficiente, para un proyecto a largo plazo, conviene que se organice así:

Parafraseando a The Gentleman Programmer

1. Instalas [[Agent Teams Lite]], y [[Engram]]
2. Alternativamente, Openspec
3. Sería momento de inyectar el [[Agent Teams Lite]]
4. Ver abajo: Creas el `AGENT.md` en tu proyecto definiendo qué skills tiene disponibles el [[Orquestador]] y cómo routear cada tarea. El `AGENT.md` es básicamente el **Menú de Capacidades** que le das al [[Orquestador]]. Sin él, el [[Orquestador]] no sabe qué sub-agentes puede invocar ni para qué sirve cada uno.
5. Te bajas, le copias, le linkeas skills o usas alguna de Gentleman. Ver la sección de skills.
6. Entrevistas a tus usuarios. Generas un [[PRD.md]] para el [[Orquestador]], con la visión de lo que queremos tener. Ejemplo abajo y también en <https://github.com/Gentleman-Programming/[[gentle-ai]]/blob/main/[[PRD.md]]>
7. El [[Orquestador]] lee el PRD, consulta el `AGENT.md` para saber qué agentes/skills tiene disponibles, y distribuye las tareas
8. Y si entiendo bien, luego pedir la generación del [[PLAN.md]],que serán los pasos.

- **Ejecución Dirigida:** Indica a la IA: _"Lee el [[PLAN.md]], ejecuta la tarea 1.2 y actualiza el archivo al terminar"_.
  > - **Tip:** Mantener el `PLAN.md` con las tareas completadas permite que, si abres un nuevo chat o cambias de modelo, la IA "recupere la memoria" del proyecto instantáneamente.


---
**Etiquetas:** #flujo-de-trabajo #mejores-practicas