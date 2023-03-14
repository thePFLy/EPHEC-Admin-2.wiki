# Besoin fonctionnel :

-	Un service mail et web à conteneuriser.
-	Basé sur des containeurs pour stocker dans le cloud les services.
-	Migration facile en cas de changement de fournisseur.
-	Basé sur le développement durable.

# Besoin technique : 

- Accès à un repesitory docker pour gérer les images et containeurs des services.
- Les containeurs permettent une migration facile puisqu’il suffit de les utiliser sur un autre serveur compatible.
- Connexion a distance avec connexion ssh. La connexion est sécurisée car impose un échange de clés de chiffrement et pas après tous les segments TCP sont chiffrés et authentifiés. Le VPN peut être utilisé pour chiffrer toutes nos connections réseaux.
- Le développement durable vise à améliorer les conditions de vie des générations actuelles sans le faire au détriment des générations futures. Notre solution doit tenir sur la durée. Choix d’un cloud qui permet de visualiser son impact carbone pour fixer ses objectifs d’émissions en fonction de l’utilisation du matériel. 
- L'hébergeur fournit il des possibilités de faire communiquer les containers.
- Besoin d'un moyen de stocker les données.


# Choix architecturaux :

## Besoins architecturales
- Chaque service doit tourné sur un container différent.
- L'adressage IP est défini selon le schéma d'infrastructure réseau de l'entreprise.
- Pour rendre nos services disponibles en dehors de Docker, nous devons publier leur port. La publication de port se fait avec les services communiquant avec les utilisateurs externes à l'entreprise (web externe, mail et dns externe).
- Les ports exposé par le cloud sont les ports correspondants aux protocoles utilisés par les services (exemple : on publie les ports 80 et 443 pour le web).
- Le trafic menant à nos réseaux comportant nos services sera soumis à un firewall. Un pour atteindre la DMZ et deux pour communiquer avec les ressources internes de l'entreprise.
- Tous nos services doivent être accueillis sur l'hébergeur ainsi que notre volume. 

## Architecture Caas : 
Déployant nos services dans des containers, nous utiliserons le type CaaS (Container as a service) pour le cloud.
Ce type de service se trouve entre le IaaS (Infrastructure as a service) et le PaaS (Platform as a service), ce qui veut dire que le cloud s’occupera lui-même de la gestion du réseau, espace de stockage, serveur et de la virtualisation.(4)
Le cloud tournera en dessous de l’OS hôte, lui-même tournant en dessous du Container Engine. Les containers seront au-dessus de cet Engine. Il nous faut un container par service. Sachant que nous avons un service mail, un service web interne, un service web externe, un service dns public et un service dns interne. Nous devrons aussi avoir un container pour la DB.(8)

## Caas meilleur que vps ? : (28)
Un VPS est une solution d'hébergement qui permet de créer une instance isolée d'un serveur virtuel. On possède un contrôle total sur l'environnement du serveur, y compris l'installation de logiciels, la configuration de la sécurité, et l'accès root. C'est une solution idéale si on a besoin de personnaliser notre environnement de serveur et que l'on possède une expertise technique pour gérer notre serveur.

Caas est une solution d'hébergement qui vous permet de créer et de gérer des conteneurs d'application dans un environnement cloud. Les conteneurs sont isolés les uns des autres, et on n'a pas besoin de se soucier de la gestion de l'infrastructure sous-jacente. Cette solution est idéale si on a besoin d'une grande évolutivité et que l'on souhaite se concentrer sur le développement de nos applications plutôt que sur la gestion des serveurs.

En résumé, woodytoys ne comptant pas d'expert réseau, il serait difficile de les laisser avec des VPS à gérer. Le caas serait une solution plus confortable pour eux.
De plus, toutes les fonctionnalités de Docker sont présentes sur Azure, cela nous laisse en terrain connu et nous permet d'utiliser des conteneurs firewalls.
Un firewall est un élément clé de la sécurité de tout système informatique et peut être installé dans un conteneur pour protéger les applications et les services qui s'y trouvent. Il est important de choisir le bon conteneur firewall et de le configurer correctement pour assurer une protection adéquate des applications et services.

# Choix solutions hébergement :
 
## Critères : 
- Comment se connecter à distance aux conteneurs.

- Comment mettre en place les services.

