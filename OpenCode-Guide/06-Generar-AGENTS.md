## Generar o analizar el archivo AGENTS.md

Opciones

- Usar el /init de Opencode
- Usar el /sdd-init del Agents Teams Lite,
- Ver los ejemplos de <https://opencode.ai/docs/rules/#example>
- Generate one at <https://agents.md>. This takes you to GitHub's search where you can find gems such as
- Ejemplos para
  - Opencode: <https://github.com/search?q=path%3AAGENTS.md+NOT+is%3Afork+NOT+is%3Aarchived+opencode&type=code>
  - Rails: <https://github.com/diasjorge/following-agent/blob/main/[[PLAN.md]]>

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

El [[AGENTS.md]] tampoco tiene que ser gigante. Debe ser liviano, que mapee intenciones a skills. Cada [[SKILL.md]]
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


---
**Etiquetas:** #agents #configuracion #monorepo