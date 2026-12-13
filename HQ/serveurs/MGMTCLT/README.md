# MGMTCLT - poste d'administration Ansible

Les playbooks sont dans le dossier [ansible](ansible). Le mot de passe des switchs n'est **pas** dans les fichiers : il est lu dans la variable d'environnement `ANSIBLE_NET_PASSWORD`.

| Playbook | Rôle | Jalon |
|---|---|---|
| version.yml | version IOS et modèle des 4 switchs | 37 |
| environnement.yml | température, ventilateurs, alimentation des 3750 | 37 |
| interfaces.yml | état up/down des interfaces | 37 |
| backup.yml | copie la running-config de chaque switch sur le TFTP de MGMTCLT | 38 |
| restore.yml | remet une config depuis le TFTP (`ansible-playbook restore.yml -k -l CORESW1`) | 38 |
| ntp.yml | fuseau CET + NTP sur HQINFRASRV (10.10.10.3) | 39 |
