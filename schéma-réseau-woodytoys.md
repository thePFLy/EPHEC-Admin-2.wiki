
![infra reseau](https://cdn.discordapp.com/attachments/1080149970805592135/1085195234268422154/woodytoys_network.png)

## Justification
Le web, mail et dns publique doivent être accessibles pour les utilisateurs externes à l'entreprise donc nous les avons placer dans la DMZ.
Le premier firewall est placé au centre des communications pour proteger les services contre les attaques malveillantes provenant d'Internet filtrant le trafic entrant et sortant et en n'autorisant que le trafic autorisé vers les serveurs hébergeant les services.

Un deuxieme firewall est installé afin de protégé la base de donnée qui contient des informations sensibles, telles que des informations d'identification, des données financières et des données personnelles, ce qui en fait une cible attrayante pour les cybercriminels. Il est en fait une couche de protection supplémentaire pour les données stockés dans la base de donnée. 
Les utilisateurs de l'entreprise sont placés dans une partie à part.

Une trusted zone avec les dispositifs de confiance tels que un service web et mail interne sont connectés et peuvent communiquer librement entre eux 
Cela est utile pour une communication transparente et fiable, sans être bloquées ou filtrées par le firewall.

Un switch est installé vers le LAN afin de former un réseau local et de gérer facilement l'accès réseau. Le LAN est constitué de 6 sous-réseaux avec chacuns 30 adresses IP disponible dans le cas ou de nouveaux employés s'installeraient.
