L'inclusion du fichier mime.types permet à Nginx de connaître les types MIME standard et de configurer correctement les en-têtes de réponse pour les fichiers servis. Cela garantit que les navigateurs et autres clients interprètent correctement le contenu de la réponse.

En résumé, la directive include /etc/nginx/mime.types; permet d'inclure la liste des types MIME standard dans la configuration de Nginx, ce qui assure une gestion appropriée des types de fichiers lors de la réponse aux requêtes des clients.


Le web public n'est pas implémenté, pas même sous forme de test donc ce document n'est pas complet.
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

### Explication des fichiers
* `my.cnf` est le fichier de configuration de la base de données     
* `php.conf` est le fichier de configuration de php        
* Le `Dockerfile` dans le dossier php permet l'utilisation de la commande `RUN docker-php-ext-install pdo_mysql`           
* `index.php` contient le code php qui crée une connection à la DB et affiche toutes les tables et leurs contenus
* à continuer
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