
Hay dos cosas que todo Sysadmin y Devop debería saber debuggear:

- Bash scripts, desarrollado en https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/Uso-e-instalaci%C3%B3n-del-Bash-Debugger
- Builds de Dockerfile
- Instancias de docker que no arrancan

Hay muchos trucos para debuggear builds de Docker, pero ninguno es claro respecto de hacerlo PASO a PASO.

El mejor hasta ahora es en cierta forma [Depura tus builds de Docker en VS Code como un PRO 🐳 | Docker Buildx Debug paso a paso](https://www.youtube.com/watch?v=PD1OYedbP1w), de PabPereza.

Pero nunca menciona que para debuggear **se debe usar un contexto Docker Desktop** (incluso en Linux). Es decir, instalar Docker Desktop y que éste se genere (lo hace cada vez que arranca) desde el ícono" su propio contexto.

Por ejemplo, `docker debug` no funcionará (al menos hasta la fecha de redacción de este artículo) en instalaciones clásicas basadas en los paquetes `docker.io`, so pena de tener varios errores aleatorios.

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/6c7d9478-e43a-40b7-ad4e-7e830586b8c2" />

↑↑↑ Ejemplo en lanzador de XFCE ↑↑↑

¿Qué es un contexto Docker?

Un contexto en Docker tiene dos significados principales según cómo se utilice: 

- El contexto de compilación (archivos enviados para crear una imagen) que es lo que veremos aquí,
- Y el contexto de conexión (perfiles para administrar demonios locales o remotos), ejemplo, 

  - Para usar Lazydocker sin instalarlo, contra otro equipo, tipo ```DOCKER_HOST="ssh://miserver" lazydocker```
  - Para conectarse desde un IDE, tipo el plugin Docker de Visual Code Editor, tras haber creado el contexto con

```shell
docker context create sensar-swarm-prd --description "Sensar Swarm PRD" --docker "host=ssh://ubuntu@prodmgr05.sensar.nl"
```
## Ubuntu

(Armar) - esta guía está enfocada en máquinas de desarrolladores, típicamente con Archlinux, repletos de herramientas avanzadas.

Ubuntu y derivados normalmente se usan en producción, donde los builds ya llegan hechos (ej: en Kubernetes no se hacen builds, directamente se consumen las imágenes ya subidas a los registry).

## Archlinux

Para instalar Docker Desktop, desinstalamos primero el Docker "de siempre", el que podríamos haber instalado mediante el consabido `sudo pacman -S docker && sudo usermod -aG docker $USER`

Para desinstalar sin dejar rastros:

```
sudo systemctl stop docker.socket
sudo systemctl stop docker
sudo systemctl disable docker

sudo pacman -Rns docker docker-compose docker-buildx

sudo reboot # No queda otra, deja muchos servicios corriendo

sudo rm -rf /var/lib/docker && sudo rm -rf /var/lib/containerd
```

Y ahí sí,

    yay docker-desktop

Antes de comenzar: **tenerlo apagado si no se usa**: es mucho más pesado que las otras instalaciones clásicas de Linux:

    docker desktop stop

    docker desktop start

Para comenzar a usarlo, setee esto en `~/.bashrc` o shell equivalente

```shell
export BUILDX_EXPERIMENTAL=1
export BUILDKIT_PROGRESS=plain
export BUILDKIT_COLORS="run=green:warning=yellow:error=red:cancel=cyan"
```

Luego, siguiendo la guía de https://docs.docker.com/reference/cli/docker/debug/#examples

Se puede usar de varias formas. Es su forma más simple:

    docker --debug build

Esto agrega bastante información sobre warnings y errores.

Más avanzado:

## Revisar una imagen, que aunque haya pasado el build, *se cae durante durante el run* o *el docker compose up*

> Atención: ya no es `docker --debug build`, sino `docker debug`

    docker debug prakhar1989/catnip

## Revisar una instancia que se cae

    docker run --name container-roto prakhar1989/catnip sh (no usar --rm)

¿Se murió? ¿no arrancó?, no importa → figura en `docker ps -a`, entonces

    docker debug container-roto

Y le entramos y lo miramos. Como sale arriba en el video de pabpereza, podemos hacer varias cosas como

- Correr apt-get
- Usar el comando `install` de NixOS, que dejar varias herramientas montadas en un volumen
- Examinar el entrypoint con el comando `entrypoint`

En definitiva, ver que se está descarrilando cuando arranca la instancia, etc.

## Imagen **que falla en el build**

Esto es para detenerse justo donde falla:

```shell
docker buildx debug build .
```

o

```shell
docker buildx debug --invoke /bin/sh --on=error build .
```

Eso hace que se pare en un shell cuando algo anda mal, ejemplo:

```
33 | >>>     && pip -v install django
Launching interactive container. Press Ctrl-a-c to switch to monitor console
Interactive container was restarted with process "wc0kkhenh3dx1rtsj51tbf9hv". Press Ctrl-a-c to switch to the new container
#
```

Si probamos ahí ese comando, vamos a ver que en ubuntu 24 no viene pip ni python por defecto. 

Pero qué pasa si queremos parar ANTES, más ANTES de que falle la línea? Es decir, "debug paso a paso":

## Breakpoints en Docker Debug, bajo terminal

Teniendo instalado docker-desktop como dijimos, necesitamos algo más

- <https://github.com/ktock/buildg>
- O nerdctl, porque buildg forma parte de esas utilidades, <https://github.com/containerd/nerdctl/blob/main/docs/builder-debug.md>

En Archlinux

```shell
sudo pacman -S rootlesskit
yay -S buildg
```

Atención al punto final:

    buildg debug -f Dockerfile .

Se va a parar al principio

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/36b938b8-6e30-40a9-b9af-edd6970045e5" />


¡Ahora si! tenemos los comandos de todo debugger:  `next`, `list`, `break`, `help`, `breakpoints`, `reload`, un lindo log
y lo más importante, `exec`, que nos tira a un shell donde podemos probar cosas

Por ejemplo

- Vamos poniendo `next` o `n` en cada línea (no soporta solo `Enter`: hay que usar siempre `next` o `n`
- O directamente marcamos un breakpoint en una línea, tipo `break 20`. Luego escribimos `continue` o `c`. Llegamos al breakpoint, hacemos `list` para estar seguro que estamos antes de la línea que va a fallar, supongamos

    20:    pip -v install -e django

y en ese momento escribimos

    exec bash

Y probamos `pip -v install -e django`. Nos va a decir básicamente, que no tenemos pip en ubuntu 24

> Ese error en particular entre Ubuntu y ciertos viejos Python, se resuelve instalando Miniconda en el container, o usando un container con un Python específico buildeado con Ubuntu, o si se quiere una combinación exacta de Ubuntu + un Python viejo, buscar en Launchpad los repositorios de [Deadsnake](https://launchpad.net/~deadsnakes/+archive/ubuntu/ppa)

Lástima que `buildg debug` no taggea imágenes. Para ello tendremos que usar el `docker build -t` de siempre. Pero al menos ya sabremos la causa del problema, siguiendo el ejemplo, en esa línea 20.

### Debug paso a paso en Visual Studio Code

También debemos tener Docker Desktop instalado, no cualquier Docker.

Opción 1: seguir las instrucciones de [Docker DX](https://www.docker.com/blog/debug-docker-builds-with-visual-studio-code). 

> Disclaimer: es un tanto problemático e inestable: hay que abrir y cerrar el vscode tras instalarlo, a veces el exec para meterse al container se bloquea y hay que, si, reiniciar el vscode otra vez).

Éste es el `.vscode/launch.json` que hay que poner en la carpeta del proyecto:

```json
{
  // Use IntelliSense to learn about possible attributes.
  // Hover to view descriptions of existing attributes.
  // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
  "version": "0.2.0",
  "configurations": [
    {
      "type": "dockerfile",
      "request": "launch",
      "name": "Docker: Build",
      "dockerfile": "Dockerfile",
      "contextPath": "${workspaceFolder}",
      "stopOnEntry": true
    }
  ]
}
```

Opción 2 (descartado por ahora):

Usar este plugin **no oficial** y **desactualizado**, del `buildg` que usamos recién en la terminal. Hay una versión en la lista de plugins de VSCode, pero está viejo - Ver en <https://github.com/ktock/vscode-buildg>.

Requiere de instalarlo con `code --install-extension buildg-v0.2.0.vsix`, y de revisar su launch.json en <https://github.com/ktock/vscode-buildg/blob/main/sampleWorkspace/.vscode/launch.json> porque está depreacted.

---

## Más opciones

Opciones que se encuentran típicamente en Internet para lograr un debug casi "paso a paso":

---

### 1. **Use `--target` with multi-stage builds**

Split your Dockerfile into multiple stages and use `--target` to stop at a specific stage.

```dockerfile
# Stage 1: Base setup
FROM postgis/postgis:13-3.1 AS base
RUN echo "Step 1: Base image ready"

# Stage 2: Install tools
FROM base AS tools
RUN apt-get update && apt-get install -y git curl
RUN echo "Step 2: Tools installed"

# Stage 3: Final image
FROM tools AS final
CMD ["/bin/bash"]
```

Then build up to a specific stage:

```bash
docker build --target tools -t debug-tools .
```

---

### 2. **Insert temporary `RUN sleep` or `RUN tail -f`**

This lets you pause the build and inspect the container:

```dockerfile
RUN echo "Pausing for debug..." && sleep 3600
```

Then in another terminal:

```bash
docker ps  # Find the container ID
docker exec -it <container_id> /bin/bash
```

---

### 3. **Use `docker commit` to save intermediate containers**

If a build fails or you want to inspect a layer:

```bash
docker build -t myimage .
# If it fails, find the container ID from the error message
docker commit <container_id> debug-image
docker run -it debug-image /bin/bash
```


### 4. **Use `--progress=plain` for detailed logs**

```bash
docker build --progress=plain -t myimage .
```

This gives you more verbose output to see what’s happening at each step.

**Idea simple para agilizar el debugging**: pedirle a una IA que refactoree el Dockerfile como una versión multi-stage, para tener una "pseudo" sesión de building paso a paso.