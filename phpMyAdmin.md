Instalación de phpMyAdmin en un container LXD con Ubuntu 22

> Disclaimer: los pasos aquí descriptos funcionan con Ubuntu y con MySQL. Si esta usando Debian, en su lugar conviene instalar MariaDB. Son instrucciones parecidas pero que no se desarrollan aquí.

> Si no se siente seguro, y teme romper su configuración actual, pida un snapshot del container a sergio@eim.esc.edu.ar, cuestión de poder volver atrás

Resumen de las partes necesarias del documento [Página propia en Wordpress, con Apache2, MySQL, PHP y phpMyAdmin (Stack LAMP)](https://gitlab.com/bunker4/infraestructura-clasica/-/wikis/Instalaci%C3%B3n-de-Wordpress-en-una-VPS/P%C3%A1gina-propia-en-Wordpress,-con-Apache2,-MySQL,-PHP-y-phpMyAdmin-(Stack-LAMP))

## MySQL

Si no lo ha hecho, ejecute el capítulo [Bases de Datos](https://gitlab.com/bunker4/infraestructura-clasica/-/wikis/Instalaci%C3%B3n-de-Wordpress-en-una-VPS/P%C3%A1gina-propia-en-Wordpress,-con-Apache2,-MySQL,-PHP-y-phpMyAdmin-(Stack-LAMP)#base-de-datos) del documento citado, y vuelva aquí.


## Apache

Si no lo ha hecho ya, ejecute el capítulo [Apache2, Modulo PHP para Apache, y Modulo MySQL de PHP](https://gitlab.com/bunker4/infraestructura-clasica/-/wikis/Instalaci%C3%B3n-de-Wordpress-en-una-VPS/P%C3%A1gina-propia-en-Wordpress,-con-Apache2,-MySQL,-PHP-y-phpMyAdmin-(Stack-LAMP)#apache2-modulo-php-para-apache-y-modulo-mysql-de-php) y vuelva aquí

## phpMyadmin

Si ha podido terminar los pasos anteriores, ejecute

    apt install phpmyadmin php-mbstring php-zip php-gd php-json php-curl php-gettext-languages

Las siguientes preguntas es posible que las haga a todas, o que no. Normalmente aparecen cuando hubo algún problema en la instalación automática, o cuando el usuario ha realizado un `sudo apt-get install phpmyadmin --reinstall`, seguido de un `sudo dpkg-reconfigure phpmyadmin`

En configure _Configure database for phpmyadmin with dbconfig-common?_ responda yes

Método de conexión a MySQL: TCP/IP

<div align="center">
<img src="https://github.com/user-attachments/assets/7353c335-4c19-4cda-bc5e-da84ceed8501" width="80%">
</div>

Host name: localhost

<div align="center">
<img src="https://github.com/user-attachments/assets/0b452359-90a9-4657-8b58-4f268b69e5d1" width="80%">
</div>

Puerto: 3306

<div align="center">
<img src="https://github.com/user-attachments/assets/5a79e806-ef48-4e41-8f60-8eb1c93c5de6" width="80%">
</div>

Plugin de authenticación: default, o mysql_native_password

> Puede comprobarlo entrando por otra terminal a MySQL y listando los usuarios y sus plugins de autenticación, con `select user,plugin from mysql.user;`

<div align="center">
<img src="https://github.com/user-attachments/assets/f66d7a5f-a820-4a04-a374-818a799425fb" width="80%">
</div>

<div align="center">
<img src="https://github.com/user-attachments/assets/2e978a51-482a-485d-b104-9a7f0e8be984" width="80%">
</div>

<div align="center">
<img src="https://github.com/user-attachments/assets/ff055cec-cf49-4537-b3f6-dcaeb260c46d" width="80%">
</div>

El nombre donde phpMyAdmin guardará su metadata? phpmyadmin

Necesitamos un usuario de MySQL que cree la base phpmyadmin, y los permisos necesarios: Ok

<div align="center">
<img src="https://github.com/user-attachments/assets/970124c8-9c5a-4640-9930-f3c2a5097347" width="80%">
</div>

<div align="center">
<img src="https://github.com/user-attachments/assets/25514c5e-24c0-4d97-a43e-3bba692fa451" width="80%">
</div>

Si viene siguiendo los tutoriales de este repositorio, utilice Pepelepu1.

<div align="center">
<img src="https://github.com/user-attachments/assets/51a59f00-5a22-496d-a15b-89c697f3c4c3" width="80%">
</div>

Usuario que empleará phpMyAdmin para sus tareas. A menos que le haya creado uno específico, será root

<div align="center">
<img src="https://github.com/user-attachments/assets/8f3f6483-77c9-4fb9-acfe-b1fc87c57000" width="80%">
</div>

<div align="center">
<img src="https://github.com/user-attachments/assets/4ef73ad2-4ef2-4517-a348-4d98e15e7896" width="80%">
</div>

En la pregunta _web server to configure automatically_ responda apache2

<div align="center">
<img src="https://github.com/user-attachments/assets/8bba4b57-a5d5-4947-aee8-e12bf79ad671" width="80%">
</div>

Restarteamos Apache con `systemctl restart apache2` y entramos agregando /phpmyadmin a nuestro dominio.

Por ejemplo, si tenemos funcionando amolmedo.duckdns.org, ponemos http://amolmedo.duckdns.org/phpmyadmin

Alternativamente, para probar si está funcionando sin tener que configurar los virtualhost, puede solicitar a sergio@eim.esc.edu.ar el reenvio de un puerto externo del server (ejemplo 2234) hacia el 80 de su container, en cuyo caso el phpMyAdmin quedaría accesible como http://37.27.49.225:2234/phpmyadmin

<div align="center">
<img src="https://github.com/user-attachments/assets/9704ddea-e2ce-464b-a34e-8a12e21467a4" width="50%">
</div>

Ahora deberíamos poder loguearnos con **root** o con **phpmyadmin**, y con contraseña Pepelepu1.

### Errores asociados

Si hay problemas logueando desde PhpMyadmin o desde alguna aplicación, revisar adentro de MySQL. Muchas veces el tipo de plugin que viene por defecto en MySQL 8.0 para validar contraseñas es demasiado estricto. Se puede ver con el comando `select user,plugin from mysql.user;` - ejemplo

```mysql
+------------------+-----------------------+
| user             | plugin                |
+------------------+-----------------------+
| phpmyadmin       | mysql_native_password |
| root             | mysql_native_password |
| userwordpress    | caching_sha2_password |
+------------------+-----------------------+
```

Si dice `caching_sha2_password` quizas sea conveniente pasar la cuenta del usuario a mysql_native_password. Hágalo, agregando `WITH mysql_native_password` a nuevas instrucciones CREATE USER o ALTER USER.

Finalmente, en el enlace de DigitalOcean, aparecen varios workarounds mas sobre esta instalación.

> Fuentes:
> - https://www.digitalocean.com/community/tutorials/how-to-install-and-secure-phpmyadmin-on-ubuntu
> - https://www.rosehosting.com/blog/how-to-install-phpmyadmin-on-ubuntu-20-04/
> - https://stackoverflow.com/questions/43094726/your-password-does-not-satisfy-the-current-policy-requirements