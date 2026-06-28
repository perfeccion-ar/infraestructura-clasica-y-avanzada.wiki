Propuesta para aprender Arquitectura de Software

Caso de estudio: sistema que necesita escalar a muchos miles de usuarios 

Problema que resuelve: cuando un Monolito no puede seguir escalando (ej: no conseguimos servidores más potentes), y hay que desarmar en Microservicios.

[Gráfico mermaid](https://mermaid.live/edit#pako:eNqdWN1O3DgUfhUrvdnVBpjfzE9XlWbIgJCgA0yrSrvshZPYMy5JHNkJ7VD1tg-wb9DLXuzVPgJvsk-yx3biJAOU0oBmYp98n8__CXxyQh4RZ-rQmH8IN1jk6I1_lSK4Zn9eOWd3XyUqZIEF4_L3QBy86nY66L8vf6PutfnqXF85fxnAHABvUySJuGERF0jymGsMSTJGbjHCSBZUMKERBnMImIUMcYwFuiEiZ3CrMYk6-fD8LTpAl7Mz-Dw5WGqB_pAsyWLioowIjmKWsBxH3CpyOJ-tFl1gnmNJUAS_OOeyLe7tikHvsEgjsBS76HLZ1BHt7b0qSe_t9JpHtraNwG8YuOGC3fI0b5pYeYvI2jqin0cJec-bvloA1WsSEslyhRQkg3AxoSG5uPtKWcgRSXNBUMqjhsGnKjKnHEdoDrxpSJqsM630vAyhsaC5KLPB14tFqYlenM4rDlkEa4GzDVpEa6IMBiVwpAIOZuAshqiG7O7f1GqkriMBriBpBM_PsswuTXxznJOYSNlCzM5Pjt-px89P0DE88AFvITHmR0caE3IuIpbCmTFO4PQaC6yVpqfGqOows1mttEgfcs-wlQoTuF7VBAsF12ELGW8r-Ba25eomVIWgbiuY1m95eYYywTPGW5iliCzI3P8Ias7imKVrAysXT-EabtBGanMrlXf3rVq7gvpkWx9chTvMlXPMvSonk4jWT1opYJHoN7S4AWG5RblI9PM4hPBBFUu0Rf6bpWykaOV8tLevsrM67l6QZnKbKn8cQh9TiSfv_kkhVpASRpnk8chdqMBCvuE1QRcFKYwTiVEUNMqxIBiUVCe0gO-4uAZHAby800DwPOirrKp0KM29n9iNqNR2gpkXZu9CLypJc688754XfJxjUMfXXg15oruE8Su0S8kkpHrIcMuKSxIxZYP-hpqCet0YF0hoNzwlatO0SWg0Gau6y07q-6rR-HOz0HCDiQqBA7D6gcSvIGb1FKZMvgpULh9D1bhVzgWE9mgFuPIekY85EamZUL8cMQBtwTWJi14frX7Vu1iEG3bDle0JOKbtspJmGbxXhRu8J2Fe7Wnwqg-w48MVfJ6x9GT5fcZGFlQVWZenX3ZnW5ONCq1kdVk2q9SfP5hbOswPcVo_fUcItt5vjzCwqriYaRdxNVmDBwewyTgcXRI9GnTi3X0z98if18MxBqdCQNvIFVQ39Pk1oM5Vaoc6P02ylqJH3erPS_vrw5uWPiq27nxE3twxvqo0KU9fzlc6TVT3wQGLGbQ6rXLM1zob7r7lQqMPEHS3W2wMwjG8E2FTfHITcCCVCCSvVjkOr9GxwBRDe9uic8ETkm9I0cx8NY1Nz4TjH2qldlt3zp091UcaW2YzjLGUPqGIQUfliIJfpi_oiIyDgSth55pMX4yxR3vYDeH1T0xfdKn6KYV7H1iUb6bd_WH28eUOI1HaGsIoIJgSS9gPhnT8fELT6S3nBGLUt5wDOqKD4bM5w3L4VJZ70QiPLOkEexhonkuqp0rJCEqGdGwZR8EQY-_ZjJGKXaniIISroeKA9p-vojQFXvuyR2tfDvsenYTP5uR1NeTbynx9WWZPXz_CvMO9FrzIFnVGEUI9SusUDYJR9H0v3NdXc9oCsrwjgmvv0pBOxj_DO2vkAPUIbSgbjCY4-ilSv5EGlHaJZzkjD3e84Kcc0MoEsL_XUHWCMYm8p2kNMfBcr_JtrEYExUWco4qnq68nI41m7tw9dM0fX-ar5_ruwoXXfN2gmhbY13zXvMyqftOSV4PXtWPPbUzVspu0EPZV1PaFlvjCLd_RTIW3ZHoEu-VQcqvx49pB49pR7NZzV9f1Dk09eNxq6FTV2noSmni74nZcqYvFlk0LanO-VQGtR0z61pncEuo0tAnZpq5eHFrJ9dJxnbVgkTPNRUFcJyHwR4JaOp8U-MqBSZeQK2cKt2XqXDlX6WeAZTj9g_OkQgLpeuNMKY4lrIoMHEh8huGtpX4EUoKIQ16kuTPtdntDTeJMPzkfnanX2e9N-oNO3xtP-v2B13WdrTPdm_T2x8PhZNztdfuD0WQ4-uw6t_rYzv6k58GDHa_vdfvjSXfkOrjI-QqcUp0IoYeQnpl_vOj_v3z-H1IYusQ):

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

