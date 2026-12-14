# HQFWSRV - pare-feu de la DMZ (nftables)

**Etat : A faire.** Debian 13, VM sur l'ESXi.

## Ce qui est prévu

| Carte | Réseau | Adresse |
|---|---|---|
| ens192 | VLAN 30 DMZ publique | 217.10.160.1/29, passerelle 217.10.160.6 (VIP HSRP des EDGE) |
| ens224 | DMZ interne | 10.10.30.254/24 |
| ens256 | VLAN 10 Servers | 10.10.10.5/24 |

Règles nftables prévues :
- **input** : politique drop, SSH et ping seulement depuis le LAN.
- **DNAT** : 217.10.160.1 TCP 80, 443, 3389 vers HQWEBSRV 10.10.30.1.
- **forward** : politique drop, on n'ouvre que ce qui va vers HQWEBSRV.

Le fichier `/etc/nftables.conf` sera ajouté ici quand la config sera finie et testée.
