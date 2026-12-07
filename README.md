# SAE501 - Groupe 10 - Suivi des configurations

Dépôt du groupe 10 (Dylan, Grégoire, Flavio, Pierre) pour la SAE501 (infrastructure WSL2025).
On met ici les fichiers de configuration de chaque équipement et serveur. Git garde l'historique,
donc on peut voir qui a modifié quoi et revenir à une ancienne version si besoin.

Règles :
- un fichier par équipement, dans le dossier du site (HQ, REMOTE, INTERNET)
- pour les switchs et routeurs : sortie de `show running-config` en texte
- pour les serveurs : les fichiers de conf importants (named.conf, dhcpd.conf, nftables.conf...)
- un commit à chaque changement, avec un message clair (ex : "CORESW1 : ajout HSRP VLAN 10")
- **pas de mots de passe** dans les fichiers (on remplace par `****`)

## Dashboard

Etat : A faire / En cours / A tester / OK

### Réseau

| Equipement | Site | Fichier | Responsable | Etat | Dernière mise à jour |
|---|---|---|---|---|---|
| CORESW1 | HQ | HQ/reseau/CORESW1.txt | Grégoire | A faire | - |
| CORESW2 | HQ | HQ/reseau/CORESW2.txt | Grégoire | A faire | - |
| ACCSW1 | HQ | HQ/reseau/ACCSW1.txt | Dylan | A faire | - |
| ACCSW2 | HQ | HQ/reseau/ACCSW2.txt | Dylan | A faire | - |
| EDGE1 | HQ | HQ/reseau/EDGE1.txt | Dylan | A faire | - |
| EDGE2 | HQ | HQ/reseau/EDGE2.txt | Dylan | A faire | - |
| WANRTR | INTERNET | INTERNET/reseau/WANRTR.txt | Grégoire | A faire | - |
| REMFW | REMOTE | REMOTE/reseau/REMFW.txt | Flavio | A faire | - |
| HQWLC | HQ | HQ/reseau/HQWLC.txt | Pierre | A faire | - |

### Serveurs

| Serveur | Site | Dossier | Responsable | Etat | Dernière mise à jour |
|---|---|---|---|---|---|
| DCWSL | HQ | HQ/serveurs/DCWSL/ | Pierre | A faire | - |
| HQDCSRV | HQ | HQ/serveurs/HQDCSRV/ | Pierre | A faire | - |
| HQINFRASRV | HQ | HQ/serveurs/HQINFRASRV/ | Pierre | A faire | - |
| HQMAILSRV | HQ | HQ/serveurs/HQMAILSRV/ | Grégoire | A faire | - |
| HQFWSRV | HQ | HQ/serveurs/HQFWSRV/ | Flavio | A faire | - |
| HQWEBSRV | HQ | HQ/serveurs/HQWEBSRV/ | Dylan | A faire | - |
| SUPSRV | HQ | HQ/serveurs/SUPSRV/ | Grégoire | A faire | - |
| MGMTCLT | HQ | HQ/serveurs/MGMTCLT/ | Dylan | A faire | - |
| REMDCSRV | REMOTE | REMOTE/serveurs/REMDCSRV/ | Pierre | A faire | - |
| REMINFRASRV | REMOTE | REMOTE/serveurs/REMINFRASRV/ | Flavio | A faire | - |
| DNSSRV | INTERNET | INTERNET/serveurs/DNSSRV/ | Flavio | A faire | - |
| INETSRV | INTERNET | INTERNET/serveurs/INETSRV/ | Flavio | A faire | - |

### Documents

Le plan d'adressage (IP, VLAN, DNS) et la carte mentale sont rendus sur Moodle (jalons 1 et 5).
