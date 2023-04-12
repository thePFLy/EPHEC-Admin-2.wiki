# Connectivité

## Créer une instance de conteneur
Sur le portail Microsoft Azure, sélectionner "instances de conteneurs" puis "créer".
Vous arriverez sur cette page.

![créer](https://user-images.githubusercontent.com/71373002/231465650-ecf2505d-2c86-4d1d-9cf4-dc5332be5fd1.png)

Pour le groupe de ressources, entrer "woodytoys". Chaque conteneur faisant partie de ce groupe possédera les mêmes autorisations, stratégies et cycle de vie.
Renseigner le nom du conteneur puis son image. Nous basant sur les conteneurs Dockers, nous utilisons Docker Hub pour regrouper nos images dans un registre pour pouvoir les sélectionner pour la création de conteneurs.

Pour ajouter une image à un registre, il faut d'abord utiliser un Dockerfile pour construire cette image. Une fois fait, il faut donner un tag à cette image. Pour ce faire, veuiller utiliser cette commande "docker tag 'imageId or imageName' 'hostname':'repository-port'/'image':'tag'".

Exemple : docker tag <af340544ed62 ou web> julien96/admin2:web 

Une fois cette opération effectuée, entrer cette commande pour push l'image sur le répertoire. "docker push hostname:repository-port/image:tag"

Exemple : docker push julien96/admin2:web 

Après avoir sélectionner l'image pour votre conteneur, cliquer sur "vérifier et créer". Azure vous informera si toutes les options sont correctes et si le conteneur peut être déployé. En fonction des ressources attribuées, le temps de déploiement peut prendre un certain temps.

## Accéder au conteneur
Une fois le conteneur lancé sur le cloud, vous pourrez avoir accès à des panneaux de maintenance vous informant de la quantité de ressources qu'utilise le conteneur, voir l'historique d'activité ou gérer les accès au conteneur. 

![vue ensemble](https://user-images.githubusercontent.com/71373002/231470641-f9f0c784-3ae7-48ba-837c-647f13df91ef.png)

Une fois l'instance démarrée, nous pourrons le joindre en utilisant son adresse ip ou son FQDN.

En plus de cela, nous pouvons nous y connecter avec /bin/bash ou /bin/sh depuis le portail Azure.

![connect](https://user-images.githubusercontent.com/71373002/231485717-8999afeb-f737-4769-9656-6e310c2afc4a.png)



# Configuration
expliquer comment marche les dockerfile et dockercompose, volume, ...
# Changement
expliquer comment modifier les fichiers
# Détection de problèmes
Azure permet d'avoir un visuel sur les logs du conteneur afin d'identifier un problème. 

![log](https://user-images.githubusercontent.com/71373002/231486748-b9a5ad10-1327-4175-9c6d-22c5fa149ad2.png)
