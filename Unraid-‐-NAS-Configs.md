# Diese Page soll bei der Konfiguration und dem Aufbau meines Unraid NAS helfen
***

# **::Unraid Settings::**
 Unraid Dokco Englisch : (https://legacy.wiki.unraid.net/Manual)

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

# **::NextCloud Docker SMBClient Installieren:**

 1. **`docker exec --user 0 -it Nextcloud /bin/bash`** || SSH Zugriff auf Nextcloud Docker
 2. **`apt-get update && apt-get install -y sudo procps smbclient libsmbclient-dev && pecl install smbclient && docker-php-ext-enable smbclient`** || Einfach Install des SMBClient in Nextcloud Docker

// REF: https://hub.docker.com/r/icebrian/nextcloud-docker-smb

# **::NextCloud Docker FTP Client Installieren:**

 1. **`docker exec --user 0 -it Nextcloud /bin/bash`** || SSH Zugriff auf Nextcloud Docker
 2. **`docker-php-ext-install ftp && docker-php-ext-enable ftp && apache2ctl restart`** || Nextcloud FTPClient installieren

// REF: https://github.com/nextcloud/docker/issues/2152


# **::Docker Settings::**

  ## 1. [DuckDns Config] (192.168.188.111) Keine Portangabe erforderlich
![image](https://github.com/ANDREMOLENDA/IT-Know-How/assets/61452775/f85536ed-7d1a-4610-ae5f-f60a47f08be9)

  - Account+Token ist im KeyPass hinterlegt
  
  ## 2. [Nginx Proxy Manager] (192.168.188.111 Port:7818)

![image](https://github.com/ANDREMOLENDA/IT-Know-How/assets/61452775/c380df65-3d56-4448-a118-725438330916)

  ### Domain a) --> %Nextcloud-SubDomainName%.%DuckDNS.DomName%
      Details:
        > IP Adresse + Port für Docker Instanz: 
            [https://192.168.188.111:4423]
        > Aktiviere Optionen: 
            'Cache Assetts'
            'Block Common Exployts'
            'Web Socket Support'
     
      SSL-Config: 
        > LetsEncrypt SSL Cert generieren
        > Aktiviere alle Optionen: 
     
      Advanced:
        > Custom Config: 
              location /.well-known/carddav {return 301 $scheme://$host/remote.php/dav;}
              location /.well-known/caldav {return 301 $scheme://$host/remote.php/dav;}
              location /.well-known/webfinger {return 301 $scheme://$host/index.php/.well-known/webfinger;}
              location /.well-known/nodeinfo {return 301 $scheme://$host/index.php/.well-known/nodeinfo;}

              proxy_set_header Host $host;
              proxy_set_header X-Forwarded-Proto $scheme;
              proxy_set_header X-Real-IP $remote_addr;
              proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
              proxy_max_temp_file_size 16384m;
              client_max_body_size 0;

  ### Domain b) --> %Collabora-SubDomainName%.%DuckDNS.DomName%
      Details:
        > IP Adresse + Port für Docker Instanz: 
            [https://192.168.188.111:9980]
        > Aktiviere Optionen: 
            'Cache Assetts'
            'Block Common Exployts'
            'Web Socket Support'
     
      SSL-Config: 
        > LetsEncrypt SSL Cert generieren
        > Aktiviere Optionen:
            'Force SSL'
            'HTTP/2 Support'  
     
      Advanced:
        > Custom Config: 
              # static files
                 location ^~ /loleaflet {
                     proxy_pass $forward_scheme://$server:$port;
                     proxy_set_header Host $http_host;
                 }
              # WOPI discovery URL
                 location ^~ /hosting/discovery {
                     proxy_pass $forward_scheme://$server:$port;
                     proxy_set_header Host $http_host;
                 }
              # main websocket
                 location ~ ^/lool/(.*)/ws$ {
                     proxy_set_header Upgrade $http_upgrade;
                     proxy_set_header Connection "upgrade";
                     proxy_http_version 1.1;
                     proxy_pass $forward_scheme://$server:$port;
                     proxy_set_header Host $http_host;
                     proxy_read_timeout 36000s;
                 }
              # download, presentation and image upload
                 location ~ ^/lool {
                     proxy_pass $forward_scheme://$server:$port;
                     proxy_set_header Host $http_host;
                 }
             # Admin Console websocket
                 location ^~ /lool/adminws {
                     proxy_set_header Upgrade $http_upgrade;
                     proxy_set_header Connection "upgrade";
                     proxy_http_version 1.1;
                     proxy_pass $forward_scheme://$server:$port;
                     proxy_set_header Host $http_host;
                     proxy_read_timeout 36000s;
                 }
  ## 3. [MariaDB Config] ( 192.168.188.111 Port: 3336 )

![image](https://github.com/ANDREMOLENDA/IT-Know-How/assets/61452775/d663a193-f4b5-43b2-ba1f-b23640f7b06e)

  ## 4. [NextCloud Config] ( 192.168.188.111 Port: 4423 )

![image](https://github.com/ANDREMOLENDA/IT-Know-How/assets/61452775/1b147ecb-7bc7-482c-a647-c90e2e7bbb38)

### :: Config.php Settings ::

> <?php
> $CONFIG = array (
>   'datadirectory' => '/data',
>   'trusted_domains' => 
>   array (
>     1 => '%Nextcloud-Subdomain%.%DuckDNSDomain%',
>     2 => '192.168.188.111',
>     3 => '%Collabora-SubDomain%.%DuckDNSDomain%',
>   ),
>   'trusted_proxies' => 
>   array (
>     4 => '192.168.188.2',
>     5 => '192.168.188.1',
>   ),
>   'default_language' => 'de',
>   'force_language' => 'de',
>   'default_locale' => 'de_DE',
>   'default_phone_region' => 'DE',
>   'force_locale' => 'de_DE',
>   'dbname' => 'dbNextCloud',
>   'dbhost' => '192.168.188.111:3336',
>   'dbport' => '',
>   'dbtableprefix' => 'oc_',
>   'mysql.utf8mb4' => true,
>   'dbuser' => 'unc',
>   'customclient_desktop' => 'https://nextcloud.com/install/#install-clients',
>   'customclient_android' => 'https://play.google.com/store/apps/details?id=com.nextcloud.client',
>   'customclient_ios' => 'https://itunes.apple.com/us/app/nextcloud/id1125420102?mt=8',
>   'customclient_ios_appid' => '1125420102',
>   'appstoreenabled' => true,
>   'appstoreurl' => 'https://apps.nextcloud.com/api/v1',
>   'instanceid' => 'ocebu0zvqnar',
>   'passwordsalt' => '%Reioidi6oSSdqDA9+/sb9pLgpXnR4j%',
>   'secret' => 'PB0+o8cSuVATXI68j6CUG6Kk9P9ETaaSsaD5sgypy/QyxDxu',
>   'dbtype' => 'mysql',
>   'version' => '28.0.0.11',
>   'overwrite.cli.url' => 'https://192.168.188.111:4423',
>   'dbpassword' => '%MariaDB Passwort%',
>   'installed' => true,
>   'app_install_overwrite' => 
>   array (
>     0 => 'holiday_calendars',
>     1 => 'shifts',
>     2 => 'workflow_media_converter',
>     3 => 'ldap_contacts_backend',
>     4 => 'backup',
>   ),
>   'memcache.local' => '\\OC\\Memcache\\APCu',
>   'filelocking.enabled' => true,
>   'memcache.locking' => '\\OC\\Memcache\\APCu',
>   'upgrade.disable-web' => true,
>   'mail_smtpmode' => 'smtp',
>   'mail_sendmailmode' => 'smtp',
>   'mail_smtphost' => 'smtp.gmail.com',
>   'mail_from_address' => 'Olga.und.andre',
>   'mail_domain' => 'gmail.com',
>   'mail_smtpport' => '587',
>   'mail_smtpauth' => 1,
>   'mail_smtpname' => 'olga.und.andre@gmail.com',
>   'mail_smtppassword' => '~bint ttjm hrqs aukn~',
>   'maintenance' => false,
> );


  ## 5. [collabora Config] (192.168.188.111) Port: 9980

![image](https://github.com/ANDREMOLENDA/IT-Know-How/assets/61452775/9a22c016-a8bf-422c-946c-b3eed722e2c2)

_Link zum AdminCenter : *https://192.168.188.111:9980/browser/dist/admin/admin.html*_

_Siehe auch Punkt 2. [NGINX Proxy Server] Eintrag_


  ## 7. [Pihole Config] (192.168.188.111) Port: 9980

   ### ::Config aus .yml::

> TCP DNS Port="53"
> UDP DNS Port="53"
> Required Port="67"
> HTTP port="80"
> HTTPS Port="443" 
> Host Pihole directory="/mnt/disk1/appdata/pihole/"; Target="/etc/pihole/" ; Default="/mnt/user/appdata/pihole/pihole/" Mode="rw" 
> Host dnsmasq directory="/mnt/cache/appdata/pihole/dns"; Target="/etc/dnsmasq.d/" Default="/mnt/user/appdata/pihole/dnsmasq.d/" Mode="rw" 
> PIHOLE_DNS_="1.1.1.1;8.8.8.8;8.8.4.4"
> Timezone="Europe/Berlin"
> WEBPASSWORD="%MEINWEBPASSWORD%"
> INTERFACE="br0"
> ServerIP="192.168.188.2"
> ServerIPv6=""
> IPv6="False"
> DNSMASQ_LISTENING="all"
> WEBUI BOXED LAYOUT="boxed"

 
**Referenzen:**
***
* COLLABORA OFFICE ONLINE - *https://goneuland.de/collabora-office-online-mit-docker-compose-und-traefik-installieren/*
* NEXTCLOUD CONFIG - *https://docs.nextcloud.com/server/28/admin_manual/configuration_server/*


**Docker Bash:**
***
docker exec -u 0 nextcloud bash
oder
docker exec -u 0 -it c598266f716a bash
