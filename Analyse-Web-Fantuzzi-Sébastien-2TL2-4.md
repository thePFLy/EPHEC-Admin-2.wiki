## Fonctionnalités :
L'entreprise souhaite disposer de 3 sites web distincts.
-1 site de vente en ligne réservé aux revendeurs
-1 site public présentant ses produits
-1 site de gestion interne

## Besoins techniques : 
Un serveur web pour les 2 sites accessibles en ligne et 1 serveur web pour le site de gestion interne.

### Site interne (ERP)
* PHP
* MySQL
* trusted zone
* 192.168.10.2

### Site vitrine
* Statique (HTML/CSS)
* DMZ
* url : "www.woodytoys.be"

### Site de vente (B2B)
* PHP
* MySQL
* DMZ
* url : "b2b.woodytoys.be"

Et enfin, une base de données isolée dans une DMZ et située derrière un pare-feu.

## Serveurs web possibles : 
Plusieurs serveurs web existent mais seulement 2 sont majoritairement utilisés : 

||Avantages | Inconvénients|
|---|:-:|:-:|
|Apache| Accessible gratuitement + open-source sur toutes les plates-formes (Linux, Windows, MacOS et autres)<br>  Beaucoup de fonctionnalités grâce aux nombreux modules<br>  Prise en charge de: HTTP / 2, compression, fichiers statiques et équilibrage de charge<br> Serveur web open-source le plus populaire depuis des années ce qui lui confère une documentation importante<br> Facilement compatible avec Docker et Mysql+PhP(LAMP)|Architecture orientée processus peut entraîner une forte consommation de ressources (donc chargement lent des pages Web et des pannes) et nécessite un module de multitraitement<br> Les fichiers '.htaccess' créent des failles de sécurité s'ils ne sont pas bien configurés<br>  |
|Nginx| Architecture asynchrone pour la gestion de charges élevées<br> 2ème serveur web open-source le plus populaire depuis des années ce qui lui confère une documentation importante<br> Facilement compatible avec Docker et Mysql+PhP(LEMP)<br> Les meilleures capacités de gestion de fichiers statiques, d'équilibrage de charge et de proxy inverse<br>  Usage modéré des ressources mais aussi sa capacité à monter facilement en charge| Configuration plus longue car peu de fonctionnalités présentes par défaut |

## Choix et justification : 
Nous avons donc choisi le serveur web Nginx.<br>
En effet, Nginx répond mieux aux besoins du client en raison de sa capacité à croître et à augmenter le trafic, tout en étant facile à faire évoluer sur un matériel minimal, ce qui le rend durable et plus performant qu’Apache en termes d’évolutivité. De plus, il a été crée pour permettre de traiter de nombreuses requêtes simultanément et le rend donc optimale pour créer des sites web de magasins qui peuvent être visités par de nombreux utilisateurs. Enfin, il est compatible avec les technologies requises, à savoir PhP et MySql, et gère aussi bien des pages statiques que dynamiques.

## Sources : 
https://218labs.ma/top-5-serveurs-web-open-source<br>
https://geekflare.com/fr/open-source-web-servers/<br>
https://httpd.apache.org/modules/<br>
https://www.it-connect.fr/conteneuriser-votre-application-web-avec-docker/<br>
https://roygeagea.github.io/docker-tutorials/WebServer/<br>
https://doc.ubuntu-fr.org/docker_lamp<br>
https://doc4dev.com/creer-un-site-web-php-apache-mysql-en-5-minutes-avec-docker/<br>
https://www.zdnet.fr/guide-achat/quels-sont-les-serveurs-web-open-source-39840852.htm<br>
https://www.hostinger.fr/tutoriels/apache-vs-nginx#:~:text=Contrairement%20%C3%A0%20Apache%2C%20NGINX%20ne,augmenter%20les%20performances%20du%20site.