**TCP/IP**
Vérifie la réception des packets et les ports, si bien arrivé ou non

**Le champ WINDOW**
Dire le nombre de bytes qu’on a recu
Si on a une petite fenêtre on aura bcp de communication (ack) ?
Quand la fenêtre est grande on a parfois des problèmes de pertes de packets

**### TP1**
Affiche fichiers même ceux cachés		**ls -a /chemin/vers/le/repertoire**
Infos sur le propriétaire				**ls -l /chemin/vers/le/fichier**
Créer de nouveaux fichiers			**touch mon_fichier.txt**
cherche motif dans le fichier fichier		**grep "motif" fichier.txt**

Insérer du texte
**echo "Lorem ipsum dolor sit amet," > fichier1.txt**
**echo "consectetur adipiscing elit," >> fichier1.txt**
**echo "sed do eiusmod tempor incididunt ut labore et dolore magna aliqua." >> fichier1.txt**

Afficher les deux dernières lignes du fichier :	**tail -2 fichier1.txt**
Afficher les lignes du fichier qui contiennent "dolor" :	**grep "dolor" fichier1.txt**
Afficher, parmi les deux dernières lignes du fichier, celles qui contiennent "labor" :			**tail -2 fichier1.txt | grep "labor"**

La commande **umask** est utilisée pour définir les permissions par défaut lors de la création de fichiers et de répertoires
Lorsque la commande ps est utilisée sans spécifier de paramètre, elle affiche les processus appartenant à l'utilisateur courant dans le terminal actuel. Ces processus sont généralement limités à ceux qui sont associés à la session en cours de l'utilisateur.

Quelques options intéressantes de la commande ps incluent :

**-e** : Affiche tous les processus de tous les utilisateurs.
**-a** : Affiche tous les processus de tous les utilisateurs, avec le nom complet de la commande.
**-u** : Affiche des informations détaillées sur les processus, y compris le nom de l'utilisateur, l'ID du processus (PID), le pourcentage d'utilisation CPU, le pourcentage d'utilisation de la mémoire (MEM), le temps CPU, etc.

**kill [options] PID**
options : Ce sont les options de la commande kill. Par exemple, -9 est utilisé pour envoyer un signal SIGKILL, qui tue immédiatement un processus sans permettre un nettoyage approprié.
PID : C'est l'ID du processus que vous souhaitez arrêter.

Pour vous connecter à une machine distante via SSH, utilisez la commande suivante :
**ssh nomutilisateur@adresseip **

Pour transférer des fichiers entre votre machine et la machine distante, vous pouvez utiliser les commandes scp (Secure Copy) ou sftp (Secure FTP). Voici comment faire avec scp :
**scp chemin_local/mon_fichier.txt nom_utilisateur@adresse_ip_ou_nom_de_domaine:chemin_distant/**

Pour copier un fichier depuis la machine distante vers votre machine :
**scp nom_utilisateur@adresse_ip_ou_nom_de_domaine:chemin_distant/mon_fichier.txt chemin_local/**

Pour examiner le fichier /var/log/messages en temps réel, vous pouvez utiliser la commande tail avec l'option -f pour suivre les nouvelles entrées au fur et à mesure qu'elles sont ajoutées au journal :
**tail -f /var/log/messages**


Pour afficher les 10 dernières lignes du fichier /var/log/messages, utilisez la commande tail avec l'option -n :
**tail -n 10 /var/log/messages**

Pour afficher toutes les lignes du fichier /var/log/messages concernant le processus dhclient, vous pouvez utiliser la commande grep pour filtrer les résultats :
**grep "dhclient" /var/log/messages**

Pour démarrer le service SSH (Secure Shell) :
**sudo systemctl start ssh**

Pour arrêter le service SSH :
**sudo systemctl stop ssh**