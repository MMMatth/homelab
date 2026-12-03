# Backup

Je respecte le principe du **3-2-1**.

Dans le [Noeud Proxmox HP](Noeud%20Proxmox%20HP.md) j'ai deux disques SATA de 1 To branchés en USB ainsi qu'un disque de 1 To directement en SATA dans le PC.

Je fais un miroir du disque SATA sur un des disques USB via un rsync journalier exécuté par une tâche cron. J'ai choisi un rsync plutôt qu'un RAID 1, car j'utilise de l'USB et les micro-coupures y sont fréquentes.

L'autre disque USB sert à stocker des fichiers facilement récupérables. Je l'ai jugé non critique : il ne nécessite aucun miroir.

Une copie offsite est en cours de mise en place grâce à un vieux [NAS offsite](NAS%20offsite.md). Les données sont envoyées vers un dossier où les fichiers sont **copiés** et non mis en miroir : un chiffrement ou une suppression causés par un ransomware ne se propage donc pas à cette copie. Ce NAS ne sera pas au même endroit que le rack principal.