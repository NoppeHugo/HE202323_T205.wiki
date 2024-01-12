Administration systèmes et réseaux I – Troubleshooting DNS
Pour l’analyse tout au long de ce rapport je vais utiliser wireshark, gns3 ainsi que les fichiers qui nous ont étés donnés. 

### 1 er Scénario :
Le symptôme donné était le suivant :
« L'employé occupant le poste "Client-1" se plaint de ne plus pouvoir naviguer sur Internet depuis la dernière mise à jour du réseau. »

### On démarre les serveurs resolver et soa avec named -g
Ainsi que le server dhcp avec ces commandes :
* touch /var/lib/dhcp/dhcpd.leases
* dhcpd -cf /etc/dhcp/dhcpd.conf 


### Client-1 effectue un ping et un dig vers www.google.com afin de tester le bon fonctionnement du résolveur pour les requêtes internet. Aucune des deux commandes ne réussit, renvoyant plutôt un message d'erreur qui suggère que le client ne parvient pas à accéder à un serveur DNS. Un ping vers 192.168.0.1 (le résolveur) est cependant réussi, confirmant ainsi la disponibilité du résolveur.

![image](https://github.com/NoppeHugo/HE202323_T205/assets/61213088/1998d99c-4911-4904-a17f-4fc739198709)

### Wireshark sur le serveur DHCP
Le client-1 envoie une requête DHCP, et lors de l'analyse avec Wireshark, il apparaît que la réponse du serveur DHCP ne contient apparemment aucune information concernant le serveur DNS à utiliser lors des requêtes DNS émises par le client-1.

![image](https://github.com/NoppeHugo/HE202323_T205/assets/61213088/1edaee2f-0518-406f-a5bb-af946aa42631)

Client-1 est capable d'établir une communication avec le résolveur, mais lorsqu'il effectue une requête DNS, il semble ne pas savoir à quelle adresse transmettre cette demande. Le résolveur ne reçoit aucune requête, et en conséquence, le client-1 affiche un message d'erreur signalant l'indisponibilité d'un serveur. Cette erreur découle du fait que le serveur DHCP n'a jamais transmis l'adresse du résolveur au client-1.

### Le problème :
Le client-1 semble ne pas reconnaître le résolveur comme le serveur à contacter lors d'une requête DNS. Cette situation découle du fait que le serveur DHCP n'a pas transmis l'adresse du résolveur. En examinant le contenu du fichier de configuration du serveur DHCP, on constate l'absence de la commande permettant de spécifier l'adresse d'un serveur DNS.

![image](https://github.com/NoppeHugo/HE202323_T205/assets/61213088/e695c3d8-06ef-4229-98df-37c25140b080)

### Salution : 
Ajout de "option domain-name-servers 192.168.0.1;" dans le fichier de config du DHCP

![image](https://github.com/NoppeHugo/HE202323_T205/assets/61213088/081b7b15-1577-474d-80c2-6f5d1466f345)

### Nouvelle requête DHCP
Une nouvelle requête DHCP est faite depuis client-1 et cette fois ci l'adresse du résolveur (192.168.0.1) fait partie de la réponse envoyé par le serveur DHCP.

![image](https://github.com/NoppeHugo/HE202323_T205/assets/61213088/442f16b6-7995-4a22-b6ba-a10173dff0a3)

La commande "dig www.google.com" et l'analyse avec Wireshark révèlent le processus de résolution DNS. Une requête DNS est envoyée avec succès vers www.google.com et parvient au résolveur. Cependant, le résolveur ne possède pas l'adresse de www.google.com, déclenchant ainsi une requête récursive vers un serveur root (.) via le protocole UDP. La réponse du serveur root dépasse la capacité du protocole UDP, ce qui incite le résolveur à établir une connexion TCP via un "three-way handshake". Cette fois, le résolveur reçoit la réponse complète, obtenant ainsi les adresses du serveur google.com. Le résolveur réitère la requête avec le serveur google.com jusqu'à obtenir l'adresse de www.google.com, permettant ainsi de répondre au client-1 avec l'adresse recherchée.

![image](https://github.com/NoppeHugo/HE202323_T205/assets/61213088/b8e35339-3cfd-4e56-b4c8-e02e10cabba9)


### 2 ème Scénario :

Le symptôme donné était le suivant :
«  L'employé occupant le poste "Client-1" a bien accès à Internet, mais ne peut plus travailler sur le site intranet de l'entreprise. » Ce qui veut dire que l’on va devoir trouver une solution pour accéder à l’intranet de l’entreprise **‘formation.lab’**.
Comme pour le premier scénario on démarre le résolveur, le soa ainsi que le dhcp.

**touch /var/lib/dhcp/dhcpd.leases**
**dhcpd -cf /etc/dhcp/dhcpd.conf **
**named -g**

Tout d’abbord on vérifie si la connexion à internet se fait bien.

![image](https://github.com/NoppeHugo/HE202323_T205/assets/61213088/e5b5e1b7-f782-4705-8b89-c91613420496)

 

Maintenant nous testons de pinger l’intranet avec ‘www.formation.lab’ :

![image](https://github.com/NoppeHugo/HE202323_T205/assets/61213088/0255f86c-7ba0-4aef-8dbe-3e1903da3061)

 
On peut donc essayer de faire la même manipulation et d’observer le trafic entre le résolveur et le switch pour analyser le problème :

![image](https://github.com/NoppeHugo/HE202323_T205/assets/61213088/5564e7cd-b15c-4bd5-9ea9-020ca4d3b0a9)

En analysant la traçe on se rend compte que le résolveur dit au client « No such name A www.formation.lab ». Ce qui nous laisse penser que le problème se situe au niveau du fichier de zone du résolveur. Nous allons donc jeter un coup d’œil dans ces fichiers. **‘etc/bind/named.conf’**
Effectivement, dans ce fichier, aucune présence de la zone **formation.lab**.

![image](https://github.com/NoppeHugo/HE202323_T205/assets/61213088/997b1068-5a42-4564-b8b4-e3fc0fd33c4a)

 
Ici, j’ai donc ajouté cette zone, je peux expliquer les différentes lignes. 
Le ‘type forward’ spécifie le type de la zone, cela signifie que le serveur bind va rediriger les requêtes au soa, qui lui, a les informations. 
Ensuite ‘**forwarders {192.168.0.1 ;} ;**’ contient simplement l’adresse ip du serveur soa, cette ligne donne le chemin à suivre vers le soa.
Finalement ‘forward only ;’ signifie que le serveur bind ne copiera pas les informations du soa une fois trouvée. Il devra à chaque faire une demande pour obtenir les informations qu’il cherche.
Ensuite nous pouvons vérifier si tout est bon dans le fichier du soa. Le fichier ne contient aucune erreur. Nous pouvons également faire les vérifications de ces fichiers à l’aide des commandes :

**named-checkconf named.conf**

![image](https://github.com/NoppeHugo/HE202323_T205/assets/61213088/082b0e6f-6fcc-4b3a-8f26-68a181a019ef)

 
Nous pouvons donc essayer de PING **‘www.formation.lab’**

![image](https://github.com/NoppeHugo/HE202323_T205/assets/61213088/57ed34a2-6009-486f-aa98-232ceb6012a2)

![image](https://github.com/NoppeHugo/HE202323_T205/assets/61213088/57a9ba9d-5d2e-4629-a0db-487043dcf3b9)
 
Nous voyons grâce à wireshark bien la zone qui s’appelle ‘formation.lab’ est bien trouvée et l’échange se fait sans problème.
Cela fonctionne, nous avons donc trouvé que l’erreur se situait au niveau du fichier de configuration du résolveur.

### 3 ème Scénario :

Le symptôme donné était le suivant :
«  Comme pour la situation 2, l'employé occupant le poste "Client-1" a bien accès à Internet, mais ne peut plus travailler sur le site intranet de l'entreprise.  » 

Tout d’abbord nous allons vérifier que la connexion s’éffectue bien à internet avec un **‘ping [www.google.com]’** :

![image](https://github.com/NoppeHugo/HE202323_T205/assets/61213088/aaba8aa7-2bf4-4bb9-8f04-198829b374a8)

 
Cela fonctionne, nous allons donc essayer de ping **[www.formation.lab]** :

![image](https://github.com/NoppeHugo/HE202323_T205/assets/61213088/020eeb2e-227b-4eb3-9ebe-907dfdd0bc6a)

 
Nous allons donc analyser la trace wireshark entre le résolveur et le client :

![image](https://github.com/NoppeHugo/HE202323_T205/assets/61213088/e5741536-7e41-4cff-98a6-b826e636b768)

 
Cette analyse nous permet de comprendre d’où vient le problème. Tout fonctionne jusqu’à ce que le SOA essaye de répondre au résolveur. Dans la section ‘info’ nous pouvons voir les message **« Server failure »**. Cela veut dire que le problème vient du SOA.
On peut donc commencer par analyser le fichier **‘named.conf’** du soa. On peut utiliser la commande **‘named-checkconf’** pour vérifier la syntaxe et la logique du fichier. Nous obtenons ce message, mais nous pouvons ne pas en ternir compte car le **‘dnssec-enable’** ne causera pas d’erreur ici.

![image](https://github.com/NoppeHugo/HE202323_T205/assets/61213088/251d08bb-2b80-4523-bd9b-1c4bf366997d)

Nous pouvons également lire le fichier, aucune erreur ici.
Nous devons donc regarder dans le fichier de zone **‘formation.lab’** :
Dans ce fichier on peut remarquer qu’il manque des points à deux endroits au bout du mot ‘lab’. Il faut des points car ces expressions sont des FQDN, elles sont complètes.

![image](https://github.com/NoppeHugo/HE202323_T205/assets/61213088/ad6638d6-e803-4bec-8c8c-c1a37348c18f)

Après correction de ce problème nous savons pinger **‘www.formation.lab’**. Et nous pouvons finaliser avec une analyse wireshark, la connexion s’effectue bien. Dans la section ‘info’ des traces wireshark ci-dessous, l’erreur **« Server failure »** a disparu.

![image](https://github.com/NoppeHugo/HE202323_T205/assets/61213088/a8037e55-9fa2-4990-94f2-af96e2cf07ff)

![image](https://github.com/NoppeHugo/HE202323_T205/assets/61213088/3b1f5fb3-550a-4ed5-828c-84b2da655163)

