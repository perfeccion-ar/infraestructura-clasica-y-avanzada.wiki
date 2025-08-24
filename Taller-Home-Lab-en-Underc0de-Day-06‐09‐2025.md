## Home Labs for Fun & Profit

O **"cómo aprender, divertirse, y tener mejores entrevistas técnicas a futuro"**

<img alt="image" src="https://github.com/user-attachments/assets/6fa90dee-6ef9-452f-bdc6-3045c24799c9" />

Durante el taller distinguiremos VMs, containers Docker, y especialmente, containers LXC

## Respecto de LXC (Linux Containers) y de LXD (Canonical, mas centrado en Ubuntu)

* Utilizan características del kernel de Linux (namespaces y cgroups) para virtualización a nivel de sistema operativo, compartiendo kernel, pero aislando procesos.
* Docker y LXC tienen raíces comunes; Docker utilizó LXC inicialmente, pero ha evolucionado un motor propio centrado en empaquetar aplicaciones más que entornos completos. A diferencia de las VMs, tanto los containers LXC y los containers Docker son sumamente livianos, y muy simples de usar  en comparación a Docker.
* En Proxmox, manejar LXC es como trabajar con una VM ligera: se puede acceder vía SSH, instalar apps, gestionar paquetes como en una máquina normal. Se puede hacer snapshots y backups fácilmente. Incluso se puede activar nesting, y tener containers Docker adentro de containers LXC.
* Hay muchas plantillas de contenedores LXC (Ubuntu, Debian, TurnKey, etc) que se pueden bajar fácilmente, y usar desde la opción “Create CT”.

TODO

- Mientras que Linux Containers proveen LXC, e Incus y Proxmox son sus hipervisores mas conocidos, Canonical con Ubuntu mantienen LXD, que andan muy bien y son muy fáciles de usar.
No vamos a alcanzar a que practiquen LXD. Si hay buen internet, se mostrará muestro andando nuestro server productivo en Hetzner01. Preparar la UI.
- Usar recomendaciones preliminares de seteo para Proxmox
- Obtener ip del mikrotik antes de salir al evento, persistirla en el netplan del Proxmox
- Tener preparados 30 containers con docker, con los paquetes bajados (--download), seteados con Console Mode=shell
- Tener preparados 30 cnames hacia  este server -  en perfeccion.ar?
- Tener preparadas dos VMs con imágenes clouds

Que los padawans vayan armando una lista de las personas, que asignen container, que los ayuden a conectarse con ssh, que distribuyan ftpzilla, que tengan una lista de cada ip. los containeres deberían tener un usuario pve para ser accedidos

Ver como tener, mediante duckdns.org, una ip hacia el lugar del evento

Ir temprano para que el mikrotik tome ip
Chequear si la wifi del mikrotik esta en modo isolado y no llegan al cable del proxmox
tenemos conexión cableada?

Los artículos de aquí que vayamos a usar, mirrorearlos en un web server