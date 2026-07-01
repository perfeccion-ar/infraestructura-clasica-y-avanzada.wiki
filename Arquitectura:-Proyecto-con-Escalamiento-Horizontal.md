Propuesta para aprender [Arquitectura de Software](https://roadmap.sh/software-design-architecture)

Caso de estudio: sistema que necesita escalar a muchos miles de usuarios 

Problema que resuelve: 

El típico caso cuando un Monolito no puede seguir escalando

> Antes, ¿qué es un monolito? normalmente, es un programa que hace todo: control de usuarios, facturación, inventario, reportes, etc. Están construidos con algún framework como Rails, Django, Laravel, Spring, Genexus, que si bien son magníficos para desarrollar rápido, la gente que desarrolla en ellos tienden a poner todas las funciones en un misma instancia. Todo el MVC en un solo lugar.

> ¿Son los frameworks malos? No. Pero los programadores tienden a arrancar sin Arquitecto. Ni siquiera dividen en servicios, donde cada servicio podría tener su base de datos, manteniendo la integridad mediante contratos, mensajes, domain-driven, etc.

Hasta que se llega al límite:

- No conseguimos servidores más potentes
- Incluso teniendo servidores super poderosos e incluso poniéndolos en cluster, cada copia del programa en cada servidor, como hace "todo", cuando un usuario pide "una" tarea, y esa se demora, se demora el sistema completo, y el nodo, el servidor, se queda sin responder a los demás usuarios que van entrando a solicitar más cosas, hasta no terminar con el primer usuario. Lo mismo la base de datos: un solo deadlock, y todos los nodos se quedan esperando, hasta que por exceso de cola el sistema completo colapsa.

Allí es cuando un Arquitecto señalará: "hay que desarmar en Microservicios".

[Gráfico mermaid propuesto](https://mermaid.live/edit#pako:eNqdWE1u2zgUvgqhbmYwSmI5tvzTQQHbcoIASZ3ELQrMZBaURNlsZFEg5bRO0S57gLlBl13Mao6Qm8xJ5pEUKcnOT1MlsMhHvo_v_9H-5EQsJs7QSVL2IVpiXqA3wVWG4Bn9eeWc3X0TaC3WmFMmfg_5wSuv1UL_ff0bedf61bq-cv7SDGNgeJshQfgNjRlHgqVM8ZBVTsktRhiJdcIpVxyaZwI8UxHhFHN0Q3hBYah4VvLkyflbdIAuR2fweXIwUwvqQ9BVnhIX5YQzlNIVLXDMrCCT8Wg-9QB5jAVBMfzjgonmcnt7GeSO1lkMmmIXXc7qMqK9vVcl6A6lXT-yQdYLQU3BJeP0lmVFXUVjLSIq7Yjaj1bkPavbagpQr0lEBC0kJyc5uItyxVLwu28JjRgiWcEJylhcU_hUeuaU4RiNATeLSB11pIQely7UGtQnZTQEajItJVGT07HBEOtwwXG-RNN4QaTCIASOpcNBDZyn4NWI3v2bWYnkc8TBFCSLYf8oz-1U-7fABUmJEA2O0fnJ8Tu5_fwEHcOGD3gDgTE-OlI8EWM8phmcmeIVnF7xAqqR9FQrZQ7TRDNTS-qQHcXm0k1gepkTNOJMuS2irCngWyCL-U0kE0EODZuSb3Z5hnLOcsoaPDMeWyY9_hGuMU1Tmi00Wzl5iq9mBqWkUteIvE23Ym0vVCfb_GDS3VEhjaPHMp10IFo7KaEARaDf0PQGFktSwvhK7ccRuA-yWKANCt7MRC1EjfHR3r6MTnPcjpNGYpNJe0ygjsnAE3f_ZOArCAktzOphz11Ix0K84QVBF2uy1kYkWlCQqMCcYBBSntBgfMf4NRgK2MuRYgTLg7xSKyNDqe5uYNe8UukJal5o2oWamJU6rTxvxwoBLjCIEyirRmylqoS2K5RLQQWEekRxQ4tLElOpg3pDTkG-LrUJBJQblhFJ1GUSCk1OTXXZCv1AFppgrCeKXfPEa45D0PqewDcsevYUTxl8hqmcPsRV8c0LxsG1R3PgK8eIfCwIz3SH-uWIAtMGTLNy0euj-a-Kinm0pDdM6r4CwzRNVsLMwvcyccP3JCoMTTHPD4HteDKHzzOancweR6xFgcnIKj2DsjrbnKxlqFmr0rKepcH43thSbr4P09rpkUXQdbc8QsMyftHdLmays4b1DgsWeHXORLHgZH5xuhV_OL4kqlGoMLz7rscoGFetMgUTg3ubETGHXIeqvwCucxnokYpWHbrl0oNGDsalNarD63o_uGyN-8B6naItZyQpT5-N5ypoZC3CIU0pFD4lcsoWKjbuvhdccR8gqHW3WCuEU7ghYZ2KYhkyABVIWnVe4OgaHXOcYCh2G3TO2YoUS7Ku54HszbqCwvH3FVZLVnV0iyarSo2kiVGKhQhIgijUV4YSsMvwRdIj_bDjCqBck-GLPvaTNnYjuAzy4QsvkX_l4t4HGhfLobffzT--3EIkUloNGIcEJ8QCHobdpP98QF33LeYAfHRoMTtJL-l0n40Zla3IaO7HPdyzoAPsY4B5LqjqMSUiCBklfYvYC7sY-89GjKXvShE7ETw1ETvJ4fNFFDrdK1u2k8qW3UM_GUTPxmRVNhQbo756LLKvnh9B3sJecLbOp1VEEZL4SVKFaBj24setsCuvwrQJZHF7BFfWTaJk0P8Z3FEtBhKfJDVhw94Axz8FGtTCIEk84lvM2MctP_wpAzQiAfRv10QdYExi_2lYDQw41_Nik8qGkeB1WiCD46nnSU-jkTt2J67-KqZfbTdwpy5c-lWBqmtgL_2uvtrKetNYN23YtU3QrfXYspo0OOzF1NaFxvKFW97YdIY31lRDdsum5Jr249pG49rG7FZdWOX1FkzVeFzTdEy2NnZCEW9m3JYpVbLYtGmw2phvZEBjiw7fKpIbiyoMbUA2oc01ohFcL3euGxOSL-U9H15Dcy0BFyc0owUbygucq_bItzRUuaVxcYgph_sE3BbQ6WXtUjoP5A8H8EIebEdfvnyRtHZJa9doWUnL7r3KW03UF2qQ5f6iZITX-YPVU-WP59Xyp6WeR9NSHdQAtrbT_buUxXGdBaexMyz4mrjOisB3MDl1PsnNVw5cHVZgrSEMy1y8cq6yz8CW4-wPxlaGE05aLJ1hglMBs3UOEUkCisFL1RawCuETts4KZ9gZKAhn-Mn56Az73n6_0-90O57vd712x3U2znDvsLvf9Qd9r9MbeN3WoNP77Dq36szWfr_f7_n9zqDjtQdevwVoeF2wOYSYOQ4SCTQ_0z9qqd-2Pv8P18co1Q):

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

> Monolito: una aplicación monolítica hace referencia a un software en el que la capa de interfaz de usuario, de lógica de negocios y de acceso a datos están combinadas en un mismo programa y sobre una misma plataforma. Se programan fácil (ejemplo Rails, Django, Spring Boot, Laravel, Genexus, ASP.NET Core, etc).
> Pero si una sección se demora (ejemplo: el módulo Reportes, que lee **todas las tablas**), el sistema entero, que está atendiendo también a otros usuarios, **se demora también**. Se soluciona agregando mas RAM, disco y CPU. Pero en un punto, *ya no habrá un servidor físico más grande donde meterlo*.

Los monolitos están bien si estamos absolutamente seguros que nuestra aplicación nunca tendrá que servir a más de 500 usuarios al mismo tiempo.

Pero si sabemos que luego vendrán más usuarios, conviene desde el principio desagregar en microservicios.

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

