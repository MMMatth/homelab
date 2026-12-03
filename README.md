# Mon homelab

## Mon installation

J'ai plusieurs appareils dans mon homelab.

- **HP Pro Mini 400 G9** : la machine principale. Elle fait tourner mon Proxmox Virtual Environment et assure l'essentiel de ma puissance de calcul. Je l'ai choisie pour son Intel Core i5-13500T, une architecture récente qui prend en charge l'encodage AV1. Plus de détails : hp node
- **Raspberry Pi 4B** : le Pi fait tourner Home Assistant OS ainsi qu'Uptime Kuma. Il pilote toute ma domotique et surveille la disponibilité des services pour m'alerter dès que quelque chose tombe.
- **Switch Netgear** : un switch manageable pour les appareils de ma baie.

Tous ces appareils sont montés dans un rack 10 pouces imprimée en 3D. J'ai modélisé et imprimé chaque élément moi-même en PETG.

## Schéma d'architecture

![](docs/diagram/svg/architecture.drawio.svg)