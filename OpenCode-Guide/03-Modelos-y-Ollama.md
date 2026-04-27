## Modelos homologados por OpenCode "Zen"

Según sus palabras: "Si eres nuevo en el uso de proveedores de LLM, te recomendamos usar [[OpenCode Zen]] por USD 20. Tiene detras una lista curada de modelos que han sido probados y verificados por el equipo de [[OpenCode]]".

See <https://opencode.ai/zen>

> Sin embargo Alan menciona que él se paga también Codex, Claude y Gemini PRO (y de seguro mete las API en [[OpenCode]])
> Por qué? Porque posiblemente le es más redituable pagar "tarifa plana por mes" en lugar de usar Opencode Zen como pasarela, "por token".
> Y por eso debe estar considerando Opencode Black
> Pero para un newbe, Zen está mejor.

1. Correr el comando /connect en la TUI, seleccionar opencode, e ir a <https://opencode.ai/auth>.

   /connect - provider selector

2. Sign in, add your billing details, and copy your API key.
3. Paste your API key.

   /models → switch the provider models. In the Opencode Zen case, there are the ones they certify.

   Quick shortcut for everything: Ctrl + p → Switch model to go ask another model

Some are free while they train their model: from the list <https://opencode.ai/docs/zen/#pricing>

- -> Big Pickle, and MiniMax M2.1 gratis por ahora, entrenando sus modelos.
- -> Kimi K2.5 Free
- -> GLM 4.7 Free
- -> GPT 5 Nano

También con /connect puedes vincular cualquier cosa que tengas. La lista es enorme. Por ejemplo,

- Todos los proveedores: <https://opencode.ai/docs/providers#directory>

y entre los mas conocidos:

- Para Github Copilot (no M365 Copilot, desafortunadamente), como se indica en <https://opencode.ai/docs/providers/#github-copilot>, ejecuta `/connect`, y ve a <https://github.com/login/device>
  - La utilidad de Github Copilot es que actúa como un proxy para muchos modelos: <https://docs.github.com/en/copilot/reference/ai-models/supported-models>, incluyendo Claude, Gemini, etc.
  - **Para probar gratis, lo que funciona rápido**: de la lista de Copilot, al menos me respondieron gratis después de cambiar de modelo con ctrl + p
  - -> claude-haiku-4.5
  - -> grok-code-fast-1, también deberían:

  En cualquier caso, después de un corto tiempo dando comandos a esos agentes, recibí un "Too Many Requests: quota exceeded [retrying in ~4 weeks attempt #1]", y de hecho, en el Uso de <https://github.com/settings/copilot/features>, había excedido el límite de "chat messages"

- Gemini, si no se paga, no se puede usar en Opencode el modelo Pro: por lo tanto
  - defaultear en Flash,
  - o usar del crédito de Zen, en /models → Zen → buscar ahí Gemini
  - rebuscarselas con algún plugin, pero podrían banearnos de Gemini, o
  - Si queremos mas de Gemini Pro, gratis, y que sean más generosos, conviene usar sus propios agentes:
    - AntiGravity (VSCode de Google),
    - Google AI Studio (Cloud),
    - Gemini-Cli

## Costos de los modelos

Para consultar cuánto cuestan los endpoints detrás de Zen: <https://opencode.ai/docs/zen/#pricing>

## Ollama: cuando tengo mi propia GPU

> Alternativa no estudiada aquí: cuando no tengo una GPU,en vez de [[Ollama]] podría usar mi CPU, con Llama.cpp

### Configuración paso a paso

Instalar [[Ollama]]: Descarga e instala [[Ollama]] desde el sitio web oficial (ollama.com) y asegúrate de que se esté ejecutando en segundo plano (`ollama serve`).

Descargar un modelo: Usa la CLI de [[Ollama]] para descargar un modelo compatible con llamadas a herramientas (tool calling). Se recomiendan modelos como `gpt-oss`, `qwen3-coder` y `deepseek-coder-v2`.

    ollama pull qwen3-coder:30b

Aumentar la ventana de contexto (opcional pero recomendado): Para un mejor rendimiento en el análisis de código, crea una variante de modelo personalizada con una ventana de contexto más grande usando un `Modelfile` o los comandos de la sesión interactiva.

    ollama run qwen3-coder:30b

> Aquí ellos mismos dicen que funciona con [[OpenCode]]: <https://ollama.com/library/qwen3-coder>

O en nuestro caso:

    ubuntu@prodgpu01:~$ OLLAMA_HOST=10.245.96.1 ollama run qwen3-coder:latest

> O hazlo dentro de open-webui: <https://chat.sensar.nl/admin/settings/models>

### Setear modelo de la sesión interactiva de Ollama

```shell
/set parameter num_ctx 16384
/save qwen3-coder:latest
/bye
```

Sin embargo, para trabajar cómodamente con Qwen3, lo ideal es  tener 256K de contexto. Para mover eso hace falta 40 GB de VRAM, dos GPUs en la misma máquina. En ese caso, quizás convenga utilizar planes gratis en [[Ollama]] Cloud. Ver al final.

## Configurar OpenCode con Ollama

Puedo tener mi propio modelo corriendo local con [[Ollama]], y consumirlo desde Opencode? Si, pero primero deberias ir a <https://www.canirun.ai> y verificar que corra en tu hardware.

Crea un archivo de configuración en `~/.config/opencode/opencode.json` y añade una entrada para el proveedor [[Ollama]]. Esto le indica a [[OpenCode]] dónde encontrar el servicio local de [[Ollama]].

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

Open the tunnel to [[Ollama]], in GSTM, or run

    ssh my-machine-with-a-gpu.my-domain.nl -nN -p 22 -i /home/s/.ssh/id_ed25519 -l sergio -o ConnectTimeout=5 -o NumberOfPasswordPrompts=1 -L127.0.0.1:50010:10.245.96.1:11434

## Compactación con /compact

Mi GPU no tiene infinita ram para contextos. Una solución al contexto agotado: compactar. Si la IA no lo hace cuando está cerca de su límite, fuérzala y verifica cómo va para no contaminar el contexto de la siguiente ventana.

Siguiendo este ejemplo de Gemini, el plan gratuito de Gemini acepta hasta 32.000 tokens (unas 50 páginas de texto), mientras que Google AI Pro y Ultra elevan este límite a un millón de tokens (unas 1.500 páginas). Los modelos premium ofrecen 1M de tokens. Pero el ruido (la sesión larga de chat) sigue ahí, consumiéndolo y confundiéndolo todo.

Otras soluciones -parciales-: RAG y DB Vector, reentrenamiento de modelos (lento, costoso), capas de memoria (experimental), [[Engram]] (<https://github.com/Gentleman-Programming/engram>) que lo veremos mas abajo.


---
**Etiquetas:** #modelos #ollama #gpu #opencode-zen