

# Créer une instance de conteneur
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

Il vous est aussi possible d'aller chercher vos images dans un répertoire Azure si vous en possédez un. Les étapes pour joindre le répertoire Azure réalisé dans le cadre de ce projet sont décrites en dessous dans la partie "changement"

## Accéder au conteneur
Une fois le conteneur lancé sur le cloud, vous pourrez avoir accès à des panneaux de maintenance vous informant de la quantité de ressources qu'utilise le conteneur, voir l'historique d'activité ou gérer les accès au conteneur. 

![fqdn](https://user-images.githubusercontent.com/71373002/231487861-0b4e89f7-5606-4676-a6ed-ff218de146d3.png)


Une fois l'instance démarrée, nous pourrons le joindre en utilisant son adresse ip ou son FQDN.

En plus de cela, nous pouvons nous y connecter avec /bin/bash ou /bin/sh depuis le portail Azure.

![connect](https://user-images.githubusercontent.com/71373002/231485717-8999afeb-f737-4769-9656-6e310c2afc4a.png)



# Outils Docker
Voici comment se présente un Dockerfile

![dfile](https://user-images.githubusercontent.com/71373002/231489056-e703b5b4-82d4-4bef-9c99-f43dfe05fad6.png)

Ces lignes permettent d'utiliser une image pour la création d'un conteneur.
On y retrouve des lignes pour mettre à jour les composants que l'on va utiliser, exposer des ports et dire quoi faire à notre conteneur.
Cependant pour la création d'une application ou d'un réseau contenant plusieurs conteneurs, il sera plus facile de regrouper tous ces fichiers en un.
C'est pourquoi nous utilisons un Docker-compose.

Voila comment se présente un tel fichier.

![dcompose1](https://user-images.githubusercontent.com/71373002/231491083-051900ef-4395-4f7f-b55e-a52c802ad207.png)

![dcompose2](https://user-images.githubusercontent.com/71373002/231491107-5434ee4d-f9db-4991-9a21-a851945b7b2a.png)

Chaque service est configuré avec l'image qu'il doit utiliser, son adresse ip, l'adresse du résolveur, son réseau et le chemin menant à son Dockerfile.
Les volumes, qui sont des espaces de stockages, sont également définis.
Les différents réseaux et adresses sont aussi spécifiés.

Utiliser un tel fichier permet de créer rapidement tout les conteneurs et environnements nécessaires.

# Docker-compose avec Azure
Il est possible d'utiliser un Docker-compose avec Azure pour ne pas créer conteneurs après conteneurs.
Pour ce faire : il faut posséder docker Desktop et avoir Azure CLI.

Pour commencer, connectez vous à Azure avec la commande "az login"
Ensuite connecter vous au registre admin2 avec cette commande "az acr login --name admin2"
Modifiez votre Docker-compose pour qu'à la place de "build: context: ..." vous renseignez le chemin de l'image dans son répertoire Azure.

Exemple : "service : pc : image : admin2.azurecr.io/pc

Opérez la modification pour tous vos services.
Avant de lancer le docker compose, il faut créer un contexte.
Utilisez la commande "docker context create aci 'nom du contexte souhaité'"
Appuyez sur Entrée pour valider le choix d'abonnement et renseigné "woodytoys" quand on vous demandera quel groupe de ressource utilisé.
Accédez à ce contexte comme ceci "docker context use 'nom du contexte'"

Une fois ces étapes faites, positionnez vous dans le même répertoire que le Docker-compose et lancez le avec "docker compose up"
Les containers auront été créés et seront visible sur le portail Azure.

Pour supprimer l'instance de conteneurs, utiliser "docker compose down"

# Changement
## Comment tag une image pour la push dans un répertoire Azure
Connectez vous a azure avec Azure CLI et la commande "az login" puis "az acr login --name admin2" pour vous connecter au registre.
Récupérer les mots de passe fournis par l'équipe et utilisez les avec la commande "docker login admin2.azurecr.io --name 00000000-0000-0000-0000-000000000000 --password 'mot de passe secret'"
Maintenant connecté, vous pourrez tag vos images d'un répertoire Docker à un répertoire Azure.

Voila comment tag : 
"docker tag 'tag de l'image dans le répertoire Docker' admin2.azurecr.io/'nom tag choisi pour répertoire Azure'"

Exemple : docker tag resolver admin2.azurecr.io/resolver

Si l'opération est un succès, vous pouvez maintenant push l'image sur le répertoire Azure.
"docker push admin2.azurecr.io/resolver

# Détection de problèmes
Azure permet d'avoir un visuel sur les logs du conteneur afin d'identifier un problème. 
![log](https://user-images.githubusercontent.com/71373002/231486748-b9a5ad10-1327-4175-9c6d-22c5fa149ad2.png)

# Exemple d'erreur
## OS non valide
Si vous spécifiez une image non prise en charge par Azure Container Instances, une OsVersionNotSupportederreur est renvoyée. L'erreur est similaire à la suivante, où '0'est le nom de l'image que vous avez tenté de déployer.
{
  "error": {
    "code": "OsVersionNotSupported",
    "message": "The OS version of image '0' is not supported."
  }
}
## problème d'extraction
Si Azure Container Instances ne parvient pas initialement à extraire votre image, il réessaye pendant un certain temps. Si l'opération d'extraction d'image continue d'échouer, ACI finit par échouer le déploiement et vous pouvez voir une "Failed to pull imageerreur".

Pour résoudre ce problème, supprimez l'instance de conteneur et réessayez votre déploiement. Assurez-vous que l'image existe dans le registre et que vous avez correctement saisi le nom de l'image.