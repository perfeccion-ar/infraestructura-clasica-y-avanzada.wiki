> Explicación de este artículo, en vídeo, en

- https://www.youtube.com/watch?v=R7wTeHts8Qg
- https://www.youtube.com/watch?v=G4JCWvqwCP4

Artículo orientado al despliegue y uso de Microk8s bajo nuestro Proxmox. 

> Relacionado: 
> - [ArgoCD](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/Argocd)
> - Experiencias y despliegue de Kubernetes **en otros ambientes**
> - En Raspberry, PC o VPS, con Microk8s: https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/Microk8s
> - En Gcloud, con GKE, siga el video y aplique los códigos disponibles en https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/tree/main/gcloud/nginx-ingress-gke-example-bundle

<div align="center">
<img src="https://github.com/user-attachments/assets/af53dbeb-6703-43d5-8730-6b2dea11fb7e" width="70%">
</div>

## Kubernetes bajo Proxmox: Bitácora de pasos realizados

Observe la siguiente captura de pantalla

<img width="649" height="543" alt="image" src="https://github.com/user-attachments/assets/2de19b27-4f92-4684-b840-16ea30a5d0fe" />

Aquí puede la dirección http del PVE de nuestro Proxmox. Es decir, puede ver al "Hypervisor" propiamente dicho.

Solicite acceso, si no lo tiene, a una versión limitada de este Dashboard, para poder acceder a su container.

Además,

