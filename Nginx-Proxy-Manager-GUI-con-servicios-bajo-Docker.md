Actualización Enero 2025: [demostración completa en video de como setear Nginx Proxy Manager](https://drive.google.com/file/d/1pBuRWcn40l5zb02mtBmSnkQ2Kt9IPm7H/view?usp=sharing)

Relacionado:

- [Configuración de VPS de Oscar](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/Ejemplo-VPS-Oscar)
- [HTTPS, Let's Encrypt y Cloudflare](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/HTTPS,-Let's-Encrypt-y-Cloudflare)
- [Página propia en Wordpress, con Apache2, MySQL, PHP y phpMyAdmin (Stack LAMP)](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/P%C3%A1gina-propia-en-Wordpress,-con-Apache2,-MySQL,-PHP-y-phpMyAdmin-(Stack-LAMP))

En este artículo vamos a cubrir como hacer un Nginx facil de administrar con GUI integrado y con servicios web bajo Docker / Docker Compose , como ej. tenemos un sitio web con gif de gatitos y nos piden que lo despleguemos a producción como ejercicio de Docker 

<div align="center">
<img src="https://github.com/user-attachments/assets/1f36ef98-22d4-46e9-a815-1adf4246ba18" width="40%">
</div>

Como primer paso vamos a añadir un network bridge para que los contenedores se puedan ver entre ellos

`docker network create gatonet` 


Creamos una carpeta "gatitos" o el nombre que desee para contener los compose que vamos a crear para los contendores de Nginx y el sitio web de los gatos

`mkdir gatitos && cd gatitos`


ahora creamos el docker-compose.yml con nuestro editor de texto favorito, que va a contener un puerto 5000 y 50000 con el sitio web y su framework mediante **_Expose_** de puertos para ser visible únicamente por Docker ya que buscamos que el puerto no salga directamente al navegador si no que queremos llegar via Nginx y el Nginx Proxy Manager que posee puertos visibles al host

> Fuente disponible en https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/tree/main/ejemplos-docker/gatonet

```
services:
  gatoser:
    image: 'prakhar1989/catnip'
    container_name: 'gatospagina'
    restart: unless-stopped
    expose:
      - '50000'
    networks:
      - gatonet

  nginx:
    image: 'docker.io/jc21/nginx-proxy-manager:latest'
    restart: unless-stopped
    ports:
      - '80:80'
      - '81:81'
      - '443:443'
    volumes:
      - ./data:/data
      - ./letsencrypt:/etc/letsencrypt
    networks:
      - gatonet

      
      
networks:
  gatonet:
    external: true
    driver: bridge
    name: gatonet

```
Desplegamos con Docker Compose

`docker-compose up -d`

Una vez desplegado vamos al panel de control de Nginx Proxy Manager ingresando via navegador

`localhost:81`

Una vez dentro ingresamos con las siguientes credenciales:

```
 email: admin@example.com
  
 password: changeme 

```

Al ingresar por primera vez nos topamos con esta pantalla y completamos los datos que nos pide y cambiamos el password por defecto 

<div align="center">
<img src="https://github.com/user-attachments/assets/d9f4dc58-eb4e-4bd6-ade7-3cf7c4534376" width="100%">
</div>

<div align="center">
<img src="https://github.com/user-attachments/assets/930423e1-bd49-4830-b040-9e0b83f7b46a" width="100%">
</div>


Una vez finalizado con la carga del usuario de Administrador vamos a Hosts -> Proxy Hosts y presionamos el botón verde que dice "Add Proxy host"

<div align="center">
<img src="https://github.com/user-attachments/assets/3af40bd7-c913-4446-8d90-222d618d59a5" width="70%">
</div>


Y cargamos los datos para proxear desde el puerto 5000 del framework web expuesto del contenedor gatospagina al 80 que es donde se ejecuta Nginx sin SSL

> Expuesto (expose) significa expuesto solo para los containers del proyecto. En este caso, el nginx tiene que poder "ver" el 5000 del container gatoser.

<div align="center">
<img src="https://github.com/user-attachments/assets/b3e4eab3-9ee2-4553-b4a6-08d4d63e0042" width="70%">
</div>

Una vez ingresado todo le damos al botón Save y nos aparecerá en la lista de hosts como Online

<div align="center">
<img src="https://github.com/user-attachments/assets/841a90f3-ae4c-4a34-8c5b-af9e4424d1c6" width="70%">
</div>


Abrimos una nueva pestaña e ingresamos en la barra de búsqueda

`localhost`

y comprobamos que efectivamente estamos viendo el sitio web proxeado en el puerto 80

<div align="center">
<img src="https://github.com/user-attachments/assets/8b8bb6e5-a4bb-4843-ab26-879b0081272e" width="50%">
</div>

Si queremos agregar una capa SSL, necesitamos que nuestro router soporte IP pública y un subdominio para obtener un certificado gestionado por Let's Encrypt. Luego, solo se trata de ir a la pestaña SSL y activar Let's Encrypt

<div align="center">
<img src="https://github.com/user-attachments/assets/a0d1b962-2dc4-4209-b79c-5710ca220a58" width="70%">
</div>

Otra opción para tener SSL gratis, es dar de alta nuestro dominio en los DNS de Cloudflare, y proxear hacia la ip de nuestro server, dejando que Cloudflare se encargue del 443. Si no sabe cómo obtener un dominio propio, por ejemplo un dominio .com.ar, siga esta guía de nuestro compañero Nahuel Palacio: https://www.youtube.com/watch?v=HAFcPILKiIQ

## Casos especiales

Puede ocurrir, cuando hacemos proxy reverse hacia otros destinos, como un Apache, o un Ingress, que debamos indicar en la parte de configuración avanzada la propagación explícita del host header. Algo así:

```nginx
proxy_set_header host $host;
proxy_set_header X-Real-IP $remote_addr;
proxy_set_header X-Forward-For $proxy_add_x_forwarded_for;
proxy_set_header X-forwarded-proto $scheme
```

Para entender cómo funcionan, revise estos artículos

- https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/Propagaci%C3%B3n-de-headers-en-Nginx-y-en-Apache-hacia-el-endpoint
- https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/tree/main/microk8s/test-ingress-microk8s.perfeccion.ar