#Généralité
Le but du projet RestSecureSXP est de séparer la partie frontend et backend et ce de manière **sécurisé**.
Pour cela nous avons utilisé la fonctionnalité de Jetty embedded server qui permet d'utiliser le protocole HTTPS (ssl). Ainsi, comme la partie client utilise du java script via Angular, c'est le navigateur qui s'occupe de la cryptographie coté client.

La création des certificats de manière auto-signé est faite, cependant la signature par un tiers pose encore quelques problèmes (Choix de let's encrypt comme CA) même si toute la procédure sensé fonctionner est implémenté.

Un bug a été trouvé et signalé sur le git : l'adresse "HOME" est codé en dure sur la parti client. Elle ne s'adapte donc pas à l'adresse entré par l'utilisateur. Nous n'avons pas corrigé ce bug par manque de temps.

#Installation
Pour que le client puisse se connecter au serveur, il faut modifier une variable pour lui indiquer l'url du serveur.  
La variable se nomme RESTAPISERVER et se trouve dans ./src/main/js/modules/app.js (exemple : RESTAPISERVER = 'https://localhost:8081';)  
Pour lancer le serveur, il faut exécuter gradle run dans la racine du projet.  
Une fois le serveur lancer, il faut lancer google-chrome --disable-web-security --user-data-dir src/main/js/html/index.html pour lancer le client.  
Avant d'utiliser le client, il faut ouvrir un nouvel onglet et se connecter au serveur afin d'accepter le certificat car celui ci est auto signé (exemple : https://localhost:8081).  
Dans l'onglet login de l'application, il faut spécifier l’URL du serveur dans le premier champ (exemple : https://localhost:8081)  
Pour se connecter à un serveur distant en salle de tp, il faut donc :+1:  
-> Modifier la variable RESTAPISERVER (RESTAPISERVER = 'https://ip:8081')  
-> Lancer le client    
-> ouvrir un nouvel onglet et se connecter au serveur afin d'accepter le certificat (https://ip:8081)  
-> spécifier l’URL dans la gui du client dans le champ "server" (https://ip:8081)

#Déroulement du projet
La principale difficulté a été le manque de connaissance dans les technologies que ça soit en java, cryptographie (RSA, HTTPS, certificats etc..) ou en Java Script. Beaucoup de temps à été nécessaire pour comprendre et implémenter ces technologies.

Tout au long du projet nous avons utilisé la méthode scrum avec des durées de sprint d'une semaine.
Notre Product-backlog était : 
* Recherche sur la technologie Jetty (intégré)
* Mise en place du protocole HTTPS entre backend/frontend
* Gérer la certification par un CA.
* Modifier la phase de connexion de GET à POST

Le dernier point ne fait pas entièrement partie de notre projet cependant c'est un grand manque de sécurité
d'effectuer une phase de connexion client avec une requête GET, nous avons donc corrigé cela.

Les sprints back logs : 
* [Sprint 1](https://docs.google.com/document/d/1IjKcwQEzR9y-grS_u4LviYSm5W6KGL7KYUiDCYDWumo/edit?usp=sharing)
* [Sprint 2](https://docs.google.com/document/d/1OJ3Tx0aMDQN24ybe-4y2gcy51bZbilmwdL3hKSLVm-g/edit?usp=sharing)
* [Sprint 3](https://docs.google.com/document/d/1-ouCz0Y-rdZhYGsGWTzBDgyW-Zruk6g2zfvRC7iIkj4/edit?usp=sharing)
* [Sprint 4](https://docs.google.com/document/d/1szG9uzF_jh69l4pE_GLRRd3fAG-WZfB2gShnHf7l1Lg/edit?usp=sharing)
* [Sprint 5](https://docs.google.com/document/d/1w77Y1Uq4zo3PgOoNp0d345Jf5uxcJkurFcm_pi_2rPQ/edit?usp=sharing)
