# Diese Page soll bei der Konfiguration und den Aufbau meines Unraid Nas helfen

**::Docker Settings::**

  ## 1. [DuckDns Config] (192.168.188.111) Keine Portangabe erforderlich
![image](https://github.com/ANDREMOLENDA/IT-Know-How/assets/61452775/f85536ed-7d1a-4610-ae5f-f60a47f08be9)

  Account+Token ist im KeyPass hinterlegt
  

  ## 2. [Nginx Proxy Manager] (192.168.188.111 Port:7818)

![image](https://github.com/ANDREMOLENDA/IT-Know-How/assets/61452775/c380df65-3d56-4448-a118-725438330916)

  ### Domain a) [<Nextcloud-SubDomainName>.<DuckDNS.DomName>]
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

  ### Domain b) [<Collabora-SubDomainName>.<DuckDNS.DomName>]     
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

`Referenzen: `
`a) COLLABORA OFFICE ONLINE - https://goneuland.de/collabora-office-online-mit-docker-compose-und-traefik-installieren/`