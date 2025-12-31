En ocasiones no podemos acceder a phpMyAdmin, porque no está exhibido hacia afuera. O si existe, está adentro de la red de la empresa. 

A veces también ocurre que ciertos sistemas *carecen de opción de loguearse con contraseña*: simplemente se "acceden". Caso Prometheus, Prefect, Celery, etc. Y es que se supone que solo se pueden acceder por adentro de la red privada de la empresa. Pero puede ocurrir que por razones de arquitectura, deban estar expuestos a internet. En otros sistemas no es fácil poner captchas en sus logins. O esencialmente, solo los usamos nosotros (ej: Proxmox UI).

Más ejemplos: el puerto 3306 de MySQL, o el 443 de la API del Kubernetes, etc: ninguno de ellos se debería exhibir desde afuera.

Entonces, ¿cómo los protegemos? 

<div align="center">
<img src="https://github.com/user-attachments/assets/c16a5d34-60bd-43a9-b38b-55a66c9d737a" width="30%">
</div>

El punto es: necesitamos acceder a ellos desde afuera. Sobre todo si trabajamos remotos. Un bloqueo no nos permitía hacer, por ejemplo, desde casa, `mysql -u root -p -H 37.27.49.225` - Tampoco nos permite abrir una conexión desde algún bonito cliente para MySQL, como MySQL Workbench, HeidiSQL, Datagrip, DBbeaver, etc

¿Vale la pena instalar una VPN solo por estos servicios? Probablemente no: a menos que sean usuarios, *muggles*, los que tengan que acceder masivamente, no conviene por costos, complejidad y mantenimiento tener un servicio VPN. Incluso las VPN contratadas son sospechosas. Otras como Cloudflare Zero Trust nos hace dependientes. No es solución rápida para nosotros, o para unos pocos administradores.

Ésto,  porque como sysadmins, en realidad "tenemos acceso": _tenemos acceso a los equipos por SSH_. Y esto es muy útil, porque podemos canalizarnos por adentro para llegar MySQL, o a cualquier otro servicio.

> ¿Y el firewall? Típicamente en las empresas y en los clouds se pone un firewall adelante, y se deja entrar solo la ip domiciliaria. En las empresas por ejemplo, con Fortinet. En Gcloud, con el propio firewall de Gcloud. En nuestro simple server sería con iptables, o alguna interface como UFW (Uncomplicated Firewall). Pero por ahora lo dejamos así.

Es decir, usamos nuestro acceso SSH al puerto proxeado del container (ej 2225 en el host hacia el 22 del container LXD) para llegar a otro servicio (Apache, MySQL, Kubernetes, etc), o para llegar **a otro servicio de red interna de otro equipo** al que pueda llegar nuestro container LXD, devenido ahora en Bastión.

> Ya sabíamos, por cierto, que conectados a nuestro container LXD, podemos usarlo de Bastión en su forma mas simple, ya sea saltando a otro equipo mediante ssh, o tratando de conectarnos a otros servicios. Siguiendo con MySQL, y como ejemplo,`mysql -u root -h ip_otra_maquina_u_otro_container`

Pero no perdamos el objetivo: la idea es entrar a MySQL desde nuestra máquina **directamente**. No entrando con ssh primero al host Bastión, y luego volviendo a saltar con el comando mysql, lo cual es incómodo, y como dijimos, no funciona bien con clientes gráficos. Entonces, veamos como hacerlo con un túnel:

1. En la máquina domiciliaria, corremos el siguiente comando. Ello creará un túnel que durará 3600 segundos, al host, puerto 2225, entre la máquina de Adrian (10.19.29.224) y la maquina domiciliaria, usando de puente al host 37.27.49.225. Canalizamos localmente (127.0.0.1) el puerto 50000 hacia puerto 3306 que está adentro de la máquina remota (el container 10.19.29.224).

```shell
ssh -v root@37.27.49.225 -nN -p 2225  -L127.0.0.1:50000:10.19.29.224:3306 sleep 3600
```

La dirección 10.19.29.224 se puede obtener simplemente con preguntarle al container con Mysql cuál es la ip asociada a su placa externa eth0

<div>
<img src="https://github.com/user-attachments/assets/3b0ff0f7-8d55-4b6d-a67a-2b1d92f64571" width="50%">
</div>

Este túnel hay que dejarlo corriendo, debuggeando la conexión. Los certificados id_rsa.pub deben estar en el `/root/.ssh/authorized_keys` del container destino. Si se pulsa Ctrl + C, el túnel se corta.

2. Adentro del container, hace falta abrir el puerto 3306 para todas las interfaces del propio container

Abrimos con nano o con vim el archivo `/etc/mysql/mysql.conf.d/mysqld.cnf`

Esta línea

```
bind-address          = 127.0.0.1
```

La comentamos, y agregamos esta otra línea

```
bind-address            = 0.0.0.0
```

Reiniciamos MySQL con `systemctl restart mysql`

Ya podemos probar localmente. Por ejemplo, si tenemos Ubuntu en nuestra compu, o Ubuntu bajo WSL, y hemos instalado el paquete `mysql-common`, ya tenemos en la línea de comandos el cliente `mysql`

3. Estando habilitado el túnel, podemos conectarnos haciendo

```shell
mysql -u root -p'Pepelepu1.' -h 127.0.0.1 -P 50000
```

<div>

<div>
<img src="https://github.com/user-attachments/assets/d374f683-e7ad-42db-92d5-6b44d0ad9295" width="70%">
</div>

Ya podemos incluso hacer dumps e importaciones locales sin necesidad de subir y bajar archivos con scp! Ejemplo: 

`mysqldump -u root -p'Pepelepu1.' -h 127.0.0.1 -P 50000 agenda> agenda-backup.sql`

También podemos apuntar cualquier cliente gráfico de MySQL al puerto 50000.

## Extra: DBeaver

Aunque lo podemos apuntar al puerto 50000, en modo localhost, a veces el mismo cliente tiene opción para tunelearse vía SSH. En el caso de DBeaver (Ubuntu: `sudo snap install dbeaver-ce`) los pasos serían

<div align="center">
<img src="https://github.com/user-attachments/assets/06401da0-4da1-4a52-8d76-b24f932416fe" width="50%">
</div>

<div align="center">
<img src="https://github.com/user-attachments/assets/f44b3b63-d3ed-4b08-b2c3-5bcc2144c1e6" width="50%">
</div>

Y luego disfrutar de una interface mas ordenada que nuestro phpMyadmin, con todas las bases de todos los servers en una sola interface

<div align="center">
<img src="https://github.com/user-attachments/assets/0f5c7a91-2e0d-49b7-8865-4b1babc19e17" width="70%">
</div>

<div align="center">
<img src="https://github.com/user-attachments/assets/629ab150-a9aa-46e3-a5fc-12d2fe04bbec" width="70%">
</div>

<div align="center">
<img src="https://github.com/user-attachments/assets/7dddf8a0-c924-403d-b049-18d719842199" width="70%">
</div>