# HQFWSRV - pare-feu de la DMZ (nftables)

**Etat : Fait.** Debian 13, VM sur l'ESXi.

| Carte | Réseau | Adresse |
|---|---|---|
| ens192 | VLAN 30 DMZ publique | 217.10.160.1/29, passerelle 217.10.160.6 (VIP HSRP des EDGE) |
| ens224 | DMZ interne | 10.10.30.254/24 |
| ens256 | VLAN 10 Servers | 10.10.10.5/24, route 10.10.0.0/16 via 10.10.10.254 |

## Règles nftables (résumé de /etc/nftables.conf)

- **input** : politique drop. SSH et ping seulement depuis le LAN (ens256), ping depuis la DMZ.
- **prerouting (DNAT)** : 217.10.160.1 TCP 80, 443, 3389 vers HQWEBSRV 10.10.30.1.
- **forward** : politique drop. Autorisé : Internet vers HQWEBSRV (80/443/3389), LAN vers HQWEBSRV (80/443/3389 + ping), HQWEBSRV vers LAN.
- Chaque règle a un `counter`, et la fin des chaînes a `counter comment "bloque par policy drop"` pour voir ce qui est bloqué.

Autres : fail2ban (sshd, 3 essais), chrony sur HQINFRASRV avec clé 42, ip_forward activé.
Sur CORESW1/2 : `ip route 10.10.30.0 255.255.255.0 10.10.10.5` pour le retour vers la DMZ.
