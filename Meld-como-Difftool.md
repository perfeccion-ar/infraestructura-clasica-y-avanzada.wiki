# Meld como difftool en Git, Lazygit y TIG

> Copyleft Sergio Alonso - <https://about.me/elbunker>

Este manual describe cómo configurar **meld** para comparar commits, ramas y tags con una sola tecla (`x`) desde **Lazygit** y **tig**. 

## Resultado esperado

| Dónde estás                                                     | Tecla | Qué abre en meld                                 |
| --------------------------------------------------------------- | ----- | ------------------------------------------------ |
| Lazygit: commits (panel 4)                                      | `x`   | Diff completo del commit contra su padre         |
| Lazygit: commits dentro de una rama o tag (Enter sobre la rama) | `x`   | Diff completo del commit contra su padre         |
| Lazygit: Reflog (panel 4, pestaña Reflog)                       | `x`   | Diff completo de esa entrada contra su padre     |
| Lazygit: archivos modificados (panel 2)                         | `x`   | Archivo seleccionado contra `HEAD` (o contra vacío si es nuevo) |
| Lazygit: archivos de un commit                                  | `x`   | Diff de un solo archivo                          |
| Lazygit: ramas locales (panel 3)                                | `x`   | Rama seleccionada contra la rama actual (`HEAD`) |
| Lazygit: ramas remotas (panel 3)                                | `x`   | Rama remota seleccionada contra `HEAD`           |
| Lazygit: tags (panel 3)                                         | `x`   | Tag seleccionado contra `HEAD`                   |
| tig: vistas `main` y `diff`                                     | `x`   | Diff completo del commit contra su padre         |
| tig: vista `refs` (ramas y tags)                                | `x`   | Referencia seleccionada contra `HEAD`            |
| tig: vista `diff`, cursor sobre un archivo                      | `F`   | Diff de un solo archivo                          |

> Se usa `x` (minúscula) porque `d` y `D` ya tienen funciones propias en Lazygit (por ejemplo, borrar ramas o el menú de reset en el panel Files). En tig, `X` está asignada a mostrar el ID del commit.

## 1. Requisitos

Se deben instalar meld, git, lazygit y tig.

```bash
# Arch Linux
sudo pacman -S meld git lazygit tig

# Ubuntu / Debian
sudo apt install meld git tig
# lazygit: ver https://github.com/jesseduffield/lazygit#installation
```

## 2. Configurar git para usar meld

Estos comandos escriben en `~/.gitconfig` sin modificar el resto de la configuración existente.

```bash
git config --global diff.tool meld
git config --global difftool.prompt false
```

Para verificarlo, ejecutar dentro de cualquier repositorio:

**Si todavía no se ha comiteado**

```bash
git difftool -d
```

Si se quiere comparar **contra el último commit**

```bash
git log
```

Se escoge un hash, ejemplo 3459022264a3956d7713be92f71e2da10a7a0297

```bash
git difftool -d 3459022264a3956d7713be92f71e2da10a7a0297
```

Hasta acá venimos bien. Pero donde se pone laborioso es cuando queremos volver en el tiempo, o mirar en otras ramas, el remote, el reflog, etc

Lo que podemos hacer, entonces, es explorar con LazyGIT o con TIG, y **lanzar** el diff a Meld!

Es decir, de esto

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/3b51a32f-be88-4f3d-9790-58d05e13e6aa" />

A pulsar `x` y presentarlo así

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/7e227025-4667-4f5c-add6-01dbf7c7b991" />

Y pulsar `Enter` y tenerlo así

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/fbd0fc38-f037-43b1-aabc-5cdecc7eb0b7" />



## 3. Configurar Lazygit

El archivo es `~/.config/lazygit/config.yml`.

### Si el archivo no existe (o está vacío)