- En (1) puede ver al master Kubernetes que hemos armado con microk8s. Como nota de color, es una VM liviana: así como Amazon tiene sus "AMI", nosotros, en lugar de utilizar una iso clásica, [usamos una imagen cloud mucho más liviana, generada por Lautaro Celedon](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/Escenario-on-Premise:-Modem-Movistar,-Proxmox,-Mikrotik#im%C3%A1genes-cloud-para-vm)
- En (2) puede ver algunos containers de alumnos
- En (3) puede ver al Bastión

Lo ideal es que el alumno **no tenga acceso SSH ni consola PVE al masterk8s**. Es decir, se busca que tenga la misma limitación que si contrata un AKS, un EKS o un GKS: Kubernetes contratados en el Cloud, donde técnicamente, no es necesario, ni deben llegar ni al Master más que con la utilidad kubectl, ni a los nodos Workers. Nodos en los que, por otro lado, no hay mucho para hacer cuando se acceden: los crea y los destruye el Cloud.

Entendiendo esto, el alumno accederá con kubectl a la API de nuestro Master Microk8s, de dos formas

1. Desde su container, emulando en cierta forma a los [Cloud Shell de los Clouds](https://cloud.google.com/shell/docs/launching-cloud-shell?hl=es-419).

2. Desde su casa, mediante el túnel. También mediante kubectl, o mediante alguna herramienta gráfica como KubeLens

<img alt="image" src="https://github.com/user-attachments/assets/aba516c0-5081-4b03-9501-10da1565b5ce" />

## Acceso al Microk8s desde el container

Si aún no lo tiene, solicite la creación de su container en el grupo de Whatsapp (ver condiciones de ingreso [aquí](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki#condiciones-de-ingreso).

Por si usted quisiera repetir nuestros pasos (en su propio Debian Proxmox), de nuestro lado realizaremos lo siguiente:

Creamos un CT (Container)

<img alt="image" src="https://github.com/user-attachments/assets/7fab688c-7d18-4fa5-8883-f8f5c562ed51" />

<img width="712" height="280" alt="image" src="https://github.com/user-attachments/assets/a4b49109-2bfe-4c6e-b8f2-ef9e956b32ac" />

Usaremos Ubuntu 24, más que todo porque es un standard bastante conocido

<img width="725" height="543" alt="image" src="https://github.com/user-attachments/assets/b69be221-fe0e-4e47-ad9a-cee74c2cac75" />

<img width="559" height="161" alt="image" src="https://github.com/user-attachments/assets/7dd59503-8b22-4ec2-8fd7-98a9ff7615e2" />

Para este ejemplo, asignamos valores mínimos. Cuota de RAM limitada a 512 MB, porque apenas necesitamos que corra kubectl y alguna que otra herramienta de troubleshooting. No instalaremos frameworks ni servidores web como hacen habitualmente nuestros muchachos.

<img width="559" height="161" alt="image" src="https://github.com/user-attachments/assets/4241495e-c984-4bbf-812d-1d21542fc340" />

<img width="711" height="367" alt="image" src="https://github.com/user-attachments/assets/8dcf7222-a106-41cb-8727-c6a645156f4f" />

<img width="711" height="367" alt="image" src="https://github.com/user-attachments/assets/89ffb333-bf17-43b3-afbe-d132141b5b33" />

El administrador creará además, adentro del container, un usuario para el alumno, siguiendo el ejemplo, **sergio** con nivel de sudo, mediante los viejos comandos de Debian / Ubuntu `sudo adduser sergio` y `sudo adduser sergio sudo`

## Acceder al container creado

No proporcionamos -salvo excepciones- accesos desde el modem de la escuela, directos a los containers de los alumnos. En su lugar, utilizamos dos trucos muy empleados en las empresas

- Un container nginx-proxy-manager para hostear dominios (virtualhost) y reenviar mediante ProxyForward el tráfico http a los containers de los alumnos. Vea el artículo [aquí](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/Nginx-Proxy-Manager-GUI-con-servicios-bajo-Docker).

Así, un alumno puede tener sus dominios alumno.com.ar, alumno.duckdns.org, etc, hosteado en su container. Sirve para asombrar mamás y líderes técnicos durante entrevistas, por igual.

- Un bastión donde el alumno se loguea. No tiene casi ningún derecho ahí adentro. Solo lo usa para saltar o puentearse hacia su container.
- En su container, el alumno lo administra, lo protege, se auto hostea, se hace puentes, etc. Es decir, **hace lo que quiera**, incluso escaneos de seguridad. El límete es no molestar a los demás estudiantes. Más detalles sobre como lo implementamos, [aquí](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/Escenario-on-Premise:-Modem-Movistar,-Proxmox,-Mikrotik#el-basti%C3%B3n).

Focalicémonos en el bastión. Para manejar esta técnica, se enseña en dos pasos

1. El alumno se loguea con SSH, desde su casa al Bastión. Allí no puede hacer casi nada (no tiene sudo ni root). Está bien, por eso es un bastión. Es como una zona DMZ (está en su propia y limitada VLAN), o más bien un puesto de aduanas. 

<img width="412" height="245" alt="image" src="https://github.com/user-attachments/assets/2b8e7b7d-df44-4186-a823-316b16209590" />

Desde allí, salta nuevamente por SSH a su container, **donde tiene sudo**, sus herramientas, sus bases de datos, frameworks, etc. También puede instalar kubectl, como dijimos, el propósito de este artículo, para llegar al Master Microk8s Kubernetes. Más abajo detallo como instalar kubectl.

2. El alumno usa el Bastión como puente para llegar a su container. Muy útil para conectarse desde herramientas gráficas, como MySQL Workbench, PgAdmin4, Kubelens, etc.

Por el lado de los sysadmin...

a. Alguno de los administradores (Sergio, Javier, Lautaro) o alguno de los Padawans avanzados (Gero Concina) crea un usuario limitado, bajo el grupo padawans en el Bastión. El alumno puede accederlo desde su casa así

    ssh -p 10224 sergio@bunker4.perfeccion.ar

<img width="478" height="128" alt="image" src="https://github.com/user-attachments/assets/2610e30f-3020-4096-bc4c-0fd9ac45fce6" />

> Puede usar una consola con cualquier Linux, o Powershell. Si su computadora es demasiado limitada, consultenos en el grupo de Whatsapp (solicitar acceso a sergio@eim.esc.edu.ar). [Tenemos bastante práctica con Linux super livianos, trabajo en el servidor en lugar desde las estaciones de casa, WSL, y toda clase de distros](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/Escritorios-livianos).

b. Ahora el alumno puede "saltar" desde el Bastión, a su container

    ssh sergio@IP_DEL_CONTAINER

<img width="595" height="233" alt="image" src="https://github.com/user-attachments/assets/4e489f10-7db8-45f4-8fa6-5bcfd3e6ec2d" />

¡Preste atención a los prompts! No es lo mismo:

- Su casa: Algo así como `C:\Users\juan>` (Powershell)
- El bastión: `[sergio@archlinux-bastion ~]$` (Sergio sin privilegios en el Bastión)
- El container: `sergio@sergio01:~$` (Sergio con plenos poderes en su container)

c. Ahora el alumno debe proveerse el cliente Kubernetes **kubectl**. En el container de ejemplo, con Ubuntu, debido a que no tiene squashfs, no tiene posibilidad de usar el cómodo **snapd** para lanzar el clásico `snap install kubectl`. Tampoco hay paquetes Flatpack con kubectl.

Sin embargo, en el sitio oficial tenemos varios métodos muy fáciles de seguir, para varias distribuciones basadas en Debian, Redhat, SuSE, etc.

Seguiremos las instrucciones en esa web. Las ejecutaremos, adentro del container (no en el Bastión, ¡preste atención!). Atención a las versiones. Entre a esa dirección y chequee si han cambiado.

Resúmen, que no reemplaza la lectura de https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/#install-using-native-package-management

## Kubectl en containers debian / ubuntu

```shell
sudo apt-get update

sudo apt-get install -y apt-transport-https ca-certificates curl gnupg

sudo mkdir -p -m 755 /etc/apt/keyrings
```

Buscamos cual es la última release de Kubernetes. En realidad solo nos interesa el cliente kubectl, pero es lo mismo

Al 25/102026, es la 1.37 - proseguimos:

```shell

curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.37/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring

sudo chmod 644 /etc/apt/keyrings/kubernetes-apt-keyring.gpg

echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.33/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list

sudo chmod 644 /etc/apt/sources.list.d/kubernetes.list
```

Ahora sí, instale **kubectl**

    sudo apt-get install -y kubectl

Cada tanto vuelva a ese artículo, actualice el número de versión, y lance

```shell
sudo apt-get update
sudo apt-get install -y kubectl
```

## Conexión al cluster

### El archivo de contexto

Para conectarnos, necesitamos un *archivo de contextos* con el contexto del cluster del aula.

 El administrador ha entrado al microk8s, y ha disparado esta orden

    cap@master-mk8s:~$ microk8s config > config

La consecuencia ha sido que el cluster ha generado un archivo `config` (sin extensión). Contiene todo lo necesario para conectarse, y tradicionalmente si situa en la carpeta ~/.kube/

> Los Kubernetes contratados en los clouds (EKS, AKS, GKS, etc) también nos proveen un archivo `config` - de otra manera, no tenemos forma de conectarnos.

Observe el contenido:

<img width="414" height="538" alt="image" src="https://github.com/user-attachments/assets/dbd2e3ee-11eb-4640-8d68-135576a19766" />

- (1) Un nombre de contexto, por si el archivo `~/.kube/config` tiene varios contextos adentro, ej: Desarrollo, Producción, Staging
- (2) El contexto por defecto hacia donde estamos lanzando comandos: **mucho cuidado con borrar cosas en el contexto equivocado!!**
- (3) El servidor Master donde escucha la API Kubernetes. Modificaremos este valor más adelante.
- (4) El usuario con permisos RBAC para conectarse al cluster - seremos generosos y le daremos por ahora, permisos de admin al alumno sobre todo el cluster. Si a alguien le borran sus containers, no hay problema: de seguro ha sido cuidadoso y tiene sus manifiestos y el backup de sus volúmenes a salvo.

### El alumno conectándose al cluster

Examinemos esta secuencia de pasos para conectarnos en su forma más primitiva al Microk8s: entramos al Bastión, y de ahí saltamos al container.

<img width="845" height="616" alt="image" src="https://github.com/user-attachments/assets/fcd463e9-bebf-4e05-ba11-689765cf20b0" />

El alumno recibe en forma privada el archivo `config` por parte de alguno de los administradores, y lo instala en su home, carpeta `~/.kube/` - es decir, lo pone en `~/.kube/config`

Comprueba luego la conexión al cluster ejecutando cualquier comando. Ejemplo:

<img width="592" height="139" alt="image" src="https://github.com/user-attachments/assets/93faec34-e6be-46ac-b5ab-2c1360e14dcd" />

### Múltiples contextos: cuidados a tener cuenta

#### Truco 1: varios config file

Es normal que los Devops y SRE se conecten a multiples contextos todo el tiempo. Diariamente re deployan, escalan, destruyen y levantan pods y namespaces. Diariamente aplican configuraciones nuevas. ¿Cómo hacen para no confundirse, y lanzar un comando peligroso en el contexto equivocado?

Hay varios trucos en Internet para ello. Puesto que se pueden tener muchos archivos de contexto, un truco simple es hacer mención explícita al contexto, asi

    kubectl --kubeconfig .kube/config get nodes

Por defecto, kubectl busca el contexto en `.kube/config` - pero podemos indicar otro archivo. Así, podemos tener varios archivos, ejemplo: `config.aula`, `config.aws`, `config.production`, etc

#### Truco 2: Varios contextos en un solo archivo `config`

Otro truco muy usado, es tener varios contextos en el mismo archivo `~/.kube/config`. Lo siguientes comandos nos permiten cambiar entre ellos

- `kubectl config current-context`
- `kubectl config get-contexts`
- `kubectl config use-context`
- `kubectl --context=microk8s get nodes` (lanzar una orden haciendo referencia explícita al contexto)

<img width="857" height="881" alt="image" src="https://github.com/user-attachments/assets/c73147c8-3cbb-474c-aebd-30929b6d4cfc" />

Nuestro buen amigo, Pablo Fredrikson, en su video [Entendiendo KUBECONFIG y CONTEXTOS](https://youtu.be/zQ_6FNtUlnM?list=PLqRCtm0kbeHA5M_E_Anwu-vh4NWlgrOY_&t=154) tiene varios trucos para gestionar aún más agilmente los contextos,

<img alt="image" src="https://github.com/user-attachments/assets/5532cd98-df2c-4c59-9049-c71d9458a52f" />

## Túneles

En lugar de conectarnos al Bastión, y luego a nuestro container para poder lanzar comandos kubectl, podemos lanzar comandos desde nuestro propio sistema operativo. Y además podemos usar KubeLens como wrapper de kubectl.

Antes de conectarse con kubectl, conviene crear un primer túnel SSH.

### Túnel SSH por consola

Comenzamos instalando primero crear dos llaves, dos relaciones de confianza.

a. Entre nuestra máquina y el Bastión
b. Entre el Bastión y el Container

En la siguiente captura de pantalla podemos ver el proceso:

<img width="826" height="1314" alt="image" src="https://github.com/user-attachments/assets/404d27c9-cbe2-4c4d-a12b-d9592eea112d" />

1. Compruebo credenciales: me conecto, como ya habíamos hecho, al Bastión

```shell
ssh -p 10224 sergio@bunker4.perfeccion.ar
```

2. Salgo. Genero llaves si no las tengo, con `ssh-keygen -t ed25519` - las publico en el bastión, con:

```shell
ssh-copy-id -p 10224 sergio@bunker4.perfeccion.ar
```

3. Me conecto nuevamente al Bastión. Ahora no me pedirá contraseña

```shell
ssh -p 10224 sergio@bunker4.perfeccion.ar
```

4. Repito los pasos entre el Bastión y el Container: genero llaves en mi usuario del Bastión, si no las tuviera, con `ssh-keygen -t ed25519`
5. Copio las llaves en el Container destino
6. Me conecto, ya sin necesidad de contraseña, al Container

Ya tengo todo listo. Antes de tunelear al kubectl, probemos conectarnos por ssh

```shell
ssh -v sergio@bunker4.perfeccion.ar -nN -p 10224 -L127.0.0.1:50000:10.10.153.2:22 sleep 3600
```

Este comando abrirá localmente un túnel entre un puerto local 50000 y el 22 (ssh) del container. Se quedará esperando 3600 segundos. Podemos cortarlo en cualquier momento con Ctrl + C

Si ahora hacemos `ssh -p 50000 sergio@localhost` llegamos directo al Container. Pero el Container también nos pedirá contraseña: no hay relación transitiva aquí. Si B confía en A, y C confía en B, no implica que C confíe en A.

De modo que enviamos nuestras llaves locales también al container, con `sh-copy-id -p 50000 sergio@localhost`

<img width="782" height="743" alt="image" src="https://github.com/user-attachments/assets/d098daff-e107-433e-a141-22bdd37391fa" />

### Túnel para el kubectl por consola

Creamos un nuevo túnel

```shell
ssh -v sergio@bunker4.perfeccion.ar -nN -p 10224 -L127.0.0.1:50001:10.10.152.2:16443 sleep 3600
```

Como se puede ver, ha cambiado el destino final:

- Ya no es el container 10.10.153.2 escuchando en el puerto 22
- Sino que es el Master Microk8s 10.10.153.3 escuchando, como salía en el certificado ~/.kube/config, en el 16443
- También cambiamos el puerto local: para no usar el 50000 que puede estar usado por el otro túnel, usamos 50001.

Si hemos instalado `kubectl` en nuestra compu local, ya podríamos conectarnos al cluster. Pero hay que hacer dos pequeños hacks:

- Nos traemos el archivo `~/.kube/config` que tenemos funcionando en nuestro container. Vamos a esta línea:

    `server: https://10.10.152.2:16443`

No, no la cambiamos, como creeríamos, por server: `https://localhost:50001` - resulta que los certificados que emite el master Microk8s no están firmados para ser usados desde localhost. El error sería

    Unable to connect to the server: tls: failed to verify certificate: x509: certificate is valid for kubernetes, kubernetes.default, kubernetes.default.svc, kubernetes.default.svc.cluster, kubernetes.default.svc.cluster.local, not localhost

Entonces, ponemos un nombre de dominio que no sea localhost.

    server: https://kubernetes:50001

¿Y adonde se encuentra ese host `kubernetes`? - pues gracias a un viejo truco, que consiste en interceptar la resolución DNS en el archivo `/etc/hosts` (o el archivo `C:\WINDOWS\SYSTEM32\DRIVERS\ETC\HOSTS` en Windows) podemos apuntar el host "`kubernetes`" hacia localhost. De modo que abrimos ese archivo, y ponemos

    127.0.0.1 kubernetes

Listo! - Los dos túneles pueden coexistir sin problemas

<img width="858" height="537" alt="image" src="https://github.com/user-attachments/assets/7d8677ba-200f-44ab-9528-febf5e9ca3f5" />

Tip: una vez que los comandos me funcionan sin errores de sintaxis, tiendo a dejarlos listos para lanzar [bajo algún script, tipo tunel.sh](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/blob/main/scripts/tunel.sh), o bajo Terminator

<img alt="image" src="https://github.com/user-attachments/assets/8d77a08b-2035-4874-96f6-9fb41f9f7f35" />

### Gestionar varios túneles

Si ya hemos creado las llaves en los pasos anteriores, y anda todo bien, conviene utilizar algún gestor de túneles. Sobre todo cuando tenemos muchos ambientes o no queremos lanzar órdenes en ambientes sensibles.

Para ello, en Linux todavía anda muy bien el viejo gSTM (Gnome SSH Tunnel Manager). En Archlinux es muy fácil instalarlo:

<img width="403" height="201" alt="image" src="https://github.com/user-attachments/assets/8f3dfa87-8392-49c7-a530-ba6888b4bc45" />

Aquí podemos ver el túnel hacia la API del Microk8s, activo, en verde. Ademas podemos ver abajo la instrucción que gSTM piensa lanzar, por si queremos corregirla o probarla lanzandola manualmente.

<img width="748" height="1116" alt="image" src="https://github.com/user-attachments/assets/a2a7b834-ccad-438f-9803-7bf63aadefe6" />

## Interfaces interactivas para administrar y monitorear Kubernetes

### K9s

Si ya tenemos seteado el túnel, y el archivo host, podemos simplemente usar k9s. En Archlinux se instala con yay k9s

Una vez instalado, pulse 0 (cero) para ver todo los namespaces:

<img alt="image" src="https://github.com/user-attachments/assets/499ca408-85f6-4d76-a308-e3194d87af2e" />


### Lens

Una herramientas mas completa es Kubernetes Lens. Un video de Pablo nuevamente nos cuenta sus apreciaciones: https://www.youtube.com/watch?v=DFMKcR4BqwM

Ademas, hay dos productos basados en Kubernetes Lens que no requieren licencia: una es OpenLens, y la otra el FreeLens. Mirando en sus últimos commits en github, esta última está más actualizada.

Si se tiene Garuda, Manjaro, o cualquier distro basada en Archlinux, probar cualquiera de las tres es muy fácil.

<img width="414" height="239" alt="image" src="https://github.com/user-attachments/assets/df22b3df-b388-46d7-a034-3827cc2c5dfa" />

FreeLens corriendo:

<img alt="image" src="https://github.com/user-attachments/assets/84e36f1d-b284-405e-a5ef-0a9df3f9fb44" />

<img alt="image" src="https://github.com/user-attachments/assets/93465373-63c2-4a50-9741-0e51920c0667" />

Observabilidad:

Requiere de correr `microk8s enable observability` en la VM con Microk8s. Luego, FreeLens simplemente encontrará al Prometheus.

## Y ahora?

Seinfeld menciona que siempre se sorprende cuando ve a un perro persiguiendo a un auto por la calle. *"Al fin y al cabo"* dice, *"Si pudiera alcanzar el auto, de todas maneras no sabe manejarlo"*.

Ya tenemos un Kubernetes, y podemos lanzarle órdenes. ¿Qué hacemos con él?

Pues aprender a poner nuestros programas en containers. Es lo que se le llama hacer build de imágenes. Luego, subir esas imágenes a un **Registry** de imágenes, y finalmente, que Kubernetes instancie esas imágenes como containers en el cluster, genere múltiples réplicas, etc.

<div align="center">
<img alt="image" src="https://github.com/user-attachments/assets/52324e7f-7725-4491-8363-b860fc48408c" width="90%" >
</div>

Para más información sobre cómo hacer builds, sírvase seguir este capacitación, gratuita, que impartí para mis compañeros de Supercanal: https://github.com/pancutan/capacitacion-para-supercanal-en-docker

## Manifiestos

Favor de concentrar los manifiestos [en este repositorio](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/tree/main/microk8s). 

Ejemplo en vídeo de como desplegar los manifiestos, en https://youtu.be/G4JCWvqwCP4

<div align="center">
<img src="https://github.com/user-attachments/assets/5b8cebfc-f1f3-44b3-aefa-fef9747f1190" width="90%">
</div>

Si desea colaborar con un pull request, solicite permisos en este repositorio a sergio@eim.esc.edu.ar, o forkee.

## Manifiestos que llaman a imágenes hosteadas en nuestro registry local

Hay momento en los cuales vamos a hacer `kubectl apply -f` de manifiestos que contenga imágenes pusheadas a nuestro Harbor, nuestro Registry local, alojado en el container 124 ([ver experiencia de instalación aquí](https://github.com/perfeccion-ar/tanque/blob/main/harbor/README.md))

Para que la computadora que corre Kubernetes pueda bajarse imágenes del harbor, necesita una cuenta de sistema:

<img width="799" height="480" alt="image" src="https://github.com/user-attachments/assets/81a84c46-f18e-4187-b23c-6f302b7122f4" />

Luego, el master (y probablemente los workers) necesitan docker. Con un `sudo apt-get install docker.io` alcanza.

Entonces debemos cuidar de haber hecho en la máquina con kubernetes

    docker login harbor.perfeccion.ar

<img width="698" height="502" alt="image" src="https://github.com/user-attachments/assets/3beab58c-368e-4572-be69-eb8f4f64f7af" />

Ya podemos probar que el microk8s no falle si quisiera bajarse imágenes localmente para instanciar sus pods:

    docker pull harbor.perfeccion.ar/tanque/proyecto_padawans-backend:0.1

<img width="828" height="402" alt="image" src="https://github.com/user-attachments/assets/44cbf409-55bf-4ff0-a856-8ce839c4ebb5" />

    

## Errores conocidos

```shell
E1012 22:26:06.255128 1125747 memcache.go:381] "Couldn't get current server API group list" err="Get \"https://kubernetes:50001/api?timeout=32s\": tls: failed to verify certificate: x509: certificate has expired or is not yet valid: current time 2026-10-12T22:26:06-03:00 is after 2026-08-01T23:59:00Z"
```

Razón: ha pasado un año, y el certificado en el ~/.kube/config - además, puede que si lo regeneramos en el servidor con `microk8s config > config`, también genere un kubeconfig con certificado viejo.

Confirmar que sucede esto, con `sudo microk8s refresh-certs -c`

Si es así, la reparación indicada por MicroK8s es regenerar el certificado del servidor:

    sudo microk8s refresh-certs -e server.crt

Y de nuevo

    microk8s config > config

Y como se indicó, copiar el `config` a la máquina cliente, o merguear con los otros contextos que pudieran haber en `~/.kube/config`

- Ojo con sobreescribirlo si ya tiene otros contextos en `~/.kube/config` (Ejemplo, AKS, EKS, GKE, Digital Ocean, etc)
- No olvidar alterar **server**:

    server: https://kubernetes:50001
