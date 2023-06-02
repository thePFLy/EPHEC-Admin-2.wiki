Présentation des sites publics en https et ajout en direct d'1 élément dans la DB. (Par Fantuzzi Sébastien) :       
https://drive.google.com/file/d/1k5J76ff911eDamyTHKq-S8ZhNfpwGID3/view?usp=sharing        
Afin de ne pas montrer le mot de passe de la DB dans une vidéo publique, uniquement le navigateur est visible. Mais voici un bref résumé de ce qu'il se passe en arrière-plan :      
->sudo docker exec -it nginx-server-blocks_db_1 /bin/bash                  
->mysql -u root -p              
->copier/coller mot de passe root user DB              
->use woodytoys                
->insert into products (nom, quantité) values ('toys', 999);     

Sécurité mail (Moers Simon):
[sécu mail démo spf dkim dmarc](https://ephec-my.sharepoint.com/:v:/g/personal/he202071_students_ephec_be/EQO5_6Ia9NNFj6h6e_M4ubkByQmeHo5VeTXk9zhCLBLjOQ?e=I6Ga8x)             

Sécurité vps (Meire Julien):
https://ephec-my.sharepoint.com/:v:/g/personal/he124902_students_ephec_be/EUSM16K83zFJqu6m1jzxbG8BNnwUwqOLS-jHENpUNjcgcw?e=S519q8

