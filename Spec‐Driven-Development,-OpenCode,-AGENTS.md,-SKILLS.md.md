.

# OpenCode, Agentes, Habilidades, mi HowTo

Enlace de recursos curado por Sergio Alonso - sergio@eim.esc.edu.ar

Antes de procesar todo este Markdown, vale la pena colocar cada parte del mismo en este Estado del Arte de lo que existe, a febrero de 2026.

Enlaces en español:

- https://www.youtube.com/watch?v=SOxuW5K2FFY
- https://www.youtube.com/watch?v=S9g76vQA1bU

OpenCode es una herramienta de codificación de agencia de código abierto al estilo de

- Complemento Continue para VS Code, o más precisamente, su Continue-cli: consulte https://docs.continue.dev/cli/overview#key-capabilities
- Claude Code
- Códice OpenAI
- Google:
- Antigravedad (agente local)
- [Google AI Studio](https://aistudio.google.com/) (en la nube)
- Ver diferencias entre cada uno en https://rodrigoolivares.com/prototipa-google-ai-studio-antigravity-tutorial/

... pero no está vinculado a ningún modelo o proveedor de modelos específico.

## Acceso

inicio de sesión de autenticación de código abierto

Incluso si solo utiliza modelos gratuitos, consulte todo lo disponible en https://opencode.ai/docs/zen/#pricing

## Si desea utilizar sus propios modelos recomendados

Si no tienes experiencia en el uso de proveedores LLM, te recomendamos OpenCode Zen. Se trata de una lista seleccionada de modelos probados y verificados por el equipo de OpenCode.

Ver https://opencode.ai/zen

1. Ejecute el comando /connect en la TUI, seleccione opencode y diríjase a opencode.ai/auth.

/connect - selector de proveedores

2. Inicie sesión, agregue sus datos de facturación y copie su clave API.
3. Pegue su clave API.

/models para cambiar los modelos del proveedor. En el caso de Zen, estos son los que certifican.

Atajo rápido para todo: Ctrl + p → Cambiar modelo para ir a preguntar a otro modelo

Algunos son gratuitos mientras entrenan su modelo: de la lista https://opencode.ai/docs/zen/#pricing

- -> Big Pickle, por ahora - -> MiniMax M2.1 Gratis
- -> Kimi K2.5 Gratis
- -> GLM 4.7 Gratis
- -> GPT 5 Nano

También con /connect puedes vincular lo que tengas. La lista es enorme. Por ejemplo,

- Para Github Copilot (no M365 Copilot, desafortunadamente), como se indica en https://opencode.ai/docs/providers/#github-copilot, ejecute `/connect` y vaya a https://github.com/login/device
- La utilidad de Github Copilot es que actúa como proxy para muchos modelos: https://docs.github.com/en/copilot/reference/ai-models/supported-models, incluidos Claude, Gemini, etc.
- **Para probar gratis lo que funciona rápido**: de la lista de Copilot al menos me respondieron gratis después de cambiar de modelo con ctrl + p
- -> claude-haiku-4.5
- -> grok-code-fast-1, también deberían:

En cualquier caso, después de un rato dando órdenes a esos agentes, me salió "Demasiadas solicitudes: cuota excedida [reintentando en ~4 semanas intento #1]", y de hecho, en Uso de https://github.com/settings/copilot/features, había excedido el límite de "mensajes de chat".

- Al conectarte directamente a Gemini con mi clave API gratuita (la versión gratuita está bastante rota, dice "Gemini está demasiado activo en este momento [reintentando en 1 segundo, intento n.° 2]"), puedes volver a intentarlo:
- Vaya a https://aistudio.google.com
- Obtener la clave API, asociada a cualquier proyecto, "Proyecto a utilizar desde OpenCode"
Elige Gemini 2.5 Flash, que es ilimitado. Pero excluye hojas de cálculo y archivos de código. :(
Puedes elegir Gemini 2.5 Pro si continúas; responde con Flash. ¿O deja de funcionar para programar?
Según https://www.infobae.com/tecno/2025/12/02/descubre-las-principales-diferencias-entre-la-version-gratuita-y-la-de-pago-de-gemini
- Los usuarios del plan Google AI Pro pueden realizar hasta 100 consultas diarias con Gemini 2.5 Pro, mientras que los usuarios de AI Ultra disfrutan de acceso casi ilimitado a este modelo.
Uno de los puntos más diferenciadores es la ventana de contexto, es decir, la cantidad de texto, archivos e indicaciones que la IA puede procesar y recordar. El tamaño de la ventana de contexto se mide en tokens: palabras, puntuación, símbolos, etc. Una vez alcanzado este límite, la IA olvida todo y se crea una nueva ventana de contexto. Esto significa que, con el tiempo, la atención de las IA, al igual que la de los humanos, disminuye y los nuevos resultados son peores.

Mito: más contexto es mejor para las IA. No lo es. Más específico es mejor, sin más ruido.

Otra diferencia es el *símbolo del sistema*, un mensaje que no controlamos. Supongamos que Claude modela: el mensaje del sistema varía si proviene de claude-cli y código abierto (https://youtu.be/SOxuW5K2FFY?t=687).

- Más modelos: Consulta los enlaces de YouTube para aprender a certificarte con más cosas gratis.

## Compactación

Una solución para el contexto agotado: compactar. Si la IA no lo hace cuando está cerca de alcanzar su límite, forzarla y verificar cómo funciona para no contaminar el contexto de la siguiente ventana.

Siguiendo el ejemplo de Gemini, su plan gratuito acepta hasta 32 000 tokens (unas 50 páginas de texto), mientras que Google AI Pro y Ultra elevan este límite a un millón de tokens (unas 1500 páginas). Los modelos premium ofrecen 1 millón de tokens. Sin embargo, el ruido (la larga sesión de chat) sigue ahí, consumiendo y confundiendo todo. Otras soluciones parciales: RAG y DB Vector, reentrenamiento de modelos (lento y costoso), capas de memoria (experimental), engrama (https://github.com/Gentleman-Programming/engram).

## Especificación abierta

Ver https://youtu.be/SOxuW5K2FFY?t=1923

Otra solución, cuando el archivo compacto es inexacto o más grande que el contexto, es dividirlo: siga SDD y comprenda cómo funciona OpenSpec, consultando openspec.dev (incluso tienen su propio script, consulte https://github.com/Fission-AI/OpenSpec/blob/main/docs/supported-tools.md)

Ejemplo de https://github.com/Fission-AI/OpenSpec/ - Requiere Node.js 20.19.0 o superior.

Instalar OpenSpec globalmente:

npm install -g @fission-ai/openspec@latest
Luego navegue hasta el directorio de su proyecto e inicialice:

cd tu-proyecto
openspec init --tools opencode, claude, cursor, etc.

Ahora dile a tu IA: /opsx:propose <what-you-want-to-build> - preparará un esqueleto

``concha
Tú: /opsx:propose agregar modo oscuro
IA: Se creó openspec/changes/add-dark-mode/
✓ propuesta.md — por qué estamos haciendo esto, qué está cambiando
✓ especificaciones/ — requisitos y escenarios
✓ design.md — enfoque técnico
✓ tasks.md — lista de verificación de implementación
¡Listo para implementación!

Tú: /opsx:aplicar
IA: Implementando tareas...
✓ 1.1 Agregar proveedor de contexto de tema
✓ 1.2 Crear componente de alternancia
✓ 2.1 Agregar variables CSS
✓ 2.2 Conectar el almacenamiento local
¡Todas las tareas completadas!

Tú: /opsx:archivo
IA: Archivado en openspec/changes/archive/2025-01-23-add-dark-mode/
Especificaciones actualizadas. Listo para la siguiente función.
```

Esto produce (ver nuevamente https://github.com/Fission-AI/OpenSpec/blob/main/docs/getting-started.md)

``` concha
especificación abierta/
├── especificaciones/ # Fuente de verdad (el comportamiento de su sistema)
│ └── <dominio>/
│ └── especificación.md
├── cambios/ # Actualizaciones propuestas (una carpeta por cambio)
│ └── <cambiar-nombre>/
│ ├── propuesta.md
│ ├── diseño.md
│ ├── tareas.md
│ └── especificaciones/ # Especificaciones delta (qué está cambiando)
│ └── <dominio>/
│ └── especificación.md
└── config.yaml
```

Un agente "Orquestador" leería eso y delegaría en subagentes, recibiendo informes y
utilizando menos tokens y contexto.

Sin embargo, estos esqueletos no deberían estar en el repositorio. Deberían estar donde reside la verdad: el sistema de tickets, Notion, Jira, a través de un MCP.

TODO, continúa desde aquí https://youtu.be/SOxuW5K2FFY?t=1981








4. Verifique también cuánto cuestan los puntos finales, https://opencode.ai/docs/zen/#pricing (¿O está incluido?)

Alternativamente, con `/connect`, puede seleccionar uno de los otros proveedores https://opencode.ai/docs/providers#directory

Continuamos con el camino de Ollama

Prueba esto (Géminis)

Para usar OpenCode con Ollama, es necesario tener ambas aplicaciones instaladas y configurar OpenCode para que se conecte al punto final de la API local de Ollama. Los modelos utilizados con OpenCode deben ser compatibles con la llamada a herramientas y, por lo general, requieren una ventana de contexto ampliada para funcionar eficazmente como agente de codificación.

## Configuración paso a paso
Instalar Ollama: Descargue e instale Ollama desde el sitio web oficial (ollama.com) y asegúrese de que se esté ejecutando en segundo plano (ollama serve).

Extraer un modelo: Use la CLI de Ollama para extraer un modelo compatible que admita la llamada a herramientas. Se recomiendan modelos como gpt-oss, qwen3-coder y deepseek-coder-v2.

ollama tira qwen3-coder:30b

Aumentar la ventana de contexto (opcional pero recomendado): para un mejor rendimiento con el análisis de la base de código, cree una variante de modelo personalizada con una ventana de contexto más grande utilizando un Modelfile o los comandos de sesión interactiva.

ollama ejecuta qwen3-coder:30b

> Aquí ellos mismos dicen que funciona con OpenCode, https://ollama.com/library/qwen3-coder

O en nuestro caso

ubuntu@prodgpu01:~$ OLLAMA_HOST=10.245.96.1 ollama ejecuta qwen3-coder:latest

> O hazlo dentro de la interfaz web abierta, https://chat.sensar.nl/admin/settings/models

## Dentro de la sesión interactiva (con Ollama):

```
/establecer parámetro num_ctx 16384
/guardar qwen3-coder:último
/adiós
```

Instalar OpenCode: instale la extensión OpenCode CLI, TUI o VS Code según la documentación de OpenCode.

paru opencode-bin o opencode

y

paru opencode-desktop-bin

Si opencode-desktop-bin no está actualizado, verifique la versión en https://github.com/anomalyco/opencode/releases

Luego para una instalación sin rizo, más arco,

wget https://aur.archlinux.org/cgit/aur.git/snapshot/opencode-desktop-bin.tar.gz
tar xvzf opencode-desktop-bin.tar.gz
cd opencode-desktop-bin

Modifique el PKGBUILD y en la línea `pkgver=1.1.40` cambie a la última versión, por ejemplo `pkgver=1.1.42`

makepkg -i --skipinteg

Si opencode-bin no se actualiza, espere un momento o descargue y toque su PKGBUILD

## Configurar OpenCode

Cree un archivo de configuración en ~/.config/opencode/opencode.json y agregue una entrada de proveedor de Ollama. Esto le indica a OpenCode dónde encontrar el servicio local de Ollama.

``json
{
"$esquema": "https://opencode.ai/config.json",
"proveedor": {
"ollama": {
"npm": "@ai-sdk/openai-compatible",
"nombre": "Ollama (local)",
"opciones": {
"URL base": "http://localhost:50010/v1"
},
"modelos": {
"qwen3-coder:último": {
"nombre": "Qwen3 Coder más reciente (16k ctx)",
"herramientas": verdadero
}
}
}
}
}
```

Abre el túnel hacia Ollama, en GSTM, o corre

ssh mi-máquina-con-una-gpu.mi-dominio.nl -nN -p 22 -i /home/s/.ssh/id_ed25519 -l sergio -o ConnectTimeout=5 -o NumberOfPasswordPrompts=1 -L127.0.0.1:50010:10.245.96.1:11434

Crea un proyecto o únete a uno. Necesita Git, por ejemplo, ~/Descargas/Economato, con `git init`.

## Para evitar interferir con la configuración de VS Code, utilice otros como vim

https://opencode.ai/docs/tui/#configuración-del-editor

### Configuración del editor

Los comandos /editor y /export utilizan el editor especificado en su variable de entorno EDITOR.

Ejemplo para nano o vim

- exportar EDITOR=nano
- exportar EDITOR=vim

Para editores de GUI, VS Code, Cursor, VSCodium, Windsurf, Zed, etc., incluya --wait

exportar EDITOR="código --esperar"

Para hacerlo permanente, agregue esto a su perfil de shell; ~/.bashrc, ~/.zshrc, etc.

Las opciones de editor más populares incluyen:

- código - Visual Studio Code
- cursor - Cursor
- windsurf - Windsurf
- nvim - Editor de Neovim
- vim - Editor de Vim
- nano - Editor nano
- bloc de notas - Bloc de notas de Windows
- subl - Texto sublime

Algunos editores como VS Code necesitan iniciarse con el indicador --wait.
Algunos editores necesitan argumentos de línea de comandos para ejecutarse en modo de bloqueo. El indicador --wait bloquea el proceso del editor hasta que se cierra.

También con Antigravity y más proveedores de IA, tenga cuidado con las prohibiciones y verifique si esas IA están certificadas.

- https://github.com/NoeFabris/opencode-antigravity-auth
- https://www.youtube.com/watch?v=H9HMenb9LTk
- https://www.youtube.com/watch?v=wvmMfu_2xac

Para integrarlo en más cosas, por ejemplo nvim, consulte https://opencode.ai/docs/ecosystem/

## Utilice la búsqueda difusa para incluir explícitamente archivos en el proyecto

Por ejemplo, si no entiendo esta biblioteca:

¿Cómo se gestiona la autenticación en @packages/functions/src/api/index.ts?

## Generar o analizar AGENTS.md

Una vez dentro del proyecto, y con OpenCode o OpenCode Desktop ejecutándose:

Inicialice OpenCode para el proyecto ejecutando el siguiente comando.

/inicio

Esto hará que OpenCode analice su proyecto y cree un archivo AGENTS.md en la raíz del proyecto.

Debes enviar el archivo AGENTS.md de tu proyecto a Git.

Esto ayuda a OpenCode a comprender la estructura del proyecto y los patrones de codificación utilizados.

Ejemplo AGENTS.md, en https://opencode.ai/docs/rules/#example

Consejo: genera uno en https://agents.md. Esto te llevará a la búsqueda de GitHub, donde puedes encontrar gemas como

- Para código abierto:
→ https://github.com/search?q=path%3AAGENTS.md+NOT+is%3Afork+NOT+is%3Aarchived+opencode&type=code
- Para rieles
-→ https://github.com/diasjorge/siguiente-agente/blob/principal/PLAN.md

No estoy seguro de cómo usar Ctrl+x para mostrar los agentes disponibles. Implícitamente, Plan y Agente

## Agregar un plan

Consejo de Iván: si pagas por Gemini o Claude, usa Gemini Pro o Claude Opus para obtener un plan bien hecho y bien construido.
> También para evitar problemas si Gemini Flash o planes más económicos se quedan atascados.

[TAB] para cambiar al modo Plan, un tipo de Solo lectura:

*Modo restringido diseñado para planificación y análisis. En el modo de planificación, las siguientes herramientas están deshabilitadas por defecto:*

- escribir - No se pueden crear nuevos archivos
- editar - No se pueden modificar los archivos existentes, excepto los archivos ubicados en .opencode/plans/*.md para detallar el plan en sí
- parche - No se pueden aplicar parches
- bash - No se pueden ejecutar comandos de shell

Este modo es útil cuando desea que la IA analice el código, sugiera cambios o cree planes sin realizar ninguna modificación real en su base de código.

Puedes indicarle que utilice un modelo más simple para el plan y uno más costoso o más lento para la compilación, si planeas dejarlo en ejecución.

Ejemplo de `opencode.json` en la raíz del proyecto o en ~/.config/opencode/opencode.json

``json
{
"$esquema": "https://opencode.ai/config.json",
"modo": {
"construir": {
"modelo": "antrópico/claude-sonnet-4-20250514",
"prompt": "{archivo:./prompts/build.txt}",
"herramientas": {
"escribir": verdadero,
"editar": verdadero,
"bash": verdadero
}
},
"plan": {
"modelo": "antrópico/claude-haiku-4-20250514",
"herramientas": {
"escribir": falso,
"editar": falso,
"bash": falso
}
}
}
}
```

Ahora vamos a describir lo que queremos que haga.

Cuando un usuario elimina una nota, nos gustaría marcarla como eliminada en la base de datos.
Luego crea una pantalla que muestre todas las notas eliminadas recientemente.
Desde esta pantalla, el usuario puede recuperar una nota o eliminarla de forma permanente.

Debes proporcionar a OpenCode suficientes detalles para que entienda lo que quieres. Es útil hablarle como si fueras un desarrollador junior de tu equipo.

> Proporcione a OpenCode mucho contexto y ejemplos para ayudarlo a comprender lo que desea.

Iterar sobre el plan

Una vez que te proporcione un plan, puedes darle retroalimentación o agregar más detalles.

Nos gustaría diseñar esta nueva pantalla utilizando un diseño que he usado antes.

[Imagen #1] Observa esta imagen y úsala como referencia.

> Arrastre y suelte imágenes en la terminal para agregarlas al mensaje.

OpenCode puede escanear cualquier imagen que le proporciones y añadirla al prompt. Puedes hacerlo arrastrando y soltando una imagen en la terminal.

Si no funciona en Terminator, usa uno de estos

- WezTerm, multiplataforma
- Alacritty, multiplataforma
- Ghostty, Linux y macOS
- Kitty, Linux y macOS

O bien, la aplicación de escritorio, https://opencode.ai/download, y recuerda instalar sus complementos para VS Code como se muestra allí

## HABILIDADES.md

Puedes crear una carpeta llamada habilidades en la raíz del proyecto y colocar una habilidad allí.

También vi que se colocan (¿generalmente?) en .opencode/skills/

Puedes descargar
- desde https://agentskills.io
- desde https://skills.sh, tiene su propio comando npx que los instala, las habilidades de Npx las encuentran
- de los cuales, el primero en instalar sería este, https://skills.sh/vercel-labs/skills/find-skills

Ejemplo de https://skills.sh/docs

``concha

Habilidades npx agregan vercel-labs/agent-skills

Es necesario instalar los siguientes paquetes:
habilidades@1.4.1
¿Está bien para continuar? (y)

█████████╗██╗ ██╗██╗██╗ ██╗ ███████╗
██╔════╝██║ ██╔╝██║██║ ██║ ██╔════╝
████████╗█████╔╝ ██║██║ ████╗ ███████╗
╚════██║██╔═██╗ ██║██║ ██║ ╚════██║
██████╔╝██║ ██╗██║███████╗██████║
╚══════╝╚═╝ ╚═╝╚═╝╚═══════╝╚══════╝╚═════╝

┌ habilidades
│
◇ Fuente: https://github.com/vercel-labs/agent-skills.git
│
◇ Repositorio clonado
│
◇ Se encontraron 4 habilidades
│
◆ Seleccione las habilidades que desea instalar (barra espaciadora para alternar)
│ ◻ patrones de composición de vercel
│ ◻ mejores prácticas de vercel-react
│ ◻ habilidades de vercel-react-native
│ ◻ pautas de diseño web (Revisar el código de la interfaz de usuario para verificar su cumplimiento con las Pautas de interfaz web. U...) <<<<<------
│ pautas de diseño web
│
◇ 41 agentes
◆ ¿Qué agentes quieres instalar?
```

Los universales se instalan por defecto

``concha
│ ── Universal (.agentes/habilidades) ── siempre incluido ────────────
│ • Amplificador
│ • Códice
│ • Cursor
│ • CLI de Géminis
│ • Copiloto de GitHub
│ • CLI del código Kimi
│ • Código abierto ←←←←←←←←←←←←←←←←←←←←←←←←←←
│
│ ── Agentes adicionales ────────────────────────────
│ Buscar:
│ ↑↓ mover, espacio seleccionar, enter confirmar
│
│ ❯ ○ Antigravedad (.agente/habilidades)
│ ○ Aumentar (.aumentar/habilidades)
│ ○ Claude Code (.claude/habilidades)
│ ○ OpenClaw (habilidades)
│ ○ Cline (.cline/habilidades)
│ ○ CodeBuddy (.codebuddy/skills)
│ ○ Código de comando (.commandcode/skills)
│ ○ Continuar (.continue/skills) ←←←←←←←←←←←←←←←←←←←←←←←← elegirt tambien este
│ ↓ 24 más
```

Elegí extras, por si los instala, Zencoder, Windsurf, Openclaw, Claude Code, Antigravity, y Continuar

``concha
◆ Alcance de la instalación
│ ● Proyecto (Instalar en el directorio actual (comprometido con su proyecto))
│ ○ Global
```

Funciona así: si se dice Global, lo pone en ~/.agents

Si se dice Project, lo pone en .agent de la carpeta donde hayamos ejecutado el comando
y lo enlaza hacia ~/.agents

``concha
Método de instalación
│ ● Enlace simbólico (recomendado) (fuente única de información veraz, actualizaciones fáciles)
│ ○ Copiar a todos los agentes
└
```

◇ Resumen de la instalación ────────────────────────────────────────────────────────╮
│ │
│ ~/.agents/skills/pautas-de-diseño-web │
│ universal: Amp, Codex, Cursor, Gemini CLI, GitHub Copilot +2 más │
│ enlace simbólico → Claude Code, OpenClaw, Antigravity, Continue, Zencoder +1 más │
│ │
├───────────────────────────────────────────────────────────────────────────────────────────────────╯

◆ ¿Continuar con la instalación?
│ ● Sí / ○ No

◇ Instalación completada
◇ 1 habilidad instalada ─────────────────────────────────────────────────────────────╮
│ │
│ ✓ ~/.agents/skills/pautas-de-diseño-web │
│ universal: Amp, Codex, Cursor, Gemini CLI, GitHub Copilot +2 más │
│ Enlace simbólico: Claude Code, OpenClaw, Antigravity, Continue, Zencoder, +1 más │

```

Se clona desde https://github.com/vercel-labs/skills.git y ya puedes tener

Habilidades npx para encontrar Docker

y otros como (ver uso en https://skills.sh/vercel-labs/skills/find-skills)

npx skills add <package> - Instalar una habilidad desde GitHub u otras fuentes
Comprobación de habilidades de npx: comprobar si hay actualizaciones de habilidades
Actualización de habilidades de npx
```

También puedes seguir instalando copiando y pegando desde skills.sh

Leer las habilidades por dentro, algunos, como este que instalé globalmente
(y no se si tengo que vincularlo a mano si se me ocurre usarlo en algún proyecto)
por si tienen disparadores, como creo haber visto por ahí

Las habilidades npx agregan sickn33/antigravity-awesome-skills@docker-expert

Ahora estará disponible escribiendo `/docker-expert` o `/skills`

<img ancho="544" alto="518" alt="imagen" src="https://github.com/user-attachments/assets/1f0915f3-e5ca-4bfb-be91-9098d1b55702" />


## SDD

Ver como los usa para SDD el Gentleman Programming, https://www.youtube.com/watch?v=aKF1JHNDCkY

En su repositorio muestra que maneja Opencode con montones de Skills SDD: https://github.com/Gentleman-Programming/Gentleman.Dots/tree/main/GentlemanOpenCode/skill

## Construir la función

Una vez que se sienta cómodo con el plan, vuelva al modo Construir presionando la tecla Tabulador nuevamente.

<TAB> o /agentes

Y pedirle que haga los cambios. Ejemplo: empezar a implementar el plan.

¡Suena bien! Adelante, haz los cambios.

## Reutilizar un plan

Aquí habría un complemento para pasarlo y reutilizar un .md como plan.

https://github.com/IgorWarzocha/kit de herramientas de planificación de código abierto

Resumen: Creé una carpeta de complementos en ~/.config/opencode/

Adentro,

clon de git https://github.com/IgorWarzocha/opencode-planning-toolkit

Y luego en `~/.config/opencode/opencode.json` agregué, entre "$schema" y "provider"

``json
"complemento": [
"/home/s/.config/opencode/plugins/kit de herramientas de planificación de opencode/index.ts"
],
```

Ahora sí, puedes crear un plan reutilizable, como se describe en https://github.com/IgorWarzocha/opencode-planning-toolkit

Crear un plan para el sistema de Control de Inventarios para restaurantes, formalmente conocido como economato

Lo crea en una subcarpeta docs dentro del proyecto.

Para reutilizarlo después de modificarlo, habría algo así como un plan de lectura.

## Resumir la sesión para reducir el tamaño del contexto

/compacto

## Invocar al editor para escribir un mensaje largo

Como Ctrl x Ctrl + e en Bash, pero Ctrl x aquí es el líder

Es decir, Ctrl + xe

Vea más combinaciones de teclas en https://gist.github.com/johnlindquist/e2a9c28e8dd6c6434a635507b5a32540

## Explora el proyecto, por si es nuevo o no mío

@explore y luego Ctrl x →

Da una idea bastante clara del proyecto, lo que hace, su estado, lo que entiende al respecto.