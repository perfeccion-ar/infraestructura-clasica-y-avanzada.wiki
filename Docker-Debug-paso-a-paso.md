
Hay dos cosas que todo Sysadmin y Devop debería saber debuggear:

- Bash scripts, desarrollado en https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/Uso-e-instalaci%C3%B3n-del-Bash-Debugger
- Dockerfile

Hay muchos trucos para debuggear builds de Docker, pero ninguno es claro respecto de hacerlo



Pabpereza <https://www.youtube.com/watch?v=PD1OYedbP1w> / Depura tus builds de Docker en VS Code como un PRO 🐳 | Docker Buildx Debug paso a paso

Necesita docker-desktop. En arch ver en el Replicar instalación
Ver ejemplo chiquito en <https://docs.docker.com/reference/cli/docker/debug/#examples>

```shell
export BUILDX_EXPERIMENTAL=1
export BUILDKIT_PROGRESS=plain
export BUILDKIT_COLORS="run=green:warning=yellow:error=red:cancel=cyan"
```

Luego

Se puede usar de varias formas

Para revisar una imagen

    docker debug prakhar1989/catnip

Para revisar una instancia que se cae

    docker run --name container-roto prakhar1989/catnip sh (no usar --rm)

(se murió, no arrancó), no importa: figura en docker ps -a, entonces

    docker debug container-roto

Y le entramos y lo miramos. Como sale arriba en el video de pabpereza, podemos tirar apt, usar el comando install de NixOS, ver el entrypoint con el comando `entrypoint`, que le pasa que descarrila cuando arranca la instancia, etc.

### Imagen que falla en el build

```shell
docker buildx debug build .
```

o

```shell
docker buildx debug --invoke /bin/sh --on=error build .
```

Eso hace que se pare en un shell cuando algo anda mal, ejemplo:

```
33 | >>>     && pip -v install -e git+ssh://git@g1tl4b007.sensar.nl/image_ingestion/images_db.git@${API_VERSION}#egg=images_db
Launching interactive container. Press Ctrl-a-c to switch to monitor console
Interactive container was restarted with process "wc0kkhenh3dx1rtsj51tbf9hv". Press Ctrl-a-c to switch to the new container
#
```

Si probamos ahi el comando vamos a ver que ene ubuntu 24 no viene pip ni python defecto

Pero que pasa si queremos parar ANTES, más ANTES de que falle la línea? ver:

### Para meter breakpoints: teniendo instalado docker-desktop como dijimos, necesitamos

- <https://github.com/ktock/buildg>
- O nerdctl, por que buildg forma parte de esas utilidades, <https://github.com/containerd/nerdctl/blob/main/docs/builder-debug.md>

```shell
sudo pacman -S rootlesskit
yay -S buildg
```

Ahora si: atención al punto final

    buildg debug -f Dockerfile .

Ahora si, tenemos next, list, break, help, breakpoints, reload, un lindo log
y el mas importante, `exec`, que nos tira a un shell donde podemos probar cosas

Por ejemplo llegamos al breakpoint, hacemos list para estar seguro que estamos antes de la linea que va a fallar, `pip -v install -e git+ssh://git@g1tl4b007.sensar.nl/image_ingestion/images_db.git` y en ese momento, `exec bash`

Y si la probamos, ahi nos dice eh ameo no tenemos pip en ubuntu 24

### VisualStudioCode

> <https://www.docker.com/blog/debug-docker-builds-with-visual-studio-code/>

Para usar lo anterior hay que tener Docker Desktop como dijimos. Se puede hacer como dice en esa url, con el plugin docker dx, medio mañoso (hay que abrir y cerrar el vscode tras instalarlo, a veces el exec para meterse al container se bloquea y hay que, si, reiniciar el vscode otra vez).

La otra es usar este plugin no oficial desactualizado, del buildg que usamos recien en la terminal (ahi anda bien, en vscode esta viejo) <https://github.com/ktock/vscode-buildg>, y que hay que instalar con `code --install-extension buildg-v0.2.0.vsix`, pero que su launch.json en <https://github.com/ktock/vscode-buildg/blob/main/sampleWorkspace/.vscode/launch.json> hay que tocarlo un poco mas.

Sigamos con docker n dx mañosito, éste es el `.vscode/launch.json` que hay que poner en la carpeta del proyecto:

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

---

VIEJO:

Yes, you can **debug a Dockerfile step by step** using a few different techniques. While Docker doesn't have a built-in "step-through debugger," here are some effective ways to simulate that experience:

---

### 🧩 1. **Use `--target` with multi-stage builds**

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

### 🐚 2. **Insert temporary `RUN sleep` or `RUN tail -f`**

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

### 🔍 3. **Use `docker commit` to save intermediate containers**

If a build fails or you want to inspect a layer:

```bash
docker build -t myimage .
# If it fails, find the container ID from the error message
docker commit <container_id> debug-image
docker run -it debug-image /bin/bash
```

---

### 🧪 4. **Use `--progress=plain` for detailed logs**

```bash
docker build --progress=plain -t myimage .
```

This gives you more verbose output to see what’s happening at each step.

---

Would you like me to refactor your Dockerfile into a multi-stage version for step-by-step building?