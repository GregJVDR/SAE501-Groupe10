# REMINFRASRV - serveur de secours du site Remote

Windows Server 2025, 10.10.100.2/24, membre de rem.wsl2025.org.

- **DNS secondaire** de la zone rem.wsl2025.org (transfert depuis REMDCSRV), déclaré en NS.
- **DHCP** partenaire du failover avec REMDCSRV (LoadBalance 50 %), autorisé dans l'AD.
- **DFS** : cible des espaces de noms users et Department, groupe de réplication REM-DFS (membre principal), quotas FSRM 20 Mo.
- Les clients reçoivent les deux DNS (10.10.100.1 et 10.10.100.2).