- Comment faire tourner ses conteneurs et les intégrer dans le réseau de l'entreprise. 
- Les conteneurs seront hébergés sur un cloud mais doivent aussi être déployés sur un réseau.

- La facilité et rapidité de migration du code et des services. 

- Les candidats doivent aussi respecter les valeurs du développement durable.

- Besoin de maintenir les containeurs à jours pour corriger les failles trouvées, certains cloud tels que Microsoft azure, Amazon web services et google cloud permettent de de déployer automatiquement ses mises à jour. L’administrateur devra tout de même se charger de redémarrer les nœuds et et planifier les temps d’arrêts. (20) (21)

- Les données doivent être stockés en dehors du container. De cette manière, aucune donnée ne sera perdue lors de la suppression du containeur. (20) (21)

- Il nous faut la possibilité de pouvoir stocker les informations de la base de données. Nous avons la possibilité de créer des volumes si les containers sont de type Docker, sinon le cloud devra proposer une possibilité de stockage pour ces dernières.

- La protection des containers et la sécurité de l'environnement d'orchestration est importante. Il nous faudra avoir recours à des firewalls. Les firewalls de base ne sont pas efficace lorsque l'on parle de containers. En effet, ces derniers sont trop rapide dans leur déploiement et arrêt pour être efficacement surveillés par des firewalls basiques. Il faudra compter sur des firewalls de containers qui analysent dès le lancement son lancement si un container est dangereux. Plusieurs fournisseurs proposent de tels firewalls dans leurs services. La publication de port est une option de sécurité mais n'est pas assez importante pour éviter tout risques. (22)

## Hébergement du réseau : (26)  (27)
Héberger les ressources chez un fournisseur et y accéder par des connections. La qualité d'hébergement dépendra des services fournis par le fournisseur mais ce dernier doit posséder ces points capitales. 
- Un commutateur virtuel qui permet de créer des segments sur le réseau pour connecter les différents composants ensemble.
- Pour la sécurité du réseau et savoir qui doit y accéder, il faudra préparez les ports et le protocole du réseau cloud.
- Il faut pouvoir installer des firewalls sur le réseau pour sécuriser ses différentes parties.
- L'hébergement cloud peut prendre en charge les bases de données sql. Indispensable pour le web et mail.

## Acces : (19)
On peut se connecter aux conteneurs via un serveur VNC ou une connexion ssh (demande a chaque fois un login ssh et ouvrir le port sur le firewall). 
Dans la plupart des cas, les fournisseurs de Cloud tels que AWS, Azure et Google Cloud Platform fournissent un accès à distance à leurs instances de serveurs via SSH. Il est généralement possible de se connecter à un serveur dans le Cloud en utilisant une clé SSH, qui est stockée dans le système de gestion des clés de l'utilisateur.

Une fois que l'on a accès à un serveur via SSH, on peut utiliser des outils de gestion tels que Ansible, Chef ou Puppet pour gérer la configuration, la mise à jour et le déploiement des applications sur le serveur.

Une autre alternative serait d'utiliser portainer sur un serveur Docker (interface utilisateur qui permet de gérer notre hôte Docker ou notre cluster Swarm). Possibilité d’obtenir adresse ip interne du container via ipconfig ou dig. L’hôte peut toujours communiquer avec lui via son interface.

## Mise en œuvre : (18)
Utilisation de Dockerfile pour construire nos services en allant chercher des images dans la bibliothèque Docker.
Ce faisant, on aura la capacité de migrer les services sur n'importe quel machine compatible.
Docker permet d’exécuter des conteneurs en tant que service avec systemd.

## Choisir le Container as a service : (4) (5)
### avantage : 
-    Plus simple de déployer des services plus petits.
-    Possibilité de lier des containers dans un protocole réseau en vue d’un transfert
-    Des structures de conteneurs prédéterminés peuvent être rapidement installés dans le cloud.
-    Les petites entreprises peuvent bénéficier du même matériel que les grands groupes.
-    Fonctionnalités de sécurité de serveur Web intégrées.

###  Désavantages : 
-    Risquer de récupérer données d’entreprise via le cloud
-    Au plus le nombre de containers sont déployés dans le cloud, le risque augmente exponentiellement.
-    Les conteneurs partagent le même noyau que le système hôte, cela représente un risque.
-    Le prix peut vite monter si les ressources sont trop importantes.

