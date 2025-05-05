<div align="center">
<img src="https://github.com/user-attachments/assets/bb7f5660-1cfb-4d3f-8b4c-e8ac0aa63b42" width="70%">
</div>

Pasos:

1. Teoría: https://www.youtube.com/watch?v=bvUZuANQdhI
2. Práctica: docker-compose para ejemplo con Wordpress no disponible. Posibles sustitutos:

  - https://github.com/sskender/wordpress-docker, con MySQL
  - https://gitlab.com/pancutan/perfeccion.ar/-/blob/master/docker-compose.yml?ref_type=heads#L319-366, con MariaDB (cerrado, de sergio)

## Experiencia 2025.05.04

- Creados 3 CT: 1 Master y dos worker swarm

## Problema encontrado

Si bien con el nesting es suficiente para tener docker andando, Swarm tiene algún tipo de problema que hace que los services se queden sin red. Especialmente con Ubuntu.

De modo que se sigue un camino parecido al planteado aquí, con un Debian - https://gist.github.com/Drallas/e03eb5a4f68bb526f920a423455bc0c9

## Comandos empleados: cuidar el orden

Swarm Master:

1. Se baja una imagen especial de Debian, desde https://community-scripts.github.io/ProxmoxVE/scripts?id=docker mediante este comando en la terminal del Proxmox

```shell
root@bunker4:~# bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/ct/docker.sh)"
```

En el asistente se escoge 

- Avanzado
- Se pone un nombre
- Se escoge Container 0 (privilegiado),
- 2048 MB de RAM, 2 cores.

Las opciones de red parecen confundirlo, dejarlas para cuando termine.

Arrancará encendida: se apaga

Se ajusta la red: DNS Servers 8.8.8.8, y VLAN.

Se toma nota del ID y se edita `/etc/pve/lxc/110.conf` - que estas líneas estén así:

```shell
features: keyctl=1,nesting=1
unprivileged: 0
```

> Ideas para hardenear no el LXC Container, sino el Docker, aquí: https://gist.github.com/Drallas/e03eb5a4f68bb526f920a423455bc0c9#set-userns-remap

4. Se enciende el container, se entra a él

    pct start 110
    pct enter 110

Tiramos un `ping google.com` - si no anda, puede ser porque ha ignorado 8.8.8.8 en los DNS Servers, e insiste en tomar el DNS de la VLAN (TODO: arreglar eso). Corregir en /etc/resolv.conf

Si tras reiniciar, esa configuración no queda persistirla, utilizar resolvconf como se detalla en https://serverfault.com/a/1162618


6. Iniciamos Swarm. Importante porque hasta entonces no estará disponible ingress_sbox

```shell
root@Swarm-Master:~# docker swarm init
Swarm initialized: current node (kw4b9ichmb65x4ew8cix64uvl) is now a manager.
```

7. Activamos el forward

    nsenter --net=/run/docker/netns/ingress_sbox sysctl -w net.ipv4.ip_forward=1

> Si se demora el swarm en arrancar, se espera unos segundos mas antes de lanzar ese comando

8. Armamos un service de prueba

```shell
root@SwarmMaster:~# docker service create --name web --replicas 3 --publish 8080:80 nginx
msd81cq3zsqn4o30twneepkll
overall progress: 3 out of 3 tasks 
1/3: running   [==================================================>] 
2/3: running   [==================================================>] 
3/3: running   [==================================================>] 
verify: Service msd81cq3zsqn4o30twneepkll converged
```

Controlar (debe aparecer el log!)

```shell
root@docker:~# docker service logs web
```

Además

```shell
root@docker:~# curl localhost:8080 | grep Welcome

<title>Welcome to nginx!</title>
<h1>Welcome to nginx!</h1>
```

El ip_forward no sobrevivirá a un reinicio, de modo que conviene convertirlo en servicio. [Seguir estas instrucciones para dejarlo fijo](https://gist.github.com/Drallas/e03eb5a4f68bb526f920a423455bc0c9#make-it-permanent).

## Workers 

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
docker service create --name web --replicas 5 --publish 8080:80 nginx
```

root@Swarm-Master:~# docker service ls
ID             NAME      MODE         REPLICAS   IMAGE          PORTS
9r5y4xogs10t   web       replicated   1/1        nginx:latest   *:8080->80/tcp