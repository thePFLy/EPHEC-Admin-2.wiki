# Quels sont les biens à protéger ?   
Ce qui est à protéger est l'intégrité, la confidentialité et la disponibilité de la base de données et des sites web. En effet, si ces aspects ne sont pas protégés, cela peut entrainer des pertes de revenus pour l'entreprise dans le meilleur des cas, et de forts coût de réparation pouvant amener la faillite de l'entreprise dans le pire des cas.

# Quelles sont leurs vulnérabilités et les menaces qui en découlent?  
Les serveurs web public peuvent être l'objet de nombreux types d'attaques différentes. Voici quelques exemples¹ :    
* **Attaques par force brute**  
Dans ce cas de figure, un attaquant, via l’utilisation d’outils spécifiques, bombarde une page d’authentification avec des valeurs d’identifiant et de mots de passe jusqu’à ce qu’il obtienne un accès à une application web.
* **Exploitation de failles XSS**         
Le Cross Site Scripting (abrégé XSS) est une vulnérabilité courante des applications web qui, bien exploitée, peut permettre de voler une session, remplacer une partie de l’interface utilisateur, télécharger des logiciels malveillants [etc.] via de l’injection de code (JavaScript, HTML, CSS).
* **DDOS**     
Une attaque DDoS, ou par déni de service distribué, est un type de cyberattaque qui tente de rendre un site Web ou une ressource réseau indisponible en l'inondant de trafic malveillant afin de l'empêcher de fonctionner.             

La DB est susceptible de subir des attaques du type :   
* **Injection SQL**           
Les failles d’injection SQL permettent d’interagir avec la base de données d’une application par le biais de requêtes non-prévues. Ces failles peuvent conduire à des vols, pertes de données, une suppression ou une manipulation des données stockées.
### Vulnérabilités :     
* **HTTP**²
Ne pas utiliser le protocole https signifie que les échanges entre le navigateur de l’internaute et le site web ne sont pas chiffrées.

* Utilisateurs DB :   
Par défaut, l'utilisateur DB 'root' sera utilisé par l'administrateur et par les sites web, ce qui peut constituer une vulnérabilité importante.

* Disponibilité :    
Les serveurs/BDD peuvent tomber en panne, soit naturellement, soit dû à une destruction physique externe.

# Pour chaque menace, quels sont les risques associés ?
* DDOS serveur OVH
 La disponibilité du site web est en danger.
* Panne serveur/DB naturel
 La disponibilité du site web est en danger.
* Attaques par force brute du vps
 L'intégrité, la confidentialité et la disponibilité du site web est en danger.
* Injection SQL
  L'intégrité(si modification des données), la confidentialité(si les données ont été lues) et la disponibilité(si les données ont été supprimées) du site web est en danger.
* Panne serveur/DB intentionnelle
 La disponibilité du site web est en danger.
* admin(root DB user) qui supprime par erreur
 La disponibilité du site web est en danger.
* HTTP
 Diminution de la crédibilité de l'entreprise et donc diminution des clients.
* Exploitation de failles XSS
 L'intégrité du site web est en danger.

