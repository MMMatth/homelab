# HP Proxmox node

Mon nœud principal est donc un HP Pro Mini 400 G9. Il a un Intel Core i5-13500T et 2 x 16 Go de RAM (possibilité de passer à 2 x 32 Go).

Pour la partie stockage j'ai un SSD NVMe de 512 Go pour le système et les conteneurs, un disque dur 2,5 pouces de 1 To interne ainsi que deux autres disques 2,5 pouces de 1 To en USB pour faire du miroir. Voir : [Backup](Backup.md).

## Ce qui tourne dessus

J'ai fait le choix de tout faire tourner dans des Linux Containers (LXC). Ce choix apporte plus de flexibilité et de visibilité qu'un système avec 3 VM et des Dockers dessus. Cela facilite aussi les sauvegardes gérées par le PVE.

J'ai une vingtaine de conteneurs. J'ai fait le choix de les séparer par des VNets.

Chaque LXC a son propre firewall avec de la microsegmentation, voir [Firewall](Firewall.md).