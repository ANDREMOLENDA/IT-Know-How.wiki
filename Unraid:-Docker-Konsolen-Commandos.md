# **::Unraid SSH Kommandos::**

## ::NextCloud Docker SMBClient Installieren::
 1. **`docker exec --user 0 -it Nextcloud /bin/bash`** || SSH Zugriff auf Nextcloud Docker
 2. **`apt-get update && apt-get install -y sudo procps smbclient libsmbclient-dev && pecl install smbclient && docker-php-ext-enable smbclient && apache2ctl restart`** || 

Einfach Install des SMBClient in Nextcloud Docker

// REF: https://hub.docker.com/r/icebrian/nextcloud-docker-smb

## ::NextCloud Docker FTP Client Installieren::

 1. **`docker exec --user 0 -it Nextcloud /bin/bash`** || SSH Zugriff auf Nextcloud Docker
 2. **`docker-php-ext-install ftp && docker-php-ext-enable ftp && apache2ctl restart`** || Nextcloud FTPClient installieren

// REF: https://github.com/nextcloud/docker/issues/2152

## ::FixDB Issues after Update::

Nextcloud often needs manual interaction to fix database indexes. In those cases execute the following through the Unraid Terminal to fix them:
 1. **`docker exec --user 99 Nextcloud php occ db:add-missing-indices`**

Sometimes this command is needed:

 1. **`docker exec --user 99 Nextcloud php occ db:convert-filecache-bigint --no-interaction`**

## ::Papperless NGX Docker Daten sichern::

DATE='date +%d%m%Y'
docker exec --tty paperless-ngx document_exporter -z ../export/paperless-ngx.backup.$DATE.zip --compare-checksums --delete weekly


## ::INFO MELDUNG Im Unraid::
/usr/local/emhttp/plugins/dynamix/scripts/notify -s "Test" -d "Dies ist ein Test."



