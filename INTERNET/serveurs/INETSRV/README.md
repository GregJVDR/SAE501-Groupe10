# INETSRV - site web haute dispo (Docker) et FTPS

Debian 13 (Proxmox du site Internet), 8.8.10.2/24.

## Web HTTPS en haute disponibilité

Dossier `/srv/web` lancé avec `docker compose up -d` :

```
            Internet
               |
         +-----------+
         |  haproxy  |  80 -> redirection 301 vers https
         |   (lb)    |  443 -> TLS, en-têtes Server / X-Powered-By supprimés
         +-----------+
          /         \
   +--------+     +--------+
   |  web1  |     |  web2  |   php:8.3-apache, même dossier html
   +--------+     +--------+
```

- roundrobin + vérification de santé : si web1 tombe, web2 prend tout (testé avec `docker stop`).
- `index.php` affiche l'IP du client, le navigateur, la date et le nœud (web1 ou web2).
- Certificat signé par WSFR-ROOT-CA (www, ftp, inetsrv.worldskills.org).

## FTPS (vsftpd)

Extrait de `/etc/vsftpd.conf` :

```
anonymous_enable=NO
local_enable=YES
write_enable=YES
chroot_local_user=YES
userlist_enable=YES
userlist_deny=NO          # seul devops peut se connecter
ssl_enable=YES
force_local_logins_ssl=YES
force_local_data_ssl=YES
ssl_sslv2=NO
ssl_sslv3=NO
ssl_tlsv1=NO
pasv_min_port=40000
pasv_max_port=40100
```

fail2ban protège sshd et vsftpd (bannissement après 3 erreurs).
