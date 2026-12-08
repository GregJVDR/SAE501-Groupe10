# SAE501 - Groupe 10 - Suivi des configurations

Dépôt du groupe 10 (Dylan, Grégoire, Flavio, Pierre) pour la SAE501 (infrastructure WSL2025).
On met ici les fichiers de configuration de chaque équipement et serveur. Git garde l'historique,
donc on peut voir qui a modifié quoi et revenir à une ancienne version si besoin.

Règles :
- un fichier par équipement, dans le dossier du site (HQ, REMOTE, INTERNET)
- pour les switchs et routeurs : sortie de `show running-config` en texte (fichier .cfg)
- pour les serveurs : les fichiers de conf importants (named.conf, dhcpd.conf, nftables.conf...)
- un commit à chaque changement, avec un message clair (ex : "CORESW1 : ajout HSRP VLAN 10")
- pas de mots de passe dans les fichiers : les secrets, mots de passe et clés OSPF sont remplacés par `<masqué>`

Dernière mise à jour du tableau : 08/12/2026

## Dashboard

Etat : A faire / En cours / A tester / Fait

### Réseau

| Equipement | Site | Fichier | Responsable | Etat | Dernière mise à jour |
|---|---|---|---|---|---|
| CORESW1 | HQ | HQ/reseau/CORESW1.cfg | Grégoire | Fait | 08/12 |
| CORESW2 | HQ | HQ/reseau/CORESW2.cfg | Grégoire | Fait | 08/12 |
| ACCSW1 | HQ | HQ/reseau/ACCSW1.cfg | Dylan | Fait | 08/12 |
| ACCSW2 | HQ | HQ/reseau/ACCSW2.cfg | Dylan | Fait | 08/12 |
| EDGE1 | HQ | HQ/reseau/EDGE1.cfg | Dylan | Fait | 08/12 |
| EDGE2 | HQ | HQ/reseau/EDGE2.cfg | Dylan | Fait | 08/12 |
| WANRTR | INTERNET | INTERNET/reseau/WANRTR.cfg | Grégoire | Fait | 08/12 |
| REMFW | REMOTE | REMOTE/reseau/REMFW.cfg | Flavio | A faire | - |
| HQWLC | HQ | HQ/reseau/HQWLC.cfg | Pierre | A faire | - |

### Virtualisation

| Element | Site | Responsable | Etat | Dernière mise à jour |
|---|---|---|---|---|
| ESXi (serveur HQ) | HQ | Equipe | A faire | - |
| VM Proxmox site Internet (DNSSRV, INETSRV, INETCLT, VPNCLT) | INTERNET | Flavio | En cours | 08/12 |
| VM Proxmox site Remote (REMDCSRV, REMINFRASRV, REMCLT) | REMOTE | Flavio / Pierre | En cours | 08/12 |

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
| REMDCSRV | REMOTE | REMOTE/serveurs/REMDCSRV/ | Pierre | En cours | 08/12 |
| REMINFRASRV | REMOTE | REMOTE/serveurs/REMINFRASRV/ | Flavio | En cours | 08/12 |
| REMCLT | REMOTE | REMOTE/serveurs/REMCLT/ | Pierre | En cours | 08/12 |
| DNSSRV | INTERNET | INTERNET/serveurs/DNSSRV/ | Flavio | En cours | 08/12 |
| INETSRV | INTERNET | INTERNET/serveurs/INETSRV/ | Flavio | En cours | 08/12 |
| INETCLT | INTERNET | INTERNET/serveurs/INETCLT/ | Flavio | En cours | 08/12 |
| VPNCLT | INTERNET | INTERNET/serveurs/VPNCLT/ | Flavio | En cours | 08/12 |

Note : les configs réseau du 08/12 correspondent à la phase 2 (VLAN, LACP, RPVST, HSRP, OSPF, BGP, NAT).
Les serveurs HQ ne sont pas encore commencés, les VM des sites Internet et Remote sont en cours d'installation sur Proxmox.

### Documents

| Document | Fichier |
|---|---|
| Plan d'adressage IP + VLAN + DNS | docs/Plan_adressage_Groupe10.pdf |
| Carte mentale | docs/carte_mentale_SAE501.png |
