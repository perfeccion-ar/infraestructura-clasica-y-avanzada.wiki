Propuesta de Proyecto de infraestructura 

Solución a cuando una aplicación necesita escalar a muchos miles de usuarios 

La clave se encuentra en que los servidores sean stateless: cualquier servidor debe poder atender cualquier request.

La sesión (cookies) y los datos compartidos se guardan en sistemas comunes: Filesystem u Object Storage. Los servidores deben poder buscar rápidamente las sesiones en Redis, y el resto de los datos en una base de datos.

Después aparecen otras piezas importantes: load balancers, cache, réplicas, queues y particiones.

[Gráfico mermaid](https://mermaid.live/edit#pako:eNqNlE1rGzEQhv_KoIuT4mNPvrl2UhZSMF1MoOxlIs2u1epjkWZpTMh_r7Qf9tpxaW_S6J1H74w-3oT0isRKbD5vvGN65coBsGZDsAteUozaNbAzyLUPFuRZtKMQvbt7cI12RGEJlVi3rdESWXsXYVqoRL_kgMYA8AEZfqPjCOyhHbYBzCPVSa7EfeaXx8hk757pZV9kwhN2Th5aVAMwxUEnM6FGSZDMJSxNsOy5HT1f4jZPPWzjrUWnwCRHsC8uNefCp7pzyo12jE5yOQV0EY05QqA6l-gBIyyypfWuWFzwty95h58kOY7cfgyP2lAckOUBAym4WBqzP6B85CZQj_pKHso29R_NKXcB2y8DdFJeE0pG-SsOXQnU6BTOmxcWm4_iIZrFs_Ws-E5mdhdOp7aPJ0ZWjPF5_VeKW82f1_gcNP8FeePQruD96f-X8qaNK9efZvqpL-dmrgMBGt241Mt0Uf0_4OfEkxOxFJaCRa3SA33LyZVIN8pSJVZpqKjGzqTnUrn3JMWOfXl0Uqw4dLQUXauQaauxCWinYIvuh_dpWqOJaU5Ksw_fhj-g_wre_wClcWLX):

```mermaid
flowchart TD
    A["Más usuarios<br/>100 → 1k → 10k"]
    B["Un servidor solo<br/>empieza a sufrir"]

    C["Escalar vertical<br/>más CPU / RAM / I/O<br/><br/>simple, pero limitado. Típico de frameworks monolíticos"]
    D["Escalar horizontal<br/>más servidores<br/><br/>escala mejor"]

    E["Necesitás repartir<br/>tráfico entre nodos"]
    F["Load Balancer"]

    Frontend["App Frontend<br/>stateless"]

    G["App Backend Server A<br/>stateless"]
    H["App Backend Server B<br/>stateless"]
    I["App Backend Server C<br/>stateless"]

    J["Estado compartido<br/>fuera de los servidores"]

    K["Base de datos<br/>datos durables"]
    L["Redis / cache<br/>sesión"]
    M["Storage externo<br/>archivos / media"]

    N["Réplicas DB<br/>más lecturas"]
    O["Particiones<br/>sharding"]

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

    J --> K
    J --> L
    J --> M

    K --> N
    N --> O

    classDef box fill:#1e1e1e,stroke:#dddddd,color:#ffffff,stroke-width:1px;
    class A,B,C,D,E,F,Frontend,G,H,I,J,K,L,M,N,O box;
```