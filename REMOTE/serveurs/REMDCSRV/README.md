# REMDCSRV - contrôleur du domaine rem.wsl2025.org

**Etat : A faire.** Windows Server 2025, 10.10.100.1/24, passerelle 10.10.100.254 (REMFW).

## Ce qui est prévu

| Service | Prévu |
|---|---|
| AD DS | domaine enfant **rem.wsl2025.org** (NetBIOS REM) sous wsl2025.org |
| DNS | zone rem.wsl2025.org signée DNSSEC, redirecteur vers DCWSL |
| Annuaire | OU Remote > Workers, Computers, Groups, groupes IT / Direction / Warehouse |
| DHCP | étendue 10.10.100.0/24, bail 2 h, failover avec REMINFRASRV |
| DFS | partages users et Department, quota 20 Mo |

La fiche sera complétée au fur et à mesure.
