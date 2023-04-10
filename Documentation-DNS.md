# configuration générale
Nous avons choisi de regrouper le SOA interne avec le résolveur interne. Ce faisant, le DNS contiendra les fichiers de zone. Il n'aura plus besoin de transférer les requêtes car il sera apte à répondre. 
La configuration du résolveur se trouve dans le fichier named.conf. On y retrouve les lignes de code permettant de préciser qui peut le joindre ou la définition des zones.
Etant un service interne, ce dernier ne pourra être accéder depuis l'extérieur. Il faut alors préciser qui peut le joindre.

![recursion dns](https://user-images.githubusercontent.com/71373002/230860107-ded57651-adb6-4791-8a5f-b311f5bc79cf.png)

En précisant dans la partie "allow-recursion" les adresses souhaités, uniquement ces dernières pourront communiquer avec le résolveur.

La déclaration des zones se fait comme ceci.

![declaration zone](https://user-images.githubusercontent.com/71373002/230863789-f16e7735-c0ec-4028-8563-12853edf69f7.png)

De cette manière, le résolveur connaitra les zones renseignés et saura trouver leur fichier de zone pour faire aboutir les requêtes. Le type de zone est aussi spécifié. "master" désigne le serveur de noms faisant autorité pour cette zone. "hint" pour que les requêtes récursives puissent accéder aux serveurs racine.


# Update le code
expliquer comment ajouter/supprimer des entrées dans les fichiers de zones, paramètres du named.conf
# Troubleshooting
expliquer comment debug 
# Soucis pouvant être rencontrés