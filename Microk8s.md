Experiencias varias de instalación en Raspberry,  PC y VPS, bajo Archlinux, y Ubuntu

Artículo relacionado: [Kubernetes, experiencia en el Proxmox de Bunker 4, con videos. Incluye túneles de acceso](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/Kubernetes)

## Instalación en Rasp

### Guias https://ubuntu.com/tutorials/how-to-kubernetes-cluster-on-raspberry-pi

- Ahi sale tambien como instalar ubuntu server, que sería lo recomendado para Microk8s
  Pero ver mi resumen en ~/Mochila/Trucos/Raspberry/rpi-imager_para_microk8s.md
- Luego, siguiendo la guía:

En /boot/firmware/cmdline.txt, esta linea

elevator=deadline net.ifnames=0 console=serial0,115200 dwc_otg.lpm_enable=0 console=tty1 root=LABEL=writable rootfstype=ext4 rootwait fixrtc quiet splash

Cambia por

cgroup_enable=memory cgroup_memory=1 net.ifnames=0 dwc_otg.lpm_enable=0 console=ttyAMA0,115200 console=tty1 root=/dev/mmcblk0p2 rootfstype=ext4 elevator=deadline rootwait

## Notas de instalación en el Proxmox

Videos con mis alumnos, incluyendo lo de los tuneles, mi solución Latam-like para asegurarlo

- https://www.youtube.com/watch?v=R7wTeHts8Qg&t=5515s
- https://www.youtube.com/watch?v=G4JCWvqwCP4

Tutoriales

- https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/Kubernetes

Repos

- https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/tree/main/microk8s

## Notas de Instalación en una VPS: 209.145.50.205, la que le había alquilado a Alberto

En /etc/default/grub

   GRUB_CMDLINE_LINUX="cgroup_enable=memory swapaccount=1"

## Notas de Instalación en PC

### Guias

* Video y comparación PeladoNerd: https://www.youtube.com/watch?v=e_MAZGeosSw&t=168s
* Comentarios de Pablo, reivindicados por Canonical, como el caso de sqlite (dlite), etcd y controlplane
  https://ubuntu.com/blog/introducing-ha-microk8s-the-ultra-reliable-minimal-kubernetes

### Para todos los casos: instalación sobre Ubuntu y Arch

#### Ubuntu:

Facil, siguiendo https://microk8s.io

```shell
sudo update-grub
reboot
sudo snap install microk8s --classic
```

No usar microk8s como root, usarlo como usuario, o mejor, desde afuera con kubectl (ver mas adelante)

Por lo pront, en el master recien desplegado

```shell
sudo adduser sergio microk8s
exit
microk8s status
```

Loguearse de nuevo

    microk8s status --wait-ready

#### Arch

Lo podría haber instalado desde AUR, conforme https://wiki.archlinux.org/index.php/Snap_(Espa%C3%B1ol)

Pero seguí este camino, de

https://snapcraft.io/install/microk8s/arch

    git clone https://aur.archlinux.org/snapd.git
    cd snapd
    makepkg -si
    sudo systemctl enable --now snapd.socket
    sudo ln -s /var/lib/snapd/snap /snap

Cuando quize empezar a instalar, mi tiro error *Snap refused by apparmor profiles blah*
La gente del enlace anterior recomendada activar Apparmor

    systemctl enable --now apparmor.service
    systemctl enable --now snapd.apparmor.service

Pero lo ¿solucione? saliendo del kernel 5.4 LTS hacia el kernel 5.10, de acuerdo al consejo del mismisimo Philm de Manjaro, mediante el manejador de kernels en Manjaro
en https://forum.manjaro.org/t/snaps-stopped-working-after-2020-12-30-update/45518/13

Sigamos:

    sudo snap install microk8s --classic
    microk8s status --wait-ready
    sudo usermod -a -G microk8s s
    sudo chown -f -R s ~/.kube
    newgrp microk8s
    microk8s status --wait-ready   AHORA SI!!!!
    microk8s kubectl get all --all-namespaces
    kubectl get nodes -w (curiosidad, que bueno el -w)
    kubectl get pods -w (curiosidad, que bueno el -w)


## Uso de Microk8s, independiente de la distro

> MicroK8s incluye su propia versión de kubectl para acceder a Kubernetes. Úselo para ejecutar comandos para monitorear y controlar su Kubernetes

Generarse un config para conectarse desde un kubectl cliente, desde afuera. Necesario para k9s, freelens, etc

    microk8s.kubectl config view --raw > $HOME/.kube/config

Regla:

- Este config me lo puedo llevar a mi maquina cliente. De hecho los comandos microk8s deberian correr en el server, para agegarle funcionalidades al cluster,
pararlo, agregar nodos, etc.
- Pero para crear namespaces, servicios, etc, debería trabajar desde la maquina cliente. 

