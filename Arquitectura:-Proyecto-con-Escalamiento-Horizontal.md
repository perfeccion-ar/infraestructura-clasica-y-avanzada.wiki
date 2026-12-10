Propuesta para aprender [Arquitectura de Software](https://roadmap.sh/software-design-architecture)

Caso de estudio: **sistema que necesita escalar a muchos miles de usuarios**

## Videos de apoyo 

- [Sobre Kubernetes](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/Kubernetes)
- Sobre [Túneles](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/T%C3%BAneles)

## [Sesiones anteriores](https://www.youtube.com/playlist?list=PLVf-PS-3T0AcRqv_qtV3DjdifAP-A_BVc):

### [Sesión 1](https://youtu.be/bPlYQMGd5Ok)

Puesta en común - arquitectura

### [Sesión 2](https://youtu.be/XNG23fJsqvk)

Onboarding nuevos padawans, creación del repo "Tanque" y del dashboard del Trello. Explicación breve de Kanban. Gráficos Mermaid. Llaves ssh para Github y SSH. Clonación. Proxmox. Creación de container LXC con capacidad de anidamiento de Containers Docker.

### [Sesión 3](https://youtu.be/GB27yOk1zIE)

Cuentas con TOTP, diferencia entre cuentas PAM y cuentas PVE. Cómo se asignan containers y permisos a cada alumno, como se llega al container mediante dos pasos (salto al bastión, salto al container), como hacerlo por el túnel, como exponer un servicio (python -m http.server) y hacer un segundo túnel para llegar a él. Y mucho de llaves ssh.

### [Sesion 4](https://www.youtube.com/watch?v=v5J6asqxOW4)

Exhibición de servicios a través de Nginx Proxy Manager: caso con página HTML simple, servida en un container con Apache, y mismo sistema reprogramado con Python+Flask+PostgreSQL. Ademas: caso de harcodeo (resolvconf) de DNS en container que no salía a Internet. Y como siempre, metaconocimiento de todo tipo: llaves SSH, usuarios. Instalación de entornos virtuales para Python: Miniconda. Uso de Ctrl x Ctrl e para juntar varios comandos, dejarlos bien listos, y lanzarlos todo juntos.

### [Sesión 5](https://youtu.be/pIIoR5EIZEE)

ProxyJump, LazySSH, conexión al PostgreSQL: administración simple de usuarios, permisos hacia afuera, conexión via DBeaver por el tunel SSH

### [Sesión 6](https://youtu.be/v5J6asqxOW4)

Usando Docker y Opencode para desarmar una aplicación monolítica, en varios servicios en docker-compose.

### [Sesión 7](https://youtu.be/-52wgJYRoX8)

Preparación para Kubernetes: portado de pequeño sistema de alumnos, a Docker

### [Sesión 8](https://youtu.be/UYFX9_nKuCk)

Desacoplar una aplicación en microservicios con Docker Compose, publicar imágenes en un registro privado con Harbor, conexión de forma segura a nuestro clúster de Kubernetes mediante túneles SSH, y herramientas avanzadas de administración.

### [Sesión 9](https://www.youtube.com/watch?v=PjJbc_PfvIo)

Desplegamos en microk8s. Agregamos un Kubernetes LoadBalancer, y desde el Nginx Proxy Manager publicamos el servicio bunker4 (el pequeño y desacoplado sistema de control de alumnos) a servir en padawans.perfeccion.ar

### [Sesión 10](https://youtu.be/LXKkTCY2K2g)

Como montar un [NFS](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/NFS), y cómo vamos a hacer para que nuestros pods, encuentren los archivos que subió otro pod.

### [Sesión 11](https://youtu.be/ppVCnwD8pJ8)

Video que se ve feo: Volúmenes en Docker, varios ejemplos. Ej, como para que Postgresql tenga donde dumpear sus bases (hacemos de paso un pg_dump), y [agregamos volúmenes](https://github.com/pablore79/proyecto_padawans/commit/58a2d80d26968123e1778618e224c321b36cded0) al proyecto de Pablo. Nos preparamos para que esos volúmenes corriendo en docker-compose corran también en el Kubernetes, de modo que buscamos manifiestos de ejemplo. Jugamos con los volúmenes de este simple nginx que tenemos de ejemplo en [este otro repo](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/blob/main/microk8s/PersistentVolume_Local/local-web.yaml)  

---

**Problema que resuelve este proyecto**: 

El típico caso cuando un Monolito no puede seguir escalando

> Antes, ¿qué es un monolito? normalmente, es un programa que hace todo: control de usuarios, facturación, inventario, reportes, etc. Están construidos con algún framework como Rails, Django, Laravel, Spring, Genexus, que si bien son magníficos para desarrollar rápido, la gente que desarrolla en ellos tienden a poner todas las funciones en un misma instancia. Todo el MVC en un solo lugar.

> ¿Son los frameworks malos? No. Pero los programadores tienden a arrancar sin Arquitecto. Ni siquiera dividen el framework en varios servicios, donde cada servicio podría tener su base de datos, y mantener el acoplamiento mediante contratos, mensajes, domain-driven, etc.

Los monolitos están bien si estamos absolutamente seguros que nuestra aplicación nunca tendrá que servir a más de 500 usuarios al mismo tiempo. Además, tienen muy buenas capas de seguridad, protecciones, buenas prácticas, ORM propio...

... hasta que se llega al límite:

- No conseguimos servidores más potentes
- Incluso teniendo servidores super poderosos e incluso poniéndolos en cluster, cada copia del programa en cada servidor, como hace "todo", cuando un usuario pide "una" tarea, y esa se demora, se demora el sistema completo, y el nodo, el servidor, se queda sin responder a los demás usuarios que van entrando a solicitar más cosas, hasta no terminar con el primer usuario. Lo mismo la base de datos: un solo deadlock, y todos los nodos se quedan esperando, hasta que por exceso de cola el sistema completo colapsa.

Allí es cuando un Arquitecto señalará: "hay que desarmar en Microservicios".

## Arquitectura

[Gráfico mermaid propuesto, click aquí para agrandar/navegar/modificar](https://mermaid.live/edit#pako:eNq1Gtty28b1V3aY8Uw7XUsECF6TZoY3yZxQokzQSdOqDwtgQcLChVkAsmnHeexbX_oHfsx0-pS39C36k35Jz-5icRPpSBoa9lAAds9lz5774n3DjhzaGDSePXvvhV4yQO-vG64fvbE3hCXXDfHsUJekfrKkoUMZZfztdYP6N9cNDDebJPDnxKJ-zAcSltIPHz48e3YdXoc5IrSa8GcE17Nn6M9PvnIU4-V0PLuYTS9XC_Q9ulhcLuaz1eIoFCSS4d-uGxd3H2OUxilhXhR_ZbHTr7VmE_3vH_9C2o380wQZ_F2BjADkVYhiym49J2IojvxIQNFg69F3BBEUpy7zWAlmzMlEYeR7STQQk00v2PoUAxq0ZdGakYAgdvdxCyixmLClLBK4EY1t4hN0S1niwV1Aw4RKJILz8dUrdIqWwwv4nZ0uylRHQ3OqAekRATIO_CdJFNcn6PUJwJOdhg6Ig2C0LCOcwNSp4IahTcS8d1GYEL9gRcmExhgRf333a4heDK9Y9HYn5ogfCY8C-jpiGIlVhhECkJT6txTZEZdLQsQqpVh9LiHLpyAhBx6CTI4lvqbA14TGhAXAWGmKlNLLFNASh6AUCMEi4zRGwd0vTupn2x1TPoYCz2aRWILtlbEP0fPnX6NRvv_icVx-yLV-DI9gK0M_oSwkiXdLrhv3Z3yd7cy9N3p15_YMTMS76XGt7JtXo-nycrqamke0rDi1QKu3G_RNaoEwaEJj2KXiQUgeNg12e02cCDY-RCvKGHEjFqA_oWEYe7DppX3gl-Mxaicenzsqv59zq5xHxEEj0K7QpqwGOGTraMz1V94I6gvm0JBwhXE4Hx5dp1LluD4S3wNbZpHvW8S-qWHLFzd11pQbRZgwrmEEgWoTQGUT27v7JayBVVcwX9bHzhgYFLhfzuZ2mz9KJU1IQn0ax3twDq9m599xoKsZOodpb8gOnMHo7ExAjqOIOR4s1PfByzhEin6YAupEMcrtouICYZgbeDa6BncfEzHwB_r6ZIBOiRN44Slsmuut_7iHJcU7-umnnyR_5RkwsFecprA-oSkXZWuMHynIVwAYm7c2d9X8ViGW27684B5lWzFydXGdUKDy_uGws_AWRBqxnQTPHx-OQfEtpJazcoBDMalMs47tCN6hhGq8uFwth6uFiSAcL6fInC6_nY1nC_OoRKvIxhE3LDvhCiHveXyCBTOKct2Q-no1i8FrUCEN-eoMHImYT2wwAPAxMdqhyWoRf0rwz0-4z1VkD0m-PuugZs9lgFDWUB7KLYRPuGch4oUYUqztG9ujIsXgIdWQHlCuoWBs3-ge0qXRfcRLw_vIl0QwFTzOcy8uf8tAB6R8nJh3tVyMp-Ywyy2H5t0_L8dLyC8_RwQcxruQO4QlsSwvuXg5QFb6LnO6kOfE5DWND8a5qnN7yT0jBAGypgjymixeTaXWg3onBCIXaHx8958Q_GdI6oi_i9gN7Bqgye4EAsjRwOtGJUCVGh2IOi_RV7B9P143JCQJPM5BCVxAw_pojbXrxo-Khz1KUVgYR49e7lEKNXBMZZgIt_Y9upouzZm5ml6OZ8PPoQgTkhCeqgqvxDNdqJk86ZcgEY69GEzR9sgDc54ldTy-keLvAFJce3P3M0iT1wKyxqAxQFGOXib2WYFR38wlXQNptuMxK-CataTbKPZE6DrNR6WmvYYqx48G6AVhVsQOpUXLyejCzOqKuCgsGPUhoQCt9OmTIvqEZ3mTkXyQCaTA66SMWPtxSo1SgPLpYZC51ing_MXD4DOOS6F8MtrPWzWQT0YPyZSGzN54t1EsMlp5-0iJmkAMNvuM71N2L8OmB-vZgSoGsPmXZ2ZRul0pHU3Qt5GfBrSkw7JUE4GZ3f0sMuAYwRikwxl7oIUBaCop8I3pdnNmylmgIMTllLm2XEVxsmbUfDnfs6aM14X1mqdo1mtYICrzb7aA7_OxCb8XXjhbyPTgIBO5Rq_gLxTb4a1HQqhHpMYSieMwG8A_372CqQObV7rNIjQPbsJ01fsiB1GhVylMKfHI464aq0bMctyViqSwZ063RFdG3WP60ak5Hs6HkwWaTNHVwlydL6d8Dz-DJzVtqM_CtTBN2VFwRG1vVRoZB_XokF0sKXHA-Qnt5Z4112RA6QMEWHvR7bDJFrwZJJZ8FCqhOPWTe_HW3BBefK0B2xW3FOH-gNfTfER6E-5iPSvNi7F6q6akP8qxPBcbWTBc1pW9wzWFyeYoPo7cuZtevfgcG899Bi8G4M8AET8gNpTwWfbhZEIEd_TA_c7RLsyJqDH8FPwbE1Qe6U4BA2-18VIPEMAT0vaFI3OiV2fp-2eF1Vnh_lmajC6A9D4ZNRT-vkcqfJnoOPHFh1VXWxo4ppYsRryKHI5m89lkODmivgBiER14kUgsz-dmKgxtHq1jML7g7mdQFW7ZpwjKi3eqKeJTloiXDok3VgSWIQfMhNg36JwRl4QEggikvQFNNjQt2yhP76SHHpnqXdHwqo9wf-mjMAJnAD4rSCkoL-ERNUIp0Ci8C7wOY1CEmPgnOahJURR4EItFOxO8D30rcz0RTRl1wJWIXijj5oBuvTgV4MfcveEYSigoniYXs0tIm5fD1ezbozbneY-J2zQRPWWe6lTflLvyJOaGKXPOpNZ7q4HJJu3q7tcQ5GOaL2S_ncttwxuQwpuAEvz2b9vntzT-7b8DlKjeJEY3sKd24mO0jX-A38mIEtgejFxGoVYKY4yCHYzIAirewAD4DTd6i5GdMgCgiX2S9YUztmurkEFaFtP7BmSz4N77olzfM5ilGvuBVDJRg5CJ_5FrLai6l8vFfM5PdEQn6fyYtdZVdpiiNKbyXLZVehttY3FucLvYZtYPucKahGgS2ZAq8Wy0BHDuJZvUAgC4eZFaZVRiuhyU96g6ocKDlK3EVmUmOzvYw4RQlRqIIiqhgMQtpcgL7j6uKXcDPBFSZw8C-z5aY0haEpbuwIvkkEISO-Tz9D21eOYQZnjq-iAZyuinvg9eM_ZE9a_6xhmgUuTjppqr2RyKdsg0LxeTxTFPLmxYezyhLvKgnInAeH1_8IXbpT3LwLD-6IYOvuiRjqsTbEd-xAZfaC7_lw0-f-M5yWagnbS3b7-8h5M6UF9LlI5FiUtzlC2r7faeglI2QnOsfcj5WjlWw-26RvsJWO2s76bW33G6pJuj7ZMOAUSPR0t4LyzDCYzabi_H2bXahHSegJPXjopNw4arxKbhtp7CZizri0KmulvItN3quH37CVijIh9JdkoI4spxd8T1BNxW5rol1qa4DmiBK66HaYFnO4rRHu3lUMCo0TFI7ymilUmlEq24Ch1otY3eUzZskwYkhJIv41VKUWHNpPG45aMhHuExlkex8o-OJ3iK5yPpGWrTVSsdy_qeG3pthorPOK_ncaV6zwy5BpU3wHOTrE14iVVtL4yrNiriPs6iPFbVIS5VgVg5dpzXAbiU-XPruoezKCuxqh-VzdTm8ioF83qE_4Rq9-uTRmbVOGrjKi_JlLy-USK-YBmPcBEZufLWplZCMZaxENfTw0yXvvxsEct8NTpfDq9eHPW8Pdn5tFxuZA7Rcdu089i4VUU6LWIWpW6n5AR6ltV1Pm2udWTqiLdA2KWkcNiu7fZ7j0I4LEUUt0PdEntWt0-cx2GblGKJ62ol0Tkd0uxYj0Im2uAFtp6r59jsfs_tdh63UNXDVBmJ26LFWonbN7r0cVuhmmjFXugl6fUJoc7jWOQdAuXYO_xfgUzTSsgq4ekQMt6T2R8kq1Hid5AdqZ-1mC-WU2G948Xl9C8z-Dmm-XIHcRv5eQMw5mdnpY-dxCTYrRtTyKaJNazjFjZwG3dwF-tNlAvH7dk9p27UvVJ448spGgZeeOuJT21ilCYe_-rFUa37SHwgw0STIq6z0MN9rDWxDsR7WO_jVh8bOReiZwE4IMZUOWlW-Vixu4-uZ4veLc0-otnlH6qItmv1g5oaE5qGNR1rLawZWGvnMtD63Y6jVynrJ0aV9iT_6CdW3_vws7htxCqld4lYB2tdrPWw1s8p9ahhkJq09Xuyrny4EFS_bKkR0WFjday3UOF3en2t-UkK6mCZnyMeOI-9R8bAehvrnZyM2-rb2u-JTCYTorgsHevt6o3YNOYtbi7IN-qot0q91cQtDbdAg1u4ZeBWsXPNJumBl_00G-WOf6nHXyfSwa0ubvVQLW__NG7hwnafai3XyBgaNvQK_6RXp9Gu0hja_LQdkTzvSMCvy4MpSCG53VuqiVUnBiZvYEjljQ42utjoYaPQRd1pGa1OnXarSltlQMKccKljsEPj2el9pW83cVvDbR23W7htfFrvhSwbuLFmntMY8G-EcSOgLCD8sfGeo75uJBsaUPlxcfbF8XXjOvwAYFsS_jWKAgXJonS9aQxc4sfwlG5B2ejEI5z7fIr4VnkcpWHSGGggEI6jMXjfeNsYPG_p3ZOm3u20DDAgA_4YuLGD91rXOGlpvb6uaf1eu9Putz7gxjtBWD_pt9vdZktv99qaYTRB3A2SJpEJKYaiCbsEOeyF_J5afFb94f9ief-y):

```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk", "htmlLabels": true}}}%%

flowchart TD

    %% ==========================================================
    %% CRECIMIENTO Y MONOLITO
    %% ==========================================================

    A["Más usuarios<br/>100 → 1k → 10k"]

    B["Un servidor solo<br/>empieza a sufrir"]

    C["Monolito:<br/>Simple, se programa rápido,<br/>pero solo escala verticalmente:<br/>Más CPU / RAM / I/O"]

    CBASE1["Base de datos"]

    CBASE2["Base de datos secundaria, RO"]

    D["Escalar horizontal<br/>Más servidores, algún HAProxy<br/><br/>Escala mejor, pero no resuelve completamente<br/>el problema del monolito"]

    E["Desarmar el monolito:<br/>Que cada uno de sus módulos<br/>sea un microservicio"]

    A --> B

    B --> C
    B --> D

    C -- "Alternativa" --> D

    C --> CBASE1
    C --> CBASE2

    CBASE1 --> CBASE2

    D --> E

    %% ==========================================================
    %% KUBERNETES
    %% ==========================================================

    subgraph Kubernetes["Kubernetes<br/>Desplegado con Terraform + Ansible"]

        direction TB

        LB["Load Balancer"]

        ArgoCD["ArgoCD<br/>Ordena el despliegue<br/>o realiza rollback"]

        subgraph Edge["Entrada a la aplicación"]

            direction LR

            Frontend["App Frontend<br/>stateless"]

            APIGW["API Gateway / BFF<br/>Coordina llamadas<br/>Autenticación de usuarios<br/>Autorización gruesa<br/>(ej.: /admin/config)"]

            Frontend ~~~ APIGW

        end

        subgraph Services["Microservicios"]

            direction LR

            UsersSvc["Users Service<br/>ORM propio"]

            OrdersSvc["Orders Service<br/>ORM propio"]

            InventorySvc["Inventory Service<br/>ORM propio"]

            UsersSvc ~~~ OrdersSvc
            OrdersSvc ~~~ InventorySvc

            %% ==========================================================
            %% CONTRATOS ENTRE SERVICIOS
            %% ==========================================================

            Contracts["Contratos entre servicios<br/>APIs + eventos<br/>Formatos acordados y DTOs"]

            UsersSvc -.-> Contracts
            OrdersSvc -.-> Contracts

        end

        LB --> Frontend

        Frontend --> APIGW

        APIGW --> UsersSvc
        APIGW --> OrdersSvc
        APIGW --> InventorySvc

        ArgoCD -.-> Frontend
        ArgoCD -.-> UsersSvc
        ArgoCD -.-> OrdersSvc
        ArgoCD -.-> InventorySvc

    end

    E --> LB

    
    InventorySvc -.-> Contracts

    %% ==========================================================
    %% PROCESAMIENTO ASÍNCRONO
    %% ==========================================================

    subgraph Async["RabbitMQ: buzón de mensajes"]

        direction LR

        Q["Message Queue<br/>Eventos y tareas asíncronas"]

        Workers["Workers<br/>Procesos asíncronos<br/>stateless"]

        Q <-->|"Procesamiento asíncrono<br/>de eventos y tareas"| Workers

    end

    OrdersSvc <--> Q
    InventorySvc <--> Q

    %% ==========================================================
    %% DATOS Y PERSISTENCIA
    %% ==========================================================

    subgraph Data["Datos compartidos y persistencia"]

        direction TB

        Redis["Redis: caché en RAM<br/>Sesiones y datos rápidos"]

        Registry["Image Repository / Registry<br/>Ejemplo: Harbor"]

        subgraph RDBMS["Bases de datos relacionales"]

            direction LR

            UsersDB["DB Users<br/>Datos durables"]

            OrdersDB["DB Orders<br/>Datos durables"]

            InventoryDB["DB Inventory<br/>Datos durables"]

            UsersDB ~~~ OrdersDB
            OrdersDB ~~~ InventoryDB

        end

        subgraph Archivos["Archivos"]

            direction LR

            StorageFS["Storage<br/>Filesystem / NFS<br/><br/>Persistent Volume compartido<br/>entre réplicas para archivos y media<br/><br/>CephFS para datafiles de PostgreSQL"]

            StorageObj["Object Storage<br/>S3 / GCS / MinIO<br/>Archivos y media<br/><br/>Ejemplo: Tempo enviando datos a MinIO"]

            StorageFS ~~~ StorageObj

        end

    end

    APIGW -.-> Redis

    UsersSvc --> UsersDB
    OrdersSvc --> OrdersDB
    InventorySvc --> InventoryDB



    Workers -.-> Redis    

    %% ==========================================================
    %% ESCALADO DE POSTGRESQL
    %% ==========================================================

    subgraph ScalingDB["Escalado de base de datos PostgreSQL"]

        direction LR

        ReadReplicas["Réplicas de lectura<br/>Más capacidad de consultas"]

        Sharding["Particionado / Sharding<br/>Distribución de datos"]

    end

    UsersDB --> ReadReplicas
    OrdersDB --> ReadReplicas

    InventoryDB --> Sharding

    %% ==========================================================
    %% CEPH
    %% ==========================================================

    subgraph Ceph["Ceph: almacenamiento distribuido"]

        direction LR

        subgraph OSDs["Cluster Ceph"]

            direction LR

            OSD1["Server OSD 1"]

            OSD2["Server OSD 2"]

            OSDn["Server OSD n"]

            OSD1 ~~~ OSD2
            OSD2 ~~~ OSDn

        end

    end

    StorageFS --> Ceph
    StorageObj --> Ceph

    %% ==========================================================
    %% OBSERVABILIDAD
    %% ==========================================================

    OBS["Observabilidad<br/>Logs / métricas / trazas<br/>Alertas / dashboards<br/>Stack Grafana y Prometheus"]

    Data --> OBS

    Kubernetes --> OBS

    %% El nodo se muestra como una capacidad transversal.
    %% Se omiten sus conexiones para reducir el ruido visual.

    %% ==========================================================
    %% ACCESO ADMINISTRATIVO
    %% ==========================================================

    Administradores["Administradores"]

    Bastion["Bastión"]

    Administradores -- "Túnel SSH<br/>para herramientas «clientes»: terraform, kubectl, psql, DBeaver, freelens, mysql<br/>ssh, firefox, curl, etc." --> Bastion

    Bastion -.-> ArgoCD
    Bastion -.-> APIGW
    Bastion -.-> UsersSvc

    Bastion -.-> Redis
    Bastion -.-> UsersDB
    Bastion -.-> Registry

    %% ==========================================================
    %% DESARROLLO Y ENTREGA
    %% ==========================================================

    Programadores["Programadores"]

    Devops["DevOps<br/>Agregan Dockerfile"]

    Github["GitHub"]

    Dockerhub["Docker Hub"]

    Programadores -.-> Github

    Devops -- "Agregan Dockerfile" --> Github

    Dockerhub -- "Provee imágenes base" --> Devops

    Devops -- "Construyen imágenes<br/>y las publican" --> Registry

    Github -- "Pull / sincronización" --> ArgoCD

    %% ==========================================================
    %% ESTILOS DE NODOS
    %% ==========================================================

    classDef intro fill:#f7e8b4,stroke:#8a6f2a,color:#1f1f1f,stroke-width:1.5px;

    classDef edge fill:#dbeafe,stroke:#3b5f8a,color:#1f1f1f,stroke-width:1.5px;

    classDef service fill:#d9ead3,stroke:#4f7f45,color:#1f1f1f,stroke-width:1.5px;

    classDef contract fill:#f6d7a7,stroke:#9a6a1f,color:#1f1f1f,stroke-width:1.5px;

    classDef async fill:#eadcf8,stroke:#7b5aa6,color:#1f1f1f,stroke-width:1.5px;

    classDef data fill:#f4cccc,stroke:#9a4f3f,color:#1f1f1f,stroke-width:1.5px;

    classDef scaling fill:#d9e2f3,stroke:#536f9c,color:#1f1f1f,stroke-width:1.5px;

    classDef observability fill:#eeeeee,stroke:#666666,color:#1f1f1f,stroke-width:1.5px;

    classDef bastion fill:#000000,stroke:#4f7f45,color:#ffffff,stroke-width:1.5px;

    classDef cicd fill:#e8e8ff,stroke:#6464a8,color:#1f1f1f,stroke-width:1.5px;

    classDef storage fill:#dddddd,stroke:#73548f,color:#1f1f1f,stroke-width:1.5px;

    classDef humanos fill:#e66666,stroke:#000000,color:#ffffff,stroke-width:1.5px;

    class A,B,C,CBASE1,CBASE2,D,E,LB intro;

    class Frontend,APIGW edge;

    class UsersSvc,OrdersSvc,InventorySvc service;

    class Contracts contract;

    class Q,Workers async;

    class Redis,UsersDB,OrdersDB,InventoryDB,Registry,StorageFS,StorageObj data;

    class ReadReplicas,Sharding scaling;

    class OSD1,OSD2,OSDn storage;

    class OBS observability;

    class Bastion bastion;

    class ArgoCD,Github,Dockerhub cicd;

    class Programadores,Devops,Administradores humanos;

    %% ==========================================================
    %% ESTILOS DE SUBGRAPHS
    %% ==========================================================

    style Kubernetes fill:#fdf5e6,stroke:#8a6f2a,color:#1f1f1f,stroke-width:1.5px

    style Edge fill:#eef6ff,stroke:#8bb7df,color:#1f1f1f,stroke-width:1px

    style Services fill:#eef7ea,stroke:#9fcf98,color:#1f1f1f,stroke-width:1px

    style Async fill:#f6efff,stroke:#b79ad8,color:#1f1f1f,stroke-width:1px

    style Data fill:#fff1e6,stroke:#d6a06b,color:#1f1f1f,stroke-width:1px

    style RDBMS fill:#fff8f2,stroke:#c98f76,color:#1f1f1f,stroke-width:1px

    style Archivos fill:#f7f3ef,stroke:#af947e,color:#1f1f1f,stroke-width:1px

    style ScalingDB fill:#eef2ff,stroke:#9aaed6,color:#1f1f1f,stroke-width:1px

    style Ceph fill:#d6d6d6,stroke:#911ed6,color:#000000,stroke-width:1px

    style OSDs fill:#eeeeee,stroke:#73548f,color:#000000,stroke-width:1px

    %% ==========================================================
    %% COLORES DE CONEXIONES
    %% ==========================================================

    %% Evolución desde el monolito
    linkStyle 0,1,2,3,4,5,6,7,20 stroke:#7f8c8d,stroke-width:1.8px;

    %% Conexiones invisibles utilizadas para ordenar nodos
    linkStyle 8,9,10,27,28,29,39,40 stroke:transparent,stroke-width:0px;

    %% Tráfico de entrada y llamadas de la aplicación
    linkStyle 11,12,13,14,15 stroke:#1976d2,stroke-width:2.4px;

    %% Despliegues realizados por ArgoCD
    linkStyle 16,17,18,19 stroke:#8e44ad,stroke-width:2px;

    %% Contratos entre microservicios
    linkStyle 21,22,23 stroke:#d68910,stroke-width:2px;

    %% RabbitMQ y procesamiento asíncrono
    linkStyle 24,25,26 stroke:#f39c12,stroke-width:2.4px;

    %% Redis, bases de datos y almacenamiento usado por workers
    linkStyle 30,31,32,33,34,35 stroke:#00a86b,stroke-width:2.4px;

    %% Escalado de PostgreSQL
    linkStyle 36,37,38 stroke:#536f9c,stroke-width:2.4px;

    %% Ceph y almacenamiento distribuido
    linkStyle 41,42 stroke:#00a8a8,stroke-width:2.5px;

    %% Acceso administrativo mediante el bastión
    linkStyle 43,44,45,46,47,48,49 stroke:#2d3436,stroke-width:2.3px;

    %% Programación, imágenes y CI/CD
    linkStyle 50,51,52,53,54 stroke:#8e44ad,stroke-width:2.4px;
```

- La clave se encuentra en poner varios servers. Cada servidor debería enlazarse a un cluster rápidamente, y destruirse si no hacen falta. Cada vez que arranquen, deben descargarse una copia de la aplicación (Frontend o alguna parte del Backend).

- Las copias de la misma aplicación deben ser stateless: cualquier servidor debe poder atender cualquier request.

- Además cada aplicación que armen los alumnos debe estar separada en microservicios, es decir, si es monolítica, debe ser desarmada: tarea fácil para cualquier IA.

Si seguimos el ciclo de desarrollo de software, trabajaremos así:

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/25154d79-08a8-497d-b08c-fbc9bab878f1" />

(Gráfico perteneciente a nuestro curso de Docker, que se puede descargar desde [este enlace](https://github.com/pancutan/capacitacion-para-supercanal-en-docker/blob/main/Capacitaci%C3%B3n-Supercanal-Docker.pdf)

Es decir, cada microservicio debe ser una instancia de una imagen Docker, guardada en un repositorio privado, "nuestro" de imágenes, lo que se conoce como "Registry". [Harbor, por ejemplo, nos provee en harbor.perfeccion.ar, de un Registry de imágenes autohosteado]

- Configuración del Harbor:

Fuentes: 

- https://www.akamai.com/cloud/guides/setting-up-harbor-registry-with-lke/
- https://github.com/perfeccion-ar/tanque/tree/main/harbor

Este registry es accesible también desde afuera, para que los programadores y Devops puedan subir nuevas versiones. Además Harbor es necesario para que Kubernetes se descargue las imágenes de allí en cada nuevo deploy: no olvidemos que Kubernetes *no hace builds*, como hace **docker compose**, solo descarga imágenes ya listas.

- La sesión (cookies) y los datos compartidos no se guardan en las instancias de los containers: se guardan en servicios comunes: Filesystem si son archivos (ej: PDFs) u Object Storage si necesitamos esos archivos muy, pero muy rápido. Los servidores deben poder buscar rápidamente las sesiones en una base en RAM, como Redis, y el resto de los datos se guardan en una base de datos, como PostgreSQL.

Después aparecen otras piezas importantes: load balancers, cache, mensajería, réplicas, queues y particiones.

- El servicio de mensajería permitirá desacoplar tareas pesadas o lentas del request principal. El backend responde rápido al usuario y delega el trabajo a una cola. Luego, workers independientes consumen esos mensajes y procesan las tareas en segundo plano. Los microservicios de backend retiran los mensajes a medida que van pudiendo procesarlos.

Un fuerte de los Monoliticos es que sus ORM son súper fáciles de usar. En este caso no convienen. En su lugar se debe definir contratos claros entre servicios: APIs HTTP para consultas directas y eventos JSON para comunicación asíncrona. Cada microservicio mantiene su propio ORM y solo comparte DTOs (Data Transfer Object), pequeños Json con el dato que necesita.

Ejemplo:

```json
{
    name: adrian, 
    id: 3, 
    email: tal@server.com 
}
```

De esta forma, el microservicio Billing, con solo tener el id de un usuario, le consulta al microservicio Users por los demás detalles.

O si queremos que Billing no esté preguntando todo el tiempo, se guarda temporalmente los datos del usuario, **en su propia base** - así resolvemos que no haya solo una base gigante con **todas las tablas**, y que esa capa también escale horizontalmente). Si el microservicio Users actualiza los datos del usuario, manda un evento a la cola de mensajes tipo "UserFulanoUpdated", así los otros "micro servicios" se enteran y actualizan sus "micro bases".

Esto mejora la escalabilidad, permite reintentos y evita saturar los servidores web.

De paso, entiéndase que cada microservicio es un namespace en kubernetes, con "n" réplicas corriendo. La medición de "n" lo da la capa de Observabilidad.

- La observabilidad, la "torre de control de los SRE") permite a los SRE entender qué está pasando dentro del sistema cuando ya hay muchos servidores y componentes distribuidos. Cada microservicio envía logs, métricas y trazas a una plataforma común. Con eso se pueden crear dashboards, detectar errores, medir latencia, saber si una cola está acumulando mensajes, ver si Redis o la base de datos están saturados y disparar alertas antes de que el usuario note el problema.

Gracias a Observabilidad es que entenderemos cuantas réplicas hacen falta (escalamiento horizontal).

- La idea es intercalar a OpenTelemetry en el código fuente (https://grafana.com/oss/opentelemetry/) para mandar métricas al Stack Grafana (Grafana, Loki, Tempo) - es decir, Métricas, Logs y Tracert.

<img  alt="image" src="https://github.com/user-attachments/assets/2c47778f-573d-4829-85de-ce2754a332c1" />

- Con Prometheus + Grafana nos daremos cuenta por ejemplo, si hace falta asignar más CPU, si se pierden Requests. Entenderemos cuando hay que escalar verticalmente cada pod. Ejemplo: si los pod se están muriendo por falta de memoria, hay que desarmarlos aún más, refactorizar el código, o agregar RAM. Ej: https://grafana.com/docs/tempo/latest/docker-example/

https://grafana.com/grafana/dashboards/315-kubernetes-cluster-monitoring-via-prometheus/

- Recolectando traza con Promtail, mandandola a Loki podremos ver, por ejemplo cuántos 404 están llegando (ej; un ataque, o una versión que no satisface lo que pide el cliente). También, mirando cuántos errores 500 hay en los logs del backend, entenderemos cuantos requests fallidos tiene el Frontend (los pods muertos producen errores 500). Ej https://www.metricfire.com/blog/easiest-way-to-ship-docker-nginx-logs-to-loki-with-promtail/

- Y mirando Tempo podremos ver los cuellos de botellas. Mirar más en profundidad (hacer Drill Down). Cuando un usuario dice que el sistema "anda lento"... ¿adónde miramos? Haciendo un traceo podremos ver cuando el microservicio espera demasiado a otro, razón por la cual hay que mirar por dentro cual de esas funciones está mal programada. A veces simplemente no se puede refactorizar más: es el momento en que hay que subdividir en más microservicios, ¡o agregar más réplicas! - ver https://grafana.com/docs/tempo/latest/docker-example/
- Lo mismo observar si hay demoras desde la base de datos. Si le faltan índices, si el REDO está en un disco muy lento, si hay deadlocks, etc.

<img  alt="image" src="https://github.com/user-attachments/assets/f4534ba9-40e0-4190-88a8-90687c2199d6" />

<img  alt="image" src="https://github.com/user-attachments/assets/68726dc7-f32e-425e-8245-3271703370e1" />

