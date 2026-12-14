# HQDCSRV - contrôleur du domaine hq.wsl2025.org + CA intermédiaire

**Etat : En cours.** Windows Server 2025, 10.10.10.1/24. Géré par Pierre.

Fait :
- Domaine enfant **hq.wsl2025.org** (NetBIOS HQ) sous wsl2025.org (DCWSL), zone DNS.
- OU HQ > Users (IT, Direction, Factory, Sales, AUTO), Computers, Groups.
- Utilisateurs wslusr001 à wslusr1000 + utilisateurs du sujet.
- **WSFR-SUB-CA** : CA intermédiaire signée par WSFR-ROOT-CA (DNSSRV), CRL et AIA publiées.
- Partages users, Department, Public et lecteurs réseau.
- Poste client HQCLT joint au domaine.

En cours :
- GPO du site HQ (jalon 24) ;
- modèles de certificats WSFR_Machines / WSFR_Users et auto-inscription (jalon 25).
