Artículos relacionados:

- https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/tree/main/microk8s/test-ingress-microk8s.perfeccion.ar
- https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/Nginx-Proxy-Manager-GUI-con-servicios-bajo-Docker

En el [transcurso del taller](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki), con nuestros muchachos vemos en varias ocasiones la forma de usar [Apache](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/P%C3%A1gina-propia-en-Wordpress,-con-Apache2,-MySQL,-PHP-y-phpMyAdmin-(Stack-LAMP)) o [Nginx](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/Nginx-Proxy-Manager-GUI-con-servicios-bajo-Docker) no solo como manejadores de Virtualhost, sino como servers de borde, y en ese plan, como ProxyReverse.

ProxyReverse es, cuando la conexión del navegador cliente llega a un servidor web (Nginx, Apache, etc). Luego los paquetes son servidos, o "proxeados" desde y hacia otro punto, normalmente inaccesible. Un servicio común y corriente, o en mi caso, que me gusta "contener" todo:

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

Veamos tres implementaciones: una con Nginx Proxy Manager, otra con Apache, y otra con Cloudflare - independientemente de las preferencias del sysadmin, vale la pena examinar cómo ambos resuelven muy bien, ciertas necesidades específicas.

## Nginx como Reverse Proxy

En esta configuración vamos a "dejar pasar la verdad" al servidor que está detrás de Nginx.

Por defecto, cuando Nginx, configurado como Proxy Reverse, recibe una petición, la reenvía a otro servidor (como dijimos, una app en un Apache, otro Nginx, Rails, Django, Python, Node.js, Go, etc). Pero el servidor de destino ve que la conexión **viene de Nginx, no del usuario real**.

Si has llegado aquí [tras configurar tu Nginx Proxy Manager en este artículo](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/Nginx-Proxy-Manager-GUI-con-servicios-bajo-Docker), o tras configurar el [Ingress de Kubernetes](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/tree/main/microk8s/test-ingress-microk8s.perfeccion.ar), estas líneas corrigen eso.

Ejemplo en el server Proxmox de mis alumnos:

<div align="center">

</div>

<img width="100%" src="https://github.com/user-attachments/assets/fb2306c0-d51b-49bf-8cb3-42bfd1228393" />

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/1f842a67-3cfc-49a4-baf6-77717110d124" /> />

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/2e62b833-8ed4-432a-a25d-f2b6fc576493" />


Éste es el desglose de cada una:

1. `proxy_set_header host $host;`

Qué hace: Le dice al servidor de destino cuál fue el dominio original que el usuario escribió en su navegador (ej. www.tusitio.com).

Por qué es importante: Sin esto, el servidor interno podría ver su propia IP o nombre interno (como localhost:8080) en lugar del dominio real, lo que rompería los enlaces o redirecciones dentro de la aplicación. Es muy importante en Ingress y en ciertos CMS.

2. `proxy_set_header X-Real-IP $remote_addr;`

Qué hace: Envía la dirección IP real del usuario en una cabecera llamada X-Real-IP.

Por qué es importante: Si no se usa esto, la aplicación en el server Endpoint pensará que todas las visitas vienen de la IP de Nginx. Esto es crítico para inspeccionar **registros de seguridad (logs)** o para **bloquear usuarios por IP** - en mi caso, cuando escribo reglas WAF para fail2ban.

3. `proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;`

Qué hace: Esta es una lista de IPs. Si el usuario ya pasó por otros proxies antes de llegar al Nginx de borde, esta directiva añade la IP del usuario a esa lista existente.

Por qué es importante: Es el estándar de la industria para rastrear el origen de una petición a través de múltiples saltos de red.

4. `proxy_set_header X-forwarded-proto $scheme;`

Qué hace: Indica si el usuario original entró por HTTP o HTTPS.

Por qué es importante: el servidor de aplicaciones (Node, Django, etc.) necesita saber esto para generar URLs correctas o para obligar al usuario a usar una conexión segura.

Este fue concretamente el caso del Ingress que publicamos [en el Microk8s](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/Microk8s) que tenemos en nuestro [server Proxmox casero](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/Escenario-on-Premise:-Modem-Movistar,-Proxmox,-Mikrotik) - Ver repo del Microk8s en en https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/tree/main

```nginx
proxy_set_header host $host;
proxy_set_header X-Real-IP $remote_addr;
proxy_set_header X-Forward-For $proxy_add_x_forwarded_for;
proxy_set_header X-forwarded-proto $scheme
```

Ya con esa configuración, el Ingress entiende que sitios debe mandar a los servicios internos.

## Apache como Reverse Proxy

Como hacerlo con mi viejo, buen y venerable Apache.

Al principio del cursado *usamos Apache como Reverse Proxy*. Su sintaxis, más simple, es idónea para estudiantes. Artículos relacionados en este wiki:

- https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/Ejemplo-VPS-Oscar
- https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/P%C3%A1gina-propia-en-Wordpress,-con-Apache2,-MySQL,-PHP-y-phpMyAdmin-(Stack-LAMP)

Este Apache corre en un servidor "metal" contratado en Hetzner. Está ubicado en Finlandia.

Sin embargo, tras años de brindar un servicio sin cortes, en diciembre de 2025 nos encontramos con que un rango amplio de direcciones de ips de Movistar Argentina, que consumían futbol gratis mediante VPNs, fueron bloqueadas por un organismo llamado La Liga. Ese organismo tiene potestad legal para obligar a Telefónica a cerrar el acceso a montones de datacenters europeos.

