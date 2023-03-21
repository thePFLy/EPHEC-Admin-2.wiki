Arborescence                   
(Explication des options)                
CRUD               
Troubleshooting                 
(Erreurs fréquentes)                
Source?                     

# Arborescence
/EPHEC-Admin-2    
&nbsp;├──/web        
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├──/.docker       
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├──/mysql    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└──my.cnf <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├──/nginx/conf.d           
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└──php.conf<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├──/php     
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└──Dockerfile<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├──/src   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└──index.php    
&nbsp;├──docker-compose.yml      

# CRUD
### Ajouter et/ou modifier les tables de la DB : 
* Rentrer dans le container 'mysql-1' en cours d'exécution. <br>
-Option 1: via Docker Desktop->Containers->mysql-1->Terminal<br>
-Option 2: via Visual studio->onglet 'Docker'->mysql-1->click droit 'attach shell' <br>
* Se connecter à la DB<br>
mysql -u root -p <br>
(PS:root=user)  <br>
* Commencer modification :     <br>    
use demo;    (PS:demo=DB_name) <br>
CREATE TABLE jouets ( id int NOT NULL AUTO_INCREMENT PRIMARY KEY, nom varchar(255) NOT NULL, quantité int NOT NULL );
insert into jouets (nom, quantité) values ('robot', 100);
etc;



# Troubleshooting                 