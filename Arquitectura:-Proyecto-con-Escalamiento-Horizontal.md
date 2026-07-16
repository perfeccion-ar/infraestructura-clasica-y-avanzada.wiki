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

[Gráfico mermaid propuesto, click aquí para agrandar/navegar/modificar](https://mermaid.live/edit#pako:eNqtWs1y27oVfhUMM3fGTmlbpP6V1DP6s-OpfeVIydyZ1l2AJCgxpggVIJ0omXTZXTd9g7u8i67urlu_SZ-kBwAJgZLsWJzSHksEcA7O-fCdgwOMv1k-DYjVs8KYfvYXmKXow-guQfD0_3Jn3Tz-ylHGM8wiyt967OzcqdXQf__xL-Tcq4_a_Z31VyUwAIGPCeKEPUQBZYjTmEoZslxF5CtGGPEsZBGTEkpmKCahCY2jlPaQHD2LlquY2KAHrRidM7zEiD3-ugKdNloRRqViRLiPY4weCEsj-LYkSUp6oOBc2jy8_YjO0LR_A3-vziZSsTZ0OOjPxg7MPMAwSQC_OKW83O1ud4M9fpYEgAS20XRi-oBOTtCd1Y9TwhKcRg_4zoKmczQyR5zn0-60uKZRpWbVMQJL3vrCPXY-lk4ztKAs-kqTFMfSs6VwucCdcBvheP74nwS9698y-mUtx6iVUKAtySfKcjATikAkI_EDQT4V0KdYgolILBbAiwksQAAvy3ydDNfHhm2vX48Ix2wJ5sFgvaivX8uZ32egHgcYZTAhYMozjpaPvwdZLKEV7WgZ-YxKN_yI6uUo5uoDNgKdQc62_HVYfs3JO5JAjnMr877rQaGLZx4Qa7VA42BOwIdxkjJhHEaADl7FwCg_evw90UaI54IB4iQJYHx_tdKv0j2e4pTEhAsWob-LB_Vvry5_EWNvr9Al9H7GayDj4OJCCgwpZUGUwIQxEDzAIrrO-xkoTIvJBUxG7Ilesex555xlADc6Ip966AwHyyg582kSRvNjbTQYVzh8XeBTWF3GVuMxk-gTLsLSXA1eQuIjNPPZgy8CXnwtxKRnk-mN4M1KLqHAAk1YoMer7z8QuEoeAAfK1kpGvz4ttuOw9uhPmQdhSVLpU8HVTaMAFngLtJ_jgEIEJOgDYQyHlC3RH1A_4RFEwNuzXLAEw7XIeNcUB2gAUZX4hJW6BbfKbzkzCpA3nX02p0Mz0FWDME4AlogABBsjMocwOroH6_00Rl6M4fcYUbTAEpTzKY1jD_v3u_Ya0Cjd6OT09FTEiLay3L4xUvX6MebcQNP4OhRdb4xhIxJud6MwiuPeqzAIm6Rl85TRe9J71cGt0MW2Dwmd9V45ofjJO08-R0G66DmnzdWXN8KI3EgRVTmXCxru9mjG7XaZ3NL5mYr491NBEfVdJHwYxgjSESBJB5o40GIsdagmwRQ5HvsQ0kAijtZo9GHCjTxZgCnBPVUA60nVkCmZR-D5uhiyZwk0p_t8nYjAmGLPi9IeGmRf83wBmZvjT6Qcru8NYt1AjsLARMjHmYojonwBo1PMCAY_hHYRim9PTiBgVyrfYIFijkkpUfMeGkLhIBInf_x3Aj1AV0HGfWPvLLEGv1B2D-tjmJW3SIMgqMFpAWihL0faTLI7rNYQv5XL_P6JBDfCKYZ5R3LFxH4HJU-k1gy2Qw5LQBI_wiX8piSITGPlO-RyyNMLhSEnPKIJEY2qWMgLlvI6aCOmo8HNLC8wuFg2Zc6UxJDcAb54awF1zh0NDDNGA9UoLVDTBhmDlEB4OfNuS6nWZ8R0jGxL6o79wgXaxTODoUC2i5mhJW9D5Isol1SBeHQRgYI1YL-00c8Xs2PZipm_iB6oAHUJiOMdSHJVE--ToR_eIDkWfaqirIOKy-EM_t5EydXkx9oNXpmxaUxztRROTMmK8kgDUoxTcfWlh95h5lH2LF1VVpKMMAm73S8o99SeDTVdlMxLa6UKxUCWWp5ZxorAvKU8nTMye3-9RXMcgEOi-BFsnz7-pr6j0WBTZcYALiy4UefMIPihkpmDyK0IJl9GggqLvGsfADmftX-buVV_Qd0nBxgkfXKM2ZIPKswt7JgMZiX2iFSFvSiOIJVLJ2I6lyR5_C1lUs8Zgrz9FSsXIVZZilXg84VHQTmX2W-Wwj6MLqGSwJAP1wgq8SVJFyQzA8XYTvNtF8wpL7PeUCNIp7TYRtuk4zUqbKMljUSUJEph4BEcEq2w7jXDzuEKVZrXOruAfl3rbITtsNE8WKefb5OF562gjdtaaRe3MKg5VKnc4nKNYKQfdrTGttfEuHWwRgguXJjY8OExTGyE9cNN5CqqN1i64QbLZr0Vdv2DddINu9N14b58tOaWfF5WkZV0zxnNVuMNowgJW2G4oajntYPnUdi1V-rUmVDrbRO8QTf0w26nit6-wYGwRULDWK_dxUElpSODBmHoGKVu0MK1llcJgBITwH_XMLWLMQlaP1ZrFvF9e2APbXXhoD5ce2SPbTgkyiRjWqEPjLYqokXOKPUXRbita27bLLGLnFCS0aWvju5S93s7LwdVnJb65EZo55uHXWwStrEZ2LrqsDcFgozPLUWbrcEuNoUi6kojISWXI2cLTkl6Tf-SqOZuicmlIYqGG0aWOiWdNLHKqotdv0SSNzvVwZCsFuJYAx-9oiqCZQ6jRF65QbVlyzHis1w7qbsFHsGBeLmiiGOx8cM5AGqoiB6XSocgYiAIGz-6nm5aJ7ORuGWDD-ToinQ2cvM212hL8rZkb62kXc2vfMDc_fmnsFyFCpbPJlQcxwiVmnyejUA5UUmxhje_dMJcOK0q-bR0YZR3wbZeOsjtdIl13SdRuFymWjEm_9x78Db7ciBKvm7vxKF8nsvxfXG7JApbLK8XxZ1WuUV7vdWuLkbTLCExms3eyboIwYkLi3Nk5mGG8qsMG6343-Av5wsbLdJ0ZSOS-vIaVV75KZcKe27za-HCmqJ4K7XvXoHkN4Pkga5MKdUgL9igKJ7jBI2oD9kHoNu691EKLqN0kXmGAtWwb2jJIPDlVLmjBExzBFC7s6Pnhr_DMB_ysigOFK5HkEsB-WwNzZE4nRzLZjjXZnxBQDGOjUuGvGBWr6ZjQvcqi-N8iLoU0nfR0jblvv5uOKzbpBZGHwjkGjg3zIk4HMuDSH5NK_0oxH76Cf2x8qNVjGcfrq4nMzQao-vHf_487qOj6yi5n6XrmBz_3yaKC5WohnTNGHb8TvB0AbaRcSrIuBVk6hVkGhVkmhVkWhVk2hVkOhVkus_L7FvR2uEiVVjgVKGBU4UHzoYIYRjUXVwWcvcLVWGCU4UKThUuOC8jg84SKoHIXNIfDsezCeqjUf8DZJejodg2IZs9iNuj452JNgyq1bxOt_ES8NyagXit1g73C-2IVcomVXjkVuGRWyWhuM2Dw8ltHS7SPlykc7hI98UA7OTvDSPcoN6ot7YYsS_lOwcbWK-0tdQPn6fxQpEdwQ0bat1Og9RfEk31w_lQf0lOsWxrzqLA6kGRRWxrSdgSi1frm1AHde6CLMmd1YOvAQlxFqd31l3yHcRWOPkzpctCEg4U84XVC3HM4S1bwdmUjCIsSkU9BI4_hA1plqRWz224DanE6n2zvlg9p-2eOs260-x03FqrI-5rrDU017qnjZoLH62O49bcuvvdtr7KeZ3TTr3eaTScTqPTbjY6nbpt4SylMzhwFlPCwRoOOTfq30Hkf4V8_x_rdDbQ):

```mermaid
flowchart TD
    A["Más usuarios<br/>100 → 1k → 10k"]
    B["Un servidor solo<br/>empieza a sufrir"]

    C["Monolito: <br/>Simple, se programa rápido, pero solo escala verticalmente:<br>Más CPU / RAM / I/O<br/>"]
    CBASE1["Base de datos"]
    CBASE2["Base de datos secundaria, RO"]

    C -- "Alternativa" --> D

    C --> CBASE1
    C --> CBASE2
    CBASE1 --> CBASE2

    D["<center>Escalar horizontal<br/>más servidores, algún HAProxy<br/><br/>escala mejor, pero no resuelve completamente el problema del monolito"]

    E["<center>**Desarmar el Monolito:**<br/>Que cada uno de sus módulos sea un microservicio"]
    

    A ----> B
    B ----> C
    B ----> D
    D --> E
    E ----> LB

    subgraph Edge["Entrada a la aplicación"]
        Frontend["App Frontend<br/>stateless"] ~~~~~ APIGW["API Gateway / BFF<br/>Coordina llamadas<br>Autenticación de usuarios<br>Autorización gruesa (ej: /admin/config)"]
    end

    LB ----> Frontend
    

    subgraph Services["Microservicios"]
        UsersSvc["Users Service<br/>ORM propio"] ~~~ OrdersSvc["Orders Service<br/>ORM propio"] ~~~ InventorySvc["Inventory Service<br/>ORM propio"]
    end

    subgraph Kubernetes["<center>Kubernetes<br>Desplegado con Terraform + Ansible</center>"]
        LB["Load Balancer"]
        Edge
        Edge ~~~~~ Services
        ArgoCD["<center>ArgoCD<br>Ordena despliegue (kubectl blabla) o hace<br>Rollback</center>"]
    end

    ArgoCD -...-> Edge
    ArgoCD -...-> Services

    class Kubernetes KubernetesClass;
    classDef KubernetesClass fill:#fdf5e6,stroke:#8a6f2a,color:#1f1f1f,stroke-width:1.5px;


    APIGW ----> UsersSvc
    APIGW ----> OrdersSvc
    APIGW ----> InventorySvc

    Contracts["Contratos entre servicios<br/>APIs + Eventos<br/>formatos acordados y DTOs"]

    Services -.......-> Contracts
    Registry -......-> Services

    subgraph Async["Rabbit: Buzón de mensajes"]
        Q["<center>Message Queue<br/>eventos y tareas async"] <--"Opción a API entre microservicios: Charla asíncrona <br>entre microservicios"--> Workers["<center>Workers<br/>procesos asíncronos<br/>stateless"]
    end

    Services <---> Q
    

    subgraph Data["Datos compartidos y persistencia"]
        Redis["<center>Redis / cache<br/>sesiones / datos rápidos"]
        subgraph RDBMS["Bases de Datos Relacionales"]
            UsersDB["<center>DB Users<br/>datos durables"] ~~~ OrdersDB["<center>DB Orders<br/>datos durables"] ~~~ InventoryDB["<center>DB Inventory<br/>datos durables"]

            StorageFS["<center>Storage externo<br/>(Filesystem, NFS)<br/>archivos / media"]
            StorageObj["<center>Object Storage<br/>S3 / GCS / MinIO<br/>archivos / media"]
        end

        Registry["<center>Image Repository<br/>Registry<br/>ex: Harbor"]
    end

    Services ----> RDBMS    

    Services ----> Redis
    

    subgraph ScalingDB["<center>Escalado de base de datos<br>PostgreSQL"]
        ReadReplicas["Réplicas DB<br/>más lecturas"] ~~~~~ Sharding["Particiones<br/>sharding"]
    end

    UsersDB ----> ReadReplicas
    OrdersDB ----> ReadReplicas
    InventoryDB ----> ReadReplicas
    ReadReplicas ----> Sharding

    OBS["<center>Observabilidad<br/>logs / métricas / trazas<br/>alertas / dashboards <br>Stack Grafana y Prometheus"]

    Kubernetes -...-> OBS
    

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

    ScalingDB ----> Ceph

    classDef groupStorage fill:#aaaaaa,stroke:#911ed6,color:#000000,stroke-width:1px;
    class Ceph groupStorage;

    
    Bastion["Bastión"]
    Bastion -.-> Services
    Bastion -.-> Data
    Bastion -.-> ScalingDB

    class Bastion BastionClass;
    classDef BastionClass fill:#000000,stroke:#4f7f45,color:#ffffff,stroke-width:1.5px;

    Administradores["Administradores"]
    Administradores -- "tunel SSH <br> para entubar kubectl, psql, ssh, http, etc" ----> Bastion

    Programadores["<center>Programadores</center>"]
    
    Devops["<center>Devops<br>Agregan Dockerfile</center>"]

    Github["<center>Github</center>"]

    Programadores --.----> Github
    Devops -- Agregan Dockerfile ----> Github
    Devops -- Hacen build <br> (construyen image)<br> y pushean al Registry ----> Registry
    Github -- pull ----> ArgoCD

    Dockerhub["Dockerhub"]

    Dockerhub -- provee imágenes base ----> Devops

    %% ==========================================================
    %% ESTILOS DE LÍNEA (LinkStyle)
    %% ==========================================================
    linkStyle 0 stroke:#7f8c8d,stroke-width:1.5px;
    linkStyle 1 stroke:#7f8c8d,stroke-width:1.5px;
    linkStyle 2 stroke:#7f8c8d,stroke-width:1.5px;
    linkStyle 3 stroke:#7f8c8d,stroke-width:1.5px;
    linkStyle 4 stroke:#7f8c8d,stroke-width:1.5px;
    linkStyle 5 stroke:#7f8c8d,stroke-width:1.5px;
    linkStyle 6 stroke:#7f8c8d,stroke-width:1.5px;
    linkStyle 7 stroke:#7f8c8d,stroke-width:1.5px;
    linkStyle 8 stroke:#7f8c8d,stroke-width:1.5px;
    linkStyle 9 stroke:#7f8c8d,stroke-width:1px;
    linkStyle 10 stroke:#7f8c8d,stroke-width:1px;
    linkStyle 11 stroke:#7f8c8d,stroke-width:1.5px;
    linkStyle 12 stroke:#7f8c8d,stroke-width:1.5px;
    linkStyle 13 stroke:#7f8c8d,stroke-width:1.5px;
    linkStyle 14 stroke:#ffd32a,stroke-width:2.5px;
    linkStyle 15 stroke:#7f8c8d,stroke-width:1.5px;
    linkStyle 16 stroke:#7f8c8d,stroke-width:1.5px;
    linkStyle 17 stroke:#7f8c8d,stroke-width:1.5px;
    linkStyle 18 stroke:#7f8c8d,stroke-width:1.5px;

    %% LÍNEAS DE ACCESO A DATOS (Colores vivos)
    linkStyle 19 stroke:#00b894,stroke-width:2.5px;
    linkStyle 20 stroke:#ff007f,stroke-width:2.5px;

    linkStyle 21 stroke:#7f8c8d,stroke-width:1.5px;
    linkStyle 22 stroke:#7f8c8d,stroke-width:1.5px;
    linkStyle 23 stroke:#7f8c8d,stroke-width:1.5px;
    linkStyle 24 stroke:#7f8c8d,stroke-width:1.5px;
    linkStyle 25 stroke:#7f8c8d,stroke-width:1px;
    linkStyle 26 stroke:#7f8c8d,stroke-width:1px;
    linkStyle 27 stroke:#7f8c8d,stroke-width:1px;
    linkStyle 28 stroke:#7f8c8d,stroke-width:1px;
    linkStyle 29 stroke:#7f8c8d,stroke-width:1.5px;
    
    linkStyle 30 stroke:#2d3436,stroke-width:2px;
    linkStyle 31 stroke:#7f8c8d,stroke-width:1px;
    linkStyle 32 stroke:#7f8c8d,stroke-width:1.5px;
    linkStyle 33 stroke:#7f8c8d,stroke-width:1px;
    linkStyle 34 stroke:#7f8c8d,stroke-width:1px;
    
    linkStyle 35 stroke:#0984e3,stroke-width:2.5px;
    linkStyle 36 stroke:#7f8c8d,stroke-width:1px;
    linkStyle 37 stroke:#7f8c8d,stroke-width:1.5px;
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

