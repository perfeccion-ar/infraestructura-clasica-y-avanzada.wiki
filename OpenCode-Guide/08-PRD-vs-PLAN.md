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

Debes darle a [[OpenCode]] suficientes detalles para que entienda lo que quieres. Ayuda hablarle como si estuvieras hablando con un desarrollador junior de tu equipo.

> Dale a [[OpenCode]] suficiente contexto y ejemplos para ayudarlo a entender lo que quieres.

Iterar sobre el plan

Una vez que te dé un plan, puedes darle feedback o añadir más detalles.

    Me gustaría diseñar esta nueva pantalla usando un diseño que he usado antes.

[Imagen #1] Mira esta imagen y úsala como referencia.

> Arrastra y suelta imágenes en la terminal para añadirlas al prompt.

[[OpenCode]] puede escanear cualquier imagen que le des y añadirla al prompt. Puedes hacerlo arrastrando y soltando una imagen en la terminal.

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


---
**Etiquetas:** #prd #plan #documentacion #arquitectura