# **::Unraid Terminal Commandos::**
 1. **`mc`** || (MidnightComander)
 1. **`sudu -s`** || (Alle Befehle als admin ausführen)
 1. **`dd if=/dev/sda of=/mnt/disk1/unraid.img`** || (Create a backup image of your usb and store it on disk1)y
 1. **`nano /boot/syslinux/syslinux.cfg-`** || (Look at the boot parameters in the config file)
 1. **`tail -f /var/log/syslog`** || (NAS SysLog File auslesen)
 1. **`diagnostics`** || (NAS Startet Diagnostigs Programm und legt Resultate unter: /boot/logs/* ab)
 1. **`/sbin/reboot`** || (NAS Startet neu)
 1. **`/sbin/poweroff`** || (NAS fährt herunter)
 1. **`/sbin/shutdown`** || (NAS schlatet sich aus) 
 1. **`/etc/rc.d/rc.php-fpm <command>`** || (PHP Aktionen | Available commands: start stop restart status) 
 1. **`/etc/rc.d/rc.nginx <command>`** || (NGINX Aktionen | Available commands: start stop restart status) 
 1. **`docker <command> <containername>`** || (Docker Aktionen | Available commands: start stop restart pause logs) 
 1. **`docker ps --format ‘{{.Names}}’`** || (Print all container names) 
 1. **`docker ps --format ‘{{.Image}}’`** || (Print all container images)

# **::Unraid SSH Kommandos::**

## ::NextCloud Docker SMBClient Installieren::
 1. **`docker exec --user 0 -it Nextcloud /bin/bash`** || SSH Zugriff auf Nextcloud Docker
 2. **`apt-get update && apt-get install -y sudo procps smbclient libsmbclient-dev && pecl install smbclient && docker-php-ext-enable smbclient`** || Einfach Install des SMBClient in Nextcloud Docker

// REF: https://hub.docker.com/r/icebrian/nextcloud-docker-smb

## ::NextCloud Docker FTP Client Installieren::

 1. **`docker exec --user 0 -it Nextcloud /bin/bash`** || SSH Zugriff auf Nextcloud Docker
 2. **`docker-php-ext-install ftp && docker-php-ext-enable ftp && apache2ctl restart`** || Nextcloud FTPClient installieren

// REF: https://github.com/nextcloud/docker/issues/2152



