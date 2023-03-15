## Fonctionnalités :
L'entreprise souhaite disposer de 3 sites web distincts.<br>
-1 site de vente en ligne réservé aux revendeurs<br>
-1 site public présentant ses produits<br>
-1 site de gestion interne<br>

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

## Identification et comparaison des solutions possibles : 
1. Apache¹: Apache, ou plus précisément 'Apache HTTP Server', a été créé par 'The Apache Software Foundation' dans le but de maintenir un serveur HTTP open-source pour les systèmes d'exploitations modernes (UNIX, Windows). Il convient donc de fournir un serveur sécurisé, efficace et extensible qui fournit des services HTTP en synchronisation avec les normes HTTP actuelles. Créé en 1995, il est le serveur web le plus populaire depuis avril 1996.
2. Nginx²: NGINX, ou plus précisément 'NGINX Open Source', est un logiciel libre de serveur Web ainsi qu'un proxy inverse écrit par Igor Sysoev, dont le développement a débuté en 2002 pour les besoins d'un site russe à très fort trafic. Disponible dès le 4 octobre 2004, Nginx a petit à petit gagné en popularité jusqu'à devenir autant populaire qu'Apache.
3. Cloudflare Server³: Cloudflare Server est un serveur web créé par Cloudflare. Il est actuellement le 3ème serveur web le plus utilisé avec environ 20.2% des usages. C'est le serveur principalement utilisé par les sites avec beaucoup de trafic. Mais vu qu'il utilise Nginx comme plate-forme serveur de base, il n'est pas éligible et ne sera pas mentionné dans le reste de l'analyse.

### Comparatifs : 
Pour déterminer quel service est le plus adapté pour Woodytoys, nous allons nous baser sur plusieurs critères : <br>
1. Coût <br>
2. Evolutivité<br>
3. Compatible avec les technologies requises<br>
4. Facilité d'administration



|Critères de sélection |Apache| Nginx|
|---|:-:|:-:|
|Coût|Serveur web gratuit|Serveur web gratuit|
|Compatible avec les technologies requises|Apache est compatible avec les technologies requises (PHP,Mysql, docker)⁴|Nginx est compatible avec les technologies requises (PHP,Mysql, docker)⁵|
|Facilité d'administration|Apache est open-source et très populaire donc une documentation complète et utile s'est formée au cours du temps. Une politique de mise à jour stricte est nécessaire et doit être appliquée à intervalles réguliers.⁶||
|Evolutivité|Il est possible de personnaliser Apache, notamment en ajoutant des modules, mais cela peut vite entrainer des erreurs ou ouvrir des portes à d'éventuelles attaques si cela est réalisé par un débutant. Problèmes de performances sur les sites qui ont un gros trafic.⁶||


|Apache| Accessible gratuitement + open-source sur toutes les plates-formes (Linux, Windows, MacOS et autres)<br>  Beaucoup de fonctionnalités grâce aux nombreux modules<br>  Prise en charge de: HTTP / 2, compression, fichiers statiques et équilibrage de charge<br> Serveur web open-source le plus populaire depuis des années ce qui lui confère une documentation importante<br> Facilement compatible avec Docker et Mysql+PhP(LAMP)|Architecture orientée processus peut entraîner une forte consommation de ressources (donc chargement lent des pages Web et des pannes) et nécessite un module de multitraitement<br> Les fichiers '.htaccess' créent des failles de sécurité s'ils ne sont pas bien configurés<br>  |
|Nginx| Architecture asynchrone pour la gestion de charges élevées<br> 2ème serveur web open-source le plus populaire depuis des années ce qui lui confère une documentation importante<br> Facilement compatible avec Docker et Mysql+PhP(LEMP)<br> Les meilleures capacités de gestion de fichiers statiques, d'équilibrage de charge et de proxy inverse<br>  Usage modéré des ressources mais aussi sa capacité à monter facilement en charge| Configuration plus longue car peu de fonctionnalités présentes par défaut |

## Choix et justification : 
Nous avons donc choisi le serveur web Nginx.<br>
En effet, Nginx répond mieux aux besoins du client en raison de sa capacité à croître et à augmenter le trafic, tout en étant facile à faire évoluer sur un matériel minimal, ce qui le rend durable et plus performant qu’Apache en termes d’évolutivité. De plus, il a été crée pour permettre de traiter de nombreuses requêtes simultanément et le rend donc optimale pour créer des sites web de magasins qui peuvent être visités par de nombreux utilisateurs. Enfin, il est compatible avec les technologies requises, à savoir PhP et MySql, et gère aussi bien des pages statiques que dynamiques.

## Étapes de configuration : 
* Créer les dockerfile (nginx,php,mysql)
* Configurer les fichiers de configuration
* Créer le docker-compose

## Sources : 
1. * Apache, [site officiel d'Apache HTTP Server ](https://httpd.apache.org/), 2023, consulté le 15/03/2023
2. * Wikipédia, [NGINX wiki](https://fr.wikipedia.org/wiki/NGINX), 13 décembre 2022, consulté le 15/03/2023
3. * W3Techs, [Usage statistics of Cloudflare Server](https://w3techs.com/technologies/details/ws-cloudflare), 15/03/2023, consulté le 15/03/2023
   * Cloudflare, [CloudFlare And Open Source Software](https://blog.cloudflare.com/open-source-two-way-street/#:~:text=CloudFlare%20uses%20a%20great%20deal,own%20BSD%2Dlike%20license).), 07/10/2013, consulté le 15/03/2023
4. * Ubuntu, [Ubuntu documentation](https://doc.ubuntu-fr.org/docker_lamp), 11/09/2022, consulté le 15/03/2023
5. * Osteel's blog, [Docker for local web development, part 1: a basic LEMP stack](https://tech.osteel.me/posts/docker-for-local-web-development-part-1-a-basic-lemp-stack), 2020-03-04, consulté le 15/03/2023
6. * Serverguy, [What-is-apache-web-server](https://serverguy.com/servers/what-is-apache-web-server/#webserver), July 14-2022, consulté le 15/03/2023






https://218labs.ma/top-5-serveurs-web-open-source<br>
https://geekflare.com/fr/open-source-web-servers/<br>
https://httpd.apache.org/modules/<br>
https://www.it-connect.fr/conteneuriser-votre-application-web-avec-docker/<br>
https://roygeagea.github.io/docker-tutorials/WebServer/<br>
https://doc.ubuntu-fr.org/docker_lamp<br>
https://doc4dev.com/creer-un-site-web-php-apache-mysql-en-5-minutes-avec-docker/<br>
https://www.zdnet.fr/guide-achat/quels-sont-les-serveurs-web-open-source-39840852.htm<br>
https://www.hostinger.fr/tutoriels/apache-vs-nginx#:~:text=Contrairement%20%C3%A0%20Apache%2C%20NGINX%20ne,augmenter%20les%20performances%20du%20site.