X-Content-Type-Options: Cette directive indique aux navigateurs de ne pas deviner le type de contenu en se basant sur le contenu du fichier. Cela aide à prévenir les attaques MIME-sniffing.         
X-Frame-Options: Cette directive limite l'inclusion de votre site dans des frames ou des iframes provenant d'autres domaines, ce qui protège contre les attaques de clickjacking.                 
Content-Security-Policy: Cette directive définit une politique de sécurité pour les ressources chargées sur votre site. Dans l'exemple donné, seule l'origine du site lui-même est autorisée à charger des ressources.                
server_tokens: Cette directive contrôle l'affichage des informations de version de votre serveur Nginx dans les en-têtes de réponse. Pour des raisons de sécurité, il est recommandé de désactiver l'affichage de ces informations en utilisant server_tokens off;.

### https :
Accédez au shell du conteneur Nginx
sudo docker exec -it nginx-server-blocks_nginx_1 /bin/bash
Installez le plugin Certbot pour Nginx             
apt-get update       
apt-get install certbot python3-certbot-nginx

certbot --nginx -d www.l2-4.ephec-ti.be    
certbot --nginx -d b2b.l2-4.ephec-ti.be          
Suivez les instructions de Certbot pour effectuer les vérifications nécessaires et configurer le certificat SSL. Lorsque vous êtes invité à choisir une option pour la configuration de Nginx, sélectionnez celle correspondant à votre configuration actuelle du serveur Nginx.      

Une fois que Certbot a terminé avec succès, il mettra à jour automatiquement la configuration de Nginx à l'intérieur du conteneur pour activer HTTPS.

### user db :    
se co à la db : sudo docker exec -it nginx-server-blocks_db_1 /bin/bash             
puis accerder au user root : mysql -u root -p    
creer user localhost:       
CREATE USER 'woodytoys_user'@'localhost' IDENTIFIED BY 'mdp-user'; (cf .env)
donner acces qu'au select :      
GRANT SELECT ON woodytoys.* TO 'woodytoys_user'@'localhost';       

### autre :     
error_log /var/log/nginx/error.log warn; : Cette directive indique à Nginx d'écrire les erreurs dans le fichier /var/log/nginx/error.log avec le niveau de gravité "warn" (avertissement) ou supérieur.          
access_log /var/log/nginx/access.log combined; : Cette directive indique à Nginx d'écrire les journaux d'accès dans le fichier /var/log/nginx/access.log en utilisant le format de journal "combined".                   
(Le format "combined" est généralement utilisé car il fournit un ensemble complet d'informations sur chaque requête, ce qui peut être utile pour l'analyse des journaux, le suivi des erreurs, la détection des attaques ou les audits de sécurité.)


# Quels sont les biens à protéger ?   
Ce qui est à protéger est l'intégrité, la confidentialité et la disponibilité de la base de données et des sites web.

# Menaces :  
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
# Vulnérabilités :     
* **HTTP**²
Ne pas utiliser le protocole https signifie que les échanges entre le navigateur de l’internaute et le site web ne sont pas chiffrées.

* Utilisateurs DB :   
Par défaut, l'utilisateur DB 'root' sera utilisé par l'administrateur et par les sites web, ce qui constitue une vulnérabilité importante.

* Disponibilité :    


