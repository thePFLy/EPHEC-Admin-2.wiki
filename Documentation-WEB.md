

# Arborescence
/EPHEC-Admin-2    
&nbsp;├──/web-interne        
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├──/.docker       
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├──/mysql    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└──my.cnf <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├──/nginx/conf.d           
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└──php.conf<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├──/php     
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└──Dockerfile<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├──/src   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└──index.php    
&nbsp;├──/web-externe       
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├──/html                
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├──site-vitrine.html        
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├──backend             
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└──Dockerfile                              
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└──index.php               
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├──/.env              
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├──/docker-compose.yml                
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├──/sites-available                    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├──b2b.l2-4.ephec-ti.be.conf              
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├──www.l2-4.ephec-ti.be.conf                   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├──/sites-enabled             



### Explication des fichiers        
* `my.cnf` est le fichier de configuration de la base de données     
* `php.conf` est le fichier de configuration de php        
* Le `Dockerfile` dans le dossier php permet l'utilisation de la commande `RUN docker-php-ext-install pdo_mysql`           
* `index.php` contient le code php qui crée une connection à la DB et affiche toutes les tables et leurs contenus


# Fichiers de configuration
### Partie publique
`nginx.cong`
```
events {}

http {
   include /etc/nginx/mime.types;
   error_log /var/log/nginx/error.log warn;
   access_log /var/log/nginx/access.log combined;

    server {
        listen 80;

        location / {
            return 404;
        }
    }
    include /etc/nginx/sites-available/*.conf;
}
```
Section **events** : Cette section définit les paramètres relatifs aux événements du serveur Nginx, tels que le nombre maximal de connexions simultanées (workers), les méthodes de gestion des connexions, etc. Ce n'est pas utile dans le cadre du prototype mais c'est une section qui devrait être remplie pour un site public d'entreprise.    
    
Section **http **: C'est la section principale qui englobe toutes les configurations liées au protocole HTTP.

a. `include /etc/nginx/mime.types;` : Cette directive inclut le fichier de types MIME qui associe les extensions de fichiers aux types MIME correspondants. Cela permet à Nginx de déterminer le type de contenu approprié lorsqu'il répond aux requêtes.

b. `error_log /var/log/nginx/error.log warn;` : Cette directive définit le chemin du fichier de journal des erreurs et le niveau de gravité des erreurs à enregistrer. Dans cet exemple, les erreurs de niveau "warn" ou supérieur seront enregistrées.

c. `access_log /var/log/nginx/access.log combined;` : Cette directive définit le chemin du fichier de journal d'accès et le format du journal. Dans cet exemple, le format "combined" est utilisé, ce qui inclut des informations détaillées sur chaque requête, y compris l'adresse IP du client, la date et l'heure, l'URL demandée, le code de réponse, etc.

d. `server`: Cette directive définit la configuration pour un serveur virtuel. 

`listen 80;` : Cette directive spécifie le port sur lequel le serveur virtuel écoute les requêtes entrantes.

`location /` : Cette directive définit la configuration pour l'emplacement racine ("/") du serveur virtuel. Dans cet exemple, elle renvoie simplement une réponse 404 (non trouvé) pour toutes les requêtes qui atteignent cet emplacement.

e. `include /etc/nginx/sites-available/*.conf;` : Cette directive inclut tous les fichiers de configuration des sites disponibles situés dans le répertoire /etc/nginx/sites-available/. Chaque fichier de configuration correspond à un site spécifique et contient les directives spécifiques pour ce site.

