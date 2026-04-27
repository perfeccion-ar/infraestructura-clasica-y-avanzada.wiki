## Modelos gratis y/o de bajo costo

Personalización 5/4/2026 en base a algunos aportes de la comunidad de discord, en <https://discord.com/channels/769863833996754944/1488462617524703252/1488462617524703252>

<img width="1193" height="695" alt="image" src="https://github.com/user-attachments/assets/5324daa9-f6ea-40bf-bf0a-07dfbd9e6004" />

... nuestra brigada de ratas ingenieras

<img width="1200" height="678" alt="image" src="https://github.com/user-attachments/assets/424ffb6f-5b30-41fb-b92d-156bb3191990" />

Por ejemplo, si necesitamos afinar el código generado por Opencode,
se puede conectar a [[Ollama]] Cloud y usar el model Kimi 2.5 cloud dentro de Opencode, e incluso VSCode

Solo hace falta la API de [[Ollama]]:

    ollama login

Para probar nomas: se baja unos pocos k, y manda todo a la nube. Es privado... dicen en el disclaimer.

    ollama run kimi-k2.5:cloud # Ya no está gratis)

Se puede escoger más modelos en [[Ollama]], ver aquellos que dicen "cloud" para que se ejecuten arriba, contenidos: <https://ollama.com/search?c=cloud>

> Consumo: 250.000 token horas. Loguearse y ver quota restante en <https://ollama.com/settings>

Luego correr local:

    ollama serve

### Para enlazar Opencode con Ollama Cloud

Escribir `/connect` y buscar [[Ollama]] Cloud

<img width="710" height="783" alt="image" src="https://github.com/user-attachments/assets/1c5595a3-c010-478f-9531-915fdd9c3050" />

Pegar la API que nos ha dado (no requiere tarjeta de crédito), y ya podemos acceder a los modelos

<img width="710" height="783" alt="image" src="https://github.com/user-attachments/assets/33ec46aa-b6f4-41c3-a293-ace2167c098a" />

<img width="710" height="783" alt="image" src="https://github.com/user-attachments/assets/64967d65-7901-46a7-8749-58e90484066d" />

En este ejemplo, se puede ver que el agente elegido es solo "Build", no Gentleman, ni Sdd-Orchestator, a los que normalmente se le pone planes pagos, para tener al menos 1 M de tokens. De esa forma no te auto switchea de proveedor, y no ocasiona gastos sorpresivos.

<img width="1090" height="999" alt="image" src="https://github.com/user-attachments/assets/ba62407c-3327-44d1-927b-866371196597" />

### Para enlazar VSCode con Ollama cloud

VSCode puede tunelearse gratis por adentro de ollama. Ver las siguientes capturas

<img width="659" height="383" alt="image" src="https://github.com/user-attachments/assets/dbc5e6bb-729d-4f18-ac38-d56ce29f1e71" />

<img width="659" height="383" alt="image" src="https://github.com/user-attachments/assets/232a46aa-e93b-41b0-9a27-e4a9c6c0f400" />

<img width="868" height="580" alt="image" src="https://github.com/user-attachments/assets/827fd826-27b0-4d1d-a5c4-525bba414b20" />

<img width="874" height="465" alt="image" src="https://github.com/user-attachments/assets/dc24ff55-2f02-4176-9e02-436234b2097b" />

<img width="410" height="225" alt="image" src="https://github.com/user-attachments/assets/e10a13d8-edb4-498e-a7d7-9d04cb729d50" />

Mas tarde, en <https://ollama.com/settings>

<img width="800" height="446" alt="image" src="https://github.com/user-attachments/assets/a7ffa38b-9b0c-44aa-a9e2-18c4cf34dc71" />


---
**Etiquetas:** #modelos-gratis #costos #kimi #ollama-cloud #vscode