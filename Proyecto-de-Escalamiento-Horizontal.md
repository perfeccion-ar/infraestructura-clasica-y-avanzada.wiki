Propuesta de Proyecto de infraestructura 

Solución a cuando una aplicación necesita escalar a muchos miles de usuarios 

La clave se encuentra en que los servidores sean stateless: cualquier servidor debe poder atender cualquier request.

La sesión (cookies) y los datos compartidos se guardan en sistemas comunes: Filesystem u Object Storage. Los servidores deben poder buscar rápidamente las sesiones en Redis, y el resto de los datos en una base de datos.

Después aparecen otras piezas importantes: load balancers, cache, réplicas, queues y particiones.

C4Context
  title Processing Platform context
  Person(Engineer, "Applications Engineer", "An engineer that wants to process a product")
  System(WebUI, "Launchpad", "Web interface for the processing platform")
  System(CLI, "Command line UI")
  System(ProcessingPlatform, "Processing Platform", "What I usally refer to as 'the API'")
  SystemDb(Projects, "Projects Files", "Shared Projects File System")
  SystemDb(Postgres, "Geo Spatial Projects' DB", "Postgres")
  SystemDb(Stacks, "Coregistered Images")
  SystemDb(Images, "Images")

  Rel(Engineer, WebUI, "Uses")
  Rel(WebUI, Projects, "Uses")
  Rel(ProcessingPlatform, Postgres, "Writes")
  Rel(WebUI, ProcessingPlatform, "Uses")
  Rel(CLI, ProcessingPlatform, "Uses")
  Rel(ProcessingPlatform, Projects, "Uses*")
  Rel(Images, Stacks, "Are aligned into")
  Rel(ProcessingPlatform, Stacks, "Uses")

flowchart TD
    A["Más usuarios<br/>100 → 1k → 10k"]
    B["Un servidor solo<br/>empieza a sufrir"]

    C["Escalar vertical<br/>más CPU / RAM / I/O<br/><br/>simple, pero limitado"]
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