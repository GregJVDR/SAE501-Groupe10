# HQINFRASRV - DHCP, NTP, VPN, stockage, fichiers

Debian 13, VM sur l'ESXi, 10.10.10.3/24 (VLAN 10 Servers).

| Service | Ce qui est fait |
|---|---|
| DHCP (isc-dhcp-server) | serveur **primaire** en failover avec HQMAILSRV. VLAN 20 : .50 à .200, bail 2 h (testé avec le poste HQCLT, joint au domaine), DNS 10.10.10.1, NTP 10.10.10.3. VLAN 99 : .50 à .79 |
| NTP (chrony) | serveur de temps du site, avec clé symétrique (ID 42, valeur `<masqué>`), autorise 10.10.10/20/99 |
| Stockage (LVM) | groupe `vgstorage` (2 disques) : `lvdatastorage` 2 Go monté sur /srv/datastorage, `lviscsi` 2 Go pour l'iSCSI |
| iSCSI | cible LIO du noyau (script `cible-iscsi.sh` + service systemd), IQN `iqn.2026-12.org.wsl2025:hqinfrasrv.backup`, accès autorisé seulement à HQMAILSRV |
| Samba | Partage Public en lecture seule (exe et zip refusés), partage Private caché pour tom, emma et jean, accessible seulement depuis les réseaux HQ |
| Intégration AD (jalon 55) | serveur Linux membre du domaine hq.wsl2025.org avec winbind : les comptes AD peuvent se connecter |
| OpenVPN | serveur UDP 4443, authentification par compte AD (PAM winbind), certificat signé par WSFR-SUB-CA |

## Extrait de /etc/openvpn/server/server.conf

```
port 4443
proto udp
dev tun
ca   ca.pem          # WSFR-ROOT-CA + WSFR-SUB-CA
cert vpn.crt
key  vpn.key         # clé privée, jamais copiée ici
dh none
server 10.10.250.0 255.255.255.0
push "route 10.10.0.0 255.255.0.0"
push "dhcp-option DNS 10.10.10.1"
plugin /usr/lib/x86_64-linux-gnu/openvpn/plugins/openvpn-plugin-auth-pam.so openvpn
verify-client-cert none
```

Test : depuis VPNCLT (site Internet) on se connecte avec `HQ\utilisateur`, on reçoit 10.10.250.x et on ping HQ (10.10.10.1) et Remote (10.10.100.1).
