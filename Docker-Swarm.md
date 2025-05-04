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

Swarm Nodos

```shell
root@SwarmNode01:~# docker swarm join --token SWMTKN-1-3q5cn363j9wgbah9vujo85e5q2u909bsyluhxrzgps6pht09si-73dcqcvk5ajdkq0zfezlnjvx5 192.168.89.194:2377
This node joined a swarm as a worker.
```

¿Nodos operando?

```shell
root@Swarm-Master:~# docker node ls
ID                            HOSTNAME       STATUS    AVAILABILITY   MANAGER STATUS   ENGINE VERSION
kw4b9ichmb65x4ew8cix64uvl *   Swarm-Master   Ready     Active         Leader           26.1.3
d6q4xv333a6bwiam6uidyr3th     SwarmNode01    Ready     Active                          26.1.3
pvro1w4rpzjzcvaw6g38m5csd     SwarmNode02    Ready     Active                          26.1.3
```

Conceptos clave:

- Los stacks agrupan servicios.
- Los servicios agrupan containers.

## Servicios

Si queremos usar servicios sin pasar por el stack, en forma rápida, imperativa, se puede por ejemplo haciendo:

```shell
root@Swarm-Master:~# docker service create --name web --replicas 5 nginx
slavkiox7bkgska9p2ism19hr
overall progress: 0 out of 5 tasks 
overall progress: 1 out of 5 tasks 
overall progress: 5 out of 5 tasks 
1/5: running   [==================================================>] 
2/5: running   [==================================================>] 
3/5: running   [==================================================>] 
4/5: running   [==================================================>] 
5/5: running   [==================================================>] 
verify: Service slavkiox7bkgska9p2ism19hr converged

root@Swarm-Master:~# docker service logs web                                                                                                                          
web.2.x6fvph1bsysy@Swarm-Master    | /docker-entrypoint.sh: /docker-entrypoint.d/ is not empty, will attempt to perform configuration                                 
web.2.x6fvph1bsysy@Swarm-Master    | /docker-entrypoint.sh: Looking for shell scripts in /docker-entrypoint.d/

[etc]
```

Si quiero borrarlo y hacerlo de nuevo, pero con un puerto 8080 como punto de entrada:

```shell
docker service rm web
docker service create --name web --replicas 5 --publish 8080:80 --replicas 5 ngnix
```

root@Swarm-Master:~# docker service ls
ID             NAME      MODE         REPLICAS   IMAGE          PORTS
9r5y4xogs10t   web       replicated   1/1        nginx:latest   *:8080->80/tcp