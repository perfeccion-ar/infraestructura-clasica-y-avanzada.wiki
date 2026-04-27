## Orquestador

Es una mejora de Openspec - como se puede ver en <https://youtu.be/SOxuW5K2FFY?t=2170>

> Ver ademas
>
> - <https://youtu.be/SOxuW5K2FFY?t=2180>
> - <https://youtu.be/SOxuW5K2FFY?t=3887>

La propuesta consiste en que el [[AGENTS.md]] deja de planificar y programar todo. Es algo así como un CEO o un CTO, convirtiéndose en un "[[Orquestador]]" que delega en subagentes, recibiendo informes y utilizando menos tokens y contexto.

> Idea de Gentleman: todo ese esqueleto no debería estar en el repositorio, sino de donde proviene la verdad: el sistema de tickets: Notion, Jira, Trello, etc., y deberían ejecutarse a través de un MCP, un protocolo entre agentes. Gracias al MCP, un servicio o una página puede exponer lo que "se puede hacer" con ellos. Mi duda es,y como se versiona?

Ahora si: como funciona el [[Orquestador]]: <https://youtu.be/SOxuW5K2FFY?t=2102>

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

Ejemplo de [[Spec-Driven-Development (SDD)]] [[Orquestador]]: <https://youtu.be/SOxuW5K2FFY?t=2204> - crear endpoints de usuarios

- Init

- Explora lo que hay
  - Detecta React, ej: un stack Prisma, etc

- `/sdd:new create-users-endpoint` → Inicia un nuevo cambio delegando la exploración + propuesta a sub-agentes.
  - _Abajo están los demas comandos_

- Proposer: define alcance.
  - IA propone POST /api/users/etc
  - Propone también validación con Zod

- Spec: genera requerimientos y escenarios, al mismo tiempo Design trabaja arquitectura técnica
  - Ahora, ya ambos empiezan a persistir en [[OpenSpec]] y en [[Engram]]

- Tasks: No persiste, solo divide entre tareas, ejemplo
  - Hacer Modelos
  - Crear la API
  - Validaciones
  - Testing

- Implementador: codea siguiendo spec + design. Y persiste en [[OpenSpec]] / [[Engram]]

- Verificador: valida contra specs

Por qué todo esto escala ↑ <https://youtu.be/SOxuW5K2FFY?t=2293>

1. Aislamiento de Contexto: porque cada agente solo ve lo que necesita. Sin ruido acumulado.
2. Checkpoints de calidad: el Verifier rechaza si no se cumplen los specs
3. Memoria "Institucional": se guarda en [[Engram]], Openspec las decisiones, y la próxima sesión sigue donde se quedó la otra.


---
**Etiquetas:** #orquestador #agentes #dag #sdd