Propuesta para aprender [Arquitectura de Software](https://roadmap.sh/software-design-architecture)

Caso de estudio: sistema que necesita escalar a muchos miles de usuarios 

Video:

- [Sesión 1](https://youtu.be/bPlYQMGd5Ok): Puesta en común - arquitectura
- [Sesión 2](https://youtu.be/XNG23fJsqvk): Onboarding nuevos padawans, creación del repo "Tanque" y del dashboard del Trello. Explicación breve de Kanba. Gráficos Mermaid. Llaves ssh para Github y SSH. Clonación. Proxmox. Creación de container LXC con capacidad de anidamiento de Containers Docker.
- [Sesión 3](https://youtu.be/GB27yOk1zIE): Cuentas con TOTP, diferencia entre cuentas PAM y cuentas PVE. Cómo se asignan containers y permisos a cada alumno, como se llega al container mediante dos pasos (salto al bastioón, salto al container), como hacerlo por el túnel, como exponer un servicio (python -m http.server) y hacer un segundo túnel para llegar a él. Y mucho de llaves ssh.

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

[Gráfico mermaid propuesto, click aquí para agrandar/navegar/modificar](https://mermaid.live/edit#pako:eNq1GsmS28b1V7roUlVSac0QBLjacRU3jVjmDCmCsuNkcmgADRIaLHQDGImS5WNuueQPdPQhJ998nT_Jl-R1NxrbkPLMFAWpOAC639Kv347-0LAjhzYGjWfPPnihlwzQh-uG60dv7S1hyXVDPDvUJamfrGjoUEYZf3vdoP7NdQPDzTYJ_DmxqB_zgYSl9OPHj8-eXYfXYY4IrSf8GcH17Bn665OvHMV4NR3PLmfTq_UC_YguF1eL-Wy9OAkFiWT4j-vG5d2nGKVxSpgXxd9Y7PxbrdlE__vXf5B2I_80QQb_VCAjAHkdopiyW8-JGIojPxJQNNh59D1BBMWpyzxWghlzMlEY-V4SDcRk0wt2PsWABu1YtGEkIIjdfdoBSiwm7CiLBG5EY5v4BN1SlnhwF9AwoRKJ4Hy8fI3O0Wp4Cb-z80WZ6mhoTjUgPSJAxoH_JIni-oRWfQLwZKehA-IgGK3KCCcwdSq4YWgbMe99FCbEL1hRMqExRsTf3P0eopfDJYve7cUc8SPhUUDfRAwjscowQgCSUv-WIjvickmIWKUUq88lZPkUJOTAQ5DJscTXFPia0JiwABgrTZFSepUCWuIQlAIhWGScxii4-81J_Wy7Y8rHUODZLBJLsL0y9iF6_vxbNMr3XzyOyw-51o_hEWxl6CeUhSTxbsl14_6Mb7OdufemVd25AwMT8W56Wiv77vVourqarqfmCS0rTi3Q6t0WfZdaIAya0Bh2qXgQkodNg93eECeCjQ_RmjJG3IgF6C9oGMYebHppH_jleIzaicfnjsrv59wq5xFx0Ai0K7QpqwEO2SYac_2VN4L6gjk0JFxhHM6HRzepVDmuj8T3wJZZ5PsWsW9q2PLFTZ0N5UYRJoxrGEGg2gRQ2cT27n4La2DVFcxX9bEXDAwK3C9nc7fLH6WSJiShPo3jAziHy9nFDxxoOUMXMO0t2YMzGL14ISDHUcQcDxbq--BlHCJFP0wBdaIY5XZRcYEwzA08G92Au4-JGPgTfXM2QOfECbzwHDbN9TZ_PsCS4h398ssvkr_yDBg4KE5TWJ_QlMuyNcaPFORrAIzNW5u7an6rEMttX11yj7KrGLm6uE4oUHn_cNhZeAsijdheguePD8eg-BZSy1k5wqGYVKZZx3YC71BCNV5crVfD9cJEEI5XU2ROV9_PxrOFeVKiVWTjiBuWnXCFkPc8PsGCGUW5bkh9Xc5i8BpUSEO-egGORMwnNhgA-JgY7dFkvYg_J_jnZ9znKrLHJF-fdVSz5zJAKGsoD-UWwifcsxDxQgwp1g6NHVCRYvCYakgPKNdQMHZo9ADp0ugh4qXhQ-RLIpgKHue5F5e_ZaAjUj5NzFuuFuOpOcxyy6F59--r8Qryyy8RAYfxPuQOYUUsy0suXw2Qlb7PnC7kOTF5Q-Ojca7q3F5xzwhBgGwogrwmi1dTqfWg3gmByAUaH9_9NwT_GZI64h8idgO7BmiyO4EAcjTwulEJUKVGR6LOK_QNbN_P1w0JSQKPc1ACF9CwPlpj7brxs-LhgFIUFsbRo1cHlEINnFIZJsKt_YiW05U5M9fTq_Fs-CUUYUISwlNV4ZV4pgs1kyf9EiTCsReDKdoeeWDOs6KOxzdS_B1Aimtv734FafJaQNYYNAYoytHLxD4rMOqbuaIbIM32PGYFXLNWdBfFnghd5_mo1LQ3UOX40QC9JMyK2LG0aDUZXZpZXREXhQWjPiQUoJU-fVJEn_AsbzKSDzKBFHidlBHrME6pUQpQPj0MMtc6BZy_eBh8xnEplE9Gh3mrBvLJ6CGZ0pDZW-82ikVGK28fKVETiMFmv-D7lN3LsOnBevagigFs_tULsyjdlkpHE_R95KcBLemwLNVEYGZ3v4oMOEYwBulwxh5oYQCaSgp8Y7rbvjDlLFAQ4nLKXFuWUZxsGDVfzQ-sKeN1Yb3hKZr1BhaIyvybOvB9MTbh99ILZwuZHhxlItfoNfyFYju89UgI9YjUWCJxHGcD-Oe7VzB1ZPNKt1mE5sFNmK56X-QgKvQqhSklHnncVWPViFmOu1KRFPbM6Zboyqh7Sj86NcfD-XCyQJMpWi7M9cVqyvfwC3hS04b6LNwI05QdBUfU9lalkXFUj47ZxYoSB5yf0F7uWXNNBpQ-QIC1F90Om-zAm0FiyUehEopTP7kXb80t4cXXBrAtuaUI9we8nucj0ptwF-tZaV6M1Vs1Jf1RjuW52MiC4bKuHByuKUw2R_Fx4s7ddPnyS2w89xm8GIA_A0T8gNhQwmfZh5MJEdzRA_c7R7swJ6LG8FPwb0xQeaQ7BQy81cZLPUAAT0g7FI7MSas6q3V4VlidFR6epcnoAkjvk1FD4R97pMKXiY4TX3xYdbWlgVNqyWLEq8jhaDafTYaTE-oLIBbRgReJxPJ8bqbC0ObRJgbjC-5-BVXhln2OoLx4r5oiPmWJeOmQeGtFYBlywEyIfYMuGHFJSCCIQNob0GRL07KN8vROeuiRqd4VDa_6CPeXPgojcAbgs4KUgvISHlEjlAKNwrvA6zAGRYiJf5aDmhRFgQexWLQzwfvQdzLXE9GUUQdcieiFMm4O6NaLUwF-yt0bjqGEguJpcjm7grR5NVzPvj9pc573mLhNE9FT5qlO9U25K09ibpgy50xqvbcamGzSru9-D0E-pvlS9tu53ISodxHoAEM3sHN24mO0i3_yZU8e5mL0cr1eYkQT-yzr7Waka5zIQCsL4kMDsuC_974ouQ8MZunCYSCVENQgZPJ-4noJKufVajGf868yoht0ccp6aZl9EFG7Xnku2xu9jXax6P3fLnaZBUO835AQTSIb0h2eUZYALrxkm1oAADcvU6uMSkyXg_IeVSdUeJCyldiqzGT9_wNMCFWpgSiiEgpI3FKKvODu04ZyU-bJjPp-ILAfojWGxCNh6R48QQ4pJLFHPk_BU4tH_zDDU9cHyVBGP_V98HyxJyp41fvNAJUinzZdXM_mUHhDtni1mCxO-fXBhrXHE-oiD0qSCMEW-IOv3C7tWQaG9Uc3dPBVj3TcFsF25Eds8JXm8n_Z4PO3npNsB9pZe_fu63s4qQM1skTpWJS4NEepW2239xSUspmZY-1D3qbnWA236xrtJ2C1s96ZWn_H6ZJujrZPOgQQPR4t4f2sDCcwaru9HGfXahPSeQJOXv8pNg0brhKbhqs_hc1Y1giFTFtuIdO23nH79hOwRkVOkeyVEMSV4-6I6wm4rcx1S6xNcR3RAldcD9MCz3YUoz3ay6GAUaNjkN5TRCsTQyVacRU6oLeN3lM2bJsGJISyLeNVSlFhzaTxuOWjIR7hMZafU-WfFp7gKZ6PpGeoTVftcCxrdG7otRkqPuO8JseVCjwz5BpU3sTOTbI24RVW9bkwrtqoiPs4i_JYVXi4VMlh5dhxnsvjUvbOresezqI0xKoGVDZTm8srDcxrCv4Tqt2vTxqZVeOojau8JFPy-kaJ-IJlPMJFZOTKW5taCcVYxkJcT_EyXfr6i0Us8_XoYjVcvjzpN_Nk79NyyZA5RMdt085j41YV6bSIWZS6nZIT6FlW1_m8udaRqc-0BcIuJYXDdm2333sUwmEporgd6pbYs7p94jwO26QUS1xXK4nO6ZBmx3oUMtHKLrD13FaOze733G7ncQtVfUiVkbg6LdZK3L7RpY_bCtUIK_aiVZJenxDqPI5FXuUrx97h_wpkmlZCVglPx5DxvsrhIFmNEn-A7EQ9qcV8sZoK6x0vrqZ_m8HPKc2XO4jbyM-beDH__lU6sCQmwW7dmEI2TazhFtaxgdu4g7u41US5cNye3XPqRt0rhTe-nKLo90Io8PlxmRilicdPrjiq_R6JQy5MNBriOgs93MdaE7eAeA-3-ljvYyPnQhbDhEGMqXLSrPKxZnefXM8W_VeaHYTZ54dNROu0eiimxoSmYa2FNR1rBtbauQy0frfjtKqUW2dGlfYkP7gTqzM7_HsalPCV0rtErIO1LtZ6WOvnlHrUMEhN2q17sq4cPgiqp1NqRFqwsS3c0lHhd3p9rflZCurjMP8WeOSb6j0yBm61cauTk3H1vq39kchkMiGKy9KnuX29mZrGvE3NBflWfa6tUtebWNewDhqsY93AerFzzSbpgZf9PBvlrn2pT18n0sF6F-s9VMvbP49buLD959rDNTKGho1WhX_Sq9NoV2kMbf7FHJE870jAr8uPS5BCcru3VCOqTgxM3sCQyhsdbHSx0cNGoYstRzf0Tp22XqWtMiBhTrjUMdij8ez8vtK3m7it4XYLt3XcNj6v90KWDdzYMM9pDPg5X9wIKAsIf2x84KivG8mWBlQeEM5ODV83rsOPALYj4d-jKFCQLEo328bAJX4MT-kOlI1OPMK5z6eI88bjKA2TxkBrdUCXOJbG4EPjHbwwmmddo21ofb3V1TvNTg839vBa75219T6ES6PZM1rNjv4RN94LwtqZ3m33OzADPIjeNzot3CBpEpmQYiiasEuQw17KM9HiaPTH_wMIRefY):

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

    Administradores -- "Túnel SSH<br/>para transportar kubectl, psql,<br/>SSH, HTTP, etc." --> Bastion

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

