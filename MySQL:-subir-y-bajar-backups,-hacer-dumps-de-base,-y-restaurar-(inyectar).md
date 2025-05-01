# Resumen de clase 2/4/2024

<div align="center">
<img src="https://github.com/user-attachments/assets/43d4b38e-da63-4ff3-a9b5-a35251566e9f" width="50%">
</div>

Temario: 

- Generar backups, bajarlo al equipo local.
- E inversamente, subir un backup, y reinyectarlo

A continuación vemos el método de backup y restauración de bases por consola. 

Este método es alternativo a hacerlo con phpMyAdmin, el cual instalamos en [la clase de Wordpress](https://gitlab.com/bunker4/infraestructura-clasica/-/wikis/Instalaci%C3%B3n-de-Wordpress-en-una-VPS/P%C3%A1gina-propia-en-Wordpress,-con-Apache2,-MySQL,-PHP-y-phpMyAdmin-(Stack-LAMP)#phpmyadmin).

La ventaja de hacerlo por consola, es que podemos bajar y subir backups mucho mas grandes de lo que normalmente podemos hacer con phpMyAdmin, el cual está limitado por tiempos de sesión y de tamaño. Ademas nos vemos más viriles y atractivos en las entrevistas de trabajo :sunglasses:

## Ejemplo de generar un backup

1. Entramos al container, con

    `ssh -p <puerto> root@37.27.49.225`

2. Estando parados en el container, hacemos backup a la base agenda

    `mysqldump -u root -p'Pepelepu1.' agenda > /root/agenda-backup.sql`

3. Luego volvemos a nuestro equipo local, y nos bajamos el backup. Cuidado el punto al final.

    `scp -P <puerto> root@37.27.49.225:/root/agenda-backup.sql .`

> Para mas información sobre subir y bajar archivos a los containers LXD del servidor, [haga click aquí](https://gitlab.com/bunker4/infraestructura-clasica/-/wikis/LXD#copiar-desde-y-hacia-los-containers).

## Ejemplo de restaurar un backup

1. Examinamos la cabecera del backup: a veces ya existen órdenes como `CREATE DATABASE`, a veces no. Chequee también instrucciones DROP TABLE o DROP DATABASE.

Por ejemplo, si la base no existe, debemos entrar al motor y crear la base con CREATE DATABASE `nombre-base`, como ya hicimos en el [artículo sobre Wordpress.](https://gitlab.com/bunker4/infraestructura-clasica/-/wikis/Instalaci%C3%B3n-de-Wordpress-en-una-VPS/P%C3%A1gina-propia-en-Wordpress,-con-Apache2,-MySQL,-PHP-y-phpMyAdmin-(Stack-LAMP)#base-de-datos) 

2. Chequeado el archivo de backup, en nuestra maquina local o donde tenemos los backups, lo subimos al servidor con [FtpZilla](https://gitlab.com/bunker4/infraestructura-clasica/-/wikis/LXD#copiar-desde-y-hacia-los-containers) o con scp:

    `scp -P <puerto> agenda-backup.sql root@37.27.49.225:/root/`

3. Entramos al container con

    `ssh -p <puerto> root@37.27.49.225`

4. Restauramos el backup con

    `mysql -u root -p'Pepelepu1.' agenda < agenda-backup.sql`

5. Entramos al motor y nos aseguramos que todo se encuentre bien.

```shell
mysql -u root -p'Pepelepu1.'

USE agenda;

SHOW TABLES;
```

## ¿No hay algún método mas fácil?

Si, podría usar DBVeaver, una interface muy linda y fácil de usar desde su computadora. Pero en nuestro contexto, en el cual su base se encuentra adentro de un [container LXD](https://gitlab.com/bunker4/infraestructura-clasica/-/wikis/LXD), deberá hacer un túnel. [Siga el siguiente link sobre túneles.](https://gitlab.com/bunker4/infraestructura-clasica/-/wikis/T%C3%BAneles,-aplicados-a-MySQL#extra-dbeaver)