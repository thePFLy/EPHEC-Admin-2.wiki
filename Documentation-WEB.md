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


* `my.cnf` est le fichier de configuration de la base de données     
* `php.conf` est le fichier de configuration de php        
* Le `Dockerfile` dans le dossier php permet l'utilisation de la commande `RUN docker-php-ext-install pdo_mysql`           
* `index.php` contient le code php qui crée une connection à la DB et affiche toutes les tables et leurs contenus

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


# Troubleshooting        
### Afficher les logs d'un container: 
-Option 1: via Docker Desktop->Containers->container_name->Logs<br>
-Option 2: via Visual studio->onglet 'Docker'->container_name->click droit 'View logs' <br> 
### Arrêter les containers:         
docker-compose stop      
### Arrêter et supprimer les containers:       
docker compose down      
### Arrêter et supprimer les containers et leurs volumes:    
docker compose down -v     
### Arrêter et supprimer tout, y compris les images et les containers orphelins:     
docker compose down -v --rmi all --remove-orphans         
### Afficher les logs du navigateur:      
Aller sur 'http://localhost/' (lorsque les containers sont up et opérationnels) et ouvrir les outils de développements    