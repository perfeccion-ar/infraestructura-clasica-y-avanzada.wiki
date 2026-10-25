Miniconda es un manejador de versiones de Python. Mantiene separadas librerías y distintas versiones de Python, apuntadas por variables de entorno.

> Miniconda es una versión liviana de Conda, una versión pensada más que todo para científicos, mucho más grande y con miles de paquetes para casi todo... como para trabajar desde una base en Antártida, sin Internet, por un año entero. Probablemente, **demasiado grande** para nuestros proyectos.

- Ver también: [Ejemplo con un proyecto completo con Miniconda, usado para tener aislado a Django](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/LXD,-Virtualhosts-y-Docker#como-instalar-miniconda-pip-y-un-django-de-prueba)

## ¿Cómo funcionan Conda / Miniconda? 

Nos mantienen separado el **Python del Sistema Operativo**, del **Python de nuestros proyectos**

Conda y Miniconda usan ambos el comando `conda`

Ejemplo, el comando `conda activate py3.12` nos reconfigurará la terminal para que el comando `python` vaya por ejemplo, siempre a `/home/$USER/miniconda3/envs/py3.12/bin/python`

Miniconda **protege** al Python del sistema operativo Linux, de instalación de librerías que podrían dañarlo. 

Cuando hablamos del "*python del sistema operativo*" nos referimos a `/usr/bin/python` (versión "la que traiga por defecto el Linux que he instalado). Es tradicionalmente, el Python al cual se le agregan librerias mediante apt-get (Ubuntu, Debian), pacman, yay (Archlinux), o pipx.

¿Y si necesito varias versiones de Python?

- Versiones viejas para proyectos viejos.
- Versiones nuevas para proyectos nuevos.

El problema es que si actualizamos el sistema operativo, actualizamos también al Python por defecto. Y los sistemas viejos podrían romperse, llamar a funciones que se tratan de otra forma, con distintos parámetros, etc. 

Miniconda es una solución simple, rápida y aislada.

> Otra opción para son los containers Docker. Pero Docker es una solución mucho más compleja, que distrae al programador, quien debe ponerse a estudiar temas que competen más que todo a Devops y a SREs, enfocados en proyectos grandes, CI/CD, y desempeño en Producción.

## Instalación en Windows

Siga la guía oficial, en https://docs.conda.io/projects/conda/en/stable/user-guide/install/windows.html

## Instalación en Ubuntu y Archlinux

Basado en https://docs.conda.io/projects/conda/en/stable/user-guide/install/linux.html

```shell
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
bash Miniconda3-latest-Linux-x86_64.sh
~/miniconda3/bin/conda init
source ~/.bashrc
pip install virtualenvwrapper
conda update conda
conda update --all
```

## Crear entornos virtuales con Miniconda

¿Qué nombre le pongo a mi entorno?

El que quiera

- Ejemplo 1: py3.12-proyecto-biblioteca
- Ejemplo 2: py3.12

Siendo el segundo, una agrupación de todo lo que yo quiera usar con Python 3.12 - si actualizo allí una librería, todos los proyectos que usen ese entorno acusarán el cambio.

Y siendo la primera opción mas atómica, más aislada: puedo dejar técnicamente, mi proyecto Biblioteca *para siempre* en Python 3.12 sin que ninguna otra instalación del sistema operativo lo afecte. 

Entonces, siguiendo el ejemplo, si nos hemos decidido en efecto, por Python 3.12, bajo el nombre cortito `py3.12`

```
conda create -n py3.12 Python=3.12
```

Cuando termine, activamos nuevo nuevo entorno virtual:

```
conda activate py3.12
```

A partir de ahora nuestra sesión de terminal usará `/home/$USER/miniconda3/envs/py3.12/bin/python` como el `python`por defecto.

¡Adelante, compruebelo! Escriba 

- `which python`

> Si la respuesta es `/bin/python`, o `/usr/bin/python` o `/usr/bin/python3`, tiene un error en los pasos anteriores.

Si en cambio dice `/home/$USER/miniconda3/envs/py3.12/bin/python`, ya tenemos nuestro Python 3.12 totalmente aparte del sistema operativo.

Supongamos ahora que quisiéramos programar un sistema en Streamlit, el framework más fácil de usar para quienes no saben nada de Javascript ni de Frontend.

```shell
pip install streamlit
```

Eso es todo. Recuerde **cada vez que arranque una nueva terminal**, y quiera hacer andar el proyecto, invocar nuevamente

    conda activate py3.12 

## IDEs

No olvide informar a VSCode o a sus IDEs, del nuevo entorno, abajo a la derecha. 

<img width="932" height="756" alt="image" src="https://github.com/user-attachments/assets/d13b1dc3-4e0f-4bd3-a11c-a18f921658e3" />
