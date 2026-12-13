# HQWEBSRV - site web IIS et bureau à distance (RDS)

Windows Server 2025, membre de hq.wsl2025.org, 10.10.30.1/24 (DMZ interne derrière HQFWSRV).

| Service | Ce qui est fait |
|---|---|
| Site www | "Default Web Site", https://www.wsl2025.org, http redirige en 301 vers https |
| Site authentication | https://authentication.wsl2025.org, anonyme désactivé, authentification Windows, accès autorisé seulement au groupe HQ\Sales (autres = 401) |
| Certificat | modèle WSFR_Services de WSFR-SUB-CA (www, wsl2025.org, authentication, hqwebsrv) |
| RDS | déploiement complet sur HQWEBSRV, collection "Bureautique", RemoteApps LibreOffice Writer et Calc dans https://hqwebsrv.hq.wsl2025.org/RDWeb |

Publication sur Internet : DNAT de HQFWSRV (217.10.160.1 vers 10.10.30.1, ports 80/443/3389).
