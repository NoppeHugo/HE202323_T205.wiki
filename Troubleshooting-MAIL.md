                         Noppe Hugo L2 Administration systèmes et réseaux I 02/01/24

Dans ce rapport je vous expliquerai la démarche que j'ai suivi pour la résolution des troubleshooting Mail dans le cadre du cours d'Administration systèmes et réseaux I. Je ferai également quelques rappels théoriques ou/et explications.
 
**Les resources utilisées sont :** Wireshark, GNS3, les labos fournis pour le troubleshooting*.

**Quelques commandes utiles :** 
* named -g (pour démarrer le résolver et le soa) 
* dhcpd (pour démarrer le dhcp) 
* postfix start, 
* dovecot (pour démarrer les services postfix et dovecot sur le serveur mail).



EXPLIQUER le fonctionnement du mail (architecture, format, protocoles)
service de transport utilisé + explication complète d'un envoi de mail


Fonctionnement du Mail :

Le système de messagerie électronique (mail) est basé sur une architecture client-serveur. Voici une explication simple et structurée du fonctionnement du mail, en mettant en avant les principaux composants, le format des messages, et les protocoles utilisés.

Composants du Système de Messagerie :

Utilisateur (Client) : L'utilisateur interagit avec un client de messagerie (comme Outlook, Thunderbird, ou un client webmail) pour composer, envoyer, recevoir et lire des e-mails.

Serveur de Messagerie (Mail Server) : Les serveurs de messagerie stockent, transmettent, et gèrent les e-mails. Il y a deux types principaux :

Serveur SMTP (Simple Mail Transfer Protocol) : Responsable de l'envoi des e-mails.

Serveur IMAP (Internet Message Access Protocol) ou POP3 (Post Office Protocol) : Permet aux utilisateurs de récupérer leurs e-mails.

Format des Messages :

