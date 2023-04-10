# configuration générale
Nous avons choisi de regrouper le SOA interne avec le résolveur interne. Ce faisant, le DNS contiendra les fichiers de zone. Il n'aura plus besoin de transférer les requêtes car il sera apte à répondre. 
La configuration du résolveur se trouve dans le fichier named.conf. On y retrouve les lignes de code permettant de préciser qui peut le joindre ou la définition des zones.
Etant un service interne, ce dernier ne pourra être accéder depuis l'extérieur. Il faut alors préciser qui peut le joindre.

![recursion dns](https://user-images.githubusercontent.com/71373002/230860107-ded57651-adb6-4791-8a5f-b311f5bc79cf.png)

En précisant dans la partie "allow-recursion" les adresses souhaités, uniquement ces dernières pourront communiquer avec le résolveur.

La déclaration des zones se fait comme ceci.

![declaration zone](https://user-images.githubusercontent.com/71373002/230871331-5c2fef39-151b-47b6-bf17-5781eab1973b.png)


De cette manière, le résolveur connaitra les zones renseignés et saura trouver leur fichier de zone pour faire aboutir les requêtes. Le type de zone est aussi spécifié. "master" désigne le serveur de noms faisant autorité pour cette zone. "hint" pour que les requêtes récursives puissent accéder aux serveurs racine.

Voila comment est configurer un fichier de zone.


![filezoen](https://user-images.githubusercontent.com/71373002/230871383-11a2ff9e-ab16-48ec-a3e6-6c136cf736bd.png)

Chaque service interne se voit renseigner une adresse ip, permettant au résolveur de pouvoir communiquer cette adresse quand on la lui demande.
 Ce fichier de zone fonctionne dans le sens nom vers adresse. En demandant l'adresse de mail, le résolveur nous répondra 192.168.20.2

Il existe le même principe pour l'autre sens. Donner une adresse au résolveur pour qu'il nous réponde par le nom qui occupe cette dernière. Pour ce faire il nous faut un autre fichier de zone appelé fichier de zone reverse. Voila comment il se configure.

![reverse zone](https://user-images.githubusercontent.com/71373002/230868212-56104517-8adf-4e25-8309-f47bb9ecbcae.png)

Cette fois-ci, on renseigne pour chaque adresse le nom du service qui l'occupe.

# Update le code

expliquer comment ajouter/supprimer des entrées dans les fichiers de zones, paramètres du named.conf
# Troubleshooting
expliquer comment debug 
# Soucis pouvant être rencontrés