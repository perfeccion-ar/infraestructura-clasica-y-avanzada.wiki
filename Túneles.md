> Relacionado: [Túneles, aplicado con MySQL](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/Tuneles,-aplicados-a-MySQL)

## Referencia rápida de túneles

En el Bunker en lugar de VPNs, usamos SSH, DMZ y bastiones.

Algunos ejemplos

Lado derecho: ejemplo de `~/.ssh/config`

- Varios ejemplos para acceder por ssh, psql, curl, w3m, firefox, Dbeaver

Lado izquierdo
- Como entrar al menos a los servicios SSH, con un simple enter por LazySSH

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/ed5a482a-a38f-4a7c-8408-20082231dbba" />

Entendiendo ese concepto (consumir solo nosotros cosas que estén adentro o detrás del bastión, como nuestra VPS de alumno), **podemos hacer cosas más avanzadas**, como

- No depender en lo absoluto de una sospechosa VPN comercial para salir de nuestra máquina HACIA máquinas remotas
- Publicar cosas al exterior que estén en nuestra máquina local, sin depender de una ip real ni de servicios pagos como Ngrok, ni Cloudflare tunnels: solo nuestra VPS proxeandonos.
- Usar varios servicios internos, como bases de datos, e incluso el [Kubernetes de los alumnos](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/Kubernetes#conexi%C3%B3n-al-cluster).

# Guía práctica de port forwarding con LazySSH

## Objetivo

En esta guía vamos a aprender a crear túneles SSH con LazySSH usando las tres modalidades disponibles:

- **Local**: permite acceder desde nuestra computadora a un servicio disponible desde la VPS.
- **Remote**: permite acceder desde la VPS a un servicio que corre en nuestra computadora.
- **Dynamic**: convierte la VPS en la salida de un proxy SOCKS.

También vamos a distinguir los dos modos de ejecución:

- **Only forward**: crea solamente el túnel, sin abrir una terminal remota.
- **Forward + SSH**: crea el túnel y, al mismo tiempo, abre una terminal en la VPS.

LazySSH es optativo. Funciona como una interfaz para el cliente OpenSSH instalado en el sistema. Por eso, cada ejercicio incluye también el comando `ssh` equivalente.

## Escenario utilizado

Para los ejemplos vamos a suponer que:

- **Equipo local**: nuestra computadora personal.
- **Servidor SSH**: la VPS de práctica provista para el curso.
- **Nombre de la conexión en LazySSH**: `bunker4-bastion`.

Antes de comenzar, cada alumno debe

- generar una llave pública con `ssh-keygen -t ed25519` y dármela (sergio@eim.esc.edu.ar) para que se la publique
  - en su usuario del container Bastión del Proxmox.
  - en el root de la VPS/Container que se le asigna al principio del cursado.
- tener el siguiente bloque en el archivo `~/.ssh/config` de su computadora:

```sshconfig
Host bunker4-bastion
    HostName bunker4.perfeccion.ar
    User alumno
    Port 10224
```

En esta configuración:

- `Host bunker4-bastion` define el alias que vamos a utilizar en LazySSH y en los comandos `ssh`.
- `HostName bunker4.perfeccion.ar` indica el nombre real del servidor. Es en realidad, el dominio que apunta a la ip de la escuela.
- `User alumno` establece el usuario remoto en el container Bastión.
- `Port 10224` indica que el modem de la escuela escucha en el puerto `10224`, en lugar del puerto predeterminado `22` y reenvía hacia el container Bastión. 

Es recomendable comprobar los permisos del archivo:

```bash
chmod 600 ~/.ssh/config
```

Luego prueben la conexión antes de comenzar con los túneles:

```bash
ssh bunker4-bastion
```

Si este comando funciona, LazySSH tamvién podrá usar la misma entrada y no será necesario repetir el nombre del servidor, el usuario ni el puerto en cada forwarding.

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/f34b5bc5-fdc6-4d91-a964-ce60a1a42ca2" />

¿Ya pudo entrar a su usuario en el Bastión? 

Vamos a algo más avanzado: si pulsan f (Forwarding), tenemos:

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/1f7316f1-7dfa-4af4-9f95-6796516b0c8c" />

y además

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/1395f93f-c489-42a9-b3f5-6749a6201e03" />

Veamos para que sirve todo eso:
---

## 1. Local forwarding


El forwarding local se utiliza para acceder **desde nuestra computadora**:

- A un servicio que se encuentra en el bastión (lo llamaremos Salto 1)
- A un servicio que se encuentra en otra máquina accesible desde ella (lo llamaremos Salto 2)

<img width="100%" alt="salto hiperespacial" src="https://github.com/user-attachments/assets/23e8e4d2-70b9-4ace-821c-4cf839797ac1" />


### Ejemplo Salto 1: acceder a un servicio escondido en el bastión. 

Por supuesto, **los bastiones no son para alojar aplicaciones web**. Son una zona desmilitarizada, una DMZ, un puesto de guardia, una zona de frontera donde no tenemos permisos de root.

Pero me sirve este ejemplo para ilustrar en forma didáctica que *tenemos acceso, aunque sea solo por ssh*, y que por ahí podemos tunelear cosas locales... y cosas que están más adentro de la red.

Supongamos que hemos entrado al bastión así

    ssh bunker4-bastion

(si hemos seteado las líneas anteriores en `~/.ssh/config`)

O así

    ssh -p 10224 sergio@bunker4.perfeccion.ar    

Y una vez en el bastión, hemos levantado un servicio simple, tipo

    python3 -m http.server 8080

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/44b6136c-f117-4a54-b8ec-e28bb2685752" />

Aquí se ve que hemos llegado al bastión por el puerto para alumnos, por ssh, mediante el puerto 10224, y hemos levantado un servicio http en el puerto 8080

> Solo el root puede servicios por abajo del 1024 (ejemplo, el 80)

Pero para llegar hasta ese puerto 8080 hay que atravesar el Modem, el Router Mikrotik, el Host Proxmox, y finalmente el bastión! 😁 - no, ni modo. No se llega directo desde Internet. 

> Y eso que `python3 http.server 8080` escucha en el 0.0.0.0 del bastión ("todas las interfaces"), porque normalmente los servicios escuchan en localhost, 127.0.0.1 (típicamente, las bases de datos)

En definitiva, no se puede acceder a ese 8080 directamente desde Internet. 

¡Pero! Si tenemos acceso acceso por SSH, podemos tunelearnos vía SSH a ese puerto HTTP:

<img width="100%" alt="tunel simple" src="https://github.com/user-attachments/assets/a6a18777-a2ea-4bc1-849e-cd7774569faf" />

## Ejemplo Salto 2

Ahora bien, la idea no es publicar cosas en el bastión. Es más útil como una DMZ, y como no tenemos root, no podremos hacer gran cosa. ¿O sí?

[Como dijimos, cada padawan recibe su container LXC en el Proxmox](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki#containers-lxd-de-los-alumnos). Y allí es root. Puede llegar a través de la [interface web PVE](https://bunker4.perfeccion.ar:10050), o a través de SSH, que nos brinda muchas otras ventajas. Ejemplo en dos saltos, a través del bastión:

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/8c1a7c8b-4558-4d6f-8d23-d883c981cd6c" />

Esto requiere de tener una sesión con el administrador, y de poner

- Su llave pública, la de su equipo personal, en su usuario del bastión, y también en el root de su VPS/container
- La VPS/Container debe tener también la llave pública del usuario del bastión

> [Hay varios videos sobre esto en el grupo](https://www.youtube.com/playlist?list=PLVf-PS-3T0AcRqv_qtV3DjdifAP-A_BVc).

Entonces, simplemente podemos llegar al puerto SSH de la VPS/Container:

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/66f29a32-54fe-4e41-b3f5-5dc48f9cbf0b" />

¿Se puede hacer más fácil?

Si, si en `~/.ssh/config` agrega

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/db695e88-6001-4f7c-91f9-f091e739d73c" />

Simplemente se puede llegar así, con un solo comando:

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/ae43f421-38bb-4c6c-84ec-61e693699d47" />


### Variante: acceder a una base de datos

En el Proxmox del colegio tenemos varios servicios útiles para los alumnos. Docker Swarm, VMs, [Kubernetes](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/Kubernetes#conexi%C3%B3n-al-cluster), e incluso un PostgreSQL ubicado en el container `10.10.153.13` puerto `5432`

Ese PostgreSQL por supuesto es para consumo interno, de container a container.

Pero es muy común que querramos accederlo desde una interface más amable, como DBeaver.
 
El comando equivalente sería:

```bash
ssh -N -L 127.0.0.1:50001:10.10.153.13:5432 bunker4-bastion
```

Si no tenemos DBeaver, desde nuestra computadora podríamos conectarnos con el cliente de consola `psql`. Algo así:

```bash
psql -h 127.0.0.1 -p 50001 -U usuario -d basedatos
```

Aunque el cliente se conecta a `127.0.0.1:50001`, el destino real es `10.10.153.13:5432`, alcanzado a través del Bastión.

### Atajos y alias para poner en `~/.ssh/config`

Felicitaciones: ya habiendo entendido lo anterior, puede copiar y adaptar mi configuración:

```
## Tuneles Bunker 4

# ssh bunker4-bastion
Host bunker4-bastion
    HostName bunker4.perfeccion.ar
    User sergio
    Port 10224
    
    # Requieren que el comando `ssh bunker4-bastion` esté corriendo:
    #
    # Túnel para llegar al puerto 5432 del container con PostgreSQL, vía DBeaver, pgAdmin4, o por consola:
    # - psql -h 127.0.0.1 -p 50001 -U postgres -d postgres
    LocalForward 127.0.0.1:50001 10.10.153.13:5432

    # Túnel para llegar por http al python3 -m http.server de prueba que dejé en sergio02
    # - curl 127.0.0.1:50002
    LocalForward 127.0.0.1:50002 10.10.153.16:8000
    
# Ya no hace falta ir por el puerto 50000, es un ProxyJump, solo hacer
# ssh bunker4-sergio02
Host bunker4-container-sergio02
    HostName 10.10.153.16
    User root
    Port 22
    ProxyJump bunker4-bastion

```

Y así de fácil se conecta desde una máquina local al PostgreSQL para alumnos.

Solo requiere que el comando `ssh bunker4-bastion` esté activo

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/9db64f9c-5f90-4174-8dbf-4994c9135e81" />


---

## 2. Remote forwarding

El forwarding remoto funciona en el sentido contrario: crea un puerto en la VPS que conduce hacia un servicio disponible desde nuestra computadora.

En OpenSSH corresponde a la opción:

```text
-R
```

### Ejemplo: permitir que **la VPS** acceda a un servicio web de nuestra PC.

Esto es muy útil, si se tiene algo de imaginación. Por ejemplo en la VPS puede haber un servicio web... pero que el verdadero backend no está allí, sino en otro lado. Es parecido a lo que hace Cloudflare cuando proxea un dominio hacia otro lado. 

Primero, en nuestra computadora, levantamos un servidor web:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Luego completamos LazySSH de esta manera:

| Campo | Valor |
|---|---|
| **Type** | `Remote` |
| **Port** | `9000` |
| **Host** | `localhost` |
| **Host Port** | `8000` |
| **Bind Address** | `127.0.0.1` |
| **Mode** | `Only forward` |

Esto equivale aproximadamente a:

```bash
ssh -N -R 127.0.0.1:9000:localhost:8000 bunker4-bastion
```

Ahora, desde una terminal dentro de la VPS, podemos ejecutar:

```bash
curl http://127.0.0.1:9000
```

El recorrido es:

```text
VPS:9000 → túnel SSH → nuestra PC → localhost:8000
```

Por supuesto si en vez de ese modesto curl, como dijimos, hubiera un Nginx Proxy Manager, podríamos re encausar el tráfico hacia nuestra casa. Esto tiene varias utilidades, si se sabe aprovecharlas.

<img width="50%" alt="image" src="https://github.com/user-attachments/assets/ae887143-4571-41b4-82d7-dd2c3900ea66" />

---

## 3. Dynamic forwarding

El forwarding dinámico crea un proxy SOCKS en nuestra computadora. A diferencia de los tipos Local y Remote, no establece un único destino fijo: cada aplicación que use el proxy puede solicitar una conexión diferente.

En OpenSSH corresponde a la opción:

```text
-D
```

Completen el formulario así:

| Campo | Valor |
|---|---|
| **Type** | `Dynamic` |
| **Port** | `1080` |
| **Host** | No se utiliza |
| **Host Port** | No se utiliza |
| **Bind Address** | `127.0.0.1` |
| **Mode** | `Only forward` |

El comando equivalente es:

```bash
ssh -N -D 127.0.0.1:1080 bunker4-bastion
```

El proxy SOCKS queda escuchando en **nuestra** computadora, en:

```text
127.0.0.1:1080
```

### Prueba desde la terminal

Podemos enviar una petición a través del proxy con:

```bash
curl --proxy socks5h://127.0.0.1:1080 https://ifconfig.me
```

El servicio debería detectar la dirección IP pública de la VPS, en lugar de la IP pública de nuestra conexión local.

La letra `h` de `socks5h` hace que la resolución DNS también se realice a través del proxy. Esto evita que la consulta DNS se resuelva directamente desde nuestra red local.

Este truco tiene especial relevancia, para usar como nuestra VPN de salida propia. Si tenemos por ejemplo una VPS o un server contratado afuera... vea este ejemplo usando la ip del server productivo que usamos en el Taller:

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/171a9a13-b6ac-4530-8758-2f9368a97589" />


### Configuración en Firefox

En la configuración manual del proxy indiquen:

```text
SOCKS Host: 127.0.0.1
Port:       1080
SOCKS v5
```

También es conveniente activar la opción equivalente a:

```text
Proxy DNS when using SOCKS v5
```

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/d895874e-b529-4e84-a067-d8fda2a30be3" />


> **Advertencia:** no usen `0.0.0.0` como Bind Address para un proxy SOCKS salvo que sepan exactamente por qué lo necesitan. De lo contrario, podrían dejar el proxy disponible para otros equipos de la red.

---

## 4. Diferencia entre los modos

Los tres tipos de forwarding pueden utilizarse con cualquiera de los dos modos.

| Modo | Qué hace |
|---|---|
| **Only forward** | Mantiene el túnel sin abrir un shell remoto. Se aproxima al uso de `ssh -N`. |
| **Forward + SSH** | Mantiene el mismo túnel y además abre una terminal interactiva en la VPS. |

Por ejemplo, un forwarding local con **Only forward** equivale aproximadamente a:

```bash
ssh -N -L 127.0.0.1:9000:localhost:8080 bunker4-bastion
```

El mismo forwarding con **Forward + SSH** equivale a:

```bash
ssh -L 127.0.0.1:9000:localhost:8080 bunker4-bastion
```

La redirección de puertos es la misma. La diferencia es que el segundo comando también abre una terminal dentro de la VPS.

---

## 5. Cuadro comparativo

| Tipo | Puerto que escucha | Destino | Uso habitual |
|---|---|---|---|
| **Local** | En nuestra computadora | Un servicio visto desde la VPS | Acceder a bases de datos, paneles web o servicios internos. |
| **Remote** | En la VPS | Un servicio visto desde nuestra computadora | Mostrar temporalmente a la VPS una aplicación local. |
| **Dynamic** | En nuestra computadora | Destinos variables solicitados mediante SOCKS | Navegar o hacer peticiones usando la VPS como punto de salida. |

Una forma sencilla de recordarlos es:

- Con **Local**, abrimos acá un puerto que lleva hacia allá.
- Con **Remote**, abrimos allá un puerto que trae hacia acá.
- Con **Dynamic**, abrimos acá un proxy que puede ir a distintos destinos a través de la VPS.

---

## 6. Comprobaciones útiles

### Ver qué proceso escucha un puerto en nuestra computadora

```bash
ss -lntp
```

Para buscar un puerto particular:

```bash
ss -lntp | grep ':9000'
```

### Comprobar los puertos de la VPS

Dentro de la VPS:

```bash
ss -lntp
```

### Obtener más información del cliente SSH

Para diagnosticar un túnel desde la terminal, se puede agregar `-v`:

```bash
ssh -v -N -L 127.0.0.1:9000:localhost:8080 bunker4-bastion
```

Si hace falta todavía más detalle, se pueden usar `-vv` o `-vvv`.

### Evitar un túnel aparentemente activo que en realidad falló

En una prueba manual puede agregarse:

```text
-o ExitOnForwardFailure=yes
```

Por ejemplo:

```bash
ssh -N \
  -o ExitOnForwardFailure=yes \
  -L 127.0.0.1:9000:localhost:8080 \
  bunker4-bastion
```

De esta manera, SSH termina inmediatamente si no puede crear el puerto solicitado.

---

## 7. Actividad propuesta

Realicen las siguientes prácticas en orden:

1. Levanten un servidor web en el puerto `8080` de la VPS y accedan desde su computadora mediante un forwarding **Local**.
2. Levanten un servidor web en el puerto `8000` de su computadora y accedan desde la VPS mediante un forwarding **Remote**.
3. Creen un forwarding **Dynamic** en el puerto `1080` y comprueben con `curl` cuál es la IP pública utilizada.
4. Repitan el primer ejercicio usando primero **Only forward** y después **Forward + SSH**. Expliquen qué cambia y qué permanece igual.
5. En cada ejercicio identifiquen explícitamente:
   - dónde escucha el puerto inicial;
   - desde qué equipo se interpreta el campo **Host**;
   - dónde corre realmente el servicio de destino.

## Conclusión, para charlar en clase:

Los túneles SSH permiten acceder a servicios sin publicarlos directamente en Internet. El punto central para entenderlos es identificar **dónde escucha el puerto inicial** y **desde qué lado se alcanza el destino**.

El forwarding **Local** es el más habitual para tareas de administración: permite acceder de forma segura a bases de datos, paneles y servicios internos utilizando la VPS como punto intermedio. El forwarding **Remote** invierte el recorrido, mientras que el forwarding **Dynamic** ofrece un proxy SOCKS con destinos variables.