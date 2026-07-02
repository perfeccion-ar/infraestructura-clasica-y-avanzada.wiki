Propuesta para aprender [Arquitectura de Software](https://roadmap.sh/software-design-architecture)

Caso de estudio: sistema que necesita escalar a muchos miles de usuarios 

Problema que resuelve: 

El típico caso cuando un Monolito no puede seguir escalando

> Antes, ¿qué es un monolito? normalmente, es un programa que hace todo: control de usuarios, facturación, inventario, reportes, etc. Están construidos con algún framework como Rails, Django, Laravel, Spring, Genexus, que si bien son magníficos para desarrollar rápido, la gente que desarrolla en ellos tienden a poner todas las funciones en un misma instancia. Todo el MVC en un solo lugar.

> ¿Son los frameworks malos? No. Pero los programadores tienden a arrancar sin Arquitecto. Ni siquiera dividen en servicios, donde cada servicio podría tener su base de datos, manteniendo la integridad mediante contratos, mensajes, domain-driven, etc.

Los monolitos están bien si estamos absolutamente seguros que nuestra aplicación nunca tendrá que servir a más de 500 usuarios al mismo tiempo. Además, tienen muy buenas capas de seguridad, protecciones, buenas prácticas, ORM propio...

... hasta que se llega al límite:

- No conseguimos servidores más potentes
- Incluso teniendo servidores super poderosos e incluso poniéndolos en cluster, cada copia del programa en cada servidor, como hace "todo", cuando un usuario pide "una" tarea, y esa se demora, se demora el sistema completo, y el nodo, el servidor, se queda sin responder a los demás usuarios que van entrando a solicitar más cosas, hasta no terminar con el primer usuario. Lo mismo la base de datos: un solo deadlock, y todos los nodos se quedan esperando, hasta que por exceso de cola el sistema completo colapsa.

Allí es cuando un Arquitecto señalará: "hay que desarmar en Microservicios".

[Gráfico mermaid propuesto](https://mermaid.live/edit#pako:eNqdWE1y2zYUvgqG2bRT2rEkixKVTmYk0U49tesfJZOZ1l2AJCghpggOSDpRMsmyB-gNuuyiqx7BN-lJ-gAQICDLSRzaIxIPeB_e_wP5wUtYSryJl-XsbbLCvEYvo-sCwTX97do7u_urQk3VYE5Z9WPMnz7vHRyg__74E_Vu1O3g5tr7XTHMgOFVgSrCb2nKOKpYziQPWZeUvMcIo6rJOOWSQ_HMgeeoSnCOObolvKbwKHnWYuf5xSv0FF1Nz-D35Om5nJA_FV2XOfFRSThDOV3TGqfMCDKfTRdHPUCe4YqgFP5xzSp3ur89DXInTZGCpthHV-e2jGhv73kLeo_St7d0yGoishRcMU7fs6K2VdTWIlWnHZHr0Zq8YbatjgDqF5KQitaCk5MS3EW5ZKn53V8ZTRgiRc0JKlhqKXwqPHPKcIpmgFskxEadSqFnrQuVBvagjYZIDo5aSeTgdKYxqiZeclyu0FG6JEJhEAKnwuGgBi5z8GpC7_4tjETiOuZgClKksH5almao_FvjmuSkEjqgT58-oenFyYvXYuXFCXoBc2_xBmJidnwslyeM8ZQWsF2O17BxpzoAaiFPlT56H0W8p8FC-ANsLIKfJpxJ_yTUsqa4XgG5WtwmIuLFo2aT0pxfnaGSs5Iyh-ecp4ZJPX8N10lxCy5lfKMYzfBLvJbiRrefm5jwgtRSu27g7Cc82I20NTrKlC_ZXAS1eti1n5pBe_v7ImIMnkPugNVkkuOqsgS0Hudi6pm1LCLZ9jTKaJ5PnmB5-VXN2Q2ZPDnMRtnh0E-gDvHJk0xe7eTeW5rWq0lvf1i-eyaEaGUUYSbDRHt4m268uD1hO8pUDiYSIamFvdWzKDQqRU1gSQ8CToV-QEcSQ5EyxtdyPU4guqG-VWiDopfnlZW82oxgVZG3ert7np9Wm0KEzxwqvEjJ6u6fAoIbMkYJs3441C9FJkAm4iVBlw1pVMQRJShIVGNOMAgpdnAYXzN-A6YC9vZJMkKYgrxCKy1Dq66d8vdCqtMT1LxUtEs5cCNU0dr97lkhwjUGcSJp1YStZf1UdoVGUtEK6kJCsaPFFUmp0EHeoeRAJVspE1RQiFlBBFE1ECjBJdV1d6tWRKIERzM1kOyKJ204jvOtHFQxplnU6Es8Jvw0myE8xGllOSwD9x4vgLN9RuRdDQmm-vd3xxSYNmCetY9-OV58L6mYJyt6y4T-azCOa7YW5jx-I6pd_IYktaZJ5sUA2F7MF_B7RouT888jWpGg87JL0qjtXSYzrTzVc3ZyutkazXbGmHT3Llxjq89Mgr73-wq0dFospXfUeSBl4uwR22cQsMLzC1bVS04Wl6dbcYjTKyJbqQzHu7_VM4pm3WEiBzODi93IWEDOQ3NcAteFCPhERq0K4XbqQUNHs9Ya3ea23g9OW-Z9YIVNUbbTsrT7n88WMnREVcIxzSmUQCl0zpYyQu7-rrnkfoqg6r3HSiWcwykSq6SsVjED0AoJuy5qnNygFxxnGMreBl1wtib1ijR2NohupWopbL-rxBqyrKhbNFFfLNJWy6JQaVnbqLIRGceHplGNcZD1sW5UvUz87W5UDiIR0irANCY4IwZwEA-z8eMBVQcwmCH4aPBAN_1qzKRtSlrzIB3hkQENcYAB5rGgstu0iCBkko0N4igeYhw8GjEVvmtFPEzgskQ8zAaPF7FSCd_Zsp91thwOgixMHo3JumyoN1p9eRnkQF5fg7yFveSsKY-6iCIkC8xxCUI0jkfp561wX16JaRLI4I5Id0YLsyQLx9-CO7ViIAtIZgkbj0KcfhNoZIVBlvVIYDDTAB8E8TcZwIkE0L9viRpiTNLgy7AKGHBuFvUmFy0jw01eI43Tk9cXPY2m_syf--p1Vd36fuQf-fB2JAuUrYF5V_LVMVfUG2deN2PftEHf6bRtPXF4zCHVVAZn-tJvT28qx5052ZT9tjH5ugX5VrPxTXv2u14sc3sLqGs-vm48OmOdlVDI3azbMqdMGJM6DquJeycLnCUqhLtodiZlKJqgdKH1YcIJsGf3Dh1zUq7EqR9uE304ATdntKA1m4ijnC_XiLswlF7yHSvl-zq8wMPpjLLvnQNFSjmcM-AUgU6vrEPrIhKfXOCGevqtHQb9lta3aEVLK3Ye9Y1u8lMESLe7VGlZd775hb2elVUH8vpsssqNHGBjzfZjCK6EyuqrUe18zGinVOd330ecKeHGXRxaYTey9Jr2vvMt2J5rDeHo-rhXYHmsSdfg8Ep8vhHfpMR7vksxWm_RwVvo2qubguRosfjp2lOflZSAnu8tOU29Sc0b4ntrAm-2Yuh9EFjAtiJrcu1N4LGta9fedfER2Epc_MrYWnOCf5Yrb5LhvIJRU0Jmk4hiiPZuCcQS4XPWFLU3GfYDieFNPnjvYBjuj4fB4DAYB_1xOA5D39t4k8E-jILecDQ8CEfDMAw--t57uenB_njU7x30B6NwFI7H43Dge7ip2QJyVe8HNQkC5kx9RZUfUz_-D41w-3c):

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
        Frontend["App Frontend<br/>stateless"] ~~~ APIGW["API Gateway / BFF<br/>coordina llamadas"]
    end

    LB --> Frontend
    

    subgraph Services["Microservicios"]
        UsersSvc["Users Service<br/>ORM propio"]
        OrdersSvc["Orders Service<br/>ORM propio"]
        InventorySvc["Inventory Service<br/>ORM propio"]
    end

    subgraph Kubernetes["Kubernetes"]
        Edge
        Services
        ArgoCD["ArgoCD"]
    end

    ArgoCD -..-> Edge
    ArgoCD -..-> Services

    class Kubernetes KubernetesClass;
    classDef KubernetesClass fill:#aaaaaa,stroke:#4f7f45,color:#ffffff,stroke-width:1.5px;


    APIGW --> UsersSvc
    APIGW --> OrdersSvc
    APIGW --> InventorySvc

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
        InventoryDB["DB Inventory<br/>datos durables"]

        StorageFS["Storage externo<br/>(Filesystem, NFS)<br/>archivos / media"]
        StorageObj["Object Storage<br/>S3 / GCS / MinIO<br/>archivos / media"]
    end

    UsersSvc --> UsersDB
    OrdersSvc --> OrdersDB
    InventorySvc --> InventoryDB

    Services --> Redis
    OrdersSvc --> StorageFS
    OrdersSvc --> StorageObj

    subgraph ScalingDB["Escalado de base de datos<br>PostgreSQL"]
        ReadReplicas["Réplicas DB<br/>más lecturas"]
        Sharding["Particiones<br/>sharding"]
    end

    UsersDB --> ReadReplicas
    OrdersDB --> ReadReplicas
    InventoryDB --> ReadReplicas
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

    subgraph Ceph["Ceph: Storage infinito: NFS, CephFS, Obj Storage (opción a Minio)"]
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
```

La clave se encuentra en poner varios servers. Cada servidor debería enlazarse a un cluster rápidamente, y destruirse si no hacen falta. Cada vez que arranquen, deben descargarse una copia de la aplicación (Frontend o alguna parte del Backend).

Las copias de la misma aplicación deben ser stateless: cualquier servidor debe poder atender cualquier request.

- La sesión (cookies) y los datos compartidos se guardan en sistemas comunes: Filesystem u Object Storage. Los servidores deben poder buscar rápidamente las sesiones en Redis, y el resto de los datos en una base de datos.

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

De esta forma, el servicio Billing, con solo tener el id de un usuario, le consulta al servicio Users por los demás detalles.

O si queremos que Billing no esté preguntando todo el tiempo, se guarda temporalmente los datos del usuario, **en su propia base** - así resolvemos que no haya solo una base gigante con **todas las tablas**, y que esa capa también escale horizontalmente). Si el servicio Users actualiza los datos del usuario, manda un evento a la cola de mensajes tipo "UserFulanoUpdated", así los otros "micro servicios" se enteran y actualizan sus "micro bases".

Esto mejora la escalabilidad, permite reintentos y evita saturar los servidores web.

- La observabilidad permitirá a los SRE entender qué está pasando dentro del sistema cuando ya hay muchos servidores y componentes distribuidos. Cada servicio envía logs, métricas y trazas a una plataforma común. Con eso se pueden crear dashboards, detectar errores, medir latencia, saber si una cola está acumulando mensajes, ver si Redis o la base de datos están saturados y disparar alertas antes de que el usuario note el problema.

