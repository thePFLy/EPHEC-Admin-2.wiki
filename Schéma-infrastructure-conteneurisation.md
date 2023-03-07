![infra conte](https://user-images.githubusercontent.com/71373002/223380669-f7328923-8981-49eb-9b03-edb80df009ca.png)

Pour s'assurer du bon fonctionnement de nos services, nous les séparons les uns des autres pour qu'ils tournent indépendamment.
Certains d'entre eux se trouve dans le même réseau pour pouvoir échanger des informations.
Nous avons décider d'utiliser des réseau personnalisés pour être sur de bien isoler nos conteneurs en sachant dans quel environnement ils tourneraient.
Le réseau backup est pour l'instant en suspens. Il faudrait pour bien faire les choses un réseau backup pour chaque service et non un backup général de l'ensemble des services. 
Le DNS interne et publique sont séparés pour être sur qu'en cas de faille de sécurité, on ne peut pas remonter jusque la trusted zone.
La différence par rapport au réseau de base de Woodytoys est la séparation en plusieurs réseaux des services.
