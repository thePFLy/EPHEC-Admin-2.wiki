Pour l'analyse d'un service, le travail consiste à partir du cahier des charges, à relever toutes les fonctionnalités et demandes liées à ce service, et à y proposer une réponse. La démarche d'analyse doit respecter la structure ci-dessous :

    Identification dans le cahier des charges des fonctionnalités et demandes liée au service
    Identification des besoins techniques découlant de l'étape précédente
    Identification des choix architecturaux à poser :
        Discussion des alternatives possibles
            Pour le web : Positionnement et communication serveurs web / DB, utilisation éventuelle de proxy, ...
            Pour le mail : Gestion des identités utilisateurs, stockage des boites mails, ...
        Justification du choix posé
        Traduction du choix d'architecture en schéma réseau
    Choix des solutions logicielles
        Détermination des critères de choix en regard de la demande du client
        Identification des solutions possibles
        Classification des solutions identifiées en regard des critères, sur base d'éléments factuels référencés
        Présentation du choix et justification de la solution sélectionnée
    Synthèse de la solution finale et de son architecture : Description de l'ensemble et identification des éléments importants de la configuration.

Les sources seront bien entendu reprises dans une bibliographie adéquatement présentée et référencées dans le texte aux endroits où elles sont exploitées.

Les aspects Green IT et développement durable ont été mentionnés par le client dans le cahier des charges. C'est un questionnement qu'il est important d'intégrer à vos futures pratiques professionnelles (que ce soit pour des raisons écologiques, éthiques, ou plus prosaïquement économique). Nous vous proposons donc dans le cadre de ces analyses d'intégrer ces critères dans votre argumentation. Vous pouvez ainsi réfléchir en terme de modèle de développement (open source ou propriétaire), en terme de sobriété numérique (choisir la solution nécessaire sans superflu), ou encore en terme de source d'énergie (ex : comment est géré l'alimentation / le refroidissement des datacenters utilisés). 
--------------------------------------------------------------------------------------------------------------

## Besoins techniques : 
Un serveur web avec 3 sites web différents sont nécessaires : 

### Site interne (ERP)
* PHP
* MySQL
* réseau local uniquement

### Site vitrine
* Statique (HTML/CSS)
* url : "www.woodytoys.be"

### Site de vente (B2B)
* PHP
* MySQL
* url : "b2b.woodytoys.be"

-->Détail : 1 seule DB

## Serveurs web possibles : 
Plusieurs serveurs web existent mais seulement 2 sont majoritairement utilisés : 

||Avantages | Inconvénients|
|---|:-:|:-:|
|Apache| Accessible gratuitement + open-source sur toutes les plates-formes (Linux, Windows, MacOS et autres)<br>  Beaucoup de fonctionnalités grâce aux nombreux modules<br>  Prise en charge de: HTTP / 2, compression, fichiers statiques et équilibrage de charge<br> Serveur web open-source le plus populaire depuis des années ce qui lui confère une documentation importante<br> Facilement compatible avec Docker et Mysql+PhP(LAMP)|Architecture orientée processus peut entraîner une forte consommation de ressources (donc chargement lent des pages Web et des pannes) et nécessite un module de multitraitement<br> Les fichiers '.htaccess' créent des failles de sécurité s'ils ne sont pas bien configurés<br>  |
|Nginx| Architecture asynchrone pour la gestion de charges élevées<br> 2ème serveur web open-source le plus populaire depuis des années ce qui lui confère une documentation importante<br> Facilement compatible avec Docker et Mysql+PhP(LEMP)<br> Les meilleures capacités de gestion de fichiers statiques, d'équilibrage de charge et de proxy inverse<br>  Usage modéré des ressources mais aussi sa capacité à monter facilement en charge| Configuration plus longue car peu de fonctionnalités présentes par défaut |

## Choix et justification : 
Nous avons donc choisi le serveur web Nginx.
En effet, Nginx répond mieux aux besoins du client en raison de sa capacité à croître et à augmenter le trafic, tout en étant facile à faire évoluer sur un matériel minimal, ce qui le rend plus performant qu’Apache en termes d’évolutivité. De plus, il a été crée pour permettre de traiter de nombreuses requêtes simultanément et le rend donc optimale pour créer des sites web de magasins qui peuvent être visités par de nombreux utilisateurs. Enfin, il est compatible avec les technologies requises, à savoir PhP et MySql, et gère aussi bien des pages statiques que dynamiques.

## Sources : 
https://218labs.ma/top-5-serveurs-web-open-source
https://geekflare.com/fr/open-source-web-servers/
https://httpd.apache.org/modules/
https://www.it-connect.fr/conteneuriser-votre-application-web-avec-docker/
https://roygeagea.github.io/docker-tutorials/WebServer/
https://doc.ubuntu-fr.org/docker_lamp
https://doc4dev.com/creer-un-site-web-php-apache-mysql-en-5-minutes-avec-docker/
https://www.zdnet.fr/guide-achat/quels-sont-les-serveurs-web-open-source-39840852.htm
https://www.hostinger.fr/tutoriels/apache-vs-nginx#:~:text=Contrairement%20%C3%A0%20Apache%2C%20NGINX%20ne,augmenter%20les%20performances%20du%20site.