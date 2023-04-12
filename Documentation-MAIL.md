## Démarrage
* Démarrage de l'ensemble des conteneurs : Il suffit de lancer la commande `docker-compose -f "docker-compose.yml" up -d --build` en s'assurant de se placer dans le répertoire où se trouve le fichier `docker-compose.yml`
* Démarrage du conteneur mail indépendamment : Dans le répertoire mail, construire l'image grâce à la commande `docker build -t nom_image .` Ensuite, démarrer le conteneur en utilisant la commande suivante : `docker run -d -p 25:25 -p 143:143 -p 587:587 --name nom_conteneur nom_image`

## Ajout de clients mails
Pour ajouter ou modifier la liste des utilisateurs de messagerie et leurs mots de passe, il vous suffit de modifier le fichier `user.txt` en y ajoutant les différents utilisateurs souhaités. 
Ceux-ci sont séparés par une virgule afin que le script puisse les récupérer correctement. Le mot de passe doit être saisi en clair et sera crypté automatiquement lors de la création de l'utilisateur. Assurez-vous que le fichier user.txt est accessible uniquement par les personnes autorisées, car il contient des informations sensibles.

## Maintenance

## Erreurs