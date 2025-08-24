## Home Labs for Fun & Profit

O **"cómo aprender, divertirse, y tener mejores entrevistas técnicas a futuro"**

<img alt="image" src="https://github.com/user-attachments/assets/6fa90dee-6ef9-452f-bdc6-3045c24799c9" />

Durante el taller distinguiremos VMs, containers Docker, y especialmente, containers LXC

## Respecto de LXC (Linux Containers) y de LXD (Canonical, mas centrado en Ubuntu)

* Utilizan características del kernel de Linux (namespaces y cgroups) para virtualización a nivel de sistema operativo, compartiendo kernel, pero aislando procesos.
* Docker y LXC tienen raíces comunes; Docker utilizó LXC inicialmente, pero ha evolucionado un motor propio centrado en empaquetar aplicaciones más que entornos completos. A diferencia de las VMs, tanto los containers LXC y los containers Docker son sumamente livianos, y muy simples de usar  en comparación a Docker.
* En Proxmox, manejar LXC es como trabajar con una VM ligera: se puede acceder vía SSH, instalar apps, gestionar paquetes como en una máquina normal. Se puede hacer snapshots y backups fácilmente. Incluso se puede activar nesting, y tener containers Docker adentro de containers LXC.
* Hay muchas plantillas de contenedores LXC (Ubuntu, Debian, TurnKey, etc) que se pueden bajar fácilmente, y usar desde la opción “Create CT”.

## LXD versus LXC

- Mientras que Linux Containers proveen LXC, e Incus y Proxmox son sus hipervisores mas conocidos, Canonical con Ubuntu mantienen LXD, que andan muy bien y son muy fáciles de usar.

Además, LXD maneja "todo en uno" VMs y LXC Containers, mientras que Proxmox necesita manejar en forma separadas las VMs mediante QEMU y KVM
No vamos a alcanzar a que practiquen LXD. Si hay buen internet, se mostrará muestro andando nuestro server productivo en Hetzner01. Se mostrará brevemente el hypervisor simple instalado en https://37.27.49.225:8443/

En definitiva, para tener LXC, VMs y Docker

* Si se maneja bien con Ubuntu, o solo se tiene Ubuntu en la VPS / Metal contratado, LXD es una excelente opción para tener. No son muchas instrucciones (VMs y LXC se usan con los mismos comandos). De hecho es tan simple que raramente [se activa su Hipervisor](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/Hypervisor-Web-para-LXD.-Creaci%C3%B3n-y-personalizaci%C3%B3n-de-VM-con-ventanas). Se encuentra MUY probado, y se actualiza sin problemas. [Aquí tiene varios ejemplos para empezar](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/LXD). Hay que destacar que sus templates de VMs además, ya vienen listas como cloud-image.
* Proxmox por su lado cuenta con un Hipervisor con la mayoría de las opciones ya listas. Pero usted debe tener poder de elección sobre que cosas instalar en su Datacenter. Si usted no se está autohosteando (o "houseando") quizás no tenga la posibilidad de desplegar "fácilmente Proxmox". Los cloud-image, por cierto, hay que prepararlos a mano. Para controlar LXC y VMs se usan distintos comandos, lo cual a veces confunde un poco. No obstante la mayoría de estas limitaciones se solucionan con un gigantesco soporte de la comunidad. Hay videos para casi todo.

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