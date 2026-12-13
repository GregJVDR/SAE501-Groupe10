# HQDCSRV - contrôleur du domaine hq.wsl2025.org + CA intermédiaire

Windows Server 2025, 10.10.10.1/24. Géré par Pierre.

- Domaine enfant **hq.wsl2025.org** (NetBIOS HQ) sous wsl2025.org (DCWSL), catalogue global, zone DNS signée DNSSEC.
- OU HQ > Users (IT, Direction, Factory, Sales, AUTO), Computers, Groups + OU "Shadow groups" mise à jour par une tâche planifiée.
- 1000 utilisateurs wslusr001 à wslusr1000 + utilisateurs du sujet, groupes en AGDLP.
- Disque DATA en RAID 5 + déduplication. Partages users (DFS, quota 20 Mo, exe bloqués), Department, Public. Lecteurs U:, S:, P:.
- **WSFR-SUB-CA** : CA intermédiaire signée par WSFR-ROOT-CA (DNSSRV). CRL et AIA sur http://pki.hq.wsl2025.org.
- Reste à faire : GPO (jalon 24), modèles de certificats Machines/Users (jalon 25).
