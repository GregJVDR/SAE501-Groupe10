# HQDCSRV - contrôleur du domaine hq.wsl2025.org + CA intermédiaire

**Etat : En cours.** Windows Server 2025, 10.10.10.1/24. Géré par Pierre.

Fait :
- Domaine enfant **hq.wsl2025.org** (NetBIOS HQ) sous wsl2025.org (DCWSL), zone DNS.
- OU HQ > Users (IT, Direction, Factory, Sales, AUTO), Computers, Groups.
- Utilisateurs wslusr001 à wslusr1000 + utilisateurs du sujet.
- **WSFR-SUB-CA** : CA intermédiaire signée par WSFR-ROOT-CA (DNSSRV).

En cours / à faire :
- partages et lecteurs réseau (jalon 23) ;
- GPO (jalon 24) ;
- modèles de certificats et auto-inscription (jalon 25).
