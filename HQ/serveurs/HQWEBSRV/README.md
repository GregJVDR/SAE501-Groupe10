# HQWEBSRV - site web IIS et bureau à distance (RDS)

**Etat : En cours.** Windows Server 2025, membre de hq.wsl2025.org, 10.10.30.1/24 (DMZ interne derrière HQFWSRV).

| Service | Avancement |
|---|---|
| Site www | IIS installé, page "Bienvenue sur www.wsl2025.org" |
| Site authentication | site créé, authentification Windows, accès limité au groupe HQ\Sales |
| Certificat | modèle WSFR_Services de WSFR-SUB-CA |
| RDS | déploiement en cours (collection "Bureautique", Writer et Calc dans RDWeb) |

Reste : finir les tests depuis l'extérieur (passe par HQFWSRV, pas encore prêt).
