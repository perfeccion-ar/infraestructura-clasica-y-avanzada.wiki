No siempre se cuenta con un equipo nuevo, capaz de correr todos los experimentos que aquí hacemos.

A veces podemos conectarnos simplemente al servidor, y programar adentro. No es hackear, pero se parece bastante.

<img width="80%" alt="image" src="https://github.com/user-attachments/assets/71884dd0-b81f-4cc8-adc1-5f69acb71424" />

Hay muchos trucos para ello:

- Usar una VPN: pero requiere de montar toda una infra, servicios y clientes para ello.
- La clásica: SSH y algo de manejo de redes, lo que usaría el Hombre Araña si fuera Administrador de Sistemas. Saber tunelearse a cualquier lado, a veces transitoriamente, para resolver un problema y salir. Requiere de:
  1. Saber usar ssh como cliente y como servidor
  2. Saber crear y publicar llaves ssh
  3. Distinguir llaves que ya no se usan (dsa, rsa, de las nuevas (ed25519)
  4. Hacerse competente con un multiplexador de ventanas [como Byobu](https://github.com/pancutan/byobu-cheatsheet/blob/main/Mi_Byobu_Cheatsheet_advanced.pdf)
  5. Saber usar bien un editor (Vim, Nano, LunarVim, Emacs, etc)
  
Una vez que sabemos todo eso, ya podemos trabajar directamente adentro de la VPS, o adentro del Container Proxmox o LXD asignado. 

No te pierdas los días que enseñamos a los padawans a los alumnos a *tunelearse* a sus containers, y a los servicios que tenemos (Kubernetes, Bases de datos, etc)
  - Ejemplo accediendo a una MySQL "escondida" adentro del metal en Finlandia](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/T%C3%BAneles,-aplicados-a-MySQL)
  - [Ejemplo al Bastión del Proxmox](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/Escenario-on-Premise:-Modem-Movistar,-Proxmox,-Mikrotik#el-basti%C3%B3n)
  - [Ejemplo hacia nuestro Kubernetes](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/Kubernetes)
  - [Ejemplo exponiendo (proxeando) puertos hacia containers LXD](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/LXD#crear-accesos-para-que-puedan-entrar-desde-afuera-del-host-a-un-container--vm)

Cuando ya sabemos tunelearnos hacia nuestro container, podemos tunelear IDEs como VScode, o Pycharm, instalados en la máquina local, hacia "adentro" de un server o Container, y programar como si estuviéramos sentados allá.

También podemos poner a servir, adentro del container o de la VPS, a VSCode "como un server", servido por http, al estilo de Cloud9. Ejemplo, [visto en este artículo](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/Escenario-on-Premise:-Modem-Movistar,-Proxmox,-Mikrotik#visual-studio-code)

¿Y qué sucede con aquellos chicos que tienen compus tan limitadas, que no pueden abrir videos y múltiples pestañas en sus navegadores?

En el caso de los videos, se soluciona simplemente con un celular. Pero si quieren acceder a un navegador más potente, pueden desplegar Linuxcontainers remotos, bajo Docker: ver aportes de Nahuel Palacio, ejemplos con https://docs.linuxserver.io/images/docker-firefox/
  - https://www.youtube.com/watch?v=MND1vjVuDOQ
  - https://www.youtube.com/watch?v=ZHIgO-OL4xg

O levantar remoto ¡un Window Manager completo!: https://docs.linuxserver.io/images/docker-webtop/#building-locally

Ver en nuestro repo un [proyecto listo para desplegar, de Ubuntu Mate remoto, con Visual Code Editor](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/tree/main/docker-webtop).

<img width="80%" alt="image" src="https://github.com/user-attachments/assets/deaa91e2-bdeb-4ab8-971a-f0d028382e73" />


Más ideas:

- Usar Apache Guacamole (a implementar)
- Usar un escritorio en una VM usando los hipervisores de 
  - Proxmox: solicitar acceso a Sergio o a Javier
  - O de [LXD](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/Hypervisor-Web-para-LXD.-Creaci%C3%B3n-y-personalizaci%C3%B3n-de-VM-con-ventanas#creaci%C3%B3n-y-administraci%C3%B3n-de-una-vm-bajo-el-hypervisor-de-lxd) - solicitar también habilitación a Sergio o a Javier.