Administration systèmes et réseaux I – Troubleshooting DNS
Pour l’analyse tout au long de ce rapport je vais utiliser wireshark, gns3 ainsi que les fichiers qui nous ont étés donnés. 

### 1 er Scénario :
Le symptôme donné était le suivant :
« L'employé occupant le poste "Client-1" se plaint de ne plus pouvoir naviguer sur Internet depuis la dernière mise à jour du réseau. »

On démarre les serveurs resolver et soa avec named -g
Ainsi que le server dhcp avec ces commandes :
touch /var/lib/dhcp/dhcpd.leases
dhcpd -cf /etc/dhcp/dhcpd.conf 

## Le protocole DHCP :
Le protocole DHCP est un protocole réseau qui permet à un périphérique d'obtenir automatiquement une configuration réseau, notamment une adresse IP, un masque de sous-réseau, une passerelle par défaut, des serveurs DNS, etc.  On parle souvent de DORA, voici :

### Demande d'attribution d'adresse :
Lorsqu'un périphérique rejoint un réseau, il démarre le processus en envoyant une demande DHCP (DHCP Discover) sur le réseau.

### Offre d'attribution d'adresse :
Les serveurs DHCP du réseau qui reçoivent la demande envoient une offre DHCP au périphérique. (DHCP Offer) Chaque offre contient une adresse IP disponible pour le périphérique, ainsi que d'autres informations de configuration.

### Sélection de l'offre par le périphérique :
Le périphérique reçoit plusieurs offres de différents serveurs DHCP. Il sélectionne alors une offre et envoie une demande d'attribution (DHCP Request) au serveur dont il a accepté l'offre.

### Attribution de l'adresse par le serveur DHCP :
Le serveur DHCP qui a reçu la demande envoie une réponse d'attribution (DHCP Acknowledgment) au périphérique, confirmant l'attribution de l'adresse IP et des autres informations de configuration.

### Configuration du périphérique :
Une fois que le périphérique a reçu la réponse d'attribution, il configure son interface réseau avec l'adresse IP et les autres paramètres fournis par le serveur DHCP.

### Renouvellement périodique :
Les adresses IP attribuées par DHCP ne sont généralement pas permanentes. Le périphérique doit périodiquement renouveler son bail DHCP en envoyant une demande de renouvellement au serveur DHCP.

### Libération de l'adresse (facultatif) :
Lorsque le périphérique quitte le réseau ou n'a plus besoin de son adresse IP, il peut libérer cette adresse en envoyant une demande de libération (DHCP Release) au serveur DHCP.