## Alternative Platform as a service : (23)
C'est un cloud computing de par lequel un fournisseur fournit des outils logiciels et matériels aux utilisateurs via Internet. Ces outils sont hébergés chez le fournisseur. Le client n'a pas besoin d'installer le matériel ou logiciel nécessaires pour développer ou exécuter une application.

## Différence Caas et Paas : (24)
- Un CaaS est un moyen de déployer des conteneurs Docker, ce qui vous oblige à développer les applications séparément. Un PaaS est une solution intégrée de développement et de déploiement d'applications.
- Dans le cas de CaaS, les développeurs doivent définir structurellement l'espace pour le packaging et l'exécution du point de vue du système d'exploitation. PaaS cependant, est un mécanisme dans lequel le fournisseur de services déploie, héberge et exécute l'application pour les développeurs.
- CaaS offre aux développeurs la possibilité de s'adapter et de changer en fonction de leurs besoins. PaaS a cependant une limite sur la flexibilité de fonctionnement car il dépend des offres du fournisseur.

## Pourquoi pas Paas : (25)
Paas peut être une plateforme compliqué à prendre en main sans les connaissances appropriées. Il y a aussi des préoccupations concernant l'isolation des données et la sécurité des données.

## Réflexion d'une solution : 

Pour notre entreprise, cette structure cloud (Container as a service) est la meilleure car nous permet aisément d’assurer le transfert vers le cloud. Comme nous prévoyons de faire fonctionner nos services dans des containers, c'est le plus adéquat. Aussi, Comme le nombre de conteneurs ne sera pas important, le risque avec le cloud diminue.

Pour choisir optimalement notre service Caas, il faut se poser quelques question. Quels outils d’orchestration sont disponibles? quels formats de fichier sont pris en charge pour les applications de conteneur? quelles fonctions réseau et stockage sont pris en charge?

Notre cas ne requiert pas de fonctionnalité spécifiques, presque tous les différents services de cloud peuvent répondre à nos besoins. Les critères importants seront le prix, la facilité de migration dans le cloud et la facilité de migration vers un autre service, le développement durable.

Etant donné que notre client met un point d’honneur sur le développement durable, nous décidons de nous tourner vers de grands groupes qui ont les moyens de se consacrer à cette pratique.


# Comparatif :
## Couts : (28) (29) (30)
- Microsoft Azure: Les instances de conteneurisation commencent à 0.0504$ de l'heure mais ce cout peut varier en fonction de la taille des instances de conteneurs, les types de ressources nécessaires, les régions d'hébergement et la fréquence d'utilisation des services. Le stockage des données est de 0,002 $ par Go et par mois. L'offre Azure Database for MySQL Basic Tier est à partir de 4,99 $ par mois pour 50 Go de stockage. Ce sont des prix très avantageux par rapport à ses concurrents. Sur 2 mois, nous devrions payer environ 80 euros pour bénéficier de tous ces services.
- Amazone web service : Les instances de conteneurisation commencent à 0.0106$ par heure. 9$ par mois pour la gestion des données avec EBS. Le prix pour le service SQL server est difficile à calculer mais dépasse les 50€ le mois. Pour les deux mois il faudrait compter plus de 100€.
- Google cloud :  Stockage à 0.360$ par G0 par mois. 0.0747$ de l'heure pour les instances de conteneurisation. Pour l'utilisation de SQL il faut compter 0.170 $ par Go par mois. Pour deux mois il faudrait compter une centaines d'euros.
- IONOS Container Cluster :  Les services du cloud commencent à 0.05$ par heure. La gestion des données coute 0.15$ par mois pour 1GB pour du SSD et 0.05$ par mois pour du HDD toujours pour 1GB. L'accès au service SQL nous couterait 0.0168$ de l'heure. En tout, pour deux mois nous devrions payer un peu moins d'une centaine d'euros.
- VPS est une solution au tarif fixe sans mauvaise surprise si la densité du trafic ou si la quantité des ressources venaient à changer brutalement. En fonction des fournisseurs, nous pouvons en trouver pour 5€ comme 120€. Tout dépend des ressources que nous souhaitons utiliser.

## Développement durable :

