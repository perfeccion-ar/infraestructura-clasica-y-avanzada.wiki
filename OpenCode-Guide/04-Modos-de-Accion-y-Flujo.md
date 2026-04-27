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


---
**Etiquetas:** #plan-mode #build-mode #flujo-de-trabajo #fuzzy-search