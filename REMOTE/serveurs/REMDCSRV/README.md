# REMDCSRV - contrôleur du domaine rem.wsl2025.org

**Etat : Fait.** Windows Server 2025, 10.10.100.1/24, passerelle 10.10.100.254 (REMFW).

| Service | Ce qui est fait |
|---|---|
| AD DS | domaine enfant **rem.wsl2025.org** (NetBIOS REM) sous wsl2025.org, catalogue global |
| DNS | zone rem.wsl2025.org intégrée à l'AD et signée DNSSEC, redirecteur 10.10.10.2 (DCWSL) |
| Annuaire | OU Remote > Workers, Computers, Groups. Groupes IT, Direction, Warehouse. Utilisateurs estique, rtaha, dpeltier |
| DHCP | étendue 10.10.100.11 à .250, bail 2 h, autorisé dans l'AD, mises à jour DNS dynamiques (DDNS) |
| DHCP failover | REM-DHCP-FAILOVER en LoadBalance 50/50 avec REMINFRASRV (testé en coupant le DHCP du DC) |
| DFS | espaces de noms \\rem.wsl2025.org\users et \Department, réplication avec REMINFRASRV, quota 20 Mo par utilisateur (FSRM), lecteur H: |
| GPO | GPO du site Remote (admins locaux IT, panneau de configuration bloqué sauf IT, lecteurs réseau, certificats) |
| Client | REMCLT joint au domaine |