D’abbord on va vérifier que le processus dhcpd fonctionne grâce à la commande :
**‘dhcp ps -A’**

 
![image](https://github.com/NoppeHugo/HE202323_T205/assets/61213088/7e2afbf8-1d85-44fc-90de-62f4d6e0612a)


Netstat -nlpu pour vérifier si le dhcpd écoute sur les bons ports serveur :

![image](https://github.com/NoppeHugo/HE202323_T205/assets/61213088/dfe80f25-4be9-4412-afe4-5bc020b93d6e)

 
Et côté client :

![image](https://github.com/NoppeHugo/HE202323_T205/assets/61213088/c8365bea-eba6-4e54-bc92-d74f7e1f83ff)

Le serveur dhcp écoute bien sur le port 67 pour le dhcp et 68 pour le client.

### Le protocole TCP (Transmission Control Protocol) :
-Établissement de connexion : Utilise une poignée de main à trois voies.
-Transfert de données : Fiable, garantit la livraison sans erreur et dans l'ordre.
-Contrôle de flux et de congestion : Gère le contrôle de flux et surveille la congestion.
-Garantie de livraison : Garantit la livraison des données.
-Vitesse : Un peu plus lent en raison des mécanismes de contrôles.
-Utilisé pour : Transfert de fichiers, pages web, applications où l'intégrité des données est cruciale.

### Le protocole UDP (User Datagram Protocol) :
-Établissement de connexion : Non, aucune poignée de main préalable.
-Transfert de données : Non fiable, pas de garantie de livraison ni d'ordre.
-Contrôle de flux et de congestion : Non, pas de mécanismes de contrôle.
-Garantie de livraison : Aucune garantie, les données peuvent être perdues.
-Vitesse : Plus rapide, pas de surcharge due aux mécanismes de contrôle.
-Utilisé pour : Jeux en ligne, voix sur IP (VoIP), diffusion vidéo, applications où une latence minimale est essentielle.

### On peut aussi rapidement comparer TCP et UDP :
-Fiabilité : TCP est fiable et garantit la livraison des données, tandis qu'UDP est non fiable et ne garantit pas la livraison.
-Vitesse : UDP est généralement plus rapide car il n'a pas les mécanismes de contrôle de TCP.
-Utilisation : TCP est préféré lorsque l'intégrité des données est cruciale (transfert de fichiers, pages web), tandis qu'UDP est utilisé lorsque la vitesse est plus importante que la garantie de livraison totale (jeux, vidéo en streaming).
-Contrôle : TCP offre un contrôle de flux et surveille la congestion, tandis qu'UDP n'a pas de mécanismes de contrôle.

### Capture wireshark :
Le but grâce à cette capture wireshark est de voir si l’échange DHCP DORA s’éffectue correctement entre le client et le serveur dhcp.
Nous avons utilisé la commande ‘dhclient -r’ et ‘dhclient’.

La commande ‘dhclient -r‘ est utilisée pour libérer (release) l'adresse IP attribuée par le serveur DHCP. Le client DHCP envoie un message de libération au serveur DHCP, indiquant qu'il n'a plus besoin de l'adresse IP qui lui a été attribuée. Le serveur DHCP peut alors marquer cette adresse comme disponible pour d'autres périphériques.

La commande ‘dhclient’ est utilisée pour demander une nouvelle adresse IP, au serveur DHCP. Le client DHCP envoie une demande au serveur DHCP pour obtenir une adresse IP et d'autres informations de configuration réseau.

**dhclient -r**

![image](https://github.com/NoppeHugo/HE202323_T205/assets/61213088/f49ea86d-377f-415b-862b-10409459fe5a)

**dhclient **

![image](https://github.com/NoppeHugo/HE202323_T205/assets/61213088/eb448071-0862-4995-9b89-e81823237fbb)

Ici on peut bien observer le **DORA Discover, Offer, Request, ACK**.

Nous allons vérifier que notre client ait bien reçu une adresse ip avec la commande 
Ifconfig ou hostname -l

![image](https://github.com/NoppeHugo/HE202323_T205/assets/61213088/d4870546-bd6b-4071-921b-e39a2131b653)

![image](https://github.com/NoppeHugo/HE202323_T205/assets/61213088/2bd52a1f-8b5a-44f8-be6a-02ebec5c4405)


 
Avec les deux commandes on voit bien que l’adresse ip est **192.168.0.13**
Ensuite on **ping 8.8.8.8** ( ce qui est le server DNS de google)

![image](https://github.com/NoppeHugo/HE202323_T205/assets/61213088/1ea9ee24-729a-45c1-adc0-98433d1f9fe1)
 
Ce qui veut bien dire que le client à acces à internet. (avec cette commande). Nous pouvons conclure avec ces tests que le dhcp est bien configuré.

**Analysons maintenant le DNS :**
On va essayer de ping google.com

![image](https://github.com/NoppeHugo/HE202323_T205/assets/61213088/109f2350-e192-4f15-972f-dcfc82ce2098)

On peut observer que cela ne fonctionne pas au niveau de la résolution du nom de domaine, nous savons donc que le problème vient du DNS.
Essayons plus précisément la commande **dig**

![image](https://github.com/NoppeHugo/HE202323_T205/assets/61213088/8148e9d7-54a7-4d08-bb47-62cda0e75100)

 
Même résultat avec la commande **nslookup**

![image](https://github.com/NoppeHugo/HE202323_T205/assets/61213088/340d7d3d-9db3-4401-811f-fdfe6f2f36ac)

On doit donc regarder les fichiers de configurations du résolver.
Le fichier ‘named.conf’ que l’on a appris à analyser et configurer ne semble pas avoir d’erreur. On peut aussi vérifier rapidement grâce à la commande **named-checkconf**

![image](https://github.com/NoppeHugo/HE202323_T205/assets/61213088/bdb8a791-df07-475c-8234-e77ebf37cc03)

Ici on peut observer un message concernant dnssec, mais ceci n’est pas grave dans notre cas nous pouvons laisser cette instruction dans le fichier. 
On peut donc se pencher du coté du dhcp et vérifier ses fichiers de configurations. Et dans ‘dhcpd.conf’, nous pouvons apercevoir qu’il manque une ligne pour annoncer le server dhcp aux clients. Nous allons donc ajouter cette ligne :
**‘option domain-name-servers 192.168.0.1 ;’**

![image](https://github.com/NoppeHugo/HE202323_T205/assets/61213088/15635e5e-3b5d-434a-8dcb-a77a6f58f947)

En effet après avoir configuré le résolveur, il faut aussi ajouter cette instruction dans le fichier de configuration du dhcp. Cette ligne permet de donner l’adresse du résolveur aux clients. C’est donc à cause de cela que les clients n’obtenaient pas de réponse avec l’adresse **[www.google.com]**

### Fonctionnement du DNS :

Le DNS est un système essentiel sur Internet qui permet de traduire les noms de domaine en adresses IP, facilitant ainsi la localisation des ressources réseau. Voici une vue rapide de certains aspects clés :

**Hiérarchie des Noms de Domaines :**
Les noms de domaines sont structurés en une hiérarchie, avec des domaines de premier niveau (TLD) comme .com, des domaines de deuxième niveau (par exemple, google.com), et des sous-domaines (par exemple, www.google.com). Cette structure organise les noms de manière logique et évite les conflits.

**Rôle des Serveurs DNS :**
Les serveurs DNS sont responsables de la résolution des noms de domaine en adresses IP. Ils sont organisés en une hiérarchie, avec des serveurs racine au sommet, suivis de serveurs de domaine de premier niveau (TLD), puis de serveurs autoritaires pour des domaines spécifiques. Ces serveurs travaillent ensemble pour fournir des réponses aux requêtes DNS.

**Protocoles DNS :**
Le DNS utilise principalement deux protocoles : DNS (en mode non sécurisé) et DNS over TLS (DoT) ou DNS over HTTPS (DoH) pour sécuriser les communications DNS. DNSSEC est une extension de sécurité qui signe numériquement les enregistrements DNS pour garantir leur authenticité.

**Reverse DNS :**
Le reverse DNS est utilisé pour traduire une adresse IP en nom de domaine. C'est l'inverse du processus standard du DNS. Cela peut être utile pour vérifier l'authenticité d'une adresse IP ou pour des applications qui nécessitent la résolution inverse.
Maintenant nous pouvons ping [www.google.com]

![image](https://github.com/NoppeHugo/HE202323_T205/assets/61213088/45ff44db-8d2f-45ac-81e1-2679fb1d02a4)

 
Avec dig on peut tester notre résolveur et observer la trace wireshark

![image](https://github.com/NoppeHugo/HE202323_T205/assets/61213088/e61be9af-2d50-455c-8091-a4cb2cc661a9)

 
On peut observer une requête récursive entre le client et le résolveur.
Vérifions que le client possède bien un résolveur grâce à nslookup : On constate donc qu’il est bien présent avec son ip **‘192.168.0.1’**.

![image](https://github.com/NoppeHugo/HE202323_T205/assets/61213088/f2ac405d-eeaf-45be-bd4f-d9284498f0b7)
 
Le problème est donc résolu.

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

