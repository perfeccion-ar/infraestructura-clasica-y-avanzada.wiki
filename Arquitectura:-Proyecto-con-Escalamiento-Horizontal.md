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

[Gráfico mermaid propuesto](https://mermaid.live/edit#pako:eNqdGMtu3DbwVwjl0qKy49WutY8UAfZhp0bt-LEJCrTugZKoXcaSKJCSk02QHPsB_YMee-ipn-A_6Zd0SEoUuV4ncWRjJc5whvOekT54MUuIN_HSjL2N15hX6NXiukBwTX-79s7u_hKoFjXmlIkfI_70ee_gAP33x5-od6NvBzfX3u-aYAYErwskCL-lCeNIsIwpGpKXlLzHCCNRp5xyRaFp5kBzJGKcYY5uCa8oPCqaXJ48v3iNnqKr6Rn8njw9Vwj1I2heZsRHJeEMZTSnFU6YEWQ-my6PesB5hgVBCfzjigkXHWyjQe64LhLQFPvo6tyWEe3tPW-Y3oME9pEOWCMWloJrxul7VlS2iq21iOi0I2o_yskbZtvqCFi9JDERtJKUnJTgLsoVScXv_kppzBApKk5QwRJL4VPpmVOGEzQDvkVMbK5TJfSscaHWwF400bBQi6NGErU4nbU8RB2tOC7X6ChZEakwCIET6XBQA5cZeDWmd_8WRiJ5HXMwBSkS2D8tS7PU_q1wRTIipA7o06dPaHpx8uIXufPiBL0A3Fu8gZiYHR-r7TFjPKEFHJfhHA7uVAeGrZCnWp_2HA28p8FS-gNsLIOfxpwp_8TUsqa8XgNYLG9jGfHysSVT0pxfnaGSs5Iyh-acJ4ZIP38N1UlxCy5lfKMJzfJLtJbiRref64jwglRKu27hnCc92K1aa3SQKV-xuQxq_bDrPI1Be_v7MmIMPwfcMdbIOMNCWAJaj3OJemZtW5B0G41SmmWTJ1hdvqg4uyGTJ4N0mA4O_RjqEJ88SdXVIPfe0qRaT3r7h-W7Z1KIRkYZZipMWg9vw40XtxG2o0zlYDIR4kraWz_LQqNT1ASW8iDwEegHdKR4aFDKeK724xiiG-qbQBu0eHUurORtzQhWlXnbHnfP81OxKWT4zKHCy5QUd_8UENyQMVqY_OFQv5SZAJmIVwRd1qTWEUe0oCBRhTnBIKQ8wSH8hfEbMBWQN0-KEMIU5JVatTI06topfy-kOj1BzUsNu1QLN0I1rDnvnhUWuMIgzkJZNWa5qp_artBIBBVQF2KKHS2uSEKlDuoOJQcq2VqbQEAhZgWRQN1AoASXtK27W7ViIUvwYqYXilzTJDXHUbaVgzrGWhK9-hKNCb-WzAAeorSyHLaBe4-XQNk8I_KuggTT_fu7YwpEGzBP7qOXx8vvFRTzeE1vmdQ_B-O4ZmvYnEdvZLWL3pC4amGKeNkHshfzJfye0eLk_PMcrUho87JL0kXTu0xmWnna4uzkdLN1MdsZY8rdu_gaW30GCfre7yvQ0mmxUt7R80DC5OwR2TMIWOH5BRPVipPl5elWHOLkiqhWqsLx7m_9jBazbpjIwMzgYjcylpDz0BxXQHUhAz5WUatDuEE9aOjFrLFGd7it94Noy7wP7LAh2natLM3557OlCh1ZlXBEMwolUAmdsZWKkLu_K66onyKoeu-xVglnMEVinZRiHTFgKpC067LC8Q16wXGKoext0AVnOanWpLazQXYrXUvh-F0l1oBVRd2CyfpigbZaFoVKy5pGlQ7JKBqYRjXCYRrgtlH1Uvm3u1E5HImUVjNMIoJTYhj2o8N09HiGugMYnmPwUf-BbvrVPOOmKbWah8kQDw3TMQ4xsHksU9VtGo4gZJyODMdhdIhx-GiOifRdI-IghssScZD2Hy-i0Anf2TJIO1se9sN0HD-aJ-uyodq06qvLcA7V9TWct3ivOKvLoy6iCElDMy5BiEbRMPm8Fe7Lq3iaBDJ8h6Sb0cZpnI5H38J3asVAGpLUEjYajnHyTUwXVhikaY-EhmcS4oMw-iYDOJEA-geWqGOMSRJ-ma1mDHxultUmky0jxXVWoZZPT11f9DSa-jN_7uvXVX0L_IV_5MPbkSpQtgbmXcnXY66sNw6-bca-aYO-02mbeuLQmCHVVAYHfek305vOcQenmrLfNCa_bUG-1Wx80579rher3N5i1DUfv208bcY6O6GQu1m3ZU6VMCZ1HFIT904WOFt0CHfR7CBVKJqgdFm3w4QTYM_uDR1zUq7l1A-3STucgJtTWtCKTeQo56s98u4Oaeg78maCBEWvSF4yJLCcK-B9HoY1yr535ouEciCEoQKdXlkz7HIhv8DADfXal3hYBA0ssGBFAyt2Tv5GVfVlAoTdXblauXe-CI57PSvJDtT12dxVBzmMjXGbbyNYSJX1R6TK-bbRoPQg4L6eOCjp1V0UrcJuoLV7mvvOl2Ib1xjC0fVxb8RqyklycLiQX3PkJyr52u9CjNZbcPAWuvaquiAZWi5_uvb0VyYtoOd7K04Tb1LxmvheTuBFVy69D5IXkK1JTq69CTw2Ze7auy4-AlmJi18Zy1tK8M9q7U1SnAlY1SUkOllQDMHfbYFYInzO6qLyJuG4r3h4kw_eO28yGO-PDsN-cBiEvWFv0AtC39t4k71gFOz3h73-KBiNgn4vHHz0vffq2N5-fxwORgfBQRAOB6PwcOh7uK7YEpK3PRGKFITMmf6sqr6ufvwfmwwALQ):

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

