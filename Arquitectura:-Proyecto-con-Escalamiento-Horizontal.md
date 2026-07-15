Propuesta para aprender [Arquitectura de Software](https://roadmap.sh/software-design-architecture)

Caso de estudio: sistema que necesita escalar a muchos miles de usuarios 

Video:

- [Sesión 1](https://youtu.be/bPlYQMGd5Ok): Puesta en común - arquitectura
- [Sesión 2](https://youtu.be/XNG23fJsqvk): Onboarding nuevos padawans, creación del repo "Tanque" y del dashboard del Trello. Explicación breve de Kanba. Gráficos Mermaid. Llaves ssh para Github y SSH. Clonación. Proxmox. Creación de container LXC con capacidad de anidamiento de Containers Docker.

Problema que resuelve: 

El típico caso cuando un Monolito no puede seguir escalando

> Antes, ¿qué es un monolito? normalmente, es un programa que hace todo: control de usuarios, facturación, inventario, reportes, etc. Están construidos con algún framework como Rails, Django, Laravel, Spring, Genexus, que si bien son magníficos para desarrollar rápido, la gente que desarrolla en ellos tienden a poner todas las funciones en un misma instancia. Todo el MVC en un solo lugar.

> ¿Son los frameworks malos? No. Pero los programadores tienden a arrancar sin Arquitecto. Ni siquiera dividen en servicios, donde cada servicio podría tener su base de datos, manteniendo la integridad mediante contratos, mensajes, domain-driven, etc.

Los monolitos están bien si estamos absolutamente seguros que nuestra aplicación nunca tendrá que servir a más de 500 usuarios al mismo tiempo. Además, tienen muy buenas capas de seguridad, protecciones, buenas prácticas, ORM propio...

... hasta que se llega al límite:

- No conseguimos servidores más potentes
- Incluso teniendo servidores super poderosos e incluso poniéndolos en cluster, cada copia del programa en cada servidor, como hace "todo", cuando un usuario pide "una" tarea, y esa se demora, se demora el sistema completo, y el nodo, el servidor, se queda sin responder a los demás usuarios que van entrando a solicitar más cosas, hasta no terminar con el primer usuario. Lo mismo la base de datos: un solo deadlock, y todos los nodos se quedan esperando, hasta que por exceso de cola el sistema completo colapsa.

Allí es cuando un Arquitecto señalará: "hay que desarmar en Microservicios".

## Arquitectura

[Gráfico mermaid propuesto, click aquí para agrandar/navegar/modificar](https://mermaid.live/edit#pako:eNqdWV1y2zgSvgqKqalKamlb1L-UrKv0Z1s18p9kZ6pmvQ8gCUqISUILkk6UVPK4B9g9wTzOwz7tEXyTPck2ABIEJTmxQ7sssYH-0N3oP8BfLI_5xOpbQcg-eivMU3QzvosRPIO_3Vnnj38kKEsyzClL3rn86Nip1dD__vkv5Nyrj9r9nfV3xTAEhtsYJYQ_UJ9xlLCQSR4SrSn5jBFGSRZwyiWH4hkBzyTxcIg5eiA8pfBV8kRi5dHVLTpC88E5_J0eXcoB-Seh0TokNloTzlBII5pin2lBRsPBYuIA8hAnBPnwi1OWVIfr28Mgt5fFPmiKbTS_NGVEBwfHOegOpW4uWSGrgTGs884jcUr4caHoinH6mcWpqWphNZKUWhI5H0XkAzNtNjEgL4hHEpoKBE7WsH2US9aUP_4RUI8hmMYJiplvGGAmdmrGsI-GgB97xEQfSCWG-ZYqjcyX3DvG8mWSSyRfZsMCI8ncJcfrFZr4SyJ2GITAvnAAUAevQ9hljz7-N9YSieeEg0lI7MP8wXqtX9V-pzglIUmEDujbt29ocDU9_U3MvJqiUxj7iDfgI8OTEzndY4z7NIblQhzBwqXqAFgIOVP6FOso4o4GC7EvYGMRDNTjTO6TRw1riucWyMniwRMRIL4WbFKay_k5WnO2pqzCc8l9zaS-P4drGj_AljK-UYz69Ue8huJat18zl_CYpFK7wqNKIkAdj0kCgbaE6EIei9EN4RwHjEfoL2gQJ9QNybujnLEiptj48q0wYkkZ8CUbmbGhCGJJYQvYOl-sTMkyI-j1PcjkpSFyQwy_bxBDKyxVPZ6zMHSxd78rhaGwwkYHh4fCZbVkFXIpohr85Rf012c_mmUwurkdzKa_D0bTx39f9NHidng6H1ydoV9vh5P5xeRmskDvB9OL6Ww2-Ol1vBAnibF5xteRGHprTBuTYHsYBTQM-68CP2iRtp2knN2T_qsubgd1bHuQs3n_lROIn3zw4CP101XfOWytP70V9snNJ0JQhlDh_dt07eHbA6YT6yzLRJLwUuGL6rtIyip96aCT3g04CfjfRGIoknBJOR97EPngrQnaoPHNZWIktmKHYcNFTiuW2x1Ec7KkoPpmJ2AGySYWUTeCQikyWfL4nxhyAnirkjN6OkNcG75-DokMLwm6zkimApYoXUDoFHOCQQ-xUgXgN8bvwZoGTE6RABDtIL0wQCFTbhkzc-4ERqk1WORa0a7lSzViFS1fb8cqY5xiEGssN8BjkSxDagugPidgShJ7FFe0mROfmrrId8jgUBhWyiQJ1DUWE0FU9Rkq2poWZWwr9Y6HBtZ4qIgSRvH6GYfMQZI9CXibVVF_xKs9eJtdDzyFYGRFmAZucLIwEK4Kg6XvWZhFkPuu3r-RUK9PKEBsYCyy0cXJQlHB1uCH3FvRByZMFYEdq5bOV7l0PxjLwBsk1GJMIi0awH46WsDfcxpPL5-GRyLxon9AYo5V90FidH47OhsI-gMJmUchBEVjxaGlAhcwir3pASrIDKmmkYiKOVkzAC1MWMxTcfKpj84wd_N-aMudizxUJqVx3sfoTGTkpWLMTEbV7DQe7g0U6av7cPWGfmcQLL_bY0CbR-NlxZVUrwhlF8zomn2qMPIVS9IlJ4vr2VZQYR-sJ9orEVvzxz_VdzQelo1mCBsP_lh15wUkNGiYlsB1JaLXk6Gn4jAfetLg42FulXJxU_8nhw0zPzHDpCgbFrLk618OFxWnFqkXuzQU_ieFD9lSuu3jnymXKEcIsv5nrFTDIZw4sMowycplAJ5I516k0FKgU2h1MOT2DbriLCLpimRmCItGQtUSEGNfidFkWTa2aCJpGqStkk2hnLCiUHdI123-RKGuIBIhrQL0XYIDogEbbivovhxQlTmN2YO9amjMZtAJmq0XY3p5US40b_sd3NGgPdzGAPNSUFlKc0QQ0gu6GrHjtjBuvxjRF3uXi9j04DFEbAaNl4uYqARQ2rIelLZsNdpBz3sxJiujId0U6stHI7fl87yer4K95CxbT0qPIiRoB0Hpoq7b8b9vhV15JaYOII3bIbi0buAFve7P4A4MHwjaJDCEdTs97P8U6NhwgyBwjGbab-Na2_0pA1Q8AfSvG6L2MCZ--8ew5jFhYA_tka2uJ9RH3R7bExtOvzLJmFLos7CtWnWRMyrjRYG1dWmzK9UzzwkVHt1o6-iuDF_beVup4rQyJgutnRcZuygntlE4bF1y7bK-yvjcAioLiV0UkSLqKjMhGVcjZ8uc0um1-1dYte9WPLkyRblh6ZGVQelO2rGq0EWDUHGStzuNxIisV-J4Ah_9ouGAbQ5oDP1UX3SNtpwjPqstIHpNPvRRQuGEH60ZSrDoERAWrSBlbyq9gk-hrUuhQUCzudFML8bixg0-kFNc0sBLPafVDVqc0-K9RxKtqrx5AmH3Z59CbhUoWD5loDiOESg1-Xw3_uRCFWBt3PzuCydCZXVpmFburvIhVcyr56bKkNjVfRyFwlVHK-bkn3sP9uZYboiKrtt1OJDP9zL8wI9gwxNxWyeuIsUFW5Witd6iw26hOyvNYhKixeLszlK3iErAAh3aKPDTSGPrQ49J373JyRsm8sDWJpciiHZtAL3wEsdozDzIJGCIrUspBXBK01XmGgCKsG9qRSDQ5FAoo6abwgild9dGT08-w7AWcjMa-uoQ9RpyItgw2wCZitPPG0mGg3OWrAjA4lAflPImubiaKFUSyOssDOUEdamlb5-lVEpt_d1QVNMkBmcPBPIFHBOWRJy85blD3vlKDYyrsZFwKJgBh5IZje8X6Qb0jrAoHvLkL8-NpcOHeo7TQ4Vv1mput9esemPd6GRKpnpNMwVBp91pPYvJMVbyiNd7FlPdWKlW6wTPYmpoJrfR6DWet1JTM_XcVs9tP4fJaRni-Y06fg5To2Sq-41mY3ulPSzN0uC1XrdJGvvWsWxryalv9cF_iW1FhEdYvFpfBBwkgxWJyJ3Vh68-CXAWpnfWXfwV2NY4_p2xqOCErLtcWf0Ahwm8ZWso32RMsYhAPQUqBOEjlsWp1XeabUeCWP0v1ierf9BqNQ-ddr3pdJ1GCzrahm1trH6ne1jvdp0mbEjXaXWc-lfb-iyXdQ4brWar2el1Os1mpwUq2hbOUraAklysCK0HFIJz9c8x-T-yr_8HlrHmMQ):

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

    D["<center>Escalar horizontal<br/>más servidores<br/><br/>escala mejor"]

    E["<center>Necesitás repartir<br/>tráfico entre nodos"]
    LB["Load Balancer"]

    A --> B
    B --> C
    B --> D
    D --> E
    E --> LB

    subgraph Edge["Entrada a la aplicación"]
        Frontend["App Frontend<br/>stateless"] ~~~ APIGW["API Gateway / BFF<br/>coordina llamadas"]
    end

    LB --> Frontend
    

    subgraph Services["Microservicios"]
        UsersSvc["Users Service<br/>ORM propio"]
        OrdersSvc["Orders Service<br/>ORM propio"]
        InventorySvc["Inventory Service<br/>ORM propio"]
    end

    subgraph Kubernetes["<center>Kubernetes<br>Desplegado con Terraform + Ansible</center>"]
        Edge
        Services
        ArgoCD["<center>ArgoCD<br>Ordena despliegue (kubectl blabla) o hace<br>Rollback</center>"]
    end

    ArgoCD -..-> Edge
    ArgoCD -..-> Services

    %% ==========================================
    %% ACTUALIZACIÓN: SUBGRAPH KUBERNETES VAINILLA
    %% ==========================================
    class Kubernetes KubernetesClass;
    classDef KubernetesClass fill:#fdf5e6,stroke:#8a6f2a,color:#1f1f1f,stroke-width:1.5px;


    APIGW --> UsersSvc
    APIGW --> OrdersSvc
    APIGW --> InventorySvc

    Contracts["Contratos entre servicios<br/>APIs + Eventos<br/>formatos acordados y DTOs"]

    Services -.-> Contracts
    Services -.- Registry

    subgraph Async["Charla asíncrona entre microservicios"]
        Q["<center>Message Queue<br/>eventos y tareas async"]
        Workers["<center>Workers<br/>procesos asíncronos<br/>stateless"]
    end

    Services --> Q
    Q --> Services
    Q --> Workers

    subgraph Data["Datos compartidos y persistencia"]
        Redis["<center>Redis / cache<br/>sesiones / datos rápidos"]

        UsersDB["<center>DB Users<br/>datos durables"]
        OrdersDB["<center>DB Orders<br/>datos durables"]
        InventoryDB["<center>DB Inventory<br/>datos durables"]

        StorageFS["<center>PersistentVolume (PV)<br/>(Filesystem, NFS)<br/>para archivos / media"]
        StorageObj["<center>Object Storage<br/>S3 / GCS / MinIO<br/>para archivos / media <br> que necesiten MUCHA<br>velocidad de recuperación"]

        Registry["<center>Image Repository<br/>Registry<br/>ex: Harbor"]
    end

    UsersSvc --> UsersDB
    OrdersSvc --> OrdersDB
    InventorySvc --> InventoryDB

    Services --> Redis
    OrdersSvc --> StorageFS
    OrdersSvc --> StorageObj

    subgraph ScalingDB["<center>Escalado de base de datos<br>PostgreSQL"]
        ReadReplicas["Réplicas DB<br/>más lecturas"]
        Sharding["Particiones<br/>sharding"]
    end

    UsersDB --> ReadReplicas
    OrdersDB --> ReadReplicas
    InventoryDB --> ReadReplicas
    ReadReplicas --> Sharding

    OBS["<center>Observabilidad<br/>logs / métricas / trazas<br/>alertas / dashboards <br>Stack Grafana y Prometheus"]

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

    class A,B,C,CBASE1,CBASE2,D,E,LB intro;
    class Frontend,APIGW edge;
    class UsersSvc,OrdersSvc,InventorySvc service;
    class Contracts contract;
    class Q,Workers async;
    class Redis,UsersDB,OrdersDB,InventoryDB,StorageFS,StorageObj data;
    class ReadReplicas,Sharding scaling;
    class OBS observability;

    class Edge groupEdge;
    class Services groupServices;
    class Async groupAsync;
    class Data groupData;
    class ScalingDB groupScaling;

    subgraph Ceph["Ceph: Storage infinito: NFS, CephFS, Object Storage (ej: si Tempo satura a Minio)"]
        direction LR
        OSD1["OSD 1"] ~~~ OSD2["OSD 2"] ~~~ OSDn["OSD n"]
    end

    ScalingDB --> Ceph

    classDef groupStorage fill:#aaaaaa,stroke:#911ed6,color:#000000,stroke-width:1px;
    class Ceph groupStorage;

    
    Bastion["Bastión"]
    Bastion -.-> Services
    Bastion -.-> Data
    Bastion -.-> ScalingDB

    class Bastion BastionClass;
    classDef BastionClass fill:#000000,stroke:#4f7f45,color:#ffffff,stroke-width:1.5px;

    Administradores["Administradores"]
    Administradores -- "tunel SSH" --> Bastion

    Programadores["<center>Programadores</center>"]
    
    Devops["<center>Devops<br>Agregan Dockerfile</center>"]

    Github["<center>Github</center>"]

    Programadores --.--> Github
    Devops -- Agregan Dockerfile --> Github
    Devops -- Hacen build <br> (construyen image)<br> y pushean al Registry --> Registry
    Github -- pull --> ArgoCD

    Dockerhub["Dockerhub"]

    Dockerhub -- provee imágenes base --> Devops

    %% Colores de LinkStyle mantenidos para Data
    linkStyle 19 stroke:#00b894,stroke-width:2.5px;
    linkStyle 20 stroke:#ff7675,stroke-width:2.5px;
    linkStyle 21 stroke:#00cec9,stroke-width:2.5px;
    linkStyle 22 stroke:#ff007f,stroke-width:2.5px;
    linkStyle 23 stroke:#b33939,stroke-width:2.5px;
    linkStyle 24 stroke:#9b59b6,stroke-width:2.5px;
    linkStyle 15 stroke:#ffd32a,stroke-width:2.5px;
    linkStyle 35 stroke:#2d3436,stroke-width:2px;
    linkStyle 40 stroke:#0984e3,stroke-width:2.5px;
```

La clave se encuentra en poner varios servers. Cada servidor debería enlazarse a un cluster rápidamente, y destruirse si no hacen falta. Cada vez que arranquen, deben descargarse una copia de la aplicación (Frontend o alguna parte del Backend).

Las copias de la misma aplicación deben ser stateless: cualquier servidor debe poder atender cualquier request.

Además cada aplicación debe estar contenida. Es decir, debe ser una instancia de una imagen Docker guardada en un repositorio privado, nuestro de imágenes, lo que se conoce como "Registry". [Harbor, por ejemplo, puede proveernos un Registry autohosteado](https://www.akamai.com/cloud/guides/setting-up-harbor-registry-with-lke/), accesible también desde afuera para que los programadores y Devops puedan subir nuevas versiones. Kubernetes se descargará las imágenes de allí en cada nuevo deploy.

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

