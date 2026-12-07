
> (2024) Pancutan - https://about.me/elbunker

Relacionado: otro skill que deberían saber manejar todo Sysadmin: https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/Docker-Debug-paso-a-paso

Expuesto en conferencia **Suckless scripting** - *Con Bash trabajamos y nos divertimos* - [Sábado 12 de octubre de 2024 para /var/mdz, Campus Barcala](https://docs.google.com/presentation/d/1B9JpC7eAKHpGicATZOaPUS5fOfBhiTnC/edit?usp=sharing&ouid=109031625076744985252&rtpof=true&sd=true)

> Recomendado: vea primero este video de Fernando Leiva: [Desde cero #13 - ¡Aprendemos a hacer scripts!](https://www.youtube.com/watch?v=ba4G8FGvK2o)

Programar en Bash es necesario para automatizar montones de tareas en servidores Linux. Pero tiene una sintaxis complicada en relación con los nuevos lenguajes. Un buen debugger como Bashdb puede ayudarnos en el proceso. Y conectado al plugin Bash Debug de VSCode, puede incluso ser una experiencia bastante divertida.

<div align="center">
<img src="https://github.com/user-attachments/assets/b2651be6-90ad-4554-a3d5-aed663889db8" width="50%">
</div>

## Instalación

Para instalar puede usarlo desde Docker, o compilarlo desde las fuentes.

En el caso de Docker

Si solo quiere probar, y tiene Docker, puede hacer antes

    docker run -it --rm --name ejemplo-bashdb ubuntu:24.04 bash

En mi caso, prefiero tenerlo disponible en las distribuciones que uso habitualmente:

### Archlinux

Bashdb ya está en AUR, pero hasta la versión 5.0 procedente del viejo repo de bashdb.sourceforge.net

Si quiere tener la última versión:

    pacman -S texinfo autoconf automake base-devel libtool git
    yay pod2man

> Si no tiene yay, [instale desde aquí](https://itsfoss.com/install-yay-arch-linux/).

### Ubuntu

```shell
sudo apt-get install texinfo autoconf automake build-essential libtool git
```

### Compilar Bashdb

<div align="center">
<img src="https://github.com/user-attachments/assets/ed2b1ad0-946b-4a98-b43c-3acdebd242f0" width="50%">
</div>

Si ya cumplimos con todas las dependencias anteriores, podemos seguir con la compilación.

¿Por qué compilar?

- Porque no hay binarios precompilados. Bashdb se encuentra enlazado dinámicamente a la versión de Bash que usted tenga. 
- Porque Bashdb no viene como paquete en Ubuntu. Y en versiones nuevas (ej:  Ubuntu 24.04), no compila bien desde su fuente original y desmantenida, en https://bashdb.sourceforge.net
- En el caso de Archlinux, bashdb está en AUR. Pero tiene el mismo problema: su PKGBUILD apunta al viejo sourceforge, con soporte solo hasta Bash 5.0. Si usted tiene Arch, probablemente ya tenga Bash 5.2 o superior.

Entonces: ignorar fuentes de Sourceforge y, en cambio, clonar y compilar desde Github.

**Atención a la rama**: hay para todas las versiones de Bash. Haga `bash --version` para saber su propia versión de Bash.

    git clone https://github.com/rocky/bashdb/
    cd bashdb

Ver todas las ramas

    git branch -a

Ejemplo

```shell
$ bash --version
GNU bash, version 5.0.17(1)-release (x86_64-pc-linux-gnu)
```

Entonces, en ese caso, tras clonar el repo, usted debería switchear de rama

```shell
$ git switch bash-5.0
```

Si usa Arch, preste atención a correr `bash --version` y a switchearse a la última rama disponible. Al momento de la redacción de este documento, tanto Bash como Bashdb están en versión 5.2

¿Ya eligió su rama? ¡Pues a compilar!

```shell
./autogen.sh
make
sudo make install
```

## Pre configuración

Algunas variables para que Bashdb sea mas fácil de usar

```shell
echo "set autolist on" > ~/.bashdbinit
echo "set listsize 20" >> ~/.bashdbinit
echo "alias bashdb='bashdb -x ~/.bashdbinit'" >> ~/.bashrc
source ~/.bashrc
```

Como usarlo:

```shell
bashdb ./tonto_script_se_mas_divertido.bash
```

> Nota: Si tuviéramos que correr un script con sudo, no podremos "ver" desde nuestro usuario las variables de entorno del root, de modo que lo corremos así:

sudo bashdb -x ~/.bashdbinit ./tonto_script_se_mas_divertido.bash


## Control de flujo

```shell
n       - next
s       - step to next line
l       - show local lines, press l again to scroll down
restart - reruns bashscript, it re-loads it prior to execution.
```

Mostrar variables

```shell
set -o posix; set        - Mostrar TODAS las variables disponibles del sistema
                           Ejemplo: USER, PATH, HOSTNAME, JAVA_HOME, etc
env, printenv            - Mostrar solo las variables de entorno del shell actual
p o print $VAR           - Mostrar el contenido de algúna variables, ejemplo, $HOSTNAME
```

Breakpoints

```shell
b <line num>             - Set breakpoint
c                        - Continuar hasta alcanzar breakpoint
info b                   - Listar todos los breakpoints
d <line #>               - Borrar breakpoint de la linea #
```

Mas cosas

```shell
eval - evaluate some custom command, ex: eval echo hi
shell - launch a sub-shell in the middle of execution, this is handy for manipulating variables
```

Ejemplo debuggeando un script de limpieza, bajo Byobu

<div align="center">
<img src="https://github.com/user-attachments/assets/2eacea48-06a6-4199-b415-f7af537ffb5f" width="100%">
</div>

## Configurarlo adentro de VSCODE

<div align="center">
<img src="https://github.com/user-attachments/assets/6c46b02e-50f7-437c-96eb-56c84f47e61c" width="100%">
</div>

Para debuggear fácilmente desde Vscode, bashdb debe estar instalado. Lo mismo el paquete shellcheck (ej: sudo apt-get install shellcheck) para tener un lintern (inspección de código).

<div align="center">
<img src="https://github.com/user-attachments/assets/6b6adfa6-059b-4fdd-a1a2-3fed3a06a6bf" width="50%">
</div>

Luego, se debe generar un  launch.json como dice la documentación del plugin "Bash Debug" en https://marketplace.visualstudio.com/items?itemName=rogalmic.bash-debug

Es decir, básicamente, generar un launch.json

<div align="center">
<img src="https://github.com/user-attachments/assets/17f8ab81-7d5a-4868-a720-d421ab4dcac5" width="50%">
</div>

Ese archivo se auto generará en .vscode/launch.json - su contenido debería ser parecido a esto:

```json
{
    // Use IntelliSense para saber los atributos posibles.
    // Mantenga el puntero para ver las descripciones de los existentes atributos.
    // Para más información, visite: https://go.microsoft.com/fwlink/?linkid=830387
    "version": "0.2.0",
    "configurations": [
        {
            "type": "bashdb",
            "request": "launch",
            "name": "Bash-Debug (type in script name)",
            "cwd": "${workspaceFolder}",
            "program": "${command:AskForScriptName}",
            "args": []
        },
        {
            "type": "bashdb",
            "request": "launch",
            "name": "Bash-Debug (select script from list of sh files)",
            "cwd": "${workspaceFolder}",
            "program": "${command:SelectScriptName}",
            "args": []
        },
        {
            "type": "bashdb",
            "request": "launch",
            "name": "Bash-Debug (hardcoded script name)",
            "cwd": "${workspaceFolder}",
            "program": "${workspaceFolder}/path/to/script.sh",
            "args": []
        },
        {
            "type": "bashdb",
            "request": "launch",
            "name": "Bash-Debug (simplest configuration)",
            "program": "${file}"
        },
        { //ejemplo debugging pasando ruta al script y parámetros
            "type": "bashdb",
            "name": "fullname.bash con parametros", 
            "request": "launch",
            "program": "/home/s/Insync/sergio@eim.esc.edu.ar/Google Drive/Mochila/Trucos/Shell/fullname-cuit-leiva/fullname.bash",
            "args": [
                "23180414",
            ],
            "cwd": "/home/s/Insync/sergio@eim.esc.edu.ar/Google Drive/Mochila/Trucos/Shell/fullname-cuit-leiva/",
            "env": {},
        }
    ]
}
```

Aproveche especialmente la última de las configuraciones aquí presentes: aquella en la que se le puede pasar parámetros:

<div align="center">
<img src="https://github.com/user-attachments/assets/33ceeff5-d030-4f6c-92d3-b98f8084ea50" width="100%">
</div>

## ¿Y cuando estoy remoto?

- VSCODE funciona muy bien desplegado remoto mediante el plugin SSH
- Vim tiene muy buen soporte. Mejor aún lo tiene Neovim, y aún mucho más completo lo tiene LunarVim

<hr>

Eso es todo: happy debugging!

Sergio Alonso - sergio@eim.esc.edu.ar