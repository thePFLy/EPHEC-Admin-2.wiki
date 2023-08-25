Ajouts demandés : expliquer plus l'architecture(un serv en trusted, autre en dmz); dire pq en dmz y a 1 ou 2 containers avec nginx-reverse proxy
•	J'aurais bien voulu lire une justification de votre architecture à deux serveurs web.
•	Mentionner Cloudfare comme candidat n'est pas opportun, il ne s'agit pas d'un logiciel serveur web comme tu l'indiques toi même.
•	Ta démarche argumentaire est conforme à ce qui est demandé, mais j'aurais souhaité plus de critères (et notamment des critères concernant la sécurité!), qui me paraissent plus importants que les performances (WoodyToys n'a pas l'ambition de rigaliser avec Neflix...)
•	Les étapes de configuration sont trop peu précises, tu ne parles même pas de la DB, ou des restrictions d'accès.


## Fonctionnalités :
L'entreprise souhaite disposer de 3 sites web distincts.<br>
-1 site de vente en ligne réservé aux revendeurs<br>
-1 site public présentant ses produits<br>
-1 site de gestion interne<br>

## Besoins techniques : 
Un serveur web pour les 2 sites accessibles en ligne et 1 serveur web pour le site de gestion interne.
Le serveur web qui contiendra les 2 sites accessibles en ligne sera en DMZ et le serveur web qui contiendra le site de gestion interne sera dans la Trusted zone. En effet, les sites accessibles en ligne constituent des risques potentiels (cf securité web) et doivent donc être placés dans la dmz.
Le site de gestion interne ne présente pas ces risques et peut être placé dans la trusted zone.

### Site interne (ERP)
* PHP
* MySQL
* trusted zone
* 192.168.10.2

### Site vitrine
* Statique (HTML/CSS)
* DMZ
* exemple d'url : "www.woodytoys.be"

### Site de vente (B2B)
* PHP
* MySQL
* DMZ
* exemple d'url : "b2b.woodytoys.be"

Et enfin, une base de données isolée dans une DMZ et située derrière un pare-feu.

## Identification et comparaison des solutions possibles : 
1. Apache¹: Apache, ou plus précisément 'Apache HTTP Server', a été créé par 'The Apache Software Foundation' dans le but de maintenir un serveur HTTP open-source pour les systèmes d'exploitations modernes (UNIX, Windows). Il convient donc de fournir un serveur sécurisé, efficace et extensible qui fournit des services HTTP en synchronisation avec les normes HTTP actuelles. Créé en 1995, il est le serveur web le plus populaire depuis avril 1996.
2. Nginx²: NGINX, ou plus précisément 'NGINX Open Source', est un logiciel libre de serveur Web ainsi qu'un proxy inverse écrit par Igor Sysoev, dont le développement a débuté en 2002 pour les besoins d'un site russe à très fort trafic. Disponible dès le 4 octobre 2004, Nginx a petit à petit gagné en popularité jusqu'à devenir autant populaire qu'Apache.
3. Lighttpd³: Lighttpd existe depuis 2003. Il est utilisé par environ 0,1% des sites Web et est distribué sous licence BSD.

### Comparatifs : 
Pour déterminer quel service est le plus adapté pour Woodytoys, nous allons nous baser sur plusieurs critères : <br>
1. Coût: En tant qu'entreprise, le but est de générer le plus grand profit possible donc un coût de production et d'entretien minimal est recherché.<br>
2. Evolutivité: Une entreprise vise à avoir de plus en plus de clients donc il faut que l'infrastructure puisse évoluer<br>
3. Compatible avec les technologies requises<br>
4. Facilité d'administration: Pour Woodytoys, une gestion facile et intuitive permet de réduire les coûts liés à la formation et à l'emploi de personnel qualifié.
5. Sécurité : En tant qu'entreprise, une bonne sécurité est nécessaire pour maintenir l'intégrité, la confidentialité et la disponibilité de ses données.



|Critères de sélection |Apache| Nginx| Lighttpd|
|---|:-:|:-:|:-:|
|Coût|Serveur web gratuit|Serveur web gratuit. Nginx est apprécié aussi en raison de son usage modéré des ressources.⁴|Serveur web gratuit|
|Compatible avec les technologies requises|Apache est compatible avec les technologies requises (PHP,Mysql, docker). Prise en charge de HTTP / 2, compression, fichiers statiques.⁵|Nginx est compatible avec les technologies requises (PHP,Mysql, docker). Les meilleures capacités de gestion de fichiers statiques.⁶|Lighttpd est compatible avec les technologies requises (PHP,Mysql,docker) mais avec FastCGI.¹¹|
|Facilité d'administration|Apache est open-source et très populaire donc une documentation complète et utile s'est formée au cours du temps. Une politique de mise à jour stricte est nécessaire et doit être appliquée à intervalles réguliers. Apache a un site de documentation sur la mise à jour de leur service.⁷|Nginx est open-source et également très populaire donc une documentation complète et utile s'est formée au cours du temps. Nginx a un site user-friendly concernant la maintenance et la mise à jour de leur service.⁸|Lighttpd est open-source mais bien moins populaire que les 2 précedents donc moins de documentation et le site officiel n'a pas un design user-friendly.¹²|
|Evolutivité|Il est possible de rajouter des fonctionnalités à Apache, notamment en ajoutant des modules, mais cela peut vite entrainer des erreurs ou ouvrir des portes à d'éventuelles attaques si cela est réalisé par un débutant. Problèmes de performances sur les sites qui ont un gros trafic.⁹|Nginx repose sur une architecture événementielle asynchrone, ce qui permet de gérer des sessions simultanées massives. NGINX est particulièrement populaire en raison de sa capacité à croître et à augmenter le trafic, tout en étant facile à faire évoluer sur un matériel minimal.¹⁰|LigHTTPd n'a qu'un seul fichier de configuration et qu'il ne supporte pas les fichiers '.htaccess'.¹¹|
|Sécurité|Apache est un serveur web ancien qui possède une longue histoire de développement et de sécurité et possède donc une gamme de modules de sécurité accompagnées de nombreuses documentations.⁷|Nginx possède aussi des fonctionnalités de sécurité.¹³ |Lighttpd est connu pour sa sécurité¹⁴ mais il est difficile de trouver de la documentation précise à ce sujet.|

## Choix et justification : 
Nous avons donc choisi le serveur web Nginx.<br>
En effet, Nginx répond mieux aux besoins du client en raison de sa capacité à croître et à augmenter le trafic, tout en étant facile à faire évoluer sur un matériel minimal, ce qui le rend durable et plus performant qu’Apache en termes d’évolutivité. De plus, il a été crée pour permettre de traiter de nombreuses requêtes simultanément et le rend donc optimale pour créer des sites web d'entreprises qui peuvent être visités par un nombre croissant d'utilisateurs. En plus, il n'y a pas besoin de FastCGI(Lighttpd) et il n'y a pas un grand nombre de modules qui peuvent rendre l'implémentation complexe. Enfin, il est compatible avec les technologies requises, à savoir PhP et MySql, gère aussi bien des pages statiques que dynamiques et possède suffisamment de fonctionnalité de sécurité.

## Étapes de configuration : 
* Créer les dockerfile (nginx,php,mysql)
* Configurer les fichiers de configuration
* Créer le docker-compose

## Sources : 
1. * Apache, [site officiel d'Apache HTTP Server ](https://httpd.apache.org/), consulté le 15/03/2023
2. * Wikipédia, [NGINX wiki](https://fr.wikipedia.org/wiki/NGINX), 13 décembre 2022, consulté le 15/03/2023
3. * Zdnet, [5 serveurs web open source](https://www.zdnet.fr/guide-achat/quels-sont-les-serveurs-web-open-source-39840852.htm), 17 mars 2022, consulté le 15/03/2023
   * Wiki Deimos, [Lighttpd : Installation et configuration d'une alternative d'Apache](https://wiki.deimos.fr/Lighttpd_:_Installation_et_configuration_d'une_alternative_d'Apache.html#:~:text=Le%20principal%20d%C3%A9savantage%20de%20LigHTTPd,un%20seul%20fichier%20%C3%A0%20g%C3%A9rer.), 10 May 2011, consulté le 20/08/2023
4. * Zdnet, [5 serveurs web open source](https://www.zdnet.fr/guide-achat/quels-sont-les-serveurs-web-open-source-39840852.htm), 17 mars 2022, consulté le 15/03/2023
5. * Ubuntu, [Ubuntu documentation](https://doc.ubuntu-fr.org/docker_lamp), 11/09/2022, consulté le 15/03/2023
   * Geekflare, [6 serveurs Web Open Source pour les petits et grands sites](https://geekflare.com/fr/open-source-web-servers/),30 novembre 2022, consulté le 15/03/2023
6. * Osteel's blog, [Docker for local web development, part 1: a basic LEMP stack](https://tech.osteel.me/posts/docker-for-local-web-development-part-1-a-basic-lemp-stack), 2020-03-04, consulté le 15/03/2023
   * Geekflare, [6 serveurs Web Open Source pour les petits et grands sites](https://geekflare.com/fr/open-source-web-servers/),30 novembre 2022, consulté le 15/03/2023
7. * Serverguy, [What-is-apache-web-server](https://serverguy.com/servers/what-is-apache-web-server/#webserver), July 14-2022, consulté le 15/03/2023
   * Apache, [Apache HTTP Server Documentation](https://httpd.apache.org/docs/), consulté le 16/03/2023
8. * Nginx doc, [NGINX Management Suite](https://docs.nginx.com/nginx-management-suite/), consulté le 16/03/2023
9. * Serverguy, [What-is-apache-web-server](https://serverguy.com/servers/what-is-apache-web-server/#webserver), July 14-2022, consulté le 16/03/2023
10. * Zdnet, [5 serveurs web open source](https://www.zdnet.fr/guide-achat/quels-sont-les-serveurs-web-open-source-39840852.htm), 17 mars 2022, consulté le 15/03/2023
    * Hostinger , [NGINX vs Apache](https://www.hostinger.fr/tutoriels/apache-vs-nginx#:~:text=Contrairement%20%C3%A0%20Apache%2C%20NGINX%20ne,augmenter%20les%20performances%20du%20site), Mar 09-2023, consulté le 15/03/2023
11. * Wiki Deimos, [Lighttpd : Installation et configuration d'une alternative d'Apache](https://wiki.deimos.fr/Lighttpd_:_Installation_et_configuration_d'une_alternative_d'Apache.html#:~:text=Le%20principal%20d%C3%A9savantage%20de%20LigHTTPd,un%20seul%20fichier%20%C3%A0%20g%C3%A9rer.), 10 May 2011, consulté le 20/08/2023
12. * Lighttpd, [lighttpd home page](https://redmine.lighttpd.net/), 2006-2023, consulté le 20/08/2023
13. * Geekflare, [Guide de sécurité et de renforcement du serveur Web Nginx](https://geekflare.com/fr/nginx-webserver-security-hardening-guide/), 6 septembre 2022, consulté le 20/08/2023
14. * Containerize, [LightTPD | Solution de serveur Web open source et léger](https://products.containerize.com/fr/solution-stack/lighttpd/), 2001-2023, consulté le 20/08/2023