----------------------------
`www.l2-4.ephec-ti.be.conf`
```
server {
  server_name www.l2-4.ephec-ti.be;
  root /var/www/html;
  index site-vitrine.html;

  add_header X-Content-Type-Options nosniff;
  add_header X-Frame-Options "SAMEORIGIN";
  add_header Content-Security-Policy "default-src 'self'";

  server_tokens off;

  location / {
        try_files $uri $uri/ /site-vitrine.html;
  }
    listen 443 ssl; # managed by Certbot
    ssl_certificate /etc/letsencrypt/live/www.l2-4.ephec-ti.be/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/www.l2-4.ephec-ti.be/privkey.pem; # managed by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot
}
server {
    if ($host = www.l2-4.ephec-ti.be) {
        return 301 https://$host$request_uri;
    } # managed by Certbot

  listen 80;
    server_name www.l2-4.ephec-ti.be;
    return 404; # managed by Certbot
}
```
`server`: Cette directive définit la configuration pour le serveur virtuel correspondant au nom de domaine www.l2-4.ephec-ti.be.

`server_name www.l2-4.ephec-ti.be;` : Cette directive spécifie le nom de domaine associé à ce serveur virtuel. Dans cet exemple, il s'agit de www.l2-4.ephec-ti.be.

`root /var/www/html;` : Cette directive indique le répertoire racine du site web. Les fichiers du site seront servis à partir de ce répertoire.

`index site-vitrine.html;` : Cette directive spécifie le fichier par défaut à afficher lorsque le visiteur accède au site sans spécifier de fichier spécifique dans l'URL. Dans cet exemple, le fichier site-vitrine.html sera utilisé comme page d'accueil.

`add_header` : Mesures de sécurité expliquer dans la partie sécurité web.

`server_tokens off;` : Mesures de sécurité expliquer dans la partie sécurité web.

`location /` : Cette directive définit la configuration pour l'emplacement racine ("/") du site.

`try_files $uri $uri/ /site-vitrine.html;` : Cette directive indique à Nginx de rechercher les fichiers correspondant à l'URI demandée. S'il trouve un fichier correspondant, il sera renvoyé. Sinon, il renverra le fichier site-vitrine.html. Cela permet de gérer les routes et de renvoyer la page d'accueil pour toutes les autres URL.           
->Tous ce qui suit est généré automatiquement par certbot et est expliqué dans la partie sécurité web.      

--------------------------
`b2b.l2-4.ephec-ti.be.conf`
```
server {
    server_name b2b.l2-4.ephec-ti.be;
    root /var/www/html/index.php;
    index index.php;

    add_header X-Content-Type-Options nosniff;
    add_header X-Frame-Options "SAMEORIGIN";
    add_header Content-Security-Policy "default-src 'self'";

    server_tokens off;

    location / {
        try_files $uri $uri/ /index.php;
    }

    location ~ \.php$ {
        fastcgi_pass php:9000;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include fastcgi_params;
    }

    listen 443 ssl; # managed by Certbot
    ssl_certificate /etc/letsencrypt/live/b2b.l2-4.ephec-ti.be/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/b2b.l2-4.ephec-ti.be/privkey.pem; # managed by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot
}
server {
      if ($host = b2b.l2-4.ephec-ti.be) {
        return 301 https://$host$request_uri;
    } # managed by Certbot

    listen 80;
    server_name b2b.l2-4.ephec-ti.be;
    return 404; # managed by Certbot
}
```
`server`: Cette directive définit la configuration pour le serveur virtuel correspondant au nom de domaine b2b.l2-4.ephec-ti.be.

`server_name b2b.l2-4.ephec-ti.be;` : Cette directive spécifie le nom de domaine associé à ce serveur virtuel. Dans cet exemple, il s'agit de b2b.l2-4.ephec-ti.be.

`root /var/www/html/index.php;` : Cette directive indique le répertoire racine du site web. Les fichiers du site seront servis à partir de ce répertoire.

`index index.php;` : Cette directive spécifie le fichier par défaut à afficher lorsque le visiteur accède au site sans spécifier de fichier spécifique dans l'URL. Dans cet exemple, le fichier index.php sera utilisé comme page d'accueil.

`add_header` : Mesures de sécurité expliquer dans la partie sécurité web.

`server_tokens off;` : Mesures de sécurité expliquer dans la partie sécurité web.

