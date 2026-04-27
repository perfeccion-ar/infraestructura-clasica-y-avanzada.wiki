## gentle-ai

Permite integrar todo lo que hemos mencionado anteriormente. Setea [[Spec-Driven-Development (SDD)]], [[Engram]], GGA y otras cosas en el system prompt de [[OpenCode]], Vsual Code Editor, y toda otra herramientas compatible.

Ver <https://www.youtube.com/watch?v=UoS_LP-PCG8&t=801s>

Instalar primero Opencode, ver arriba en "Instalar [[OpenCode]]"

A continuación, instalación del ecosistema de Gentle-ai

### Windows: nativo (no WSL)

Dependencias:

- GGA no tiene instalador para Windows nativo:, solo en WSL - <https://github.com/Gentleman-Programming/gentleman-guardian-angel/blob/main/README.md#windows-git-bash>

  De modo que los PR Reviews los haga alguien que tenga Linux / Mac / WSL

- Instalar antes Visual Code Editor, no desde la Tienda, sino desde <https://code.visualstudio.com> - poner en el PATH.
Arrancarlo al menos una vez y habilitar a la derecha las funciones de AI. Haga el paso de loguearse a Github, etc. Necesitamos esa secuencia para que [[gentle-ai]] detecte un .copilot en el home del usuario.

- Evitar instalar con curl (linux) o irm (Windows): usar un manejador de paquetes, para que hagan updates automáticos o triggereados por [[gentle-ai]]

Windows, usar Scoop, o Chocolatey. Si no se tiene scoop, en Powershell:

    Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser

    Invoke-RestMethod -Uri https://get.scoop.sh | Invoke-Expression

Si ya tiene scoop, actualice con `scoop update`

Si no tiene Chocolatey, instalarlo como dice en <https://chocolatey.org/install>, en un powershell elevado.

    Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))

Si ya tiene chocolatey, actualice con `choco upgrade cocholatey -y`

Luego, con scoop

    scoop install nodejs
    scoop install go
    scoop install gh

Si fallan, instalarlos con chocolatey

    choco install nodejs
    choco install go
    scoop install gh

GIT necesita estar en el PATH: revisar, escribiendo `git`: de otra forma, instalar en forma clásica, bajándolo de la página, o usar scoop o chocolatey (no probado)

[[Engram]] también conviene que esté disponible: hay varias formas de instalarlo: aquí se la opción C de ellas. Ver los otros métodos en <https://github.com/Gentleman-Programming/engram/blob/main/docs/INSTALLATION.md#windows>

Bajar en Descargas/Downloads la ultima release, `engram_<version>_windows_amd64.zip` desde <https://github.com/Gentleman-Programming/engram/releases>

```powershell

cd Downloads

# Example: extract and add to PATH (PowerShell)
Expand-Archive engram_*_windows_amd64.zip -DestinationPath "$env:USERPROFILE\bin"

# Add to PATH permanently (run once):
[Environment]::SetEnvironmentVariable("Path", "$env:USERPROFILE\bin;" + [Environment]::GetEnvironmentVariable("Path", "User"), "User")
```

Reiniciar Powershell

Probar:

    engram tui

Python: el método recomendado es utilizar Miniconda

1. Desinstale desde **Programas y Características** todo otro Python
2. Descargue el instalador de Miniconda, de <https://repo.anaconda.com/miniconda/Miniconda3-latest-Windows-x86_64.exe>
3. Active opciones: "Just me", y aunque aparezca desaconsejado, active todas las opciones:

<img width="376" height="290" alt="image" src="https://github.com/user-attachments/assets/27a06f58-ab6c-4dc5-bcb4-fe521e37263d" />

<img width="374" height="287" alt="image" src="https://github.com/user-attachments/assets/287a0bf4-3be8-4861-b43e-cc0990280efd" />

1. Reinicie toda terminal. En una nueva, corra

```powershell
    conda update conda
    conda update --all
```

1. Lea <https://docs.conda.io/projects/conda/en/latest/user-guide/getting-started.html>
2. Fabrique un entorno con un python actualizado, al menos 3.12 - ejemplo

```shell
conda create -n py3.12 python=3.12
```

1. Instale todo lo que quiera ahí.
2. Los agentes de Opencode deben tener como instrucción que cada vez que hagan referencia a python, **deben primero activar esos entornos**, con

```shell
conda activate py3.12
```

Lo mismo antes de levantar cualquier proyecto.

1. Deje instalada algunas cosas que la IA agradecerá, y agregue ipdb para debuggear por consola:

```shell
pip install ipdb pytest pylint ruff black
```

---

