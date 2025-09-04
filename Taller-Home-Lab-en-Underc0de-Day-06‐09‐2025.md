## Home Labs for Fun & Profit

O **"cómo aprender, divertirse, y tener mejores entrevistas técnicas a futuro"**

[Presentación Underc0de Day 2025](https://docs.google.com/presentation/d/1IDes6lJjPM3luR2uTTcovRlWcoTa7gAYCbteM_9zSlg/edit?usp=sharing)

<p style="text-align: center"><img src="https://github.com/user-attachments/assets/4741514e-ba23-4fb8-9af5-2f6b704e8520"></p>

Durante el taller distinguiremos VMs, containers Docker, y especialmente, containers LXC

## Respecto de LXC (Linux Containers) y de LXD (Canonical, mas centrado en Ubuntu)

Puesto que los Home Labs no son de tener muchos recursos, ni de estar montados en grandes servidores, es necesario poder virtualizar y simular usando la menor potencia posible. Los containers Docker son una solución, pero parcial: cuesta dominarlos al principio, y están mas orientados a microservicios. 

Las VMs por su lado, usan bastante mas recursos.

Por tal razón conviene empezar con containers LXD o LXC. Veamos que tienen de particular:

* Utilizan características del kernel de Linux (namespaces y cgroups) para virtualización a nivel de sistema operativo, compartiendo kernel, pero aislando procesos.
* Docker y LXC tienen raíces comunes; Docker utilizó LXC inicialmente, pero ha evolucionado un motor propio centrado en empaquetar aplicaciones más que entornos completos. A diferencia de las VMs, tanto los containers LXC y los containers Docker son sumamente livianos, y muy simples de usar  en comparación a Docker.
* En Proxmox, manejar LXC es como trabajar con una VM ligera: se puede acceder vía SSH, instalar apps, gestionar paquetes como en una máquina normal. Se puede hacer snapshots y backups fácilmente. Incluso se puede activar nesting, y tener containers Docker adentro de containers LXC.
* Hay muchas plantillas de contenedores LXC (Ubuntu, Debian, TurnKey, etc) que se pueden bajar fácilmente, y usar desde la opción “Create CT”.

## LXD versus LXC

Son dos proyectos que han divergido hace un tiempo. Hay que prestar atención lo siguiente, sobre todo cuando se busca ayuda en el Google.

- LXD está mantenido por Canonical (Ubuntu). Está más orientado a la consola. El comando `lxd` sería el "Daemon" y `lxc` es el comando cliente.
- Linux Containers, en adelante "LXC", está mantenido por la comunidad. Incus y Proxmox son sus hipervisores mas conocidos.

Entonces, para distinguir, en este artículo llamaremos **lxd** al primero, y **lxc** al segundo. Si desea crear su ecosistema con LXD, siga nuestro artículo [aquí](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/LXD). Si quiere hacerlo con LXC y Proxmox, [esta fue nuestra experiencia](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/Escenario-on-Premise:-Modem-Movistar,-Proxmox,-Mikrotik).

Si los comparamos, la implementación de Canonical (LXD), maneja "todo en uno" tanto VMs como su propia implementación de LXC Containers. Por ejemplo, el comando `lxc` crea y controla tanto VMs como LXC Containers.

Proxmox por su lado, necesita manejar en forma separadas las VMs mediante QEMU y KVM. Para controlar LXC, Proxmox usa los comandos `lxc-"algo"` (ejemplo `lxc-start`. Tiene también un comando `pct` (un wrapper más simple, ejemplo pct start). Pero para VMs usa el comando `qm`, ejemplo `qm start`.

Durante el taller no vamos a alcanzar a que practiquen LXD. Si hay buen internet durante la Underc0de Day, se mostrará andando nuestro server LXD productivo en Hetzner01. Idealmente, veremos también un hipervisor LXD simple, instalado en un metal en Finlandia, https://37.27.49.225:8443/

Para las prácticas trabajaremos con un Proxmox que vamos a llevar al evento. Los talleristas trabajaran adentro de varios containers LXC. Tendrán su propio Linux donde instalar pequeños servicios. Si hay tiempo, trabajaremos también con VMs y con Docker.

En definitiva, para tener LXC, VMs y Docker, con poca plata:

* Si se maneja bien con Ubuntu, o solo se tiene Ubuntu en la VPS / Metal contratado, LXD es una excelente opción. Como dijimos, no usa muchas instrucciones. De hecho es tan simple que raramente [se activa su Hipervisor](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/Hypervisor-Web-para-LXD.-Creaci%C3%B3n-y-personalizaci%C3%B3n-de-VM-con-ventanas). LXD se encuentra MUY probado, y se actualiza sin problemas. Hay que destacar también que sus templates de VMs además, ya vienen listas como cloud-image. 

* Proxmox por su lado cuenta con un magnífico Hipervisor con la mayoría de las opciones ya listas. Pero no es una opción común cuando se contrata un provedor. Ejemplo: Contabo, Godaddy, Hostinguer no lo tienen. Hetzner si, permite instalarlo con ciertos cuidados en sus metales. Como contra, los cloud-image para las VMs, hay que prepararlas a mano (en LXD ya están listas). No obstante la mayoría de estas limitaciones de Proxmox se solucionan con un gigantesco soporte de la comunidad. Hay vídeos para casi todo, y muchas de nuestras clases están grabadas.

## TODO del taller

Los talleristas deberían poder setear sus propios Wordress. Idealmente, con dominio.

* [ ] Usar recomendaciones preliminares de seteo para Proxmox
* [ ] Obtener ip del mikrotik antes de salir al evento, persistirla en el netplan del Proxmox


* [ ] Tener preparados una template para lanzar unos 30 containers. La template debe tener
  - Clave del root: padawan, aunque probablemente no la usen. No hay tiempo para que aprendan a crear usuarios.
  - Paquetes necesarios para Streamlit PREBAJADOS (apt-get --download): stack lamp
  - MariaDB ya lista, usuarios
    - root, entra simplemente por estar autenticado local por socket, con el comando `mysql`
    - userwordpress, P@ssW0rd, base wordpress-base 
      Ejemplo para probar: `mysql -u userwordpress -p'P@ssW0rd' wordpress-base`

  - Con git, code-server, mc, vim
  - Con acceso a la consola pve del proxmox.

### Etapa de familiarización con sus containers LXC

- Entrar por la consola pve a la ip del Proxmox
- Ejecutar htop, mc, ip ad, etc, y que tomen nota de la ip
- Ahora que saben la ip de su container, entrar por ssh (Linux ssh o powershell)
- Levantar los proyectos de prueba

```shell
source my-virtualenv/bin/activate
cd streamlit-dataview
pip install -r requirements.txt
```


### Aprender a deployar

Ahora ustedes! - Clonar con git cualquier otro proyecto de https://streamlit.io/gallery - Ejemplos que funcionan bien con poco Internet:

- Simulador de Ondas Gravitacionales
  - Demo: https://gw-quickview.streamlit.app
  - Código: https://github.com/jkanner/streamlit-dataview

- Streamlit Dungeon
  - Demo: Demo: https://dungeon.streamlit.app
  - Código: https://github.com/TomJohnH/streamlit-dungeon

- PrettyMapp
  - Demo: https://prettymapp.streamlit.app
  - Código: https://github.com/chrieke/prettymapp
  
- Desplegar alguno de ellos con pip

## Aprender a programar bajo containers

- A programar! Para modificarlo, que levanten el code-server

, y que vuelvan a entrar pero por el Visual Code Editor
- Consigna: deben MODIFICAR cualquier parte del código si quieren tener el certificado de Underc0de

* Que aprendan a clonar proyectos desde https://streamlit.io/gallery
* Que aprendan a instalar dependencias con apt-get y con pip
* Por si no les sale, dejo un ejemplo andando en base a
  * Demo: https://gw-quickview.streamlit.app/?ref=streamlit-io-gallery-favorites
  * Fuente: https://github.com/jkanner/streamlit-dataview.git

### Etapa deploy clásico

Desplegamos un Wordpress: [documentación de apoyo](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/P%C3%A1gina-propia-en-Wordpress,-con-Apache2,-MySQL,-PHP-y-phpMyAdmin-(Stack-LAMP)).

### Etapa Docker

  * [ ] Buscar proyecto que incluya al menos PostgreSQL

## 

* [ ] Pensar en grok

## Durante el evento:

- Que los padawans vayan armando una lista de las personas, que asignen container
- Que carguen los datos para el certificado: dni, apellido, nombre
- Que les den un usuario pve a cada uno para que lo accedan desde un navegador. Setear como shell en Option así no se complican con las claves.
- Que los ayuden a conectarse con ssh

## Actividades asistidas en el taller

- Que se bajen el streamlit
- Que instalen Docker y GIT
- Que clonen el proyecto
- Que levanten un vscode-server?
- Que arreglen el proyecto.

Extras:

Ver como tener, mediante duckdns.org, una ip hacia el lugar del evento
Ir temprano para que el mikrotik tome ip
Tenemos conexión cableada. LLEVAR CABLE LARGO.

Los artículos de aquí que vayamos a usar, mirrorearlos en un web server

<img alt="image" src="https://github.com/user-attachments/assets/6fa90dee-6ef9-452f-bdc6-3045c24799c9" />