<div align="center">
<img src="https://github.com/user-attachments/assets/bb7f5660-1cfb-4d3f-8b4c-e8ac0aa63b42" width="70%">
</div>

Experiencia 2025.05.04

- Creados 3 CT: 1 Master y dos worker Swarm

## Problema encontrado

Si bien con el nesting es suficiente para tener Docker andando, Swarm tiene algún tipo de problema que hace que los services se queden sin red. Especialmente con Ubuntu.

## Comandos empleados: cuidar el orden

Swarm Master:

1. Se baja una imagen especial de Debian, desde https://community-scripts.github.io/ProxmoxVE/scripts?id=docker mediante este comando en la terminal del Proxmox

```shell
root@bunker4:~# bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/ct/docker.sh)"
```

2. En el asistente se escoge 

- Avanzado
- Se pone un nombre, ejemplo: MasterSwarm (sino queda "docker")
- Se escoge Container 0 (privilegiado),
- 2048 MB de RAM, 2 cores.
- Las opciones de red parecen confundirlo, dejarlas para cuando termine.
- FUSE: Si, activarlo, pero en el backup activar que el container se apague, de otra forma podría colgarse el dump
- Nesting, si
- GPU Passthrough: solo si hace falta
- Keyctl: si

Arrancará encendida: por mas que le ande todo, se apaga (pct stop) porque algunas cosas de entrada, no andan tras el reboot si no se ajustan

3. Se ajusta la red: DNS Servers 8.8.8.8, y VLAN. En el Mikrotik se fija la ip dinámica  y se backupea la conf (opción Files)

4. Se toma nota del ID y se edita `/etc/pve/lxc/110.conf` - que estas líneas estén así:

```shell
features: keyctl=1,nesting=1
unprivileged: 0
```

5. Se enciende el container, se entra a él

```shell
pct start 110
pct enter 110
```

Tiramos un `ping google.com` - si no anda, puede ser porque ha ignorado 8.8.8.8 en los DNS Servers, e insiste en tomar el DNS de la VLAN (TODO: arreglar eso). Corregir en /etc/resolv.conf

Si tras reiniciar, esa configuración no queda, persistirla. Utilizar resolvconf como se detalla en https://serverfault.com/a/1162618

Se prueba la red de docker: 

```shell
docker run --name my-nginx -p 8080:80 -d nginx

curl localhost:8080

curl (desde otros containers, como el npm y el bastión)
```

Se reinicia y se vuelve a probar.

6. Iniciamos un Swarm. Importante porque hasta entonces no estará disponible ingress_sbox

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

9. Controlar (debe aparecer el log!)

```shell
root@docker:~# docker service logs web
```

Además

```shell
root@docker:~# curl localhost:8080 | grep Welcome

<title>Welcome to nginx!</title>
<h1>Welcome to nginx!</h1>
```

10. El ip_forward no sobrevivirá a un reinicio, de modo que conviene convertirlo en servicio. [Siga estas instrucciones para dejarlo fijo](https://gist.github.com/Drallas/e03eb5a4f68bb526f920a423455bc0c9#make-it-permanent).

Además, [esta versión del script de arranque parece más sólida](https://gist.github.com/Drallas/e03eb5a4f68bb526f920a423455bc0c9?permalink_comment_id=4853698#gistcomment-4853698).

## Workers 

Sí se perdieron los tokens para los workers ( o más Managers), hacer

```shell
docker swarm join-token worker
docker swarm join-token manager
```

Agregue más workers mediante `docker swarm join` - ajuste la ip al final del comando

    docker swarm join --token ******************************************* 192.168.89.194:2377


¿Nodos operando?

```shell
root@Swarm-Master:~# docker node ls
ID                            HOSTNAME       STATUS    AVAILABILITY   MANAGER STATUS   ENGINE VERSION
kw4b9ichmb65x4ew8cix64uvl *   Swarm-Master   Ready     Active         Leader           26.1.3
d6q4xv333a6bwiam6uidyr3th     SwarmNode01    Ready     Active                          26.1.3
pvro1w4rpzjzcvaw6g38m5csd     SwarmNode02    Ready     Active                          26.1.3
```

<hr>

## Portainer

> Actualización: el script de deploy nos ofrece dejar instalado Portainer de entrada, tanto como master como worker: chequear que otro admin no lo haya dejado instalado.

Instalado mediante  https://docs.portainer.io/start/install-ce/server/swarm/linux

Listo en container Swarm Master

Pero accedido al 9000, no al 9443. O más bien, hecho Proxy Forward simple, sin https, porque Portainer se genera un certificado allí.

![image](https://github.com/user-attachments/assets/fcfbb44c-ddfc-442d-ac11-2b4168ceecfc)

Para desplegar como un simple CI/CD, a modo de simple ArgoCD (kubernetes)

![image](https://github.com/user-attachments/assets/44182d2f-f20b-42a1-be3f-3102988d744b)

## Aprendizaje de Docker Swarm

## Lazydocker

![image](https://github.com/user-attachments/assets/41fbaca0-6cb8-4ba9-b227-2f3a5114aff2)

Bajado desde https://github.com/jesseduffield/lazydocker/releases

## Conceptos clave sobre Swarm

- Los stacks agrupan servicios. Ejemplos
  - Departamento de Finanzas
  - Procesamientos OLAP
  - Stack de infraestructura

- Los servicios agrupan containers. Ejemplos
  - Servicio Front
  - Servicio Back
  - Servicios del stack de infraestructura: Jenkins, Gitlab-ce, Youtrack, etc.


TODO:

1. Teoría: https://www.youtube.com/watch?v=bvUZuANQdhI
2. Práctica

Tras haber conseguido andar los nginx de prueba, trabajaremos con docker-compose y Wordpress

El ejemplo del video no está disponible. Posibles sustitutos:

  - https://github.com/sskender/wordpress-docker, con MySQL
  - https://gitlab.com/pancutan/perfeccion.ar/-/blob/master/docker-compose.yml?ref_type=heads#L319-366, con MariaDB (cerrado, de sergio)

3. Revisar el CI/CD

Escenario: ¿cómo hace el programador para desplegar sin tener acceso al cluster?

- En su forma simple: con Portainer
- Luego: Jenkins, Gitlab-ci, etc
  