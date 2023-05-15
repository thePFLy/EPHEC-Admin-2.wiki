# Quels sont les biens à protéger?

- Nos employés. Protéger nos utilisateurs des menaces externes comme le phishing ou la distribution de malware.

- Notre intégrité. Ne pas permettre à des hackeurs d'utiliser notre nom en interceptant des échanges et les manipuler (spoofing).

- Les requêtes DNS. Si ces dernières se font compromettre, nous aurons une impossibilité de communiquer avec l'extérieur car les destinataires ne recevront pas nos requêtes. Il est également possible que les postes internes se retrouvent sur des sites frauduleux à cause de requêtes DNS corrompues.
 
# Quelles sont leurs vulnérabilités et les menaces qui en découlent?

- Erreur humaine lors de la configuration d'un fichier de zone. Ce qui provoque une impossibilité pour joindre le destinataire demandé.

- Configurer le DNS pour qu'il accepte les requêtes récursives. Possibilité d'attaque par empoisonnement de cache (corrompre le cache DNS avec de fausses informations et permet de rediriger les personnes souhaitant nous joindre sur des sites à risques).

- Une attaque par déni de service ou DoS. Consiste à faire surcharger un serveur DNS avec de requêtes en très grand nombre pour le rendre inutilisable.

- Trafic à l'apparence inoffensive qui peut passer un firewall pour contaminer le réseau derrière. 

# Pour chaque menace, quels sont les risques associés ?  

Si un attaquant arrive à prendre possession de notre trafic DNS, il pourra intercepter nos paquets, les falsifier ou les corrompre, voir lancer des attaques par déni de service. 

En utilisant certains sites internet comme BrowserLeaks.com, ont peut consulter les serveurs DNS utilisés lors de nos requêtes. Une fois le serveur DNS connu, ils existent d'autres sites qui cette fois, testent l'intégrité et la sécurité d'un serveur DNS.

Permettant à nous comme à n'importe qui de déceler les DNS facilement attaquables. 

C'est pourquoi le risque qu'une attaque nous cible est élevée, tout le monde peut trouver nos failles de sécurité. 

L'impact d'une telle attaque peut être très grande. L'attaquant peut faire fuiter des données privées à l'entreprise ou les utiliser. Faire de l'usurpation d'identité et casser notre réputation en envoyant les personnes cherchant à nous joindre, sur des sites illégaux ou dangereux. 

# Classer les menaces en fonction du risque

Le Cache poisonning ou le spoofing seraient nos pires craintes car elles briseraient la confiance que possède nos consommateurs à notre égard. De plus, en interceptant certains messages, les attaquant pourraient posséder des informations sensibles et les utiliser.

Le tunneling DNS permettrait à nos assaillants de faire communiquer nos postes internes avec des sites extérieurs nuisibles. Toute notre infrastructure pourrait être condamnée.

Une attaque DoS est contraignante car elle immobilise le trafic et empêche de faire du profit. Cependant, l'impact serait moins lourd que les attaques citées au dessus car aucune information ne fuiteraient et aucune redirection de trafic compromettante. 

# Identifier les contre-mesures

![secu2](https://github.com/thePFLy/EPHEC-Admin-2/assets/71373002/73361e94-2397-435d-92dd-ecf165ecf94d)


Dissocier le serveur DNS de l'entreprise en deux serveurs. L'un deux s'occupera des requêtes internes de l'entreprise et sera placé en trusted zone. Le second sera placé dans la DMZ et gérera les requêtes entrantes et sortantes de l'entreprise. Cela limite les risques d'interceptions de requêtes possédant des contenus sensibles.

Utiliser un proxy en interne. Un proxy joue le rôle d'intermédiaire entre l'émetteur et le destinataire d'une requête. Il permet d'assurer des fonctions de sécurité et de confidentialité en s'assurant de la provenance des requêtes et de leur destination. Son travail consiste également à bloquer tout trafic jugé dangereux.

Mettre en place DNSSEC. Pour garantir la sécurité de nos messages, nous pouvons les signer pour en garantir l'authenticité ou les chiffrer pour s'assurer qu'ils n'ont pas été consulté pendant le transit. Pour ce faire, il nous faut une clé privée et une clé publique. Chaque zone devra posséder sa paire de clés et une chaîne de confiance devra être instauré pour garantir l'authentification des clés.

Chiffrer le trafic DNS à l'aide de TLS ou HTTPS. Les requêtes DNS seront encapsulées dans des requêtes HTTP qui seront elles-mêmes encapsulés avec TLS.

Utiliser des access list pour définir qui peut envoyer des requêtes. 

Surveiller le trafic DNS avec des outils comme dnsHunter pour repérer les messages suspects. Les messages potentiellement dangereux sont plus lourd que les autres car les hackeurs souhaitent faire passer le plus d'information possibles. Généralement, tous les caractères disponibles (255 pour un nom de domaine et 63 maximum pour un label) sont utilisés, rendant aisé la tache de repérer le trafic suspect.

Ou utiliser un firewall DNS analysant chaque requête. 

# Mettre en place les contre-mesures

Le réseau de l'entreprise devra posséder une infrastructure réseau permettant d'isoler le DNS public du réseau interne de l'entreprise. 

Pour activer DNSSEC, il faudra le configurer sur deux niveaux. Le résolveur devra valider les records reçus et refuser ceux qu'ils ne valident pas.
Le SOA public doit générer sa paire de clés, faire signer sa KSK par la clé privée de la zone parente, chiffrer les RR de la zone avec sa ZKS et ajouter les signatures dans la zone et enfin chiffrer la ZSK publique avec sa KSK privée et publier la ZSK signée avec la KSK publique dans la zone, le tout sous forme de RR DNSKEY. Il est important de préciser que DNSSEC engendre une augmentation de l'utilisation des ressources. Il faut prendre cela en compte dans le calcul de la consommation.

Pour le chiffrement du DNS, il nous faut l'adresse du serveur web qui se chargera de l'encapsulation. Pour mettre en place cela, il suffit d'écrire quelques lignes de code contenant le chemin menant aux clés tsl et les ports à écouter. 

![Capture d’écran 2023-05-09 143045](https://github.com/thePFLy/EPHEC-Admin-2/assets/71373002/a77cb565-ce73-45f8-923c-08f1072fe363)


# Documenter les risques résiduels

Pour notre situation, un proxy n'est pas l'option idéale tenant compte que cela ne fait pas partie de notre offre cloud, il représente un cout supplémentaires. Néanmoins, avec l'utilisation du DNSSEC et DoH, nos informations pourront voyager en toute sécurité. Un serveur proxy peut être configuré aisément en fonction de votre fournisseur et de votre système d'exploitation, tout dépendra de la documentation disponible auprès de votre fournisseur. En un bref résumé, il faut communiquer le nom ou l'adresse ip du proxy ainsi que son port pour que l'appareil en question voit son trafic détourné par le proxy.

Le tunneling DNS reste également à surveiller. Des outils de surveillance peuvent être utilisés mais un firewall correctement configuré reste une solution optimale.

# Assurer la maintenance 

Pour le DNSSEC, les paires de clés doivent être changés régulièrement.

Mettre à jour les informations du proxy.

Vérifier que le serveur web qui se charge du DoH soit toujours activé et à jour.

Mettre à jour le firewall DNS et des blacklists de serveurs connus pour être néfastes.