```bash
mkdir -p ~/.config/lazygit

cp ~/.config/lazygit/config.yml ~/.config/lazygit/config.yml.bak

cat > ~/.config/lazygit/config.yml <<'EOF'
customCommands:
  - key: "x"
    context: "commits"
    command: "git difftool -y -d {{.SelectedLocalCommit.Sha}}^!"
    description: "View full commit diff in Meld"
    output: none
  - key: "x"
    context: "commitFiles"
    command: "git difftool -y {{.SelectedLocalCommit.Sha}}^! -- {{.SelectedCommitFile.Name}}"
    description: "View single file diff in Meld"
    output: none
  - key: "x"
    context: "localBranches"
    command: "git difftool -y -d {{.SelectedLocalBranch.Name}} HEAD"
    description: "Diff selected branch vs current branch in Meld"
    output: none
  - key: "x"
    context: "remoteBranches"
    command: "git difftool -y -d {{.SelectedRemoteBranch.RemoteName}}/{{.SelectedRemoteBranch.Name}} HEAD"
    description: "Diff selected remote branch vs current branch in Meld"
    output: none
  - key: "x"
    context: "tags"
    command: "git difftool -y -d {{.SelectedTag.Name}} HEAD"
    description: "Diff selected tag vs current branch in Meld"
    output: none
  - key: "x"
    context: "files"
    command: "~/.config/lazygit/meld-path.sh {{.SelectedPath | quote}}"
    description: "Diff selected file vs HEAD in Meld"
    output: none
  - key: "x"
    context: "subCommits"
    command: "git difftool -y -d {{.SelectedSubCommit.Sha}}^!"
    description: "View full commit diff in Meld"
    output: none
  - key: "x"
    context: "reflogCommits"
    command: "git difftool -y -d {{.SelectedReflogCommit.Sha}}^!"
    description: "View full commit diff in Meld"
    output: none
EOF
```

Es necesario reiniciar Lazygit para que lea los cambios.

### Script auxiliar para el panel Files (panel 2)

El comando de `files` llama a un script, porque la lógica es demasiado larga para escribirla en YAML. Debe crearse **antes** de usar `x` en ese panel:

```bash
mkdir -p ~/.config/lazygit
cat > ~/.config/lazygit/meld-path.sh <<'EOF'
#!/usr/bin/env bash
# Open meld in directory mode for a file or directory selected in lazygit's Files panel.
# - Tracked file: git difftool against HEAD (edits in meld are written back).
# - Directory, root, or untracked file: snapshot of HEAD (left) vs. working tree
#   including untracked, non-ignored files (right). Read-only comparison.
set -u
p="${1:-.}"
case "$p" in ""|/) p=.;; esac
MELD="${MELD:-meld}"

if [ -f "$p" ] && git ls-files --error-unmatch -- "$p" >/dev/null 2>&1; then
  exec git difftool -y -d HEAD -- "$p"
fi

top=$(git rev-parse --show-toplevel) || exit 1
cd "$top" || exit 1
t=$(mktemp -d) || exit 1
trap 'rm -rf "$t"' EXIT
mkdir "$t/HEAD" "$t/working-tree"
{ git archive HEAD -- "$p" | tar -x -C "$t/HEAD"; } 2>/dev/null
git ls-files -z --cached --others --exclude-standard -- "$p" |
  xargs -0 -r cp --parents -t "$t/working-tree" 2>/dev/null
"$MELD" "$t/HEAD" "$t/working-tree"
EOF
chmod +x ~/.config/lazygit/meld-path.sh
```

Comportamiento:
- **Archivo versionado:** `git difftool -y -d HEAD -- <archivo>`. Los cambios hechos en meld se escriben de vuelta.
- **Directorio, raíz (`/`) o archivo nuevo:** compara una copia de `HEAD` contra el árbol de trabajo, incluidos los archivos nuevos y excluidos los ignorados por `.gitignore`. Es una comparación de solo lectura: los cambios hechos en meld no se guardan.

### Contexto por panel

Lazygit trata cada lista como un contexto distinto. Al entrar a una rama con Enter, la lista de commits es `subCommits` (no `commits`), y el reflog es `reflogCommits`. Por ello existe una entrada para cada uno.

### Ramas remotas y tags (panel 3)

El panel 3 tiene varias pestañas (`]` y `[` permiten cambiar entre ellas): ramas locales, remotos y tags. La tecla `x` funciona en las tres:

- **Remotes:** primero se debe pulsar `f` (Fetch) para actualizar la información del remoto. Luego, `Enter` sobre el remoto muestra sus ramas, y `x` sobre una de ellas la compara contra la rama actual (`HEAD`).
- **Tags:** `x` sobre un tag lo compara contra la rama actual (`HEAD`).

Por ejemplo, si quiero actualizar mi rama en curso, en vez de hacer `git pull` o `git pull --rebase origin/main (mi rama local)` a ciegas, en su lugar puede abrir Lazygit, hacer fetch y comparar con cuidado

