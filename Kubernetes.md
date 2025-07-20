Para el cursado de Kubernetes, establecemos tres ambientes

- Dev: en la propia máquina de los alumnos. Puede ser microk8s, minikube, etc. Por la simpleza en su instalación, no lo hemos desarrollado (todavía) aquí.
- Staging: en el Proxmox del Grupo, que mantenemos en bunker4.perfeccion.ar
- Producción: en algún cluster que levantamos a demanda, y de a ratos con AWS (Javier) o Gcloud (Sergio)

<div align="center">
<img src="https://github.com/user-attachments/assets/af53dbeb-6703-43d5-8730-6b2dea11fb7e" width="70%">
</div>

## Kubernetes Staging: Bitácora de pasos realizados

Observe la siguiente captura de pantalla

<img width="649" height="543" alt="image" src="https://github.com/user-attachments/assets/2de19b27-4f92-4684-b840-16ea30a5d0fe" />

Aquí puede la dirección http del PVE del Proxmox. Es decir, puede ver al "Hypervisor" propiamente dicho.

Solicite acceso, si no lo tiene, a una versión limitada de este Dashboard, para poder acceder a su container.

Además, 

- En (1) puede ver al master Kubernetes que hemos armado con microk8s. Como nota de color, es una VM liviana: así como Amazon tiene sus "AMI", nosotros, en lugar de utilizar una iso clásica, [usamos una imagen cloud mucho más liviana, generada por Lautaro Celedon](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/Escenario-on-Premise:-Modem-Movistar,-Proxmox,-Mikrotik#im%C3%A1genes-cloud-para-vm=
- En (2) puede ver algunos containers de alumnos
- En (3) puede ver al Bastión

Lo ideal es que el alumno **no tenga acceso SSH ni consola PVE al masterk8s**. Es decir, se busca que tenga la misma limitación que si contrata un AKS, un EKS o un GKS: Kubernetes contratados en el Cloud, donde técnicamente, no es necesario, ni deben llegar ni al Master más que con la utilidad kubectl, ni a los nodos Workers. Nodos en los que, por otro lado, no hay mucho para hacer cuando se acceden: los crea y los destruye el Cloud.

Entendiendo esto, el alumno accederá con kubectl a la API de nuestro Master Microk8s, de dos formas

1. Desde su container, emulando en cierta forma a los [Cloud Shell de los Clouds](https://cloud.google.com/shell/docs/launching-cloud-shell?hl=es-419).

2. Desde su casa, mediante el túnel. También mediante kubectl, o mediante alguna herramienta gráfica como KubeLens

<img width="1400" height="853" alt="image" src="https://github.com/user-attachments/assets/aba516c0-5081-4b03-9501-10da1565b5ce" />

## Acceso al Microk8s desde el container

Si aún no lo tiene, solicite la creación de su container en el grupo de Whatsapp (ver condiciones de ingreso [aquí](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki#condiciones-de-ingreso).

Por si usted quisiera repetir nuestros pasos (en su propio Debian Proxmox), de nuestro lado realizaremos lo siguiente:

Creamos un CT (Container)

<img width="1439" height="265" alt="image" src="https://github.com/user-attachments/assets/7fab688c-7d18-4fa5-8883-f8f5c562ed51" />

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

- Un bastión donde el alumno se loguea, salta a su container, lo administra, protege, se auto hostea, se hace puentes, etc. Más detalles sobre como lo implementamos, [aquí](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/Escenario-on-Premise:-Modem-Movistar,-Proxmox,-Mikrotik#el-basti%C3%B3n).  

Focalicémonos en el bastión. Para manejar esta técnica, se enseña en dos pasos

1. El alumno se loguea con SSH, desde su casa al Bastión. Allí no puede hacer casi nada (no tiene sudo ni root). Está bien, por eso es un bastión. Es como una zona DMZ (está en su propia y limitada VLAN), o más bien un puesto de aduanas. Desde allí, salta nuevamente por SSH a su container, donde tiene sudo, sus herramientas, sus bases de datos, frameworks, etc. También puede instalar kubectl, como dijimos, el propósito de este artículo, para llegar al Master Microk8s Kubernetes.

2. El alumno usa el Bastión como puente para llegar a su container, o incluso directamente al Kubernetes. Muy útil para conectarse desde herramientas gráficas, como MySQL Workbench, PgAdmin4, Kubelens, etc.

Empecemos por la primera

a. Alguno de los administradores (Sergio, Javier, Lautaro) o alguno de los Padawans avanzados (Gero Concina) crea un usuario limitado, bajo el grupo padawans en el Bastión. El alumno puede accederlo desde su casa así

    ssh -p 10224 sergio@bunker4.perfeccion.ar

<img width="478" height="128" alt="image" src="https://github.com/user-attachments/assets/2610e30f-3020-4096-bc4c-0fd9ac45fce6" />

> Puede usar una consola con cualquier Linux, o Powershell. Si su computadora es demasiado limitada, consultenos en el grupo de Whatsapp (solicitar acceso a sergio@eim.esc.edu.ar). Tenemos bastante práctica con Linux super livianos, WSL, y toda clase de distros.

b. Ahora el alumno puede "saltar" desde el Bastión, a su container

    ssh sergio@IP_DEL_CONTAINER

<img width="595" height="233" alt="image" src="https://github.com/user-attachments/assets/4e489f10-7db8-45f4-8fa6-5bcfd3e6ec2d" />

¡Preste atención a los prompts! No es lo mismo:

Su casa: Algo así como `C:\Users\juan>` (Powershell)
El bastión: `[sergio@archlinux-bastion ~]$` (Sergio sin privilegios en el Bastión)
El container: `sergio@sergio01:~$` (Sergio con plenos poderes en su container)

c. Ahora el alumno debe proveerse el cliente Kubernetes **kubectl**. En el container de ejemplo, con Ubuntu, debido a que no tiene squashfs, no tiene posibilidad de usar el cómodo **snapd** para lanzar el clásico `snap install kubectl`. 

Sin embargo, en el sitio oficial, tenemos varios métodos muy fáciles de seguir, para varias distribuciones basadas en Debian, Redhat, SuSE, etc.

Siguiendo las instrucciones en esa web, adentro del  container (no en el Bastión, ¡preste atención!), seguiremos algunas instrucciones:

Fuente: https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/

> Atención a las versiones. Entre a esa dirección y chequee si han cambiado.

```shell
sudo apt-get update

sudo apt-get install -y apt-transport-https ca-certificates curl gnupg

sudo mkdir -p -m 755 /etc/apt/keyrings

curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.33/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring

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

https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/blob/main/scripts/tunel.sh


