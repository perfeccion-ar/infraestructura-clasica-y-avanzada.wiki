## Instalar OpenCode

Opencode se puede instalar

- En la terminal, llamando con `opencode-cli`
- Hay una versión desktop, llamando con `OpenCode`, `opencode-desktop`, o desde algún menú.
- E incluso puede correr en modo web - <https://opencode.ai/docs/web/> - muy útil para controlar un server remoto tipo OpenClaw. Ejemplo:

```shell
export OPENCODE_SERVER_USERNAME=Tony

export OPENCODE_SERVER_PASSWORD=UN_PASSWORD_COMPLICADO

opencode web --hostname 0.0.0.0
```

### En Arch

    yay opencode-desktop-bin

Si `opencode-desktop-bin` no está actualizado en paru o en yay, consultar las últimas versiones en <https://github.com/anomalyco/opencode/releases> e instalar manualmente desde AUR

    wget https://aur.archlinux.org/cgit/aur.git/snapshot/opencode-desktop-bin.tar.gz
    tar xvzf opencode-desktop-bin.tar.gz
    cd opencode-desktop-bin

Allí, se modifica el archivo `PKGBUILD`, y en la línea `pkgver=1.1.40` se cambia a la última versión, ej. `pkgver=1.1.42`.

    makepkg -i --skipinteg

Ya se lo puede llamar por `opencode-cli` o como `opencode-desktop`

### En Ubuntu / Ubuntu

```shell
    cd /tmp
    wget https://opencode.ai/download/stable/linux-x64-deb
    mv linux-x64-deb opencode-desktop-linux-amd64.deb
    sudo dpkg -i opencode-desktop-linux-amd64.deb
    
    # Si diera error el comando anterior, por falta de librerias
    # Luego el dpkg -i
    sudo apt-get -f install

    cd -
```

Se puede llamar incluso de WSL, al modo desktop

    [[OpenCode]]

Y al modo consola, que sirve para lanzarlo adentro de servers remotos, o adentro de
la terminal de Visual Code Editor, Antigravity, etc

    opencode-cli

Y recuerde instalar sus complementos (plugins). Ejemplo

    opencode plugin oc-plugin-vault-tec

<img width="1822" height="1312" alt="image" src="https://github.com/user-attachments/assets/145ecdcc-0c93-482c-813a-251fae3cbd4e" />

## Login

    opencode auth login

Loguearse es gratis. Saque cuenta, obtenga API, que sirve también para usar modelos gratis.

También un jefe, un amigo, puede darte su token API. Compra un monto específico, ej 20 usd
y todos usan de ahí.


---
**Etiquetas:** #instalacion #opencode #linux #wsl