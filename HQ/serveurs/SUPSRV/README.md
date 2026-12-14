# SUPSRV - supervision (Zabbix)

**Etat : Fait.** VLAN 99 Management, 10.10.99.1. Responsable : Grégoire.

| Elément | Ce qui est fait |
|---|---|
| Zabbix 7.0 | serveur + interface web |
| Switchs et routeurs Cisco | supervisés en SNMP lecture seule sur les 6 équipements (communauté `<masqué>`) |
| ESXi | supervisé |
| Alertes | envoi d'un mail quand un équipement a un problème |