`location /` : Cette directive définit la configuration pour l'emplacement racine ("/") du site.

`try_files $uri $uri/ /index.php;` : Cette directive indique à Nginx de rechercher les fichiers correspondant à l'URI demandée. S'il trouve un fichier correspondant, il sera renvoyé. Sinon, il renverra le fichier index.php. Cela permet de gérer les routes et de renvoyer la page d'accueil pour toutes les autres URL.       

`location ~ \.php$` : Cette directive spécifie que cette configuration s'applique à toutes les requêtes dont l'URI se termine par ".php". Il utilise une expression régulière pour faire correspondre les fichiers PHP.

`fastcgi_pass php:9000;` : Cette directive indique à Nginx de passer la requête au serveur FastCGI qui écoute sur l'hôte nommé "php" et le port 9000. Cela suppose que vous avez un autre conteneur Docker nommé "php" qui exécute le serveur PHP et écoute sur le port 9000. Cette configuration permet de transmettre les requêtes PHP au serveur PHP pour leur exécution.

`fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;` : Cette directive définit la variable d'environnement FastCGI "SCRIPT_FILENAME" qui spécifie le chemin complet du fichier PHP à exécuter. Elle est construite en concaténant la valeur de la variable $document_root (le répertoire racine du site) avec la valeur de la variable $fastcgi_script_name (le chemin relatif du fichier PHP).

`include fastcgi_params;` : Cette directive inclut le fichier de configuration "fastcgi_params" qui contient des paramètres FastCGI standard pour le traitement des requêtes PHP. Cela assure la transmission correcte des informations entre Nginx et le serveur FastCGI.
    
->Tous ce qui suit est généré automatiquement par certbot et est expliqué dans la partie sécurité web.

--------------------------------
`docker-compose.yml`
```
version: '3'
services:
  nginx:
    image: nginx:latest
    ports:
      - 80:80
      - 443:443
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf
      - ./sites-available:/etc/nginx/sites-available
      - ./sites-enabled:/etc/nginx/sites-enabled
      - ./html:/var/www/html
    networks:
      - mon_reseau
      
  db:
    image: mysql:5.7
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
      MYSQL_DATABASE: ${MYSQL_DATABASE}
      MYSQL_USER: ${MYSQL_USER}
      MYSQL_PASSWORD: ${MYSQL_PASSWORD}
    volumes:
      - db_data:/var/lib/mysql
    networks:
    - mon_reseau

  php:
    build:
      context: ./html/backend
      dockerfile: Dockerfile
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
      MYSQL_DATABASE: ${MYSQL_DATABASE}
      MYSQL_USER: ${MYSQL_USER}
      MYSQL_PASSWORD: ${MYSQL_PASSWORD}
    volumes:
      - ./html/backend/index.php:/var/www/html/index.php
    networks:
      - mon_reseau

networks:
  mon_reseau:
   driver: bridge

volumes:
  db_data:
```
Ce fichier docker-compose.yml définit une configuration pour exécuter les services Nginx, MySQL et PHP dans des conteneurs Docker, en les connectant au même réseau "mon_reseau".        
Les **volumes **du service nginx lui permettent de stocker les fichiers concernant les sites webs.(.conf, .html, etc)             
Le **volume **du service php lui permet de stocker les fichiers concernant le code php.            
Le **volume **du service db lui permet de stocker les données de la base de données.              
La variable **environment** est utilisée pour donner au service php et db les données de connexion à la DB qui sont cachés dans un fichier .env.

----------------------
`.env`
Contient les données de connexion à la DB.


