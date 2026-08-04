# Notas sobre cómo hacer un buen backup de server a server

<img align="center" width="50%" alt="Pinguino cuidándose los huevos" src="https://github.com/user-attachments/assets/3b1dcf3c-e3ce-44b8-9bf7-2c6d82f8beef" />

<h5><center>Pinguino cuidándose los huevos</center></h5>

Después de muchos años, en los backup.sh del Proxmox y del server productivo en Hetzner, que corren croneados todas las noches, tengo estas líneas

    tar cvzf /root/backup/backup-$(date '+%Y-%m-%d').tar.gz /etc /var/spool/cron

Y también otros parámetros al final, por supuesto, como 

- `/home`
- `/var/www`, `/var/www/moodledata`, etc
- Carpetas con dumps de bases de datos (creados con pg_dump, mysqldump)
- Carpetas con [dumps de los containers](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/Backup,-clonado-y-acarreo-de-containers-LXC)
- etc

Explicación: 

- $(date '+%Y-%m-%d') es para que esté versionado
- En `/etc` se va a backupear los scripts que estén en `/etc/cron.daily/` y en `/etc/cron.weekly/`
- En `/var/spool/cron/` todos los cron que hayan hecho los usuarios con su comando `crontab -e`

> Aporte de [Fernando Leiva](https://www.youtube.com/@fer_leiva/): una razón importante para backupear /var/spool/cron/, es porque el parámetro -r en `crontab -r` *podría restartearte* los cron: razón de más para cuidar esas configuraciones, sobre todo al escribir apuradamente `crontab -e`

## Transferencia a otro lado

    rsync -avz /root/backup/backup-$(date '+%Y-%m-%d').tar.gz backup@otra-maquina:/home/backup/carpeta-de-backup

Rsync corre con un certificado ssh como hacemos en clase, para poder copiar al otro equipo sin que le pidan contraseña.