<div align="center">
<img src="https://github.com/user-attachments/assets/bb7f5660-1cfb-4d3f-8b4c-e8ac0aa63b42" width="50%">
</div>

Pasos:

1. Teoría: https://www.youtube.com/watch?v=bvUZuANQdhI
2. Práctica: docker-compose para ejemplo con Wordpress no disponible. Posibles sustitutos:

  - https://github.com/sskender/wordpress-docker, con MySQL
  - https://gitlab.com/pancutan/perfeccion.ar/-/blob/master/docker-compose.yml?ref_type=heads#L319-366, con MariaDB (cerrado, de sergio)

## Experiencia 2025.05.04

- Creada una template con Ubuntu 24.04 en server Proxmox Bunker4.perfeccion.ar
- Creados 3 CT: 1 Master y dos worker swarm
- Se trabaja con docker.io - de acuerdo  alguna IA, presentaría más funcionalidades que el docker-ce bajado desde docker.com

## Comandos empleados

Swarm Master:

```shell
root@Swarm-Master:~# apt install docker.io
root@Swarm-Master:~# docker swarm init
Swarm initialized: current node (kw4b9ichmb65x4ew8cix64uvl) is now a manager.

To add a worker to this swarm, run the following command:

    docker swarm join --token SWMTKN-1-3q5******************************************************** 192.168.89.194:2377

To add a manager to this swarm, run 'docker swarm join-token manager' and follow the instructions.
```