Se puede llevar ese config a mi notebook. Hay que cuidar de merguear por separado las secciones cluster, context, y user.

Deberia crearme un alias para asegurarme que estoy en el cluster correcto, onda, me traigo el config generado recién en el cluster

Ejemplo entero en mi notebook

    mkdir ~/.kube -p
    scp sergio@209.145.50.205:/home/sergio/.kube/config ~/.kube/config.microk8s.contabo2

Cambio ademas, adentro del archivo ~/.kube/config.microk8s.contabo2 la linea

    127.0.0.1

por la ip de la vps

    209.145.50.205

Por si acaso, tambien importante, por si k9s o freelens se ponen a "barrer" todos los
~/.kube/config, ponerle un nombre mas representativo a este cluster, agregando por ejemplo
"contabo2" por todos lados, onda

```yaml
apiVersion: v1
clusters:
- cluster:
    certificate-authority-data: LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0tCk1JSUREekNDQWZlZ0F3SUJBZ0lVVitjY28raHVHamFZaVVkYmdXTlBJYmJybUhjd0RRWUpLb1pJaHZjTkFRRUwKQlFBd0Z6RVZNQk1HQTFVRUF3d01NVEF1TVRVeUxqRTRNeTR4TUI0WERUSTFNVEF3TlRJd05USXlOVm9YRFRNMQpNVEF3TXpJd05USXlOVm93RnpFVk1CTUdBMVVFQXd3TU1UQXVNVFV5TGpFNE15NHhNSUlCSWpBTkJna3Foa2lHCjl3MEJBUUVGQUFPQ0FROEFNSUlCQ2dLQ0FRRUFtclcxYUpoNGxaVUtXYjBZYmsxY0RTbjNmNHhzMkV3NTFiZWEKT3MxZ1hVRmtJcjZaOTdHUW9KRWQ3UU5jK0VwRVBuMnJQZXBwc1hleDV2OHdGQ3A3SThKZ3RRL1puUkJTTHZTbQpUakwzZnpkVzY0OGtCa0paQXliZE4vTS93UDg4QzNWbjZuRS9FeUVLZ0ljcllvSmsydEJqQ3pvUExKOGxHMkpmCmNzVFZ2dkJlOXRoZVJGbWw3NmhUV2J2aVpadmF5K2NHR3lBY2x3NmhCcFdLU0dmSEoycGMrU05pWmdkZWhKRmkKQ3lVUTlwb3dyZ2dIRDJaN0tvWURpZjIyWHdoRXJVMDZ2TUwrY1pRelRoSXJ3N3l4V2VVS0h1bG1RUHBkR0Y3NwpqeWhIZENjSzBIbHVlN0hDS3U5SnQxRXpKcDd4Q0p4dVZ6blVsSFRQZlRXNEI2L1FMd0lEQVFBQm8xTXdVVEFkCkJnTlZIUTRFRmdRVTNGa0Y4Vk4vVEhCRkl1SHkrcEwvMEFLZ0swTXdId1lEVlIwakJCZ3dGb0FVM0ZrRjhWTi8KVEhCRkl1SHkrcEwvMEFLZ0swTXdEd1lEVlIwVEFRSC9CQVV3QXdFQi96QU5CZ2txaGtpRzl3MEJBUXNGQUFPQwpBUUVBSGFMYmZmWUxHZzJiSFlEQU41VFJ0blVJZlJZTTU5aW9mbmQ5VjljaFFhOW96OTF2UjlwSlIyL08yT01oCkVjUTBCUW1Cdk0vUUMyU2d1dmxDWlo2cGdEVWdjYm8xRzdnbW0vMWFETSswU0w1U1NTZEZtdWJ5TkNtNFhkTXUKZ09ZSW9pUmxIT1JpNlFnOExHMkNoWEVWU3R5S09xVEFrS21KaTdMOFJSRU9RUzJxNUVlNGVQaXZiY0VrVFhjZApzR2o5U2hBL084a05XU2dqSjZGaUt2MzhyazhvVkpmZUh0bm1XTVlmZlh4UWtMcnZVMXg1QkhGL0dFOTJLT1NIClo0L1FZLzNGNS9Dc0hmV0dheExUbTN0NHhLMk9zc3pqci9zR0kxVlVPSXI1V1FCOW9ZYStYZEtmc2N2Y1NaSFUKVE9Da25rbFJIdDMvdE1PRVRaZDEvWmZRa2c9PQotLS0tLUVORCBDRVJUSUZJQ0FURS0tLS0tCg==
    server: https://209.145.50.205:16443
  name: microk8s-cluster-contabo2
contexts:
- context:
    cluster: microk8s-cluster-contabo2
    user: admin
  name: microk8s-contabo2
current-context: microk8s-contabo2
kind: Config
preferences: {}
users:
- name: admin
  user:
    client-certificate-data: LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0tCk1JSUN6RENDQWJTZ0F3SUJBZ0lVTndveDFEc2x1MzFDSzB0R21qKy9SNjlMVGVRd0RRWUpLb1pJaHZjTkFRRUwKQlFBd0Z6RVZNQk1HQTFVRUF3d01NVEF1TVRVeUxqRTRNeTR4TUI0WERUSTFNVEF3TlRJd05USXlObG9YRFRNMQpNVEF3TXpJd05USXlObG93S1RFT01Bd0dBMVVFQXd3RllXUnRhVzR4RnpBVkJnTlZCQW9NRG5ONWMzUmxiVHB0CllYTjBaWEp6TUlJQklqQU5CZ2txaGtpRzl3MEJBUUVGQUFPQ0FROEFNSUlCQ2dLQ0FRRUF6NW81UDcyTTZlemcKZ015VTBOM1UrREt5Nis4U2dxVG5zLzNZRWRKVUdsWDJ0K2RwT0dEeVFGVlNuaU1HYVBNT1NJbjR2SXpnWlRYYwpWY1FwUTh0TGVKelk2aFp1d1NJZWpFQW0vdXdkSmNUck9uYnFybjF2UG0yczdsQXBSQi9hcXZBWTh6WWZnYys5CmozMmp3cUxadkNHbWlYY3U4elJXQTBTQTlTNlg4eEJqYnlKVUsxTDI1WUt0VE1CbXB3MEdMUEl4QURuc1RHZXUKSmpHRUh5cHFpUVJVQUw0aWZqYWJPaUw2WTgrZmpYNmRzNWVrUFQwZ1djdlVWblhEM21nYklGaUFEcGVXWko5Tgpoc0dzb3FmS1Jybnk5OEFneVBLeGVGS2d6Yyt0RE5oSDV2OUlpWkJ1d2QvUjExaStHYVlTOXBvYUN5MmdlVE9jCkl3TEtoVTk3RndJREFRQUJNQTBHQ1NxR1NJYjNEUUVCQ3dVQUE0SUJBUUJTeGF5dzY5Y2piSmNLdTk0NmFpZ2kKNlZnWFY5TzlZa3dZa2NGUXVoUm81bTJJT0pLcHh0MlU4YnZ6WDNIVFYzbWdBQ3MzMUdaREVmRURGZzNhdWpNQgpDRFlicXV4Z3VaRnBrWFdoQ05pSTN4K3VtM25wdHBmenlLUTFVanFJUWlnNmdYRFZ0aUVkVnpQN1orbXdVZ25pCkIvNXdBKytPRFR1RjBGd3dicHl3elNKWVZtSEdlc3hZYnhuMnRnZnJZUVoxaTcvZWVKTDBERzZPQjU1citkdy8KMkRZWDFLaThCVHNxZ1hkMjNHVjFKeVFvV2NRZlBSS1JQMitkcWhHTjVxRmRkK0puWkFtTnNFbC83OFNuT0RrTworKzg0amo5dW5PQVBhMnpXMCtJTkNwN2M3VlB5dmU0QlVwQ0djY1ZwSitrU3lPSFVFMCtJT2J5a2VGM0hEOURMCi0tLS0tRU5EIENFUlRJRklDQVRFLS0tLS0K
    client-key-data:
```