Ahora si, cumplidas las dependencias de Gentle-ai, reiniciamos la terminal para que tome los nuevos PATHs, e instalamos así:

    scoop bucket add gentleman https://github.com/Gentleman-Programming/scoop-bucket
    scoop install [[gentle-ai]]

Para actualizar: cierre [[gentle-ai]], y corra

    scoop update [[gentle-ai]]

Ya tiene Opencode instalado? Vaya arriba a a ver como se hace, y [no olvide de loguearse a Opencode](Ya tiene Opencode instalado? A) (es gratis) Ahora en la parte de Providers (/connect, /models) "alimente" [[OpenCode]] con todas las APIs. De las pagas:

- [[OpenCode Zen]]
- [[OpenCode]] Go (es la misma),

y si ya tiene APIs pagadas, póngalas también

- OpenAI
- Kimi (moonshot)
- Nvidia,
- etc

Respecto de Claude o Gemini, vea ciertas precauciones en los videos de Gentleman, sobre usar sus API sin pasar por por sus "-cli": claude-cli, gemini-cli, antigravity, etc.

En cualquier caso, puede contratar esos modelos mediante cualquier broker de IAs, como [[OpenCode Zen]], Copilot, OpenRouter, etc.

Agregue **toda otra alternativa**. Las siguientes por ejemplo, no requieren tarjeta de crédito, y tienen muchos modelos gratis en la nube, muy poderosos, como QWen 3.6, Mimo, etc: [[Ollama]] Cloud, OpenRouter, e incluso [[Ollama]] Local, si lo ha instalado.

Baje ahora hasta la sección donde [[gentle-ai]] corre por primera vez.

### Instalar Gentle-ai: preparación en Archlinux

Se instala primero linuxbrew. Fuente: <https://linuxconfig.org/how-to-install-brew-on-linux#:~:text=How%20to%20Install%20and%20Use,official%20website%20and%20installation%20instructions>.

```shell
sudo pacman -Sy base-devel curl git nodejs npm go github-cli
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Correr las instrucciones que dice alli, sobre poner brew en el PATH. En el caso especial de bash, usar estas intrucciones:

```shell
echo >> /home/s/.bashrc
echo 'eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv bash)"' >> /home/s/.bashrc
eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv bash)"
```

### Instalar Gentle-ai: preparacion en Ubuntu

> No use esta guía para Ubuntu bajo WSL. Aunque WSL me encanta, [[gentle-ai]] tendrá problemas para inseminar todos los agentes. Trabaje bajo Powershell.

En el caso de Ubuntu: mismo caso, instalar linuxbrew primero, para que luego [[gentle-ai]] y engram se auto actualicen fácil.

```shell
sudo apt update

sudo apt install build-essential procps curl file git nodejs npm golang-go software-properties-common -y

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

echo 'eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv)"' >> $HOME/.bashrc

eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv)"
```

Probar si brew anda bien:

```shell
brew doctor
brew install btop # para testear
btop # se sale con letra q
whereis btop
```

Gentle-ai además usará gh (el cli de Github) para entender mejor lo que está pasando "arriba" antes de pushear, sobre todo durante los releases. De modo que agregaremos a github-cli. En Ubuntu:

```shell
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-key C99B11DEB97541F0

sudo apt-add-repository https://cli.github.com/packages

sudo apt install gh
```

## Ahora si: instalación de todo el ecosistema de Gentleman

Caso Linux:

```shell
brew tap Gentleman-Programming/homebrew-tap
brew install gentle-ai
brew install engram
```

y hacer seguido

```shell
brew upgrade gentle-ai
brew update && brew upgrade
brew upgrade engram
```

Ambos SO: correr `gh auth login`

Probar si engram anda, con `engram tui`, salir

Correr el comando

    [[gentle-ai]]

Ver el el resto de la instalación en

> Video: <https://www.youtube.com/watch?v=UoS_LP-PCG8&t=801s>

Caso Windows:

Por fin: Ahora Gente-ai tiene dependencias cumplidas, y varios agentes para el paso (multi):

*_Cerramos Opencode, Visual Code Editor, claude-cli, antigravity, etc_, cuestión que [[gentle-ai]] les modifique los system prompt. Y ejecutamos

    [[gentle-ai]]

En **Start installation**, las dependencias se deberían ver asi:

<img width="388" height="1083" alt="image" src="https://github.com/user-attachments/assets/45d10761-259a-41b1-840f-1c4465dae3c0" />

Además de instalar todo, seleccionar multi agente, si se quiere personalizar el ahorro


---
**Etiquetas:** #gentle-ai #instalacion #linuxbrew #windows #herramientas