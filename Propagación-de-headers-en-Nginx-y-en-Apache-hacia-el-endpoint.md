Hemos visto en varias ocasiones como usar Apache o Nginx como ProxyReverso

Esto es, cuando la conexión del navegador cliente, llega a un servidor web (Nginx, Apache, etc) y luego los paquetes son servidos, o "proxeados" desde y hacia otro punto, normalmente inaccesible, que puede estar en

1. Un container LXD interno
2. Un container Docker
3. Un container Docker adentro de un container LXD
4. Un Ingress de Kubernetes
5. Cualquiera de esas opciones EN OTRO SERVER

En los tres primeros casos se hace ProxyReverse simplemente para proteger los server Endpoint (otros Nginx, Apaches, Django, Rails, etc). También para centralizar en un único punto de entrada todo el tráfico http... una suerte de Bastión, para web.

El cuarto, es una necesidad del Ingress: recibir la cabecera HOST. Esto es, que la solicitud del navegador "quiero el sitio tal.com" no se pierda. 

El quinto caso es especial. En nuestro grupo, sirvió en dos ocasiones. 

> Para entender el caso, llamaremos **"primer server"** al server web que hace de Proxy Reverso. Gestiona los virtualhost, e incluso la terminación SSL. Y llamamos **"segundo server"** al server que tiene los servicios, las páginas web, containers, puertos, etc, al que queremos llegar. Veamos esas dos situaciones:

- Cuando el segundo server ya tiene usado el puerto 80 para otros fines, como probar tecnología nueva, especial (Kubernetes, Traefik, etc), y es otro server el que se pone adelante, gestionando varios otros sitios (Ej, Nginx Proxy Manager, Apache)
- Cuando el segundo server está bloqueado en la región. Caso Movistar en Argentina: muchas ips caen en un rango filtrado para evitar conexiones clandestinas a partidos de fútbol.

Veamos dos implementaciones: una con Nginx Proxy Manager y otra con Apache

## Nginx como Reverse Proxy (Proxy Inverso)

En esta configuración vamos a "pasar la verdad" al servidor que está detrás de Nginx.

Por defecto, cuando Nginx, configurado como Proxy Reverse, recibe una petición, y la reenvía a otro servidor (como dijimos, una app en un Apache, otro Nginx, Rails, Django, Python, Node.js, Go, etc). El servidor de destino ve que la conexión **viene de Nginx, no del usuario real**.

Si has llegado aquí [tras configurar tu Nginx Proxy Manager en este artículo](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/Nginx-Proxy-Manager-GUI-con-servicios-bajo-Docker), estas líneas corrigen eso.

Aquí tienes el desglose de cada una:

1. proxy_set_header host $host;
Qué hace: Le dice al servidor de destino cuál fue el dominio original que el usuario escribió en su navegador (ej. www.tusitio.com).

Por qué es importante: Sin esto, el servidor interno podría ver su propia IP o nombre interno (como localhost:8080) en lugar del dominio real, lo que rompería los enlaces o redirecciones dentro de tu aplicación.

2. proxy_set_header X-Real-IP $remote_addr;
Qué hace: Envía la dirección IP real del usuario en una cabecera llamada X-Real-IP.

Por qué es importante: Si no usas esto, tu aplicación pensará que todas las visitas vienen de la IP de Nginx. Esto es crítico para registros de seguridad (logs) o para bloquear usuarios por IP.

3. proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
Qué hace: Esta es una lista de IPs. Si el usuario ya pasó por otros proxies antes de llegar a tu Nginx, esta directiva añade la IP del usuario a esa lista existente.

Por qué es importante: Es el estándar de la industria para rastrear el origen de una petición a través de múltiples saltos de red.

4. proxy_set_header X-forwarded-proto $scheme;
Qué hace: Indica si el usuario original entró por HTTP o HTTPS.

Por qué es importante: Tu servidor de aplicaciones (Node, Django, etc.) necesita saber esto para generar URLs correctas o para obligar al usuario a usar una conexión segura.



https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/tree/main

proxy_set_header host $host;
proxy_set_header X-Real-IP $remote_addr;
proxy_set_header X-Forward-For $proxy_add_x_forwarded_for;
proxy_set_header X-forwarded-proto $scheme