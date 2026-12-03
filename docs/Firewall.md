# Firewall

Chaque LXC utilise le firewall de Proxmox, activé, ce qui permet de faire de la microsegmentation avec une policy de DROP par défaut.

## Principe

- **Un firewall par conteneur** plutôt qu'un seul firewall central. Le firewall natif de Proxmox est *stateful* : les réponses aux connexions autorisées passent sans règle supplémentaire.
- **Policy entrante par défaut : DROP.** Je n'ouvre que les flux dont un conteneur a réellement besoin.
- **Les VNets sont isolés entre eux.** Un conteneur ne parle à un autre VNet que si une règle l'autorise explicitement (voir [Réseaux](Reseaux.md)).
- **L'interface d'administration de Proxmox n'est pas accessible depuis les VNets.**

## Pourquoi par container

Un firewall au niveau du VNet fait confiance à tout ce qui se trouve dedans. Avec un firewall par conteneur, un conteneur compromis ne voit que ce qui lui a été ouvert : cela limite les mouvements latéraux, y compris entre deux conteneurs d'un même VNet.
