
![schéma conteneurisation](https://user-images.githubusercontent.com/71373002/225330962-0e38368f-190d-43a5-a892-4f3a592b74b0.png)



Nous nous sommes basés sur notre schéma d'infrastructure réseau et avons partagé les différents services en fonction de la zone qu'ils occupaient. 
Ainsi, les services regroupés dans la trusted zone partageront le même réseau et idem pour la DMZ.
Nous avons malgré cette logique, choisi d'isoler la Base de sonnées dans une DMZ à part.
Cette dernière ne peut se retrouver dans la même DMZ que les services externes pour des raisons de sécurité. Et l'isoler de la trusted zone permet de passer par un firewall pour éviter toutes instructions malicieuses venant de l'intérieur.
Pour atteindre chaque réseau, il faut passer par un firewall qui renforce la sécurité.
La base de données s'accompagne d'un volume afin d'y stocker ses informations.
Tout les ports exposés par la zone externe sont connecté au port correspondant de l'hôte.
Le port ssh est exposé pour chaque container afin de pouvoir s'y connecter aisément.