Esto se hace pulsando 3, luego click en Remotes, luego pulsar f (Fetch), y dar enter en `origin`. Así podrá enviar a Meld también esas diferencias, y elegir la estrategia de mergeo (git merge origin/master, o git rebase origin/master) con cuidado.

<img width="484" height="72" alt="image" src="https://github.com/user-attachments/assets/a9e82931-8003-4b1d-ad62-f69a33c69359" />

<img width="1013" height="544" alt="image" src="https://github.com/user-attachments/assets/d455991a-b672-4271-b1e2-1486118364c1" />


## 4. Configurar tig

Si prefiere tig, aunque es mas limitado, puede también configurarlo para mandar todo a Meld

El archivo es `~/.config/tig/config`.

### Si el archivo no existe

```bash
mkdir -p ~/.config/tig
cat > ~/.config/tig/config <<'EOF'
# Commit: full commit diff against its parent
bind main x !git difftool -y -d %(commit)^!
bind diff x !git difftool -y -d %(commit)^!
# Local branches, remote branches and tags: diff against current branch
bind refs x !git difftool -y -d %(refname) HEAD
# Single file diff of the commit (cursor on a file in the diff view)
bind diff F !git difftool -y %(commit)^! -- %(file)
EOF
```

### Si ya existe un archivo

Agregar las líneas al final, sin borrar el contenido existente:

```bash
cp ~/.config/tig/config ~/.config/tig/config.bak
cat >> ~/.config/tig/config <<'EOF'

# Meld comparisons
bind main x !git difftool -y -d %(commit)^!
bind diff x !git difftool -y -d %(commit)^!
bind refs x !git difftool -y -d %(refname) HEAD
bind diff F !git difftool -y %(commit)^! -- %(file)
EOF
```

### Notas sobre tig

- Las ramas locales, las remotas y los tags comparten la vista `refs` (tecla `r`). Una sola línea cubre los tres casos.
- Para ver el reflog con `x`, abrir `tig --walk-reflogs`, que utiliza la vista `main`.
- `F` solo funciona si el cursor está dentro del bloque de un archivo en la vista `diff`.

## 5. Uso

**Lazygit**

1. Pulsar el número para ir al panel deseado (3 para ramas y tags, o 4 para commits y reflog).
2. Seleccionar el elemento pulsando cursor ↑ o cursor ↓.
3. Pulsar `x`.

Opcionalmente, presionar Enter si quiere meterse (Ejemplo, está en 3, rama feature y quiere inspeccionar main)

También está configurado `x` para Remote, Tag y Fetch

**tig**

1. Abrir `tig` (o `tig refs` para ramas y tags).
2. Seleccionar el commit o la referencia.
3. Pulsar `x` (diff completo) o, en la vista `diff`, `F` para un solo archivo.

## 6. Variantes útiles

Para ver solo lo que cambió en la otra rama desde que se separó de la actual (como en un pull request), se utilizan tres puntos en lugar de `HEAD` como segundo argumento:

```text
git difftool -y -d <rama>...HEAD
```

En Lazygit se escribe así dentro de `command:`:

```yaml
command: "git difftool -y -d {{.SelectedLocalBranch.Name}}...HEAD"
```

## 7. Solución de problemas

| Síntoma                                         | Causa probable                                          | Solución                                                                             |
| ----------------------------------------------- | ------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| `x` no hace nada en Lazygit                     | El panel es otro contexto (por ejemplo `subCommits`)    | Revisar el Command log y agregar una entrada con ese `context`                       |
| Lazygit muestra un error de template            | Nombre de variable incorrecto para la versión instalada | Revisar las variables en la documentación de custom commands de la versión instalada |
| Se abre una ventana de selección de herramienta | Falta `diff.tool`                                       | Repetir la sección 2                                                                 |
| Lazygit tarda en volver tras cerrar meld        | `output: terminal`                                      | Cambiarlo a `output: none`                                                           |
| `F` en tig no hace nada                         | El cursor no está sobre un archivo                      | Mover el cursor a una línea del bloque de un archivo                                 |
| Se abre un menú de descarte o reset en Lazygit | Se pulsó `d` o `D`, o el foco está en el panel Files | Usar `x` y verificar que el foco esté en el panel correcto |

Versiones utilizadas: Lazygit 0.66.1 y tig 2.6.1.