# Résumé sous forme de tableau :   
![secu web](https://github.com/thePFLy/EPHEC-Admin-2/assets/56149268/0cab0556-733c-4970-b31a-f92fbb089e38)


# Contrer les risques potentiels :  
* **Attaques par force brute**      
Il n'y a pas de page web public contenant une page d’authentification dans notre projet donc ce n'est pas un risque potentiel. Dans le cas où cela devient un risque, il est nécessaire de :    
  - Limiter le nombre de connexions non valides et augmenter le délai après et entre chaque tentative de login
  - Mettre en place un système d’authentification multi-facteurs
* **Exploitation de failles XSS**       
Les sites web de notre projet ne reçoivent pas de données venant de l'extérieur, ce ne sont que des sites d'affichage. 
Dans le cas où cela devient un risque, il est nécessaire de suivre des règles strictes pour traiter les données venant de l’extérieur. Tout contenu doit être nettoyé, validé et/ou encodé avant d’être utilisé par l’application.
* **Injection SQL**     
Les sites web de notre projet ne sont pas conçus pour accepter des entrées utilisateur. Dans le cas où cela devient un risque, il est important d'utiliser des techniques de validation et de filtrage des données d'entrée, ainsi que de paramétriser les requêtes SQL.
* **DDOS**     
Nos sites web sont hébergés chez Azure qui possèdent des systèmes de protection contre les attaques DDOS.
* **HTTP**
Il faut utiliser le protocole https afin que les données échangées entre le navigateur de l’internaute et le site web soient chiffrées et ne peuvent  être espionnées ou modifiées.
Pour pouvoir avoir accès à HTTPS, il faut donc créer des certificats SSL.

* Utilisateurs DB :   
Dans notre cas, le seul humain qui a directement accès à la DB est l'administrateur donc un seul utilisateur ('root') avec tous les droits pourraient être suffisant. Mais il est préférable de créer un 2ème utilisateur ('admin') qui ne possède pas les droits de suppression afin de s'assurer que même l'administrateur ne puissent pas supprimer par erreur.    
De plus, les sites web ont aussi un accès à la DB donc il est nécessaire de leur attribuer un utilisateur DB approprié. Cet utilisateur ('user') n'a besoin que des droits de lecture.



## Création des certificats SSL³ :  
Ouvrir OpenSSL et générer les clés et les certificats :  
`sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout nom-service-web.key -out nom-service-web.crt`     
Créer un dossier qui contiendra 'proxy.conf' et 'ssl.conf' :     
`proxy.conf` :  
```
proxy_set_header Host $host;
proxy_set_header X-Real-IP $remote_addr;
proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
proxy_set_header X-Forwarded-Proto $scheme;
proxy_buffering off;
proxy_request_buffering off;
proxy_http_version 1.1;
proxy_intercept_errors on;
```
`ssl.conf` :   
```
ssl_session_timeout 1d;
ssl_session_cache shared:SSL:50m;
ssl_session_tickets off;
ssl_protocols TLSv1 TLSv1.1 TLSv1.2;
ssl_ciphers 'ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:ECDHE-
ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-
SHA384:ECDHE-RSA-AES256-GCM-SHA384:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-
GCM-SHA384:ECDHE-ECDSA-AES128-SHA256:ECDHE-RSA-AES128-SHA256:ECDHE-ECDSA-
AES128-SHAECDHE-RSA-AES256-SHA384:ECDHE-RSA-AES128-SHA:ECDHE-ECDSA-AES256-
SHA384:ECDHE-ECDSA-AES256-SHA:ECDHE-RSA-AES256-SHA:DHE-RSA-AES128-SHA256:
DHE-RSA-AES128-SHA:DHE-RSA-AES256-SHA256:DHE-RSA-AES256-SHA:ECDHE-ECDSA-
DES-CBC3-SHA:ECDHE-RSA-DES-CBC3-SHA:EDH-RSA-DES-CBC3-SHA:AES128-GCM-SHA256:
AES256-GCM-SHA384:AES128-SHA256:AES256-SHA256:AES128-SHA:AES256-SHA:DES-
CBC3-SHA:!DSS';
ssl_prefer_server_ciphers on;
```

# Maintenance 
* Mise à jour
Version obsolète :    
Il est important de garder les services dans leurs versions qui sont connues comme étant stable et sécurisée. Pour cela, il faut s'informer en lisant la documentation des services concernés et puis aller faire les changement nécessaire dans le Dockerfile.
* logs?

# Sources : 
1. * Vaadata, [Comment renforcer la sécurité de vos applications web pour contrer les attaques les plus courantes ?](https://www.vaadata.com/blog/fr/comment-renforcer-la-securite-de-vos-applications-web-pour-contrer-les-attaques-les-plus-courantes/), consulté le 9/05/2023
   * Akamai, [Signification d'une attaque DDoS](https://www.akamai.com/fr/our-thinking/ddos#:~:text=Signification%20d'une%20attaque%20DDoS,de%20l'emp%C3%AAcher%20de%20fonctionner.), consulté le 9/05/2023
2. * Nameshield, [ Qu’est-ce que le protocole HTTPS ?](https://www.nameshield.com/ressources/lexique/protocole-https/), consulté le 10/05/2023
3. * Phoenixnap, [How to Deploy NGINX Reverse Proxy on Docker](https://phoenixnap.com/kb/docker-nginx-reverse-proxy), consulté le 10/05/2023