## Crear una nueva imagen a partir de un contenedor - Clonación sencilla

Supongamos que tenemos un container **dev01**, creado con algún comando parecido a este:

    lxc launch ubuntu:22.04 dev01

Supón ahora que necesitas un nuevo contenedor llamado "desarrollo", basado en dev01. Solo debemos hacer:

```shell
$ lxc stop dev01
$ lxc publish dev01 --alias=dev01-image
$ lxc start dev01  # ¡Vuelve a trabajar, Eduardo!
```

Si no quieres detener el contenedor, puedes crear, y luego publicar una snapshot del contenedor como una imagen.

```shell
lxc snapshot dev01 dev01-snapshot-01
lxc publish dev01/dev01-snapshot-01 --alias dev01-image
```

> Para aprender más sobre snapshots de containers, [sigue este link.](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/LXD#snapshots)

Ahora, puedes generar un nuevo contenedor basado en la nueva imagen. Será una especie de clon de dev01, llamado desarrollo.

```shell
lxc launch dev01-image desarrollo
```

Y disfruta de tu nuevo container clonado.

## Transferencia de una imagen a un host diferente

Antes, chequee en el origen y en el destino la versión de LXD con

    lxd --version

En destino, revise las versiones disponibles con



```shell
snap info lxd

channels:
  5.21/stable:      5.21.4-9eb1368 2025-12-06 (36971) 124MB -
  5.21/candidate:   5.21.4-6acc8e6 2025-12-17 (37155) 124MB -
  5.21/beta:        ↑                                       
  5.21/edge:        git-ac7a1ed    2025-12-17 (37152) 124MB -
  latest/stable:    6.6-a89d075    2025-12-10 (37006) 119MB -
  latest/candidate: 6.6-2dcd56e    2025-12-18 (37188) 119MB -
  latest/beta:      ↑                                       
  latest/edge:      git-2324933    2025-12-19 (37213) 119MB -
  6/stable:         6.6-a89d075    2025-12-08 (37006) 119MB -
  6/candidate:      6.6-2dcd56e    2025-12-18 (37188) 119MB -
  6/beta:           ↑                                       
  6/edge:           git-2324933    2025-12-19 (37213) 119MB -
```

Por ejemplo, si ya ha instalado LXD en el destino con un simple `sudo snap install lxd`, podría estar en una versión 5.21, y podría no coincidir con la versión de origen (ejemplo: 6). En ese caso, debe remover LXD y reinstalar LXD en destino

Siguiendo ese escenario, y cuidado si ya tiene containers:

    sudo snap remove lxd
    snap install lxd --channel=6/stable

### En el Host origen:

Sigue los siguientes comandos para "exportar" tu contenedor como una imagen. O incluso mejor, como un archivo que te puedas llevar. Es lo mejor, si no has puesto a tu LXD en modo cluster. Incluso puedes versionar y almacenar tus imágenes (v1, v2, etc.)

```shell
$ lxc image rm dev01-image # Por si ya hubiera una imagen anterior
$ lxc publish dev01 --reuse --alias dev01-image # el --reuse creo que no funciona, por eso la instrucción anterior
$ lxc image list # Para ver cuanto ocupa
$ lxc image export dev01-image dev01-image-exported-v1 # (si, sin extensión)
$ lxc image rm dev01-image # De nuevo, por si no se desea dejar espacio ocupado
```

Esto generará un archivo `dev01-image-exported-v1.tar.gz` en el directorio actual. Ahora puedes transferir este archivo al host destino. Usa scp, rsync, ftp, etc.

Si has creado [proxies hacia el container](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/LXD#crear-accesos-para-que-puedan-entrar-desde-afuera-del-host-a-un-container--vm), o has enlazado carpetas del host como carpetas internas del container, o [montado volúmenes especiales para tener Docker adentro](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/LXD#docker-adentro-de-lxd), puede ser buena idea guardar como referencia, esas configuraciones

    lxc config device show dev01 > home01.txt

### En el Host destino: allí debes importar en vez de exportar.

    $ lxc image import dev01-image-exported-v1.tar.gz --alias=dev01-image-exported-v1
    $ lxc image ls # chequear

Ahora, puedes crear en el destino un nuevo contenedor "dev02", basado en esa imagen, llamándolo por su alias

    $ lxc launch dev01-image-exported-v1 dev02
    $ lxc image rm dev01-image-exported-v1 # Si no se desea seguir ocupando lugar (ver cuanto ocupa con lxc image list)



## Errores asociados al importar nuevos contenedores

- El pool zfs está completamente lleno con la nueva imagen. Mostrará `No space left on device` (No hay espacio en el dispositivo), a pesar de que / del host tenga suficiente espacio. Verifica esto con `sudo zpool list` y luego ejecuta Aumentando el espacio para contenedores [invalid URL removed]
- Sin IP en el contenedor (container "ciego de red", ej: no anda apt-get update). Si tienes Docker ademas de LXD: puede que te hayas salteado los cuidados a tener en cuenta, durante la instalación de LXD, [vuelve a revisar esta sección.](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/LXD#instalar-lxd)