Esto ocasionó que no se pueda llegar a varios sitios alojados en containers LXD en ese servidor.

Puesto que es posible que la situación sea transitoria, y que el server en cuestión tiene montones de experimentos y proyectos en curso, en lugar de mover todo a otro proveedor, se optó por simplemente reapuntar los DNS hacia una pequeña VPS. En ella, moví el container LXD con Apache, y puse a reenviar el tráfico hacia el server "invisible desde Argentina". En este caso las líneas relevantes en el Virtualhost son éstas:

```
ProxyPreserveHost On
ProxyRequests Off

# Headers equivalentes a Nginx
RequestHeader set Host "%{HTTP_HOST}s"
RequestHeader set X-Real-IP "%{REMOTE_ADDR}s"
RequestHeader add X-Forwarded-For "%{REMOTE_ADDR}s"
RequestHeader set X-Forwarded-Proto "https"
```

Veamos el ejemplo completo para este el server "de borde", para uno de los Moodles que estaban afectados:

```apache
<VirtualHost *:80>
    ServerAdmin sergio.alonso@sensar.nl
    ServerName  moodle2.eim.esc.edu.ar

    ProxyPreserveHost On

    CustomLog /var/log/apache2/moodle2.log combined
    ErrorLog /var/log/apache2/moodle2-error.log

    <Proxy *>
            Order deny,allow
            Allow from all
    </Proxy>

    RewriteEngine on
    RewriteCond %{SERVER_NAME} =moodle2.eim.esc.edu.ar
    RewriteRule ^ https://%{SERVER_NAME}%{REQUEST_URI} [END,NE,R=permanent]
</VirtualHost>

<IfModule mod_ssl.c>
<VirtualHost *:443>
    ServerName moodle2.eim.esc.edu.ar
    ServerAdmin sergio.alonso@sensar.nl

    ProxyPreserveHost On
    ProxyRequests Off

    # Headers equivalentes a Nginx
    RequestHeader set Host "%{HTTP_HOST}s"
    RequestHeader set X-Real-IP "%{REMOTE_ADDR}s"
    RequestHeader add X-Forwarded-For "%{REMOTE_ADDR}s"
    RequestHeader set X-Forwarded-Proto "https"

    # Requiere en destino
    # a2enmod remoteip headers

    # Container LXD escuchando en el otro server (si, TODO lo pongo en containers, hasta Docker)
    ProxyPass / http://37.27.49.226:9001/ # ip ficticia, de ejemplo
    ProxyPassReverse / http://37.27.49.226:9001/ # ip ficticia, de ejemplo

    CustomLog /var/log/apache2/moodle2.log combined
    ErrorLog /var/log/apache2/moodle2-error.log

    # Certificados SSL controlados desde un certbot
    SSLCertificateFile /etc/letsencrypt/live/moodle2.eim.esc.edu.ar/fullchain.pem
    SSLCertificateKeyFile /etc/letsencrypt/live/moodle2.eim.esc.edu.ar/privkey.pem
    Include /etc/letsencrypt/options-ssl-apache.conf
</VirtualHost>
</IfModule>
```

Finalmente, una configuración recomendada en el servicio de destino

```apache
<VirtualHost *:80>
        ServerName moodle2.eim.esc.edu.ar
        ServerAdmin sergio.alonso@sensar.nl
        DocumentRoot /var/www/decontabo3/moodle

        # IP del Apache de borde (proxy reverse)
        RemoteIPTrustedProxy 135.181.97.37 # ip ficticia

        # Header que trae la IP real del cliente
        RemoteIPHeader X-Forwarded-For

        # Saber que el acceso original fue HTTPS
        SetEnvIf X-Forwarded-Proto https HTTPS=on

        # Ejemplo típico: evitar redirects HTTP→HTTPS en backend
        RewriteEngine On
        RewriteCond %{ENV:HTTPS} =on
        RewriteRule ^ - [E=HTTPS:on]

        <Directory /var/www/decontabo3/moodle/>
                Options Indexes FollowSymLinks MultiViews
                AllowOverride None
                Order allow,deny
                allow from all
        </Directory>

        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```

## Cloudflare como Reverse Proxy

Si usted protesta a Movistar porque los abonados no pueden llegar a un server europeo, no será escuchado. Pero a quien Movistar escucha y muy bien, es al poderoso Cloudflare cuando le bloquean sus rangos. 

¡Y Cloudflare también puede hacer de Proxy Reverse.!

Una consecuencia en la búsqueda de certificados SSL firmados, y gratuitos, es descubrir que Cloudflare también puede proxearnos, y en forma muy rápida y simple.

No es mala opción si no le molesta perder algo de soberanía, y configuraciones especiales como las mencionadas, adentro de su propios Apaches y Nginx. 

Por ejemplo lo de la propagación del host es posible que deba hacerlo usando Cloudflare Workers. Finalmente, Cloudflare si bien es gratis, como todo lo que es cloud, cobra **muchísimo** por cualquier otro servicio que no esté en su plan gratis:

Artículo relacionado: https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/HTTPS,-Let's-Encrypt-y-Cloudflare#cloudflare

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/4aa2ebd0-dc3b-4ab3-897d-ad899c6bca43" />
