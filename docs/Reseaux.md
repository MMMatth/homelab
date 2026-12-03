# Réseaux

Pour la partie réseaux et la partie segmentation, j'utilise essentiellement les VNets du SDN de Proxmox. J'ai fait le choix de séparer mes LXC par type de conteneurs. Les IP de mes VNets sont également liées à l'ID du conteneur.

Par exemple, un conteneur 510 en production sera dans le VNet n°5 avec l'IP x.x.5.110. Cela facilite beaucoup les choses et rend l'ensemble beaucoup plus lisible et maintenable dans le futur.

## Schéma

![](diagram/svg/reseaux.drawio.svg)