# CRUD
### Ajouter et/ou modifier les tables de la DB : 
sudo docker exec -it nginx-server-blocks_db_1 /bin/bash<br>
mysql -u root -p<br>
introduire mdp<br>
use woodytoys<br>
* Commencer modification :  
exp:        
CREATE TABLE products ( id int NOT NULL AUTO_INCREMENT PRIMARY KEY, nom varchar(255) NOT NULL, quantité int NOT NULL ); <br>
insert into products (nom, quantité) values ('robot', 100);<br>
etc;
### Modifier les données récupérées et affichées sur la page web :
Ouvrir le fichier index.php et modifier le contenu de la balise 'body' <br>
### Ajouter un site web public
* Créer les fichiers pour le nouveau site dans le dossier html
* Aller dans le dossier sites-available et créer un nouveau fichier .conf avec le nom du nouveau site 
* Compléter le fichier de configuration en http
* Aller dans les fichier de configuration du DNS pour ajouter le nouveau nom de domaine utilisé par le nouveau site
* Relancer le docker-compose (`sudo docker-compose down` suivi de `sudo docker-compose up -d`)
* Une fois le site accessible en ligne, configurer certbot pour le https (cf sécurité web)

### Mise à jour 
* Ouvrir `docker-compose.yml` et mettre à jour les services en utilisant des images plus récentes.     
* Ouvrir les fichiers .conf, ajouter les modifications, sauvegarder et redémarrer nginx avec `sudo docker-compose restart nginx`.
* Aller dans le dossier html et modifier le code du site à mettre à jour.

# Configuration du SGBD : 
Un compte root est créer par défaut et est utilisé par l'administrateur.         
Un autre compte est crée et est utilisé par le site web :     
`CREATE USER 'woodytoys_user'@'localhost' IDENTIFIED BY 'mdp';`             
`GRANT SELECT ON woodytoys.* TO 'woodytoys_user'@'localhost';`            
Le vrai mot de passe est stocké dans le fichier .env.      
Cet utilisateur n'obtient que le droit de SELECT.

# Troubleshooting        
### Afficher les logs du vps :       
Il faut se connecter au vps et aller voir dans le dossier /var/log           
Il y a une option "logs data plateform" sur le site d'OVH mais qui est payante et on n'y a pas accès. 
### Vérification par commande : 
* S'assurer que les containers sont allumés : `sudo docker-compose ps` 
* Vérifier que l'accès aux sites est possible avec curl : `curl https://b2b.l2-4.ephec-ti.be/`
* Si il y a besoin de voir en détails les erreurs d'un container : `sudo docker logs nginx-server-blocks_nginx_1`
### Erreur fréquentes : 
* J'ai essayé d'obtenir le résultat final dès le début sans vraiment comprendre ce que je faisais et j'ai fini par être bloqué par une erreur générale qui ne me permettait pas de comprendre où était le problème exactement. J'ai donc recommencé en me concentrant sur l'objectif d'afficher qu'1 seul site en ligne(http) pour commencer. Cela m'a permis de mieux comprendre et de supprimer le code inutile. Mais il me reste des problèmes non résolus.
* J'ai vu que c'était une bonne pratique de faire des liens symboliques des fichiers du dossier sites-available vers le dossier sites-enabled et de ne charger que le dossier sites-enabled dans nginx.conf (include /etc/nginx/sites-enabled/*.conf;). Cela permet de retirer un site en ligne sans devoir réellement supprimer son fichier de configuration. Mais même après avoir créer les liens symboliques (`sudo ln -s sites-available/b2b.l2-4.ephec-ti.be.conf sites-enabled/b2b.l2-4.ephec-ti.be.conf`) et avoir confirmer leur création avec `ls -l`(résultat : lrwxrwxrwx 1 root root 41 May 29 14:38 b2b.l2-4.ephec-ti.be.conf -> sites-available/b2b.l2-4.ephec-ti.be.conf), j'ai une erreur me disant que ces fichiers n'existent pas si je mets `include /etc/nginx/sites-enabled/*.conf;`.
* Lorsque je fais `sudo docker-compose down` pour pouvoir prendre en compte mes modifications, j'ai des erreurs avec ssl. Je suis donc obligé de supprimer les parties ajoutées automatiquement par certbot dans mes fichiers .conf puis de redémarrer le container nginx et de refaire les certificats ssl.