Ahora preparo este alias en mi ~/.zshrc o en mi ~/.zshrc

alias kubectl.contabo2="kubectl --kubeconfig=/home/s/.kube/config.microk8s.contabo2"

Salgo de la terminal, entro, y ya puedo conectarme al cluster con comandos onda `kubectl.contabo2 get ns`, etc

## Adentro de k9s

Lo mismo para k9s, si lo quiero usar como cliente al cluster de la  VPS,
hacer un alias

    alias k9s.contabo2="k9s --kubeconfig=/home/s/.kube/config.microk8s.contabo2"

Tecla importante de k9s:

0 → mostrar los namespaces
:namespaces
:pods

etc

## Plugin de Oh-my-zsh

Lo mismo, usando mk en vez de kubectl, y microk8s para administración de Microk8s, ej:

    mk get all --all-namespaces

## microk8s[tab] especialmente útiles:

    microk8s.status  MUESTRA TAMBIEN TODOS LOS PLUGINS INSTALABLES
    microk8s.start
    microk8s.stop    TAMBIEN HACE DISABLE DEL PROXIMO REINCIO
                     FUENTE: https://github.com/ubuntu/microk8s/issues/913#issuecomment-574437401

Para comenzar se recomienda agregar administración de DNS para facilitar la comunicación entre servicios. Para las aplicaciones que necesitan almacenamiento, el complemento "almacenamiento" proporciona espacio de directorio en el host

    microk8s enable dns storage

Otros muy importantes, descripcion de todos, aca: https://microk8s.io/docs/addons#heading--list

* ingress o traefik !! Ver sección de Ingress
* helm y helm3
* gpu         Agrega soporte de Nvidia en CUDA

## Plugins mas importantes: desarrollo

### Registry

    microk8s.enable registry:size=30Gi

Aca salen todas las dudas posible, fácil https://microk8s.io/docs/registry-built-in

Corre en localhost:32000 - ejemplo

    docker build . -t localhost:32000/mynginx:registry

### Dashboard y Portainer

Hacen falta ambos. Los dos aportan

#### Portainer

Ahora con soporte para kubernetes, y para el docker interno de kubernetes.
Hay que esperar unos minutos hasta que despliega en el 30777
Administra registros

#### Dashboard

https://microk8s.io/docs/addon-dashboard

    microk8s enable dashboard

Contesta, si, que lo ideal sería tener RBAC:

```shell
If RBAC is not enabled access the dashboard using the token retrieved with:

microk8s kubectl describe secret -n kube-system microk8s-dashboard-token

Use this token in the https login UI of the kubernetes-dashboard service.

In an RBAC enabled setup (microk8s enable RBAC) you need to create a user with restricted
permissions as shown in:
https://github.com/kubernetes/dashboard/blob/master/docs/user/access-control/creating-sample-user.md
```

Osea, usar ese token generado en kubectl describe etc, para conectarse. Falta todavía:

    microk8s dashboard-proxy

Este abre el puerto, y nos deja servido el token

Para usar la opción de RBAC en el Dashboard:

TODO: Actualizar esto: viejo

- Generar un usuario así:
  In an RBAC enabled setup (microk8s enable RBAC) you need to create a user with restricted permissions as shown in:
  https://github.com/kubernetes/dashboard/blob/master/docs/user/access-control/creating-sample-user.md

Para accederlo, ojo que abre un puerto 10443, para entrarle ej https://127.0.0.1:10443/

    microk8s kubectl port-forward -n kube-system service/kubernetes-dashboard 10443:443

                             **Ctrl + C para cerrar el puerto**

### Zsh, plugins

/home/s/.oh-my-zsh/plugins/microk8s/README.md

### Agregar nodos

Si se está trabajando en un PC, quizas lo ideal es crear varias maquinas pequeñas en VBOX.
Pero una forma mas simple, sin virtualbox, es seguir esto
https://ubuntu.com/tutorials/getting-started-with-kubernetes-ha

Yo lo estoy haciendo con una rasp y algunas maquinas viejas, siguiendo esto

https://ubuntu.com/tutorials/how-to-kubernetes-cluster-on-raspberry-pi#5-master-node-and-leaf-nodes

    microk8s.add-node

This command will generate a connection string in the form of <master_ip>:<port>/<token>.

En los otros hosts

    microk8s.join <master_ip>:<port>/<token>

For example:

    microk8s.join 10.55.60.14:25000/JHpbBYMIevZSAMnmjMHmFwanrOYCWZLu

Tras unos segundos, chequear en el master

    microk8s.kubectl get node

Para sacar un nodo

    microk8s remove-node <node name>

O, desde el nodo

    microk8s.leave

## Ingress

En el host donde esta instalado

   microk8s enable ingress

## Objetivos de aprendizaje

Ahora que ya todo está corriendo, algúnas ideas

### Idea 1 - Ejercicios de Grupo Bunker

Clonar https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada



### Idea 2 - Deployar Moodle

Paso previo: deployar algo mas chico
Opcion: deployar esto bien bolu2: https://ubuntu.com/tutorials/getting-started-with-kubernetes-ha#5-deploy-a-sample-containerised-application

Pero no quiero hacerlo imperativo. Quiero manifiestos que me sirvan.

### Idea 3: usar el querido api-frank: 

~/Documents/bitbucket/xpcloud/manifest-apps-rr/xp-api-frank-prueba
Voy a tener que adaptando a estos plugins... microk8s.status
Pero sirve de yapa para probar Istio, secrets, jenkins, hacer un locate api-frank, tengo de todo para replicar

Dejo copias para adaptar en /home/sergio.alonso/M/Sincronizado/Docker/Kubernetes/Experiencia_con_Microk8s_y_Raspberry/

### Aprendizaje previo

#### Deployments y rollouts, sin argocd

https://www.katacoda.com/decoder/scenarios/k8s-deployments (apagar Ublock)