L'inclusion du fichier mime.types permet à Nginx de connaître les types MIME standard et de configurer correctement les en-têtes de réponse pour les fichiers servis. Cela garantit que les navigateurs et autres clients interprètent correctement le contenu de la réponse.

En résumé, la directive include /etc/nginx/mime.types; permet d'inclure la liste des types MIME standard dans la configuration de Nginx, ce qui assure une gestion appropriée des types de fichiers lors de la réponse aux requêtes des clients.


# Arborescence
/EPHEC-Admin-2    
&nbsp;├──/web        
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├──/.docker       
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├──/mysql    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└──my.cnf <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├──/nginx/conf.d           
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└──php.conf<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├──/php     
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└──Dockerfile<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├──/src   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└──index.php    

### Explication des fichiers (à refaire-------)        
* `my.cnf` est le fichier de configuration de la base de données     
* `php.conf` est le fichier de configuration de php        
* Le `Dockerfile` dans le dossier php permet l'utilisation de la commande `RUN docker-php-ext-install pdo_mysql`           
* `index.php` contient le code php qui crée une connection à la DB et affiche toutes les tables et leurs contenus
* à continuer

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




# CRUD
### Ajouter et/ou modifier les tables de la DB : 
* Rentrer dans le container 'mysql-1' en cours d'exécution. <br>
-Option 1: via Docker Desktop->Containers->mysql-1->Terminal<br>
-Option 2: via Visual studio->onglet 'Docker'->mysql-1->click droit 'attach shell' <br>
* Se connecter à la DB<br>
mysql -u root -p  (PS:root=user)  <br>
* Commencer modification :  
exp:        
use demo; <br>
CREATE TABLE jouets ( id int NOT NULL AUTO_INCREMENT PRIMARY KEY, nom varchar(255) NOT NULL, quantité int NOT NULL ); <br>
insert into jouets (nom, quantité) values ('robot', 100);<br>
etc;
### Modifier les données récupérées et affichées sur la page web :
Ouvrir le fichier index.php et modifier le contenu de la balise 'body' <br>
### Ajouter un site web
* Créer un container nginx et php
* Aller dans le fichier de configuration du reverse-proxy pour ajouter les nouveautés
* Aller dans le fichier de configuration du DNS pour ajouter les nouveautés
### Mise à jour 
Vous m'avez dit que cet aspect est manquant mais je ne comprends pas quelle partie est concernée.      
Sinon de manière générale : aller dans la partie "explication des fichiers", trouver le document de configuration de l'élément à mettre à jour et appliquer les nouveautés.
# Configuration du SGBD : 
Si il n'y a qu'une personne qualifiée qui gère la DB, Un utilisateur 'admin' qui a tous les droits est suffisant. Mais si le gérant ne veux pas prendre de risque ou délègue son travail à une personne non qualifiée, il est recommandé de créer et d'utiliser un 2ème utilisateur qui n'a pas les droits de suppression.
# Troubleshooting        
### Afficher les logs d'une VM azure: 
On peut voir les 'Activity log' sur le portail azure ou utiliser un [Azure Monitor agent](https://learn.microsoft.com/en-us/azure/virtual-machines/monitor-vm).
### Vérification par commande : 
Sur le terminal de la VM, utiliser des commandes tels que curl, dig, nmap.   
### Erreur fréquentes : 
à venir.