Propuesta de Proyecto de infraestructura 

Arquitectura: Solución a cuando una aplicación necesita escalar a muchos miles de usuarios 

Caso de uso: cuando un Monolito no puede seguir escalando (ej: no conseguimos servidores más potentes), y hay que desarmar en Microservicios.

> Monolito: una aplicación monolítica hace referencia a un software en el que la capa de interfaz de usuario, de lógica de negocios y de acceso a datos están combinadas en un mismo programa y sobre una misma plataforma. Se programan fácil (ejemplo Rails, Django, Spring Boot, Laravel, Genexus, ASP.NET Core. Pero si una sección se demora (ejemplo: los reportes, que leen **toda las tablas**), el sistema  entero, que está atendiendo también a otros usuarios, se demora también. Se solucionan agregando mas ram, disco y CPU. Pero en un punto, ya no habrá un servidor físico más grande donde meterlo.

Los monolitos están bien si estamos absolutamente seguros que nuestra aplicación nunca tendrá que servir a más de 500 usuarios al mismo tiempo.

Pero si sabemos que luego vendrán más usuarios, conviene desde el principio desagregar en microservicios.

La clave se encuentra en poner varios servers. Cada servidor debería enlazarse a un cluster rápidamente, y destruirse si no hacen falta. Cada vez que arranquen, deben descargarse una copia de la aplicación (Frontend o alguna parte del Backend).

Las copias de la misma aplicación deben ser stateless: cualquier servidor debe poder atender cualquier request.

- La sesión (cookies) y los datos compartidos se guardan en sistemas comunes: Filesystem u Object Storage. Los servidores deben poder buscar rápidamente las sesiones en Redis, y el resto de los datos en una base de datos.

Después aparecen otras piezas importantes: load balancers, cache, mensajería, réplicas, queues y particiones.

- El servicio de mensajería permitirá desacoplar tareas pesadas o lentas del request principal. El backend responde rápido al usuario y delega el trabajo a una cola. Luego, workers independientes consumen esos mensajes y procesan las tareas en segundo plano. Los microservicios de backend retiran los mensajes a medida que van pudiendo procesarlos.

Esto mejora la escalabilidad, permite reintentos y evita saturar los servidores web.

- La observabilidad permitirá a los SRE entender qué está pasando dentro del sistema cuando ya hay muchos servidores y componentes distribuidos. Cada servicio envía logs, métricas y trazas a una plataforma común. Con eso se pueden crear dashboards, detectar errores, medir latencia, saber si una cola está acumulando mensajes, ver si Redis o la base de datos están saturados y disparar alertas antes de que el usuario note el problema.


[Gráfico mermaid](https://mermaid.live/edit#pako:eNp1VUtu4zgQvQrBbGYAJv50EnerBwH8j2MrjuNpGJjxLGipZDOWRIGk0vkg2z7A3KCXvZjVHME3mZNMiZJtxXDLgKxHvfdYLFZRr9STPlCHBqH86q24MuT3zjwmeDX_nFN3812TVKdcCal_W6jKVa1aJf99-5vU1vlfdT2nf-WCFgq-xESDehS-VETLUFoNRImAF0440WmghLKKXNNGTVd7POSKPIIyAh-tJspmbt99IRVy33TxPqiM7Qt70yJKQmAkASVJKCJhuC93gXRKpiupxIuMTdl2GyHovSNYPongQZbj66LVLXighcmUChJMkVBWYtTmeyA8SSA2Ckgsfal3MfRQOJLcJy20jT0om_YUBgSxj5RmkuxgvjLDDYSgdYnfL4gt7q2RR6YYPyjSPCLI6NfH6a2f0AfH6e2fhjPJCgOH-BLIJIUULPOeLxbCuBPcqulkivchD9Z8N8sMRTOp1qDypCdKYlalJlxv_ok9TEFRYMdmvLEbmu0x8WRkt8DPSytIQXHiAwlleV9L2iFqW1xDRvK5KWaxT8RPFV-EsM_FCMn34AuN8XvcW-VL07j9m3_jHctF1tRIlSUAngyoWJJfegKNnrWB6Fcr4spbiUeZOUXouM-EWy_JsYQSDDkLbrx4gG14R8W5_DYLcfMjCbFVNOm09mUdgmdwQfvVjJF6lyXLEzIuil1jj_siXpYcx60pEseLLH18IULh87wWQ7m0EWx-GGVnqxCj-AsvYgyxX-2gz_VqIdFXE3xzRboPDpkaLCfSVzzgMa_cKRmBWUFa3pkmOT29Iq3i8LCgXQbFOdSxoFv0owW9XSflsGigw_6yL_tHxq6PjA123WbhTdFLZTDYgjJxUiZOysTJrmEsnBWN8N7kxsJhGYzKwH0H6ruqtvi2KAkLxqWknGW4NT1c5rvh_gG-PsCDAzw5wLMDPDzAowPsHuJ6aSAf8kKudQcCspBPJBBh6JzUIPsxbZRcg3Pi24t5-GlRzklgr-Ll6Vfhm5VTS54-l9xIk7VYm3VYl_XYNhOsz67ZgE3YjN2wIRsxl7l1dsvGDIPJJv9MGV0q4VPHqBQYjUBFPIP0NfOeU6zlCObUwUcfAp6GZk7n8RvKEh7_IWW0VSqZLlfUCXioEaUJHjzQEXyp-J6CEYFqyzQ21KlfNKwHdV7pE8Lz6lntovrpvNqo1S7xzugzdS4vzj40zj9dXn6o1xof3xh9sTNWzz42LhjlqZHT59jb-uMBgqeNm3_n7ef-7X-ZanXC):

```mermaid
flowchart TD
    A["Más usuarios<br/>100 → 1k → 10k"]
    B["Un servidor solo<br/>empieza a sufrir"]

    C["Escalar vertical<br/>más CPU / RAM / I/O<br/><br/>simple, pero limitado"]
    D["Escalar horizontal<br/>más servidores, microservicios<br/><br/>escala mejor"]

    E["Tráfico repartido entre nodos"]
    F["Load Balancer"]

    Frontend["App Frontend<br/>stateless"]

    G["App Backend Server A<br/>stateless"]
    H["App Backend Server B<br/>stateless"]
    I["App Backend Server C<br/>stateless"]

    Q["Message Queue<br/>RabbitMQ / SQS / Kafka"]
    W["Workers<br/>procesos asíncronos<br/>stateless"]

    J["Estado compartido<br/>fuera de los servidores"]

    K["Base de datos<br/>datos durables"]
    L["Redis / cache<br/>sesión"]
    M["Storage externo (Filesystem)<br/>archivos / media"]
    M2["Storage rápido de Objetos<br/>archivos / media"]

    N["Réplicas DB<br/>más lecturas"]
    O["Particiones<br/>sharding"]

    OBS["Observabilidad<br/>logs / métricas / trazas<br/>alertas / dashboards <br> Ej: Stack Grafana/Prometheus"]

    A --> B
    B --> C
    B --> D
    D --> E
    E --> F

    F --> Frontend

    Frontend --> G
    Frontend --> H
    Frontend --> I

    G --> J
    H --> J
    I --> J

    G --> Q
    H --> Q
    I --> Q

    Q --> W
    W --> J

    J --> K
    J --> L
    J --> M
    J --> M2

    K --> N
    N --> O

    F -.-> OBS
    Frontend -.-> OBS
    G -.-> OBS
    H -.-> OBS
    I -.-> OBS
    Q -.-> OBS
    W -.-> OBS
    K -.-> OBS
    L -.-> OBS
    M -.-> OBS
    M2 -.-> OBS

    classDef box fill:#1e1e1e,stroke:#dddddd,color:#ffffff,stroke-width:1px;
    class A,B,C,D,E,F,Frontend,G,H,I,Q,W,J,K,L,M,M2,N,O,OBS box;
```