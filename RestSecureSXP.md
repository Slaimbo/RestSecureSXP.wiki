#Généralité
Le but du projet RestSecureSXP est de séparer la partie frontend et backend et ce de manière **sécurisé**.
Pour cela nous avons utiliser la fonctionnalité de Jetty embedded server qui permet d'utiliser le protocole HTTPS (ssl). Ainsi, comme la partie client utilise du java script via Angular, c'est le navigateur qui s'occupe de la cryptographie coté client.

La création des certificats de manière auto-signé et faite cependant la signature par un tiers pose encore quelques problèmes (Choix de let's encrypt comme CA) même si toute la procédure sensé fonctionner est implémenté.

#Déroulement du projet
La principale difficulté a été le manque de connaissance dans les technologies que ça soit en java, cryptographie (RSA, HTTPS, certificats etc..) ou en Java Script. Beaucoup de temps à été nécessaire pour comprendre et implanter ces technologies.

Tout au long du projet nous avons utilisé la méthode scrum avec des durés de sprint d'une semaine.
Notre Product-backlog était : 
* Recherche sur la technologie Jetty (intégré)
* Mise en place du protocole HTTPS entre backend/frontend
* Gérer la certification par un CA.
* Modifier la phase de connexion de GET à POST

Le dernier point ne fait pas entièrement partie de notre projet cependant c'est un grand manque de sécurité
d'effectuer une phase de connexion client avec une requête GET, nous avons donc corrigé cela.

