<div align="center">

# SAE501 - Groupe 10
### Construire de A à Z l'infrastructure de l'entreprise WSL2025

**BUT3 Réseaux & Télécoms - IUT Belfort-Montbéliard - décembre 2026**

![Jalons validés](https://img.shields.io/badge/jalons_valid%C3%A9s-49%20%2F%2049-2ea44f?style=for-the-badge)
![En cours](https://img.shields.io/badge/en_cours-0-f0ad4e?style=for-the-badge)
![A faire](https://img.shields.io/badge/%C3%A0_faire-0-lightgrey?style=for-the-badge)
![Démo](https://img.shields.io/badge/d%C3%A9mo-16%2F12%2F2026-blue?style=for-the-badge)

*Dylan · Grégoire · Flavio · Pierre*

</div>

---

## Sommaire

- [Le projet en deux mots](#le-projet-en-deux-mots)
- [Les 3 sites](#les-3-sites)
- [Avancement des jalons](#avancement-des-jalons)
- [Tableau de bord des équipements](#tableau-de-bord-des-équipements)
- [L'équipe](#léquipe)
- [Les technos utilisées](#les-technos-utilisées)
- [Organisation du dépôt](#organisation-du-dépôt)
- [Pourquoi un dépôt Git ?](#pourquoi-un-dépôt-git-)

---

## Le projet en deux mots

On joue le rôle d'une équipe d'admins qui doit monter **tout le réseau et tous les serveurs** d'une entreprise fictive, *WSL2025*, sur le modèle des épreuves WorldSkills.
En 8 jours on câble les switchs et routeurs Cisco, on installe les serveurs (Windows et Linux) sur ESXi et Proxmox, on sécurise le tout, puis on fait une **démo de 45 minutes** devant le jury.

```mermaid
mindmap
  root((SAE501<br/>Infra WSL2025<br/>Groupe 10))
    3 sites
      HQ - siège
      REMOTE - agence
      INTERNET
    Réseau
      Switchs CORESW1/2 ACCSW1/2
      Routeurs EDGE1/2 WANRTR REMFW
      VLAN VTP LACP HSRP
      OSPF BGP NAT PAT
    Serveurs
      AD / DNS
        DCWSL HQDCSRV REMDCSRV DNSSRV
      Infra
        HQINFRASRV REMINFRASRV
      Mail / Web
        HQMAILSRV HQWEBSRV INETSRV
      Sécurité
        HQFWSRV certificats
    Outils
      Vikunja Kanban + Gantt
      ESXi / Proxmox
      Packet Tracer / GNS3
      Moodle
    Planning
      7/12 lancement
      8 au 11/12 mise en place
      14-15/12 parcours
      16/12 démo + rapport
```
<p align="center"><em>La carte mentale du projet (jalon 1)</em></p>

---

## Les 3 sites

```mermaid
flowchart LR
    subgraph INTERNET["🌐 Site INTERNET (Proxmox)"]
        DNSSRV["DNSSRV<br/>DNS public + CA racine"]
        INETSRV["INETSRV<br/>Web HA + FTPS"]
        INETCLT["INETCLT<br/>client Linux"]
        VPNCLT["VPNCLT<br/>client VPN"]
    end

    WANRTR{{"WANRTR<br/>routeur FAI<br/>VRF INET / MAN"}}

    subgraph HQ["🏢 Site HQ - siège (Cisco + ESXi)"]
        EDGE1(["EDGE1"]) --- EDGE2(["EDGE2"])
        EDGE1 --- CORESW1["CORESW1"]
        EDGE2 --- CORESW2["CORESW2"]
        CORESW1 ===|LACP| CORESW2
        CORESW1 --- ACCSW1["ACCSW1"]
        CORESW2 --- ACCSW2["ACCSW2"]
        HQFWSRV["HQFWSRV<br/>pare-feu DMZ"] --- HQWEBSRV["HQWEBSRV<br/>IIS + RDS"]
        SRV["DCWSL · HQDCSRV · HQINFRASRV<br/>HQMAILSRV · MGMTCLT · SUPSRV"]
    end

    subgraph REMOTE["🏠 Site REMOTE - agence (Proxmox)"]
        REMFW{{"REMFW<br/>pfSense"}}
        REMDCSRV["REMDCSRV<br/>AD rem + DHCP"]
        REMINFRASRV["REMINFRASRV<br/>DNS/DHCP secours + DFS"]
        REMCLT["REMCLT<br/>client"]
    end

    INTERNET --- WANRTR
    WANRTR ---|eBGP| EDGE1
    WANRTR ---|eBGP| EDGE2
    WANRTR ---|OSPF MD5| REMFW
    REMFW --- REMDCSRV & REMINFRASRV & REMCLT
    ACCSW1 --- SRV
    EDGE1 & EDGE2 --- HQFWSRV
```

| Site | Ce qu'il y a dedans | Réseau |
|---|---|---|
| 🏢 **HQ** (siège) | 2 routeurs EDGE, 2 switchs cœur 3750, 2 switchs d'accès 2960, serveurs sur ESXi | VLAN 10 Servers, 20 Clients, 30 DMZ, 40 Guest, 50 IoT, 99 Management |
| 🏠 **REMOTE** (agence) | pare-feu REMFW + 3 VM Windows | 10.10.100.0/24 |
| 🌐 **INTERNET** | routeur WANRTR + 4 VM qui jouent "Internet" | 8.8.10.0/24 |

<details>
<summary><b>Voir le plan d'adressage du HQ (clic)</b></summary>
<br>

| VLAN | Nom | Réseau | Passerelle (VIP HSRP) | Qui est dedans |
|---|---|---|---|---|
| 10 | Servers | 10.10.10.0/24 | 10.10.10.254 | HQDCSRV .1, DCWSL .2, HQINFRASRV .3, HQMAILSRV .4, HQFWSRV .5 |
| 20 | Clients | 10.10.20.0/24 | 10.10.20.254 | postes en DHCP (.50 à .200, failover HQINFRASRV + HQMAILSRV) |
| 30 | DMZ publique | 217.10.160.0/29 | 217.10.160.6 | EDGE1 .5, EDGE2 .4, HQFWSRV .1 |
| 40 | Guest (WiFi) | 10.10.40.0/26 | 10.10.40.62 | bornes WiFi, invités |
| 50 | IoT (WiFi) | 10.10.50.0/26 | 10.10.50.62 | objets connectés |
| 99 | Management | 10.10.99.0/25 | 10.10.99.126 | SUPSRV, HQWLC, MGMTCLT, switchs (.20, .21, .124, .125) |
| 666 | Blackhole | - | - | ports non utilisés (éteints) |

| Lien | Réseau |
|---|---|
| WANRTR - EDGE1/EDGE2 (INET) | 91.10.222.96/30, 31.10.126.12/30 |
| WANRTR - EDGE1/EDGE2 (MAN) | 10.116.10.128/30, 10.116.10.132/30 |
| WANRTR - REMFW (MAN) | 10.116.10.0/28 |
| EDGE - cœurs | VLAN 100 (10.10.254.0/30), VLAN 200 (10.10.254.4/30) |
| iBGP EDGE1 - EDGE2 | VLAN 300 (10.10.254.8/30) |
| Loopback EDGE (adresse publique HQ) | 191.10.157.33/28 |

</details>

---

## Avancement des jalons

```
Validés   ██████████████████████████████████████████████████   49 / 49   (100 %)
En cours  ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░    0 / 49
A faire   ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░    0 / 49
```

✅ validé  ·  🟠 en cours  ·  ⬜ à faire  —  *mise à jour du 15/12/2026* (les jalons 49 à 54 sont ceux du parcours IoM, pas le nôtre)

**Prochaines étapes :** démo le 16/12 (préparée), rapport de synthèse en cours de rédaction.

<table>
<tr><th>Gestion de projet</th><th>Réseau</th><th>Virtualisation</th></tr>
<tr valign="top"><td>

| | Jalon |
|---|---|
| ✅ | J1 Carte mentale |
| ✅ | J2 Kanban Vikunja |
| ✅ | J3 Gantt Vikunja |
| ✅ | J4 Gestion de configuration (ce dépôt) |
| ✅ | J5 Plan d'adressage |

</td><td>

| | Jalon |
|---|---|
| ✅ | J7 Simulation VLAN (Packet Tracer) |
| ✅ | J8 Simulation OSPF/BGP (GNS3) |
| ✅ | J10 Déploiement VLAN |
| ✅ | J12 OSPF / BGP |
| ✅ | J13 HSRP switchs |
| ✅ | J14 HSRP EDGE |
| ✅ | J15 NAT EDGE / WANRTR |
| ✅ | J16 Accès DMZ |
| ✅ | J17 NAT/PAT VPN |
| ✅ | J48 Filtrage REMFW |

</td><td>

| | Jalon |
|---|---|
| ✅ | J6 Installation ESXi |
| ✅ | J9 vSwitch / groupes de ports |
| ✅ | J11 ESXi + VLAN |

</td></tr>
<tr><th>Site INTERNET</th><th>Site HQ</th><th>Site REMOTE</th></tr>
<tr valign="top"><td>

| | Jalon |
|---|---|
| ✅ | J18 DNSSRV DNS |
| ✅ | J19 CA racine |
| ✅ | J20 INETSRV web HA |
| ✅ | J21 INETSRV FTPS |

</td><td>

| | Jalon |
|---|---|
| ✅ | J22 HQDCSRV AD |
| ✅ | J23 HQDCSRV fichiers |
| ✅ | J24 HQDCSRV GPO |
| ✅ | J25 HQDCSRV ADCS |
| ✅ | J26 HQINFRASRV DHCP |
| ✅ | J27 HQINFRASRV fichiers |
| ✅ | J28 HQINFRASRV VPN |
| ✅ | J29 HQWEBSRV web |
| ✅ | J30 HQWEBSRV RDS |
| ✅ | J31 HQMAILSRV SMTP/IMAP |
| ✅ | J32 HQMAILSRV webmail |
| ✅ | J33 DHCP failover HQ |
| ✅ | J34 HQFWSRV accès DMZ |
| ✅ | J35 HQFWSRV filtrage |
| ✅ | J36 Certificats partout |
| ✅ | J37 Ansible : version, environnement, interfaces |
| ✅ | J38 Ansible : sauvegarde / restauration TFTP |
| ✅ | J39 Ansible : NTP |
| ✅ | J40 SUPSRV |
| ✅ | J41 SUPSRV |
| ✅ | J55 Intégration Linux dans l'AD |

</td><td>

| | Jalon |
|---|---|
| ✅ | J42 REMDCSRV DHCP |
| ✅ | J43 REMDCSRV AD + DNS |
| ✅ | J44 REMDCSRV partages |
| ✅ | J45 REMINFRASRV DNS secondaire |
| ✅ | J46 REMINFRASRV partages |
| ✅ | J47 DHCP failover Remote |

</td></tr>
</table>

---

## Tableau de bord des équipements

### Réseau

| Equipement | Site | Fichier | Responsable | Etat | Mise à jour |
|---|---|---|---|---|---|
| CORESW1 | 🏢 HQ | [HQ/reseau/CORESW1.cfg](HQ/reseau/CORESW1.cfg) | Grégoire | ✅ Fait | 08/12 |
| CORESW2 | 🏢 HQ | [HQ/reseau/CORESW2.cfg](HQ/reseau/CORESW2.cfg) | Grégoire | ✅ Fait | 08/12 |
| ACCSW1 | 🏢 HQ | [HQ/reseau/ACCSW1.cfg](HQ/reseau/ACCSW1.cfg) | Dylan | ✅ Fait | 08/12 |
| ACCSW2 | 🏢 HQ | [HQ/reseau/ACCSW2.cfg](HQ/reseau/ACCSW2.cfg) | Dylan | ✅ Fait | 08/12 |
| EDGE1 | 🏢 HQ | [HQ/reseau/EDGE1.cfg](HQ/reseau/EDGE1.cfg) | Dylan | ✅ Fait | 08/12 |
| EDGE2 | 🏢 HQ | [HQ/reseau/EDGE2.cfg](HQ/reseau/EDGE2.cfg) | Dylan | ✅ Fait | 08/12 |
| WANRTR | 🌐 INTERNET | [INTERNET/reseau/WANRTR.cfg](INTERNET/reseau/WANRTR.cfg) | Grégoire | ✅ Fait | 08/12 |
| REMFW | 🏠 REMOTE | [REMOTE/reseau/REMFW.md](REMOTE/reseau/REMFW.md) | Flavio | ✅ Fait | 15/12 |
| HQWLC | 🏢 HQ | - | Pierre | ✅ Fait | 14/12 |

> Les configs Cisco sont celles de la phase 2 (08/12). Ajouts faits depuis : VLAN 666 (blackhole) sur les ports libres des cœurs, route vers la DMZ via HQFWSRV, NTP. Elles seront remplacées par les sauvegardes Ansible (backup.yml).

### Serveurs

| Serveur | Site | Fiche | Responsable | Etat | Mise à jour |
|---|---|---|---|---|---|
| DCWSL | 🏢 HQ | [fiche](HQ/serveurs/DCWSL/README.md) | Pierre | ✅ Fait | 14/12 |
| HQDCSRV | 🏢 HQ | [fiche](HQ/serveurs/HQDCSRV/README.md) | Pierre | ✅ Fait | 14/12 |
| HQINFRASRV | 🏢 HQ | [fiche](HQ/serveurs/HQINFRASRV/README.md) | Pierre | ✅ Fait | 14/12 |
| HQMAILSRV | 🏢 HQ | [fiche](HQ/serveurs/HQMAILSRV/README.md) | Grégoire | ✅ Fait | 11/12 |
| HQFWSRV | 🏢 HQ | [fiche](HQ/serveurs/HQFWSRV/README.md) | Flavio | ✅ Fait | 14/12 |
| HQWEBSRV | 🏢 HQ | [fiche](HQ/serveurs/HQWEBSRV/README.md) | Dylan | ✅ Fait | 14/12 |
| MGMTCLT | 🏢 HQ | [playbooks Ansible](HQ/serveurs/MGMTCLT/) | Dylan | ✅ Fait | 13/12 |
| SUPSRV | 🏢 HQ | [fiche](HQ/serveurs/SUPSRV/README.md) | Grégoire | ✅ Fait | 14/12 |
| REMDCSRV | 🏠 REMOTE | [fiche](REMOTE/serveurs/REMDCSRV/README.md) | Pierre | ✅ Fait | 14/12 |
| REMINFRASRV | 🏠 REMOTE | [fiche](REMOTE/serveurs/REMINFRASRV/README.md) | Flavio | ✅ Fait | 13/12 |
| DNSSRV | 🌐 INTERNET | [fiche](INTERNET/serveurs/DNSSRV/README.md) | Flavio | ✅ Fait | 10/12 |
| INETSRV | 🌐 INTERNET | [fiche](INTERNET/serveurs/INETSRV/README.md) | Flavio | ✅ Fait | 10/12 |

### Virtualisation

| Elément | Etat |
|---|---|
| ESXi du HQ (VM HQ) | ✅ Fait (jalons 6, 9, 11) |
| Proxmox site INTERNET (DNSSRV, INETSRV, INETCLT, VPNCLT) | ✅ Fait |
| Proxmox site REMOTE (REMFW, REMDCSRV, REMINFRASRV, REMCLT) | ✅ Fait |

---

## L'équipe

| | Qui | Parcours | Ce qu'il gère |
|---|---|---|---|
| 🧭 | **Grégoire** | Pilotage de projet | carte mentale, Git, CORESW, WANRTR, HQMAILSRV, SUPSRV |
| 📋 | **Dylan** | Pilotage de projet | Vikunja, comptes rendus, ACCSW, EDGE, HQWEBSRV, MGMTCLT |
| 🛡️ | **Flavio** | Cybersécurité | DNSSRV, INETSRV, REMFW, HQFWSRV, REMINFRASRV |
| 🔐 | **Pierre** | Cybersécurité | DCWSL, HQDCSRV, HQINFRASRV, REMDCSRV, HQWLC |

Tout le monde : plan d'adressage, tests, démo et rapport.

---

## Les technos utilisées

![Cisco](https://img.shields.io/badge/Cisco_IOS-1BA0D7?style=flat-square&logo=cisco&logoColor=white)
![Debian](https://img.shields.io/badge/Debian_13-A81D33?style=flat-square&logo=debian&logoColor=white)
![Windows Server](https://img.shields.io/badge/Windows_Server_2025-0078D6?style=flat-square&logo=windows&logoColor=white)
![VMware ESXi](https://img.shields.io/badge/VMware_ESXi-607078?style=flat-square&logo=vmware&logoColor=white)
![Proxmox](https://img.shields.io/badge/Proxmox-E57000?style=flat-square&logo=proxmox&logoColor=white)
![pfSense](https://img.shields.io/badge/pfSense-212121?style=flat-square&logo=pfsense&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white)
![OpenVPN](https://img.shields.io/badge/OpenVPN-EA7E20?style=flat-square&logo=openvpn&logoColor=white)
![GNS3](https://img.shields.io/badge/GNS3-0B3D4F?style=flat-square)
![Zabbix](https://img.shields.io/badge/Zabbix-D40000?style=flat-square&logo=zabbix&logoColor=white)
![Vikunja](https://img.shields.io/badge/Vikunja-1973FF?style=flat-square)

| Domaine | Ce qu'on a mis en place |
|---|---|
| Switching | VLAN, VTP, trunks, LACP, Rapid-PVST, port-security, HSRP avec suivi IP SLA |
| Routage | OSPF avec MD5, eBGP / iBGP, VRF sur WANRTR, NAT / PAT, script EEM |
| Annuaire | forêt wsl2025.org + domaines enfants hq et rem, DNS signé DNSSEC, GPO, DFS |
| Certificats | CA racine WSFR-ROOT-CA (DNSSRV) + CA intermédiaire WSFR-SUB-CA (HQDCSRV) |
| Services | DHCP en failover (HQ et Remote), mail SMTPS/IMAPS + webmail, IIS + RDS, web HA Docker, FTPS |
| Sécurité | nftables (HQFWSRV), pfSense, fail2ban, NTP avec clé, VPN OpenVPN avec compte AD |
| Supervision | Zabbix 7.0 sur SUPSRV (SNMP des équipements Cisco, ESXi, alertes par mail) |
| Automatisation | Ansible (sauvegarde / restauration des switchs, NTP, inventaire) |

---

## Organisation du dépôt

```
SAE501-Groupe10/
├── HQ/
│   ├── reseau/        configs Cisco : CORESW1/2, ACCSW1/2, EDGE1/2
│   └── serveurs/      une fiche par serveur + playbooks Ansible (MGMTCLT)
├── REMOTE/
│   ├── reseau/        REMFW (pfSense)
│   └── serveurs/      REMDCSRV, REMINFRASRV
├── INTERNET/
│   ├── reseau/        WANRTR
│   └── serveurs/      DNSSRV, INETSRV
└── simulation/        J7 Packet Tracer, J8 GNS3 (configs des cœurs)
```

**Règles qu'on suit :**
1. un fichier par équipement, rangé dans le dossier de son site ;
2. switchs et routeurs : la sortie de `show running-config` (fichier `.cfg`) ;
3. serveurs : une fiche avec les réglages et les extraits de conf importants ;
4. un commit par changement, avec un message clair (ex. *"CORESW1 : ajout HSRP VLAN 10"*) ;
5. **jamais de mot de passe** : secrets, clés OSPF et mots de passe sont remplacés par `<masqué>`.

---

## Pourquoi un dépôt Git ?

- **Historique** : chaque modification est enregistrée avec sa date et son auteur, on sait qui a changé quoi.
- **Retour arrière** : si une config casse le réseau, on récupère la version d'avant en deux clics.
- **Travail d'équipe** : les quatre membres voient la même version à jour, plus de clés USB ni de fichiers "config_final_v3".
- **Suivi** : ce tableau de bord montre en un coup d'œil où on en est (c'est le jalon 4).

<div align="center">
<br>
<sub>SAE501 · Groupe 10 · BUT3 R&T · IUT Belfort-Montbéliard · dernière mise à jour : 15/12/2026</sub>
</div>
