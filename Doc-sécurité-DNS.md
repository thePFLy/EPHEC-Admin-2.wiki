# Quels sont les biens à protéger?

- Nos employés. Protéger nos utilisateurs des menaces externes comme le phishing ou la distribution de malware.

- Notre intégrité. Ne pas permettre à des hackeurs d'utiliser notre nom en interceptant des échanges et les manipuler (spoofing).
 
# Quelles sont leurs vulnérabilités et les menaces qui en découlent?

- Erreur humaine lors de la configuration d'un fichier de zone. Ce qui provoque une impossibilité pour joindre le destinataire demandé.

- Configurer le DNS pour qu'il accepte les requêtes récursives. Possibilité d'attaque par empoisonnement de cache (corrompre le cache DNS avec de fausses informations et permet de rediriger les personnes souhaitant nous joindre sur des sites à risques).

- Une attaque par déni de service ou DoS. Consiste à faire surcharger un serveur DNS avec de requêtes en très grand nombre pour le rendre inutilisable.

# Pour chaque menace, quels sont les risques associés ?  Risque = probabilité d’occurrence de la menace x impact de la menace.

Si un attaquant arrive à prendre possession de notre trafic DNS, il pourra intercepter nos paquets, les falsifier ou les corrompre, voir lancer des attaques par déni de service. 

En utilisant certains sites internet comme BrowserLeaks.com, ont peut consulter les serveurs DNS utilisés lors de nos requêtes. Une fois le serveur DNS connu, ils existent d'autres sites qui cette fois, testent l'intégrité et la sécurité d'un serveur DNS.

Permettant à nous comme à n'importe qui de déceler les DNS facilement attaquables. 

C'est pourquoi le risque qu'une attaque nous cible est élevée, tout le monde peut trouver nos failles de sécurité. 

L'impact d'une telle attaque peut être très grande. L'attaquant peut faire fuiter des données privées à l'entreprise ou les utiliser. Faire de l'usurpation d'identité et casser notre réputation par l'envoi de mails frauduleux. 

# Classer les menaces en fonction du risque

Le Cache poisonning ou le spoofing seraient nos pires craintes car elles briseraient la confiance que possède nos consommateurs à notre égard. De plus, en interceptant certains messages, les attaquant pourraient posséder des informations sensibles et les utiliser.

Une attaque DoS est contraignante car elle immobilise le trafic et empêche de faire du profit. Cependant, l'impact serait moins lourd que les attaques citées au dessus car aucune information ne fuiteraient et aucune redirection de trafic compromettante. 

# Identifier les contre-mesures

# Mettre en place les contre-mesures

# Documenter les risques résiduels

# Assurer la maintenance (plan de suivi, monitoring, stratégies de réaction/mitigation, …)