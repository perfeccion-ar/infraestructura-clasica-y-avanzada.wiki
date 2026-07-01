[Grupo gratuito de estudio Bunker 4](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki)

- Solicitar ingreso a sergio@eim.esc.edu.ar o a j.tassi@gmail.com
- Todos los artículos aquí están liberados

<div align="center">
<img src="https://github.com/user-attachments/assets/9355e564-b20c-457d-baf4-cfafddd09158" width="40%">
</div>

Padawans :baby: corrijan, agreguen ↓↓↓↓↓ todo lo que quieran ↓↓↓↓↓ editando esta página en [**Markdown**](https://markdown.es/sintaxis-markdown/)

- Link permanente vía Google Meet: www.eim.esc.edu.ar/sala2

## Material de trabajo

### Alumnos:

- Opción recomendada: Compu con Linux. Allí, agregue
  - **Visual Code Editor** con extensiones SSH, Docker, Git-lens, Material-icon-theme, Retrocoders, Python, y Shellcheck. En el caso de Ubuntu, Fedora, instale siguiendo estas instrucciones:
    - [Visual Code Editor](https://code.visualstudio.com/docs/setup/linux)
    - [Docker en Ubuntu](https://docs.docker.com/engine/install/ubuntu/)
  - En el caso que su hardware sea incompatible con Linux: \*\*Compu con Windows 10/11\*\* - debe instalar
    - **Visual Code Editor** y **Windows Terminal** instalado desde Microsoft Store
    - Preferentemente, con Docker y Ubuntu bajo WSL (hay varios tutoriales en Internet sobre eso, o puede usar [el mío, pag 19 a la 26](https://github.com/pancutan/capacitacion-para-supercanal-en-docker))
    - Última opción: Powershell, que incluye un cliente SSH decente, con SCP, ssh-keygen, etc.
    - Y agregue GIT para Windows (instalado todo full!) y si tiene potencia, Docker Desktop.
- El alumno **debe en sus ratos libres**
  * Mirar estos [conceptos básicos de Linux, WSL y de GIT: vídeos de Fernando Leiva](https://www.youtube.com/@fer_leiva/playlists).
  * Tener a mano estos [conceptos básicos de Redes en Linux: libro en PDF](https://github.com/pancutan/redes-libres)
  * Mantener al día su CV. Siga estos consejos sobre [conseguir buenos empleos en Linkedin](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/Linkedin-Consejos)

### Profes:

Los profes mantienen los siguientes elementos para dar las clases

- [Repositorio con código, scripts y diagramas](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada)
- **Server físico ubicado en Hetzner, Helsinki (37.27.49.225)**. Contiene [LXD](hhttps://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/LXD). Lo usaremos en modalidad self-hosting para desplegar infra clásica, sin recurrir a Cpanel ni a Plesk.
- Server físico ubicado en Fundación Islas Malvinas, accesible vía https://bunker4.perfeccion.ar:10050 - es **un Proxmox instalado detrás de un Mikrotik, y de un modem Movistar**. Propósito:
  - Sirve para aprender a desplegar manualmente Swarm, LXD, Kubernetes gratis, como Entorno de Pruebas o "Dev". También serán útiles los conceptos de Home Lab y ruteo desde el modem casero de Movistar: reenvío de puertos, cuidados, diferencias entre Bridge y NAT. [Vea el video aquí](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/Escenario-on-Premise:-Modem-Movistar,-Proxmox,-Mikrotik).
- Google Cloud, gratis por tres meses, luego Sergio lo banca - https://console.cloud.google.com - este entorno será para
  - Mostrar despliegue de VMs en Cloud
  - Crear Kubernetes otra vez, pero _Productivo_
    - Lo encenderemos el tiempo necesario para desplegar los _mismos manifiestos_ que hemos creado en el Kubernetes Dev del Proxmox. Luego lo destruiremos.
    - Lo haremos varias veces, no solo por el costo, sino para practicar Terraform (un destructor / creador de Infraestructura por código)

## Herramientas básicas que veremos todo el tiempo

- Un multiplexador de Terminal: (Screen, Tmux) pero se prefiere [Byobu](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/Byobu-Shell) que es el más fácil de usar.
- SSH y sus GUI: Filezilla, winscp, mc (Midnight Commander)
- Pastebin, snippets
- El comando Git!
- Visual Code Editor
  * TODO: clase sobre cómo "tunelearse" vía SSH hacia el servidor, e incluso hacia adentro de los containers, para programar _like the boss_ :dark_sunglasses:

## Temario tentativo

### Infraestructura clásica: setearse uno mismo el servidor con GNU Linux

<div align="center">
<img src="https://github.com/user-attachments/assets/fdd5662a-192a-49af-b636-fa7c5de91df8" width="50%">

Imagen: Tux y Savannah
</div>

En cada VPS del servidor, los alumnos deben

- Configurar Apache (o un Nginx), un stack LAMP (Linux, Apache, PHP, MySQL)
- Instalar un CMS (ej: [Wordpress](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/P%C3%A1gina-propia-en-Wordpress,-con-Apache2,-MySQL,-PHP-y-phpMyAdmin-(Stack-LAMP)), Joomla, etc).
- Crear usuarios (adduser), establecer permisos
  * Para los usuarios (chown),
  * Para Apache (usuario www-data)
- Configurar DNS por afuera, para no complicarse en instalar Bind ni Active Directory
  - Opciones gratis: **Hurricane Electric** (dns.he.net), que es gratis.
  - DNS Dinamico (DDNS) como **duckdns.org** - acepta solo subdominios .duckdns.org
  - Cloudflare: el mejor: emite un certificado SSL por nosotros, de modo que no hace falta configurar ni 443 ni ssl
- Configurar Virtualhost por cada sitio que traigan los alumnos. Ejemplos
  - catoto.duckdns.org -\> /home/cristian/proyectos-wordpress/wordpress1/
  - alfaro-services.com.ar -\> /home/oscar/Documentos/sitio1/
- Configurar al menos dos RDBMS, y un NOSQL: usaremos
  * MongoDB
    * Apuntes clase sobre [MongoDB, by @cristianchiera](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/MongoDB-en-Ubuntu)
  * PostgreSQL
    * Ver: [Instalación, permisos, pgAdmin. Ejemplo conectando desde una pequeña aplicación en Rails](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/PostgreSQL).
  * MySQL - Ver:
    * Como hacer [backup de MySQL, y restaurar](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/MySQL:-subir-y-bajar-backups,-hacer-dumps-de-base,-y-restaurar-(inyectar))
    * Configurar [phpMyadmin](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/phpMyAdmin)
- Administrar la VPS en forma remota con SSH
- [Subir y bajar archivos mediante](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/LXD#copiar-desde-y-hacia-los-containers)
  * SCP, winscp, filezilla, Midnight Commander, etc.
  * FTP - es reviejo, pero es un clásico: algún cliente podría necesitarlo para subir sus cosas.
- Aprender a hacer backups
  - del sitio
  - de la base
  - de /etc
- Backups y tareas de mantenimiento más sofisticadas
  * Scripts en Shell
    * Relacionado: uso e instalación del [Bash Debugger](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/Uso-e-instalación-del-Bash-Debugger)
  * Scripts en otra cosa: Python, Ruby, PHP, etc
- Automatizar vía Cron
  - scripts en /etc/cron/cron.daily
  - Comando **crontab -e**
  - Cronear un comando
  - Cronear un script shell
  - Cronear un backup
- Storage: [NFS, Ceph](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/Storage)
- Despliegue de frameworks populares.

  Antes de andar dockerizando por ahí, es bueno que usted haga un deploy _en forma convencional_ de algunos frameworks conocidos.

  Si bien no son el objetivo de este taller, durante el mismo, para poder probar Bases de Datos y Virtualhosts, configuramos:
    * Python: [Django](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/LXD,-Virtualhosts-y-Docker#container-2-servicio-con-django)
    * Ruby: [Rails](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/PostgreSQL#conectarse-desde-un-framework-rails)
    * PHP: Laravel: ¿quien se anima?

- Java: tarde o temprano se encontrarán en la situación de tener que setear el JRE, o el JDK.Antes de pasar a containers, debemos tener algunos conocimientos súper básicos sobre este tema.
  - Instalar el Java de Oracle (para las muchas veces que no podemos usar OpenJDK)
  - Configurar la variable de entorno JAVA_HOME
  - Compilar una clase. Distinguir entre .java → .class → .jar → .war
  - Ejecutarla ajustando la memoria (ej: Xmx)
  - Instalar un web server de Java, como Tomcat
  - Desplegar adentro
    -  Algún war, ej: Jenkins
    - Algún framework, ej: Spring

### Infraestructura clásica, pero mas avanzada

> No, todavía Docker no. Siga leyendo.

#### Paravirtualización liviana de Sistemas Operativos con LXD

Desde un punto de vista didáctico, antes de Docker, conviene pasar antes por LXD. Este proyecto "es el abuelo de Docker", y puede ser instalado en cualquier computadora siguiendo [este enlace](https://ubuntu.com/server/docs/containers-lxd). Así funciona nuestro server donde impartimos el taller.

Gracias a LXD, cada alumno **es root en su VPS**: un container LXD que es suyo para siempre.

- Para acceder a los containers, entender como fueron creados, y aprender a subir y a bajar archivos de ellos, [**haga click aquí**](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/LXD).
- Si tiene su propio server o su propia VPS, y quiere aplicar LXD para separar sus ambientes, también puede ver la clase [en la que hemos configurado el servidor de Oscar](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/Ejemplo-VPS-Oscar), con varios containers. Allí combinamos DNS, Apache, Django, Rails y Wordpress. En este otro link encontrará los apuntes para configurar [su propio Proxy Reverso con LXD, Virtualhost y Django.](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/LXD,-Virtualhosts-y-Docker)
- Cada alumno es responsable de su propio container. Si quiere clonarlo, hacerle snapshots o llevarselo a otro server, [siga estos consejos.](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/LXD#snapshots)
- No publique material con Copyright en su container.

#### Paravirtualización de aplicaciones con Docker

Una vez que domine la creación de containers LXD bajo la línea de comandos, estará en condiciones de continuar a Docker. Puede de hecho, si desea, [meter Docker adentro de los containers LXD.](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/LXD#docker-adentro-de-lxd)

También puede seguir profundizando en infra clásica, aprendiendo a configurar [su propio Hypervisor de containers y máquinas virtuales LXD](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/Hypervisor-Web-para-LXD.-Creación-y-personalización-de-VM-con-ventanas)

<div align="center">
<img src="https://github.com/user-attachments/assets/5924ef58-8b76-48cf-892b-b64f98c272e3" width="50%">
</div>

## Actividades

- Conocer la instalación de contenedores [LXD](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/LXD) que tenemos en Hetzner01, un metal contratado en Alemania
- Configurar adentro lo más básico, con lo que comienzan todos: Stack LAMP, con Linux, Apache, MySQL, PHP, [phpMyadmin](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/phpMyAdmin). El stack mas conocido, más simple de todos, y más fácil de monetizar: [Instalación-de-Wordpress-en-una-VPS/Server-propio,-con-Apache2](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/Página-propia-en-Wordpress,-con-Apache2,-MySQL,-PHP-y-phpMyAdmin-(Stack-LAMP))
- Por el camino, cada uno se configura su propio servicio DNS, Virtualhost, Base de datos, etc
- El que pueda, que se haga su primera chamba, vendiendo un sitio o un servicio. Puede auto hosteandose en el server del aula. Ejemplo, puede configurar un Moodle, que es también stack LAMP, [fácil de administrar una vez instalado](https://www.youtube.com/playlist?list=PLVf-PS-3T0Ael\_-BdggwQWpGbSCzmmJLB), y tiene buena salida laboral.

### Infra clásica, en un server casero

Además del server en Hetzner, se propone como actividad:

- Configurar el modem router de Movistar para tener nuestro propio server casero
- Reenviar puertos: 80 (HTTP), 443 (HTTPS), SSH (22), e Hypervisor Proxmox (8006)
- Si no tenemos ip fija ni dominio, jugar con DDNS, de la mano de duckdns.org
- El mini server puede tener solo Linux, o algo mas completo, como [LXD](hhttps://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/LXD), o Proxmox, que es un especie de VMWare vSphere gratis

### Infraestructura híbrida

Hay ciertos servicios que no siempre conviene configurarlos en nuestra propia infraestructura. De hecho, conviene tercerizarlos, contratarlos en clouds, o recurrir a servicios especializados. Algunos de ellos son:

* El DNS externo: contratarlo en Hurricane (dns.he.net), en Cloudflare o en duckdns.org - revise el abundante material que tenemos sobre el tema en este wiki
* Email masivo sin complicarnos con [configurar email service en el servidor](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/Analisis-de-caso:-email-en-el-servidor,-y-env%C3%ADos-masivos)

Otra habilidad que debemos saber desarrollar cuando manejamos infraestructura que está repartida en varios datacenters, detrás de firewalls bastiones o clouds, es **aprender crear túneles**. Vea este artículo sobre [cómo acceder a los MySQL del aula mediante túneles](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/T%C3%BAneles,-aplicados-a-MySQL), sin necesidad de exhibir a [phpMyAdmin](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/phpMyAdmin).

## Infra con Docker, preparación para Clouds

Aprenderemos a:

- Generar imágenes, subirlas al Hub
- Usar docker-compose en pequeños proyectos
- Desplegar configuraciones sumamente complejas, con apenasunos simples comandos. Ejemplo
  * Gitlab-CE propio. Muy útil en las empresas.
  * Jenkins
  * etc

Cada receta de cocina ("docker-compose.yml") irá a este repositorio. Lo mismo los manifiestos Kubernetes. La idea es que los alumnos puedan llevárselas donde quieran, y que puedan desplegar rápidamente en cualquier empresa.

- Algunas guías propuestas
  - [Curso de Docker para Supercanal](https://github.com/pancutan/capacitacion-para-supercanal-en-docker) - incluye seteo de WSL y trabajar también en Windows
  - [Tutorial aportado por Catoto](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/Tutorial-docker-compose)
  - [Material de apoyo extra](https://onedrive.live.com/?id=A72E8B952EF4E78A%2125888&cid=A72E8B952EF4E78A) - by @j.tassi
  - Para docker-compose, SSL, y hosteo de servicios simples, un buen resúmen del Peladonerd: https://www.youtube.com/watch?v=FPzKyWNRWiU&t=425s

### Arquitectura

Ya podemos pensar en escalar.

Tras unas nociones de Arquitectura (ver https://roadmap.sh/software-design-architecture) podemos pensar en lanzarnos a un proyecto a gran escala, tal que nos granjee el respeto de los recruiters (ver https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/Arquitectura:-Proyecto-con-Escalamiento-Horizontal)

```mermaid
flowchart TD
    A["Más usuarios<br/>100 → 1k → 10k"]
    B["Un servidor solo<br/>empieza a sufrir"]

    C["Escalar vertical<br/>más CPU / RAM / I/O<br/><br/>simple, pero limitado"]
    CBASE1["Base de datos"]
    CBASE2["Base de datos secundaria, RO"]

    C --> CBASE1
    C --> CBASE2
    CBASE1 --> CBASE2

    D["Escalar horizontal<br/>más servidores<br/><br/>escala mejor"]

    E["Necesitás repartir<br/>tráfico entre nodos"]
    LB["Load Balancer"]

    A --> B
    B --> C
    B --> D
    D --> E
    E --> LB

    subgraph Edge["Entrada a la aplicación"]
        Frontend["App Frontend<br/>stateless"]
        APIGW["API Gateway / BFF<br/>coordina llamadas"]
    end

    LB --> Frontend
    Frontend --> APIGW

    subgraph Services["Microservicios"]
        UsersSvc["Users Service<br/>ORM propio"]
        OrdersSvc["Orders Service<br/>ORM propio"]
        BillingSvc["Billing Service<br/>ORM propio"]
    end

    APIGW --> UsersSvc
    APIGW --> OrdersSvc
    APIGW --> BillingSvc

    Contracts["Contratos entre servicios<br/>APIs + Eventos<br/>formatos acordados y DTOs"]

    Services -.-> Contracts

    subgraph Async["Charla asíncrona entre microservicios"]
        Q["Message Queue<br/>eventos y tareas async"]
        Workers["Workers<br/>procesos asíncronos<br/>stateless"]
    end

    Services --> Q
    Q --> Services
    Q --> Workers

    subgraph Data["Datos compartidos y persistencia"]
        Redis["Redis / cache<br/>sesiones / datos rápidos"]

        UsersDB["DB Users<br/>datos durables"]
        OrdersDB["DB Orders<br/>datos durables"]
        BillingDB["DB Billing<br/>datos durables"]

        StorageFS["Storage externo<br/>(Filesystem, NFS)<br/>archivos / media"]
        StorageObj["Object Storage<br/>S3 / GCS / MinIO<br/>archivos / media"]
    end

    UsersSvc --> UsersDB
    OrdersSvc --> OrdersDB
    BillingSvc --> BillingDB

    Services --> Redis
    OrdersSvc --> StorageFS
    OrdersSvc --> StorageObj

    subgraph ScalingDB["Escalado de base de datos<br>PostgreSQL"]
        ReadReplicas["Réplicas DB<br/>más lecturas"]
        Sharding["Particiones<br/>sharding"]
    end

    UsersDB --> ReadReplicas
    OrdersDB --> ReadReplicas
    BillingDB --> ReadReplicas
    ReadReplicas --> Sharding

    OBS["Observabilidad<br/>logs / métricas / trazas<br/>alertas / dashboards <br>Stack Grafana y Prometheus"]

    Edge -.-> OBS
    Services -.-> OBS
    Async -.-> OBS
    Data -.-> OBS

    classDef intro fill:#f7e8b4,stroke:#8a6f2a,color:#1f1f1f,stroke-width:1.5px;
    classDef edge fill:#dbeafe,stroke:#3b5f8a,color:#1f1f1f,stroke-width:1.5px;
    classDef service fill:#d9ead3,stroke:#4f7f45,color:#1f1f1f,stroke-width:1.5px;
    classDef contract fill:#f6d7a7,stroke:#9a6a1f,color:#1f1f1f,stroke-width:1.5px;
    classDef async fill:#eadcf8,stroke:#7b5aa6,color:#1f1f1f,stroke-width:1.5px;
    classDef data fill:#f4cccc,stroke:#9a4f3f,color:#1f1f1f,stroke-width:1.5px;
    classDef scaling fill:#d9e2f3,stroke:#536f9c,color:#1f1f1f,stroke-width:1.5px;
    classDef observability fill:#eeeeee,stroke:#666666,color:#1f1f1f,stroke-width:1.5px;

    classDef groupEdge fill:#eef6ff,stroke:#8bb7df,color:#1f1f1f,stroke-width:1px;
    classDef groupServices fill:#eef7ea,stroke:#9fcf98,color:#1f1f1f,stroke-width:1px;
    classDef groupAsync fill:#f6efff,stroke:#b79ad8,color:#1f1f1f,stroke-width:1px;
    classDef groupData fill:#fff1e6,stroke:#d6a06b,color:#1f1f1f,stroke-width:1px;
    classDef groupScaling fill:#eef2ff,stroke:#9aaed6,color:#1f1f1f,stroke-width:1px;

    linkStyle default stroke:#111111,stroke-width:1.5px;

    class A,B,C,CBASE1,CBASE2,D,E,LB intro;
    class Frontend,APIGW edge;
    class UsersSvc,OrdersSvc,BillingSvc service;
    class Contracts contract;
    class Q,Workers async;
    class Redis,UsersDB,OrdersDB,BillingDB,StorageFS,StorageObj data;
    class ReadReplicas,Sharding scaling;
    class OBS observability;

    class Edge groupEdge;
    class Services groupServices;
    class Async groupAsync;
    class Data groupData;
    class ScalingDB groupScaling;

    subgraph Ceph["Ceph: Storage infinito: NFS, CephFS, Obj Storage"]
        direction LR
        OSD1["OSD 1"] ~~~ OSD2["OSD 2"] ~~~ OSDn["OSD n"]
    end

    ScalingDB --> Ceph

    classDef groupStorage fill:#aaaaaa,stroke:#911ed6,color:#000000,stroke-width:1px;
    class Ceph groupStorage;

    Data --> Ceph
```

<img width="498" height="206" alt="matrix-guns" src="https://github.com/user-attachments/assets/5ec15f18-2f34-49f4-9b3d-dbea72812803" />

Para ello necesitaremos de varias herramientas más:



### Docker Swarm Prod, cluster chicos

- Clonar la VM, armar un clustercito Swarm en Debian
- Armar un microservicio en Flask, otro en Node que haga de Front, y que hablen entre ellos
- Meter un balanceador simple: un servidor web con virtualhost, cada uno apuntando a otros containers medíante Proxy Reverso

### Kubernetes Dev environment

- Ver como se instala un pequeño kubernetes, con kubeadm, o k0s, o minik8s (ubuntu: KISS)

### Kubernetes producción

- Levantar un cluster en un cloud
- Desplegar los pods y los servicios rápidamente gracias a los manifiestos yamls

### CI/CD

- Configurar un Jenkins en un container de hetzner01
- Ver como se configurar un hook o un Gitlab CI/CD para que trigeree al Jenkins
- El Jenkins deberia loguearse al cluster y generar un rolling update

### Terraform

- Desplegar y destruir muchas veces, pero por código, contra el cloud

### Observabilidad

Este capítulo es una preparación para SRE. La observabilidad es necesaria cuando se tienen cientos de contenedores. Se requiere para poder determinar problemas de carga, escalamiento y caídas.

> No perderse estos talleres, conferencias. Anotarse en cada una de las charlas de https://www.meetup.com/grafana-friends-mendoza/events/

Ver material del legendario Juanjo Ciarlante, que siempre [deja todo listo para replicar sus pruebas](https://github.com/jjo/talks/tree/master/2024/2024-04-17--Grafana_n_Friends_Mendoza_Meetup-April2024)

- Métricas: Configurar Prometheus, Grafana
- Logging: Configurar Grafana Loki
- Tracing: Grafana Tempo, o Jaeger

Tenemos hasta soporte en el [canal de Grafana en Slack](https://app.slack.com/client/T05675Y01/C06PM75F4CT)!

### Producto final

Para probarnos sobre el terreno, se podría crear algún producto como composición final, que tenga incluso potencial de venderse.

Por ejemplo, no he visto ningún SaaS (https://es.wikipedia.org/wiki/Software_como_servicio) para abogados. Un sistema donde puedan llevar su agenda, que el sistema les recuerde a sus clientes que deben presentarse en juzgado tal día, etc. Son pocas tablas, se podría dejar usarlo gratis, y pasado una cierta de clientes, cobrar una mensualidad.

Se aceptan ideas de ese tipo - a sergio@eim.esc.edu.ar