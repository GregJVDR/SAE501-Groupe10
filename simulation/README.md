# Simulations (avant de toucher au vrai matériel)

## J7 - VLAN sous Packet Tracer

Maquette des VLAN du site HQ dans Cisco Packet Tracer (VLAN, trunks entre les switchs, tests de ping entre les postes). Le fichier `.pkt` est gardé sur nos PC (fichier binaire, pas utile dans Git).

## J8 - OSPF / BGP sous GNS3

Topologie : WANRTR, EDGE1, EDGE2, REMFW (images qemu) + CORESW1 et CORESW2 simulés par des routeurs **c7200** (pas d'image de switch 3750 dans GNS3).

Sur les c7200 on a refait la partie routage des cœurs :
- sous-interfaces 802.1Q pour chaque VLAN, avec **HSRP** (CORESW1 priorité 110, CORESW2 100 par défaut, preempt) ;
- **IP SLA** qui ping l'EDGE + `track 1` : si l'EDGE ne répond plus, la priorité baisse de 20 et l'autre cœur prend la main ;
- OSPF 10 avec authentification MD5 vers les EDGE.

Configs (secrets masqués) : [CORESW1](GNS3_J8/CORESW1.cfg), [CORESW2](GNS3_J8/CORESW2.cfg).