### Amazon Web Service : 
permet l'utilisation d'un outil empreinte carbone pour ses utilisateurs de cloud. Consulter données géographiques et rapports mensuels sur les émissions. D’ici 2040 la plateforme devrait atteindre les zéros émissions. D’ici 2025, 100 % d’énergie renouvelable utilisé pour leurs services. Le moins transparent sur ses émissions d’hébergement cloud. (6)

### Microsoft Azur et Cloud :
 Tableau de bord sur l’impact de nos émissions. Permet de calculer son impact matériel de l’utilisation du Cloud. Ils fournissent des informations automatisées pour aider à faire les meilleurs choix durables. Aide les responsables informatiques des entreprises en leur offrant la possibilité de créer facilement des rapports sur les émissions et trouver des solutions aux problèmes de trop grande consommation. D’ici 2030, objectif 0 carbone. (6)

### Google Cloud : 
nouvel outil pour suivre ses émissions et faire les meilleurs choix pour un avenir durable. Ils fournissent des informations détaillées sur les mesures d’activités et d’émissions de l’infrastructure cloud (centre de données, serveurs et réseaux). Une amélioration d’un outil permet désormais de dénicher les codes inutilisés ou abandonnées mais qui continue de demander des ressources. De cette manière nous sommes sur de ne pas faire du gaspillage de ressources. (6)

### IONOS Container Cluster :  
IONOS s'engage à protéger l'environnement en étant un hébergement web éco-responsable. 
Afin de réduire leurs émissions de CO2, ils n'utilisent que de l'énergie verte.
Leurs nouveaux serveurs sont basés sur les technologies écoénergétiques les plus modernes, puis recyclés ou valorisés en fin de vie grâce à la mise en place d’une pratique d’élimination des déchets appropriée.

### VPS : 
Beaucoup de fournisseurs différents proposent des services VPS. Par exemple, Azure est l'un d'entre eux et il a été démontré que Microsoft fait attention à l'écologie. Si nous choisissons la formule VPS, nous nous dirigerons chez un fournisseur analysé plus haut.

## Spécifications techniques :

### Caractéristiques principales :
- Azure Container Service : basé sur Kubernetes, prend en charge les conteneurs Linux et Windows Propose une intégration avec Visual Studio et une gestion de cluster simplifiée.
- Amazon EC2 Container Service : basé sur Docker, prend en charge les conteneurs Linux et Windows. Propose une intégration avec d'autres services AWS et une gestion de cluster avancée.
- Google Container Engine : basé sur Kubernetes, prend en charge les conteneurs Linux et Windows. Propose une intégration avec d'autres services Google Cloud et une gestion de cluster avancée.
- IONOS Container Cluster :  basé sur Kubernetes, prend en charge les conteneurs Docker. Propose une infrastructure cloud robuste et hautement disponible. Offre une gestion de cluster automatisée pour simplifier la gestion des ressources.
- VPS :  Offre un accès root à l'utilisateur pour une configuration complète et une gestion autonome du serveur. Propose une infrastructure cloud solide et fiable. Prend en charge les conteneurs Docker pour stocker et exécuter des applications.

### Performance :
- Azure Container Service : offre des performances stables et rapides grâce à l'utilisation de machines virtuelles de haute qualité.
- Amazon EC2 Container Service : offre des performances élevées grâce à une infrastructure cloud solide et à une gestion de cluster avancée.
- Google Container Engine : offre des performances élevées grâce à une infrastructure cloud solide et à une gestion de cluster avancée.
- IONOS Container Cluster : offre des performances élevées grâce à une infrastructure cloud solide et à une gestion de cluster automatisée.
- VPS :  offre des performances élevées grâce à des ressources dédiées telles que le processeur, la mémoire et le stockage SSD.

### Sécurité :
- Azure Container Service : offre une sécurité renforcée grâce à l'utilisation de machines virtuelles protégées et d'une gestion de cluster sécurisée.
- Amazon EC2 Container Service : offre une sécurité renforcée grâce à l'utilisation d'une infrastructure cloud sécurisée et d'une gestion de cluster avancée.
- Google Container Engine : offre une sécurité renforcée grâce à l'utilisation d'une infrastructure cloud sécurisée et d'une gestion de cluster avancée.
- IONOS Container Cluster : offre une sécurité renforcée grâce à une infrastructure cloud sécurisée et à des fonctionnalités de sécurité avancées telles que le réseau privé virtuel (VPN).
- VPS :  offre une sécurité renforcée grâce à des fonctionnalités de sécurité avancées telles que la protection DDoS, la sauvegarde automatique et la surveillance de la sécurité.