# Classement sous forme de tableau :   
![image](https://github.com/thePFLy/EPHEC-Admin-2/assets/56149268/390c2324-447f-483c-877d-719953c2c624)


# Contrer les risques potentiels :  
* **Attaques par force brute**      
Il n'y a pas de page web public contenant une page d’authentification dans notre projet donc ce n'est pas un risque potentiel. Dans le cas où cela devient un risque, il est nécessaire de :    
  - Limiter le nombre de connexions non valides et augmenter le délai après et entre chaque tentative de login
  - Mettre en place un système d’authentification multi-facteurs                                
Pour le vps : retirer l'identification par mot de passe et passer par une identification par clés et suivre les mesures prescrites par OVH.
* **Exploitation de failles XSS**       
Il est nécessaire de suivre des règles strictes pour traiter les données venant de l’extérieur. Tout contenu doit être nettoyé, validé et/ou encodé avant d’être utilisé par l’application.
* **Injection SQL**     
Il est important d'utiliser des techniques de validation et de filtrage des données d'entrée, ainsi que de paramétriser les requêtes SQL. Restreindre les droits de l'utilisateur DB qui est utilisé par le site web.
* **DDOS**     
Nos sites web sont hébergés chez OVH qui possèdent des systèmes de protection contre les attaques DDOS.
* **HTTP**
Il faut utiliser le protocole https afin que les données échangées entre le navigateur de l’internaute et le site web soient chiffrées et ne peuvent  être espionnées ou modifiées.

# Mettre en place les contre-mesures

Pour pouvoir avoir accès à HTTPS, il faut donc créer des certificats SSL.
* Configuration réalisées dans les fichiers .conf :               
`add_header X-Content-Type-Options nosniff;` : Cette directive ajoute un en-tête HTTP X-Content-Type-Options à la réponse du serveur. L'option nosniff indique aux navigateurs de ne pas tenter de deviner le type de contenu en se basant sur le contenu réel du fichier. Cela renforce la sécurité en empêchant les attaques basées sur la mauvaise interprétation du type de contenu.                
`add_header X-Frame-Options "SAMEORIGIN";` : Cette directive ajoute un en-tête HTTP X-Frame-Options à la réponse du serveur. La valeur "SAMEORIGIN" indique aux navigateurs que le site peut être inclus dans une frame ou un iframe uniquement si l'URL d'origine est du même domaine. Cela aide à prévenir les attaques de détournement de clic et de framing.                
`add_header Content-Security-Policy "default-src 'self'";` : Cette directive ajoute un en-tête HTTP Content-Security-Policy à la réponse du serveur. La valeur "default-src 'self'" définit la politique de sécurité par défaut pour les ressources chargées sur la page. Dans cet exemple, il autorise uniquement les ressources à être chargées à partir du même domaine ('self'). Cela limite les risques liés à l'inclusion de ressources provenant de domaines tiers potentiellement non sécurisés.               
`server_tokens off;` : Cette directive désactive l'envoi des informations de version du serveur Nginx dans les en-têtes de réponse HTTP. Cela limite la divulgation d'informations sur la configuration du serveur et renforce la sécurité en évitant de fournir des informations potentiellement exploitables aux attaquants.          

* Utilisateurs DB :   
Dans notre cas, le seul humain qui a directement accès à la DB est l'administrateur donc un seul utilisateur ('root') avec tous les droits pourraient être suffisant. Mais il est préférable de créer un 2ème utilisateur ('admin') qui ne possède pas les droits de suppression afin de s'assurer que même l'administrateur ne puissent pas supprimer par erreur mais il ne sera pas créer dans le cadre de ce prototype.    
De plus, les sites web ont aussi un accès à la DB donc il est nécessaire de leur attribuer un utilisateur DB approprié. Cet utilisateur ('woodytoys_user') n'a, comme expliqué dans la documention web, que le droit de SELECT.

* Attaques par force brute du vps
On a retiré l'identification par mot de passe et créer des clés pour se connecter au vps.

* Injection SQL
Le site utilise un utilisateur DB qui n'a que les droits de lecture. Aucune donnée présente en DB n'est confidentielle dans ce projet.

* Exploitation de failles XSS
Ne pas mettre de paramètres d'entrée côté client dans nos sites web, ce qui est le cas pour ce projet.
 

## Création des certificats SSL :  
Accédez au shell du conteneur Nginx :             
`sudo docker exec -it nginx-server-blocks_nginx_1 /bin/bash`              
Installez le plugin Certbot pour Nginx                
apt-get update       
apt-get install certbot python3-certbot-nginx       

certbot --nginx -d www.l2-4.ephec-ti.be       
certbot --nginx -d b2b.l2-4.ephec-ti.be           
Suivez les instructions de Certbot pour effectuer les vérifications nécessaires et configurer le certificat SSL. Lorsque vous êtes invité à choisir une option pour la configuration de Nginx, sélectionnez celle correspondant à votre configuration actuelle du serveur Nginx.       
Une fois que Certbot a terminé avec succès, il mettra à jour automatiquement la configuration de Nginx à l'intérieur du conteneur pour activer HTTPS.
Explication des ajouts certbot dans www.l2-4.ephec-ti.be.conf :                        

`listen 443 ssl;` : Cette directive spécifie que le serveur écoute sur le port 443 pour les connexions HTTPS. Le mot-clé ssl indique que les connexions doivent être sécurisées via SSL/TLS.

`ssl_certificate` : Cette directive spécifie le chemin vers le certificat SSL utilisé pour ce site. Dans cet exemple, il est situé dans /etc/letsencrypt/live/www.l2-4.ephec-ti.be/fullchain.pem.

`ssl_certificate_key` : Cette directive spécifie le chemin vers la clé privée correspondante au certificat SSL. Dans cet exemple, elle est située dans /etc/letsencrypt/live/www.l2-4.ephec-ti.be/privkey.pem.

`include /etc/letsencrypt/options-ssl-nginx.conf;` : Cette directive inclut les options de configuration SSL spécifiques à Nginx qui ont été générées par Certbot lors de l'installation du certificat SSL.

`ssl_dhparam` : Cette directive spécifie le chemin vers les paramètres DH utilisés pour l'échange de clés lors de la négociation de la connexion SSL/TLS.

`server` (deuxième bloc) : Cette directive est un bloc de redirection pour forcer l'utilisation du protocole HTTPS.

`if ($host = www.l2-4.ephec-ti.be)` : Cette condition vérifie si la requête reçue correspond au nom de domaine www.l2-4.ephec-ti.be.

`return 301 https://$host$request_uri;` : Si la condition est remplie, cette directive renvoie une redirection permanente (code HTTP 301) vers la version HTTPS du site.

`server` (troisième bloc) : Cette directive est un bloc de configuration pour les requêtes HTTP non sécurisées (port 80).

`listen 80;` : Cette directive spécifie que le serveur écoute sur le port 80 pour les connexions HTTP non sécurisées.

`server_name www.l2-4.ephec-ti.be;` : Cette directive spécifie le nom de domaine associé à ce bloc de serveur virtuel.

`return 404;` : Cette directive renvoie une réponse 404 (non trouvé) pour toutes les requêtes qui atteignent ce bloc de configuration. Cela signifie que le serveur Nginx ne servira pas de contenu pour les requêtes HTTP non sécurisées.


# Documenter les risques résiduels

-Les serveurs/DB peuvent tomber en panne pour plusieurs raisons donc il faudrait dupliquer les données et les stockées à des endroits différents.
-L'admin pourrait supprimer par erreur les données de la DB donc il devrait se créer un autre utilisateur qui ne possède pas les droits de suppression.

# Maintenance 

Voilà ce qui est prévu pour le suivi à long terme de la sécurité :          

* Surveillance continue : Mettre en place un système de surveillance continu pour détecter les activités suspectes, les tentatives d'intrusion et les vulnérabilités. Cela peut inclure l'utilisation de solutions de surveillance réseau, de journaux d'activité, de systèmes de détection d'intrusion (IDS) ou de sécurité, etc.

* Mises à jour régulières : Maintenir le VPS à jour en appliquant régulièrement les correctifs de sécurité, les mises à jour du système d'exploitation, les mises à jour du logiciel serveur (comme Nginx, MySQL, etc.) et les mises à jour des applications web. Cela permet de bénéficier des dernières fonctionnalités de sécurité et de corriger les éventuelles vulnérabilités connues.

* Gestion des correctifs de sécurité : Indiquez que vous avez un processus établi pour évaluer et appliquer les correctifs de sécurité de manière rapide et efficace. Cela peut inclure la surveillance des annonces de sécurité, la vérification de la pertinence des correctifs pour votre environnement, les tests de compatibilité et la planification de la mise en production des correctifs.

* Gestion des vulnérabilités : Gérer les vulnérabilités potentielles en effectuant régulièrement des analyses de vulnérabilité sur nos services web, en utilisant des outils automatisés ou en effectuant des audits manuels. Evaluer les vulnérabilités identifiées, définissez des priorités en fonction du niveau de risque et mettre en place des mesures correctives pour les résoudre.

* Politiques de sécurité : Mettre en place des politiques de sécurité claires pour l'accès, l'authentification, la gestion des mots de passe, la sauvegarde des données, etc. Appliquer ces politiques de manière cohérente et sensibiliser l'entreprise et les utilisateurs sur l'importance de la sécurité.

* Sauvegardes régulières : Réaliser régulièrement des sauvegardes des données critiques et stocker ces sauvegardes en lieu sûr, en dehors du serveur principal. Pour avoir une reprise rapide après incident et avoir une protection des données en cas de perte ou de corruption.

* Gestion des journaux : Collecter et analyser régulièrement les journaux d'accès et d'erreurs de vos services web            
(Rentrer dans le container nginx et accéder au répertoire '/etc/log/nginx')et prendre des mesures appropriées pour résoudre les problèmes identifiés.




# Sources : 
1. * Vaadata, [Comment renforcer la sécurité de vos applications web pour contrer les attaques les plus courantes ?](https://www.vaadata.com/blog/fr/comment-renforcer-la-securite-de-vos-applications-web-pour-contrer-les-attaques-les-plus-courantes/), consulté le 9/05/2023
   * Akamai, [Signification d'une attaque DDoS](https://www.akamai.com/fr/our-thinking/ddos#:~:text=Signification%20d'une%20attaque%20DDoS,de%20l'emp%C3%AAcher%20de%20fonctionner.), consulté le 9/05/2023
2. * Nameshield, [ Qu’est-ce que le protocole HTTPS ?](https://www.nameshield.com/ressources/lexique/protocole-https/), consulté le 10/05/2023