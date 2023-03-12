
![infra reseau](https://cdn.discordapp.com/attachments/1080149970805592135/1084408382200500285/image.png)

## Justification
Le web, mail et dns publique doivent être accessibles pour les utilisateurs externes à l'entreprise donc nous les avons placer dans la DMZ.
Le proxy simplifie les communications dans l'entreprise en transmettant les requêtes clients au service web. De plus, il accroit les performances et la fiabilité.
Le firewall est placé au centre des communications pour empêcher le trafic indésirable d'accéder à d'autres parties du réseau.
Les utilisateurs de l'entreprise sont placés dans une partie à part.
//Le switch L3 est placé juste devant cette partie pour rediriger ce trafic vers la DMZ et non vers la trusted zone. Même les utilisateurs internes ne peuvent pas accéder aux informations sensibles.//
La DB, dns interne sont à l'écart et protégés du reste du trafic pour éviter toutes modifications extérieurs.

-
-

Nous avons répartis dans un réseau différent chaque section du réseau Woodytoys et ce évidemment pour des raisons de sécurité.
La présence d'un firewall est nécessaire mais un peu légère pour réellement défendre correctement le réseau.
Nous hésitons à en mettre un deuxième mais ce ne sera pas tache aisée et la première question est de savoir où le positionner. 
Le nombre d'adresse IP disponible pour la section LAN devrait être augmenté pour s'assurer qu'en cas de rajout d'appareil, ce dernier puisse obtenir une adresse.
