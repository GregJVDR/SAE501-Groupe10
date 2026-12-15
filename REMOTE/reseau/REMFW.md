# REMFW - pare-feu du site REMOTE

**Etat : Fait.** pfSense CE 2.7.2 (VM sur le Proxmox du site Remote). pfSense garde sa config dans un fichier XML qu'on ne peut pas exporter proprement ici (il contient les mots de passe), donc on note les réglages importants.

## Interfaces

| Interface | Réseau | Adresse | Rôle |
|---|---|---|---|
| WAN (vtnet0) | MAN vers WANRTR | 10.116.10.1/28, passerelle 10.116.10.14 | lien vers WANRTR (VRF MAN) |
| LAN (vtnet1) | LAN Remote | 10.10.100.254/24 | passerelle de REMDCSRV, REMINFRASRV, REMCLT |

## Routage OSPF (paquet FRR)

- router-id 10.116.10.1, aire 0.0.0.10
- WAN en point-to-point avec authentification MD5 (clé `<masqué>`)
- LAN en passif (on annonce le réseau mais on ne parle pas OSPF dedans)
- voisin WANRTR 10.116.10.14 en FULL, on apprend 10.10.0.0/16 et la route par défaut

## Filtrage (jalon 48)

Alias :
- `HQ_NETS` : les VLAN du site HQ
- `HQ_TCP` : 22 53 88 135 389 443 445 464 636 3268 3269 9389 49152-65535 (ports AD/DNS/SMB)
- `HQ_UDP` : 53 88 123 137 138 389 464

Règles sur le WAN :
1. OSPF autorisé depuis 10.116.10.14
2. HQ_NETS vers LAN en TCP (HQ_TCP) et UDP (HQ_UDP)
3. ping (echo request)
4. tout le reste bloqué et journalisé (règle par défaut)

Test : depuis HQ, le port 53 de REMDCSRV répond, le port 5985 est bloqué et on le voit dans filter.log.