### Intégration :
- Azure Container Service : offre une intégration complète avec les outils de développement de Microsoft et les autres services cloud Azure.
- Amazon EC2 Container Service : offre une intégration complète avec les autres services AWS et les outils de développement de Docker.
- Google Container Engine : offre une intégration complète avec les autres services Google Cloud et les outils de développement de Kubernetes.
- IONOS Container Cluster : offre une intégration complète avec les autres services IONOS, y compris l'API Cloud, l'API Object Storage et l'API Load Balancer.
- VPS :  offre une intégration complète avec d'autres services cloud, tels que les services de stockage en ligne, les services de gestion de bases de données et les services de mise en réseau.



## Résumé comparatif des fournisseurs : (1)

En conclusion, Azure Container Service, Amazon EC2 Container Service, Google Container Engine et IONOS Container Cluster sont tous des services de qualité pour la gestion et le déploiement de conteneurs. Le choix final dépendra des besoins et des préférences en termes de performance, coût, sécurité, intégration et facilité d'utilisation.

VPS est une solution de stockage de conteneurs rentable et pratique pour les utilisateurs qui souhaitent stocker et exécuter des applications dans des conteneurs de manière autonome. Mais comme expliqué dans les choix architecturaux, Etant une solution plus complexe, Il serait difficile de laisser Woodytoys se charger de la gestion des serveurs.

![comparaison cloud2](https://user-images.githubusercontent.com/71373002/223097325-f034622c-9532-464b-93b9-38446c639b34.png)
![comparaison cloud](https://user-images.githubusercontent.com/71373002/223097498-33595bc1-f1c4-4ae5-980f-8eb5d9840e0f.png)


# Solution:

Microsoft Azure est la solution optimale dans notre cas. 
Son code source est disponible et permet d’assimiler les bases de ce moteur de conteneur. 
De plus les ressources utilisées peuvent être aisément gérés grâce à une API avec un outil d’orchestration come Docker Swarm ou Kubernetes.
Le gestionnaire de cluster DC/OS en adéquation avec la plateforme d’orchestration Marathon permet aux utilisateurs d’administrer aisément clusters de conteneurs, l’assurance d’avoir toujours un nœud passif qui prend le relais si un nœud actif est défaillant, s’assurer de la santé des application, surveiller les performances . 
L’orchestration est facilement prenable en main grâce à Docker Compose, le contrôle via la ligne de commande ou le Service-Discovery.
Microsoft Azur peut aussi être intégré dans le Cloud Azure. Cela permet d’utiliser l’Azure Container Registry ce qui octroie la possibilité d’utiliser un repository privé pour déployer ses images Docker. De plus pouvoir utiliser Azure Stack pour faire des opérations sur nos conteneurs dans des environnements Cloud hybrides est fort utile pour tester diverses changement de codes pour nos services. 
L’utilisation d’ACS est gratuite et on ne paye que pour les ressources utilisées. Dans notre cas, comme l’entreprise est de petite taille, les couts resteront réduits.
L’aspect le plus important du choix est la pensée verte d’ACS. La surveillance des émissions est quelque chose de très important pour Microsoft. En fournissant aux entreprises le moyen de calculer leur impact matériel de l’utilisation du cloud, l’extraction de matériaux, la fabrication et le transport, elle permet de contrôler leur empreinte carbone et de fixer leur  objectif de durabilité en fonction de leurs besoins.


# Synthèse :

Nous avons choisi Microsoft Azure Container Service comme cloud pour accueillir nos containers. Ce cloud permet de construire un réseau Container as a Service, ce qui est parfait pour accueillir tous nos services. 
La conteneurisation est à elle seule une solution de migration et de légèreté. L’entreprise partenaire pourra effectuer une migration facile grâce à elle. De plus, elle permet une optimisation de l’utilisation des ressources hardwares, valeur importante de l’entreprise.
Les containers pouvant être une faille de sécurité devront être sécurisé et ne contenir pas plus d’un service.
Microsoft s’efforçant de s’améliorer vers le développement durable, nous respectons les idées de l’entreprise du fait de notre choix.


# Bibliographie : 
Beaucoup de sources n'ont pas été directement utilisées pour rédiger cette analyse, mais ils ont permis de se familiariser avec les différents aspects à prendre en compte pour la meilleure prise de décision possible.

- Container-as-a-Service : comparaison des offres CaaS, par Know-how le 24/06/2019 et consulté le 2 mars à 9h. https://www.ionos.fr/digitalguide/serveur/know-how/caas-comparaison-des-offres-de-container-as-a-service/    (1)
- Environmental Sustainability, pas d'auteur il s'agit du site même de cisco. consulté le 3 mars à 16h44. https://www.cisco.com/c/en/us/about/csr/environmental-sustainability.html#~impact    (2)
- The Green Cloud: How Climate-Friendly Is Your Cloud Provider?, par Anne Currie le 26/02/2020, consulté le 4 mars à 10h12 https://blog.container-solutions.com/the-green-cloud-how-climate-friendly-is-your-cloud-provider    (3)
- Container-as-a-Service (CaaS), par Know-how le 20/02/2023, consulté le 2 mars à 9h13. https://www.ionos.com/digitalguide/server/know-how/caas-container-as-a-service-service-comparison/    (4)
- Every dark cloud has a silver lining with the container as a service (CaaS), par Eray Eliaçik le 15/08/2022, consulté le 4 mars à 11h05.  https://dataconomy.com/2022/08/container-as-a-service-caas/#:~:text=Google%20Container%20Engine,Autopilot%20mode    (5)
- A Green Cloud is a Good Cloud – How Top Vendors are Developing a Green Cloud Computing Strategy, par Stuart Rauch le 23/03/2022, consulté le 4 mars à 10h23. https://www.simplilearn.com/green-cloud-computing-article    (6)
- MARCHÉ DES CONTENEURS EN TANT QUE SERVICE – CROISSANCE, TENDANCES, IMPACT DU COVID-19 ET PRÉVISIONS (2023-2028), pas d'auteur cité mais Mordor Intelligence indiqué comme source par l'article, consulté le 4 mars à 17h32. https://www.mordorintelligence.com/fr/industry-reports/container-as-a-service-market    (7)
- Understanding Containers in Azure, par Ben Briggs le 5/08/2019, consulté le 3 mars à 17h02. https://www.silversands.co.uk/blog/understanding-containers-azure/    (8)
- pas d'auteur ni de titre, il s'agit de la page explicative du cloud alibaba sur la page de l'entreprise, consulté le 3 mars à 17h48. https://eu.alibabacloud.com/ (9)
- Cloud Future, New Possibilities – Green, Ubiquitous, Trusted Computing, par Alibaba Cloud Native Community le 18/04/2022, consulté le 4 mars à 11h15.  https://www.alibabacloud.com/blog/cloud-future-new-possibilities-green-ubiquitous-trusted-computing_598835    (10)
- Container Registry & Runtime (Docker Deploys), pas d'auteur cité, rédigé le 02/11/2022, consulté le 4 mars à 11h40. https://devcenter.heroku.com/articles/container-registry-and-runtime    (11)
- Deploying Docker containers on Azure, pas d'auteur ni de date, il s'agit du guide d'utilisation des containers docker sur Azure, consulté le 4 mars à 14h07. https://docs.docker.com/cloud/aci-integration/    (12)
- 12 Best Cloud Migration Tools, par Nikki Gannon le 5/12/2019, consulté le 2 mars à 13h39. https://blog.inedo.com/12-best-cloud-migration-tools    (13)
- 8 Best Docker Hosting Platforms for your Containers, par Avi le 25/02/2023, consulté le 5 mars à 18h11. https://geekflare.com/docker-hosting-platforms/    (14)
- What are cloud containers and how do they work?, par Rob Shapaland, Ben Cole et Kyle Johnson, pas de date pour l'article, consulté le 5 mars à 19h07. https://www.techtarget.com/searchsecurity/feature/What-are-cloud-containers-and-how-do-they-work    (15)
- Microservices and Container Security: 11 Best Practices, écit par Elena et Anna, le 16/06/2022, consulté le 4 mars à 14h. https://www.apriorit.com/dev-blog/558-microservice-container-security-best-practices     (16)
- What is containers as a service?, par Ian Buchanan, pas de date, consulté le 4 mars à 14h08. https://www.atlassian.com/microservices/cloud-computing/containers-as-a-service#:~:text=Containers%20as%20a%20service%20(CaaS)%20is%20a%20cloud%2Dbased,by%20using%20container%2Dbased%20virtualization.     (17)
- Mise en conteneur d’applications monolithiques, par nishanil et erjain, le 05/10/2022, consulté le 3 mars à 16h24. https://learn.microsoft.com/fr-fr/dotnet/architecture/microservices/architect-microservice-container-applications/containerize-monolithic-applications    (18)
- Comment manager un serveur docker à distance, par infra, le 14/05/2019, consulté le 3 mars à 17h58. https://www.caliko.net/manager-un-serveur-docker-a-distance/    (19)
- Cloud Container Security Best Practices, par COUNTER THREAT UNIT RESEARCH TEAM, le 6/12/2018, consulté le 3 mars à 18h04. https://www.secureworks.com/blog/cloud-container-security-best-practices    (20)
- 6 common container security mistakes to avoid, par Bob Violina, le 7/05/2020, consulté le 4 mars à 11h35. https://www.csoonline.com/article/3541149/6-common-container-security-mistakes-to-avoid.html    (21)
- 7 Different Types of Firewalls & Deployment Options Explained, par Jenna Phipps, le 20/12/2022, consulté le 5 mars à 13h12.  https://www.enterprisestorageforum.com/networking/types-of-firewalls/#:~:text=Traditional%20firewalls%20are%20not%20able,detect%20suspicious%20behavior%20in%20one    (22)
- Platform as a service, page wikipédia non datée, consulté le 11 mars à 10h12. https://fr.wikipedia.org/wiki/Platform_as_a_service     (23)
- What is the difference between CaaS and PaaS?, par Janet Staver, le 14/06/2022, consulté le 11 mars à 15h06. https://www.peerspot.com/questions/what-is-the-difference-between-caas-and-paas    (24)
- Developer and Operational point-of-view on using PaaS service vs using containers to host an application on Cloud, par Anurag Setia, pas de date communiquée, consulté le 11 mars à 16h14. https://www.thepsi.com/developer-and-operational-point-of-view-on-using-paas-service-vs-using-containers-to-host-an-application-on-cloud/     (25)
- UN GUIDE DE DÉMARRAGE RAPIDE SUR LA MISE EN RÉSEAU CLOUD : AUTOUR DU RÉSEAU EN 8 ÉTAPES, Ni auteur ni date spécifiée, consulté le 12 mars à 11h48. https://www.comptia.org/content/guides/cloud-network-setup-guide    (26)
- Qu'est-ce que l'hébergement cloud ?, par Suj Perepa, pas de date communiquée, consulté le 12 mars à 12h07. https://www.ibm.com/cloud/learn/what-is-cloud-hosting#:~:text=Cloud%20hosting%20makes%20applications%20and,ensuring%20greater%20flexibility%20and%20scalability.   (27)
- Conteneurs vs hébergement VPS, par Max Ostryzhko le 21/12/2021, consulté le 12 mars à 12h34. https://hostadvice.com/hosting-guides/containers-vs-vps-hosting/    (28)
- Calculateur de tarification AWS, consulté le 12 mars à 14h08. https://calculator.aws/#/?ch=cta&cta=lower-pricing-calc    (28)
- Pricing calculator, consulté le 12 mars à 13h54. https://azure.microsoft.com/en-us/pricing/calculator/?&ef_id=Cj0KCQiAjbagBhD3ARIsANRrqEuyTJHkWFJ79JHtEJjoylNJYTahH4PEmEwVc2wIQt6CMQcCjci-NisaAniWEALw_wcB:G:s&OCID=AIDcmmbnk3rt9z_SEM_Cj0KCQiAjbagBhD3ARIsANRrqEuyTJHkWFJ79JHtEJjoylNJYTahH4PEmEwVc2wIQt6CMQcCjci-NisaAniWEALw_wcB:G:s&gclid=Cj0KCQiAjbagBhD3ARIsANRrqEuyTJHkWFJ79JHtEJjoylNJYTahH4PEmEwVc2wIQt6CMQcCjci-NisaAniWEALw_wcB    (29)
- Google Cloud Pricing Calculator, consulté le 12 mars à 14h16. https://cloud.google.com/products/calculator#id=e56ab721-9c7d-4f38-a856-2402b5893865 (30)




