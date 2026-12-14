# DCWSL - racine de la forêt wsl2025.org

**Etat : Fait.** Windows Server 2025, 10.10.10.2/24 (VLAN 10 Servers). Géré par Pierre.

- Contrôleur de la forêt **wsl2025.org** (domaine racine). Les domaines enfants hq.wsl2025.org (HQDCSRV) et rem.wsl2025.org (REMDCSRV) sont dessous.
- DNS de la zone wsl2025.org, complété le 14/12 avec les enregistrements des services, et signé **DNSSEC**.
- Délégations vers les zones enfants hq et rem.
- Source de temps du domaine.
