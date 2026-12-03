# Mon homelab

Mon homelab a beaucoup évolué, toujours avec le même objectif : faire quelque chose qui consomme peu tout en restant puissant. Au départ, il reposait sur deux vieux laptops démontés qui faisaient tourner Proxmox puis je suis passé à un mini PC.

## Mon installation

Aujourd'hui, mon homelab est composé de plusieurs appareils.

- **HP Pro Mini 400 G9** : la machine principale. Elle fait tourner mon Proxmox Virtual Environment et assure l'essentiel de ma puissance de calcul. Je l'ai choisie pour son Intel Core i5-13500T, une architecture récente qui prend en charge le décodage AV1. Plus de détails : [nœud Proxmox HP](docs/Noeud%20Proxmox%20HP.md).
- **Raspberry Pi 4B** : le Pi fait tourner Home Assistant OS ainsi qu'Uptime Kuma. Il pilote toute ma domotique et surveille la disponibilité des services pour m'alerter dès que quelque chose tombe.
- **Switch Netgear** : un switch manageable pour les appareils de ma baie.

Tous ces appareils sont montés dans un rack 10 pouces imprimé en 3D. J'ai modélisé et imprimé chaque élément moi-même en PETG.

## Documentation

| Page | Contenu |
| --- | --- |
| [Nœud Proxmox HP](docs/Noeud%20Proxmox%20HP.md) | la machine principale, son stockage et ses conteneurs |
| [Backup](docs/Backup.md) | stratégie 3-2-1 et sauvegardes |
| [NAS offsite](docs/NAS%20offsite.md) | le NAS de la copie offsite |
| [Réseaux](docs/Reseaux.md) | VNets et segmentation |
| [Firewall](docs/Firewall.md) | microsegmentation par container (à venir) |

## Schéma d'architecture

![](docs/diagram/svg/architecture.drawio.svg)