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

[Gráfico mermaid propuesto](https://mermaid.live/edit#pako:eNqdWM1y27YWfhUMs2nn0rYo68dSMpmRRDv11K5_lExn7vVdQCQoISYJDkA5UTLJsg_QN-iyi676CH6TPkkPAAIEZDmJw2Qs8gDnw_k_h_wYJCwlwTjIcvYuWWFeo9fxTYngmvzvJji__0OgtVhjTpl4seAHL6NOB_3z2-8outU_ndub4P-aYQoMb0okCL-jKeNIsJwpHlJUlHzACCOxzjjlikPzzIDnWCQ4xxzdEV5TuFU8hTx5dvkGHaDryTn8PT24UAvqj6BFlZMQVYQzlNOC1jhlVpDZdDI_jgB5igVBKfzHNRP-cnd7GeRO1mUKmuIQXV-4MqK9vZcN6ANK1z3SI-uFGM55kZCyJvylUXTFOP3AytpV1ViNiFZLovajgrxlrs2OHchfSEIErSUCJxW4j3LFWvP7PzKaMATbOEElSx0DnElPnTGcoinglwlx0SdKiWnjUq2R-9BER6wejhuJ1MPZ1GCI9WLJcbVCx-mSSA-DEDiVAQDq4CoHLyf0_u_SSiSvEw4mIWUK-ydVZR-1v2tck5wIqQP6_PkzmlyevvpV7rw8Ra9g7R3eQIxMT07U9oQxntISjstxAQe3qgOgEfJM62PO0cQHGsylX8DGMhlowpnyU0Ida8rrDZDF_C6RGSBvDZuS5uL6HFWcVZR5PBc8tUz6_lu4Tss7cCnjG81oH7_G6yhudft5vSC8JLXSzkRUSwSolzERkGhLyC6UsBK9JpzjjPEC_QdNSkEXOXlx0DB6YkrHt0_GiC1lwpdsJnND3-wSU6-gvf19GWgWzyO3wHoxybEQjl7O7UwuPXe2xSTbXkYZzfPxM6yuUNSc3ZLxs142zHr9MIFyxsfPMnU1i3vvaFqvxtF-v3r_XArRyCijU0WXCYxtunX-9oLrX1uAmMyfpJZu0veyXunMtvGoHA84AlxzrDA0SXpL7ccJJAU4UqANil9fCCfnjRnBqjLdzXEPF9E1WVJQfWOyxYunidiUMihn0Edkoov7v0pIGchDLWvxeAJdORF4DnmOlwRdrclaxzPR-oDgNeYEgy7yJA_gV8ZvwaIOTENRAJAMoIE0gpGpsY5bWB5EYKs5WOVK067Ugx_Qmtac9yDLYlxjECtWTkhYoaq0dgO0LwHmJGVCsafNNUmpq4t6hgIHdXOlTSKg7LOSSKJuX1DwK2qq_FZliqcOVjzVRAWjedM1x5DKYkd92mbV1K_x2ijeZrcLjyE4RQO2QRiczB2EhobIe3gq9XTxwwkF5g2YsQjRLyfzHxUV82RF75i0TwHG883bwFws3jrY8ESS2qwpkPkhsL-azeHvOS1PLx5Hdl2nM8RBPi2kzNekYtCqje5mnw7w92P0E-aLps9vxaEpIm1FiZv-bMuIU1TMmltJ_NIST3dGuAqyXbjWE19YBOs97J0wvtBy6cWAnoGgncDctXDnL9ltLpmol5zMr862sgGnYD05NsikuL7_U9-jeNoOUDk4DwLJj8M5VCIYBJbAdSnTLlE5oxOoWXrU4PG0sUp7uKv_o8uOmR_Z4VK0DY0szfkX07kXmLJm4gXNKdRvJXzOlir-7v-suUI5QFCyP2CtGs5hksa6NIjVggG4QNK-8xont-gVtHAMRXmDLjkrSL0iazf3ZKvVjQDE2NUfLFnV-y2arHYOaavfUugDrOmy2ZAcLXq2yx7hQdbFpstGmfy3u8t6iERKqwHTBcEZsYCHi3529HRA3Z8s5gh8dfjIKPDNmEnTUY3mg3SIhxZ0hAcYYJ4KqnpggwhCJtmRRRwu-hgPnoyYSt81IvYSuBwRe9nh00UUugC0tuxmrS37h4NslDwZk7XZUG-M-uqyyAN1fQvyFvaSs3V13EYUIdnAznoQoovFMP2yFR7KqzBtAlncIWkHzFGWZKOj78GdODGQDUjmCLsYjnD6XaCxEwZZFpGBxUwHuDNYfJcBvEgA_buOqCOMSTr4OqwGBpzbeb3JZevI8DqvkcGJ1PVVT6NJOA1noX5l1z_dMA6PQ3gjVAXK1cC-H4Z6Rpf1xls3zTm0bTH0Om9TTzweO2HbyuAtX4XNLKlz3FtTTTpsGlRoWlHoNJ3Qtuuw7c0qt7eA2iYUmgZkMtbbCYXcz7otc6qEsanjsdq497LA26JDuI1mb1GFog1KH9oMF16APX8whMxItZLvJPAzNsMKuDmjJcxiYzkwhmqP_PVHQPQDeTtGgsJbb1ExJLCcLxCWoyBlP3pzRko5MMJwgc6unQl6HsuvUPCDIvPhAh66Da3r0MqGVu58D7Gqqq8xIOzuymXk3vkWO4oiJ8k66vpi7qqDPGBr3OZ7EBZSZf0hrfa-5zRLehDwX5a8JenVXRxGYT_QzJ7md-cbvbvWGMLT9Wmv82rKSQtwuJBfsOTnOfnNwqdYrbfo4C10E9TrkuRoPv_pJtBf1rSAQRgsOU2Dcc3XJAwKAm_p8jH4KLGAbUUKchOM4bYpczfBTfkJ2Cpc_pexwnCCf5arYJzhXMDTuoJEJzHFEPztFoglwmdsXdbBOOpFCiMYfwzeB-O9Xn-03zuMBv2o1-8NOsOjfhhsgN7tdff7_aNo0DnsRoNBf9j_FAYf1MHRfq_TH0a9zmG_c9iLhqNhGOB1zeaQvuZMKFMQNOf647L6xvzpX6wWW_I):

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

        StorageFS["<center>Storage externo<br/>(Filesystem, NFS)<br/>archivos / media"]
        StorageObj["<center>Object Storage<br/>S3 / GCS / MinIO<br/>archivos / media"]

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

