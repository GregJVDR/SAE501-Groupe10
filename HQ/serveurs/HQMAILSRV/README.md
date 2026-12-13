# HQMAILSRV - mail, webmail, DHCP secours, sauvegardes

Debian 13, VM sur l'ESXi, 10.10.10.4/24.

| Service | Ce qui est fait |
|---|---|
| Disques | ZFS `zfspool` en raidz (3 disques), chiffré aes-256-gcm, monté sur /data, /home pointe vers /data/home |
| SMTP (Postfix) | port 465 (SMTPS) seulement, authentification par l'AD, pièces jointes .zip refusées |
| IMAP (Dovecot 2.4) | port 993 (IMAPS) seulement, comptes vérifiés en LDAPS sur hqdcsrv et remdcsrv |
| Listes | all@wsl2025.org (tout le monde) et admin@wsl2025.org (seulement le groupe IT) |
| Webmail | Roundcube sur Apache, https://webmail.wsl2025.org, http redirige vers https |
| Certificat | webmail.crt signé par WSFR-SUB-CA (SAN webmail + hqmailsrv), utilisé par Apache, Postfix et Dovecot |
| DHCP | serveur **secondaire** en failover avec HQINFRASRV (état "normal" des deux côtés) |
| Sauvegarde | LUN iSCSI de HQINFRASRV monté sur /mnt/backup, `backup_home.sh` lancé par cron à 22h00 (rsync de /data/home) |
| Sécurité | fail2ban (sshd, postfix-sasl, dovecot), NTP sur HQINFRASRV avec clé 42 |

Tests : mail envoyé en SMTPS et lu en IMAPS par un utilisateur AD, liste admin@ reçue seulement par l'IT, webmail ouvert depuis un client avec le cadenas.
