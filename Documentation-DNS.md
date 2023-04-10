# configuration générale
Nous avons choisi de regrouper le SOA interne avec le résolveur interne. Ce faisant, le DNS contiendra les fichiers de zone. Il n'aura plus besoin de transférer les requêtes car il sera apte à répondre. 
Etant un service interne, ce dernier ne pourra être accéder depuis l'extérieur. Il faut alors préciser qui peut le joindre.

![recursion dns](https://user-images.githubusercontent.com/71373002/230860107-ded57651-adb6-4791-8a5f-b311f5bc79cf.png)

En précisant dans la partie "allow-recursion" les adresses souhaités, uniquement ces dernières pourront communiquer avec le résolveur.

expliquer les différents fichiers et leur arborescence.
# Update le code
expliquer comment ajouter/supprimer des entrées dans les fichiers de zones, paramètres du named.conf
# Troubleshooting
expliquer comment debug 
# Soucis pouvant être rencontrés