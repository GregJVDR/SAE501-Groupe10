# DNSSRV - DNS public et autorité de certification racine

Debian 13 (Proxmox du site Internet), 8.8.10.1/24, passerelle WANRTR 8.8.10.254.

## DNS (bind9 + DNSSEC)

Extrait de `/etc/bind/named.conf.local` :

```
zone "worldskills.org" {
    type master;
    file "/var/lib/bind/db.worldskills.org";
    dnssec-policy default;
    inline-signing yes;
};
zone "wsl2025.org" {
    type master;
    file "/var/lib/bind/db.wsl2025.org";
    dnssec-policy default;
    inline-signing yes;
};
```

| Zone | Nom | Type | Valeur |
|---|---|---|---|
| worldskills.org | dnssrv | A | 8.8.10.1 |
| | inetsrv | A | 8.8.10.2 |
| | www, ftp | CNAME | inetsrv |
| | wanrtr | A | 8.8.10.254 |
| wsl2025.org | hqfwsrv | A | 217.10.160.1 |
| | vpn, webmail | A | 191.10.157.33 |
| | www, authentication | CNAME | hqfwsrv |

## CA racine WSFR-ROOT-CA

- Créée avec openssl (RSA 4096, 10 ans), clé privée en chmod 600 qui ne sort jamais de DNSSRV.
- A signé le certificat d'INETSRV et la CA intermédiaire **WSFR-SUB-CA** de HQDCSRV (CA:TRUE, pathlen 0, 5 ans).

## Sécurité

fail2ban sur sshd (3 essais). Routes de retour vers les IP publiques du HQ via 8.8.10.254.