Enveloppe : Contient les informations de routage (adresse de l'expéditeur, destinataire, etc.) qui sont utilisées par les serveurs de messagerie pour acheminer le message.

Corps du Message : Contient le contenu réel du message, y compris le texte, les pièces jointes, etc.

Protocoles Utilisés :

SMTP (Simple Mail Transfer Protocol) : Utilisé pour l'envoi des e-mails entre les serveurs de messagerie. Il fonctionne de manière asynchrone.

IMAP (Internet Message Access Protocol) : Permet aux utilisateurs de récupérer et de gérer leurs e-mails stockés sur le serveur. Il permet de consulter les messages sans les télécharger.

POP3 (Post Office Protocol) : Permet également de récupérer les e-mails, mais les télécharge sur l'appareil de l'utilisateur. Ils sont généralement supprimés du serveur après le téléchargement.

Envoi d'un E-mail (SMTP) :

1. L'utilisateur compose un e-mail dans son client de messagerie.
2. Lorsqu'il clique sur "Envoyer", le client de messagerie communique avec le serveur SMTP de l'expéditeur.
3. Le serveur SMTP de l'expéditeur vérifie l'adresse du destinataire et transfère le message au serveur SMTP du destinataire.
4. Le serveur SMTP du destinataire stocke le message dans la boîte aux lettres du destinataire.
5. Le destinataire peut récupérer le message via IMAP ou POP3.

Réception d'un E-mail (IMAP ou POP3) :

Étape 1 : Le client de messagerie du destinataire communique avec le serveur IMAP ou POP3.

Étape 2 : Pour IMAP, le client peut voir les en-têtes des messages sans les télécharger. Pour POP3, le client télécharge les e-mails sur son appareil.

Étape 3 : Une fois l'e-mail récupéré, le client de messagerie peut le stocker localement, permettant à l'utilisateur de lire les messages hors ligne.

Étape 4 : Les e-mails restent sur le serveur (IMAP) ou sont supprimés après le téléchargement (POP3), selon la configuration.

Cela résume de manière simplifiée le fonctionnement du système de messagerie électronique, en mettant en lumière les principales étapes de l'envoi et de la réception d'un e-mail.

## 1 er Scénario :
<img width="369" alt="image" src="https://github.com/NoppeHugo/HE202323_T205/assets/61213088/3bd24152-96b5-406d-b9f1-7394c216118a">
<img width="437" alt="image" src="https://github.com/NoppeHugo/HE202323_T205/assets/61213088/fdd84fd0-558e-41c1-a6c7-108e6693ffe4">

Envoi de Mail Client 1 SMTP (mutt + mail)
<img width="691" alt="image" src="https://github.com/NoppeHugo/HE202323_T205/assets/61213088/36aa6b88-458e-432c-b175-12900be5326a">
<img width="469" alt="image" src="https://github.com/NoppeHugo/HE202323_T205/assets/61213088/8d64491e-0b1b-430f-ac3a-381ecf4e7a0c">

Envoi de Mail Client 2 SMTP (mutt + mail)
<img width="703" alt="image" src="https://github.com/NoppeHugo/HE202323_T205/assets/61213088/8e6c296e-24f1-4e42-af79-7c989b09cbba">


Requête IMAP Client 1 (mutt)
<img width="692" alt="image" src="https://github.com/NoppeHugo/HE202323_T205/assets/61213088/7d12caf4-13f4-426c-9775-e13944b86705">
<img width="676" alt="image" src="https://github.com/NoppeHugo/HE202323_T205/assets/61213088/2c359c08-f765-464f-884e-610122df260d">

Problème trouvé
L'adresse du réseau est la mauvaise dans le fichier main.cf
<img width="363" alt="image" src="https://github.com/NoppeHugo/HE202323_T205/assets/61213088/a81f1d97-9991-41e6-a1ec-5cc2838f7755">

Solution, on corrige le réseau
Requête SMTP Mail Client 1
<img width="925" alt="image" src="https://github.com/NoppeHugo/HE202323_T205/assets/61213088/d47d1685-42cf-4f8a-940d-c2a4773806e2">

Requête SMTP Mail Client 2
<img width="917" alt="image" src="https://github.com/NoppeHugo/HE202323_T205/assets/61213088/fc1d7430-c1f3-42a0-843d-4f0b81918dd6">

On peut constater que les mails ont bien étés reçus 
<img width="369" alt="image" src="https://github.com/NoppeHugo/HE202323_T205/assets/61213088/055e4aed-6a65-44c2-8ccb-d1e8ff9ce917">
<img width="382" alt="image" src="https://github.com/NoppeHugo/HE202323_T205/assets/61213088/3193c4db-dfb6-43bf-b24d-a2cbf8a622d3">

Port 110 (POP3) :

Dovecot écoute sur le port 110 pour le protocole POP3.
POP3 est un protocole qui permet aux clients de télécharger des e-mails depuis le serveur de messagerie vers leur propre appareil.
Lorsqu'un client de messagerie utilise POP3 pour récupérer des e-mails, il se connecte au serveur Dovecot sur le port 110.
Port 143 (IMAP) :


## 2 ème Scénario

Requête IMAP client-1
<img width="371" alt="image" src="https://github.com/NoppeHugo/HE202323_T205/assets/61213088/fb9915e9-483b-4962-b8c5-6261cf6cf2f8">
<img width="930" alt="image" src="https://github.com/NoppeHugo/HE202323_T205/assets/61213088/36725ec9-0327-423b-a8c4-c97c8b314eab">



Requête IMAP client-2
<img width="370" alt="image" src="https://github.com/NoppeHugo/HE202323_T205/assets/61213088/2a90e397-eb58-40d4-aa9e-821bdde0acb2">
<img width="932" alt="image" src="https://github.com/NoppeHugo/HE202323_T205/assets/61213088/18801650-64dc-479f-ae1b-c76a9726446a">


Netstat =nltpu
<img width="372" alt="image" src="https://github.com/NoppeHugo/HE202323_T205/assets/61213088/90773f6d-6a29-4b52-8927-1c1965793fc0">


Erreur regarder logs
/var/log/dovecot.log
Permission denied
<img width="774" alt="image" src="https://github.com/NoppeHugo/HE202323_T205/assets/61213088/bae1e0e6-6ddc-4f20-b4ca-6d13798567ff">

Regarder fichier
<img width="512" alt="image" src="https://github.com/NoppeHugo/HE202323_T205/assets/61213088/39def67c-dd6b-4bc1-aa0c-0a609e437807">

Dovecot écoute sur le port 143 pour le protocole IMAP.
IMAP est un protocole qui permet aux clients de messagerie de consulter et de manipuler des messages directement sur le serveur sans les télécharger.
Lorsqu'un client de messagerie utilise IMAP, il se connecte au serveur Dovecot sur le port 143.

Correction du fichier dovecot.conf : 

avec mail_privileged_group = mail
<img width="355" alt="image" src="https://github.com/NoppeHugo/HE202323_T205/assets/61213088/981c1980-db61-444c-8932-d4f04ce8e6b8">


Vérifions que cela fonctionne après l'ajout de cette commande :
Requête IMAP sur le client1:
![image](https://github.com/NoppeHugo/HE202323_T205/assets/61213088/2b521a3d-b255-4ca9-a395-ef9a23fc847d)


Le client-1 a initié avec succès une requête IMAP sur le port 143 afin de récupérer le contenu de la boîte de réception (INBOX) de l'utilisateur. Contrairement à la tentative précédente, le serveur n'a pas renvoyé de message d'erreur cette fois-ci, mais a plutôt transmis les informations relatives à la boîte de réception de l'utilisateur. En résumé, la requête IMAP a été accomplie avec succès.


***
