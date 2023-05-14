# Quels sont les biens à protéger? 

L'intégrité de l'entreprise. Si notre serveur mail se retrouve blacklisté, il nous sera impossible de communiquer avec notre clientèle. Cela se traduirait par une perte de revenus et de confiance.

L'efficacité de nos employés. Dans le cas ou les boites mails de nos employés se feraient envahir de spam, ils prendraient trop de temps à faire le tri et donc deviendraient moins productifs.

Les emails. C'est le moyen de communication de l'entreprise, il faut garantir leur intégrité et confidentialité.

# Quelles sont leurs vulnérabilités et les menaces qui en découlent?  

Un serveur mail peut devenir la cible d'attaquants si ces derniers décident de prendre possession de notre identité en usurpant notre serveur mail, ou l'utiliser comme relais pour l'envoi massif de spam. 

Les vulnérabilités d'un service mail sont les suivantes :

- Si le message ainsi que les protocoles de communication ne sont pas chiffrés, c'est la porte ouvert pour les attaques.
- Une mauvaise configuration du serveur mail peut permettre à des personnes mal intentionnées de pénétrer dans le serveur.
- Une configuration en Open Relay nous ferrait très vite blacklisté.  
- Ne pas surveiller le trafic entrant et sortant

On dénombre 5 types de menaces:

- Le spam : Réception souvent en grand nombre de courrier indésirables ou frauduleux.

- Le phishing : Réception de mail à première vue légitime et inoffensif mais contenant des liens incitant à divulguer des informations confidentielles  
 ou menaçant l'intégrité de nos informations et de notre appareil.

- La menace sur la confidentialité : Le contenu du message est lu pendant l'envoi et la destination du message est connu par l'assaillant.

- La menace sur l'intégrité : Le contenu du message à été modifié durant l'envoi ou un hacker utilise notre identité pour envoyer du courrier électronique (spoofing).

- La menace sur la disponibilité : A cause d'une attaque DDOS, notre serveur mail deviendrait injoignable, nous empêchant de communiquer avec l'extérieur. Ou du fait de spoofing, se retrouver blacklisté.

# Pour chaque menace, quels sont les risques associés ? 

Le risque lié au spam est moindre que les autres, de par le nombre de solutions pouvant être mis en place et de par son impact insignifiant sur l'intégrité de nos courriers. 

Le phishing est relatif au spam. En utilisant les bons outils, nous contreront également cette menace. Son risque est néanmoins plus élevé car des données sensibles pourraient fuitées. 

Le risque d'avoir nos messages lus pendant leurs transfert est grand surtout sans sécurité adéquate. C'est la porte ouverte aux fuites d'informations. ce qui pourrait être dans certains cas, très dommageable pour l'entreprise.

Notre intégrité est essentiel pour maintenir une relation de confiance avec notre clientèle. Un ménage recevant un mail frauduleux avec notre adresse pourrait se sentir léser et décider de ne plus consommer chez nous. 

Se retrouver blacklisté pourrait vite arriver si on laisse des offenseurs utiliser notre identité. L'impact serait terrible, tout échange par mail deviendrait impossible.

Une attaque DDOS à une faible probabilité de se produire si les flux sont surveillés ou si notre fournisseur s'occupe de veiller à cette tache. Néanmoins, son impact sur l'entreprise reste important. Si la situation est rapidement réglée, les dommages ne seront pas grands mais si la elle persiste, c'est toute l'activité qui est figée.

# Classer les menaces en fonction du risque 

La priorité est de sécuriser le réseaux de l'entreprise pour garantir notre intégrité et notre confidentialité.

Se munir de moyens de défense contre les attaques DDOS vient en second plan.

Lutter contre le spam et ses dérives reste une chose importante à mettre en place mais vient en dernier lieu.


# Identifier les contre-mesures


![secu](https://github.com/thePFLy/EPHEC-Admin-2/assets/71373002/a4c4ec24-d711-4ca4-be4e-c8024d638a81)

Des filtres anti-spam existent et sont souvent mis à jour pour contrer toutes les nouvelles menaces. En lisant le contenu du message, ces filtres décideront si le message est classé comme autorisé ou indésirable. Ils fonctionnent en consultant les listes des white-lists et black-lists et cherche si le l'émetteur est renseigné dans l'une d'elles. Ils regardent également la présence de liens et vers où ils mènent. Des analyses d'expressions et de mots pour déterminer si des mauvaises occurrences sont rencontrées. Ou encore envoyer une requête inverse pour connaître le nom du domaine de l'émetteur, cela permet de vérifier l'identité d'un individu.

Cette contre-mesure cible le spam et tous ce qui en découle comme le phishing. Pour écarter tout danger, éduquer ses employés au danger d'internet reste une solution supplémentaire requise.

Le chiffrement TLS pour les communications protocolaires et le chiffrement de bout en bout pour le contenu des messages. Mettre en place ces deux chiffrements permet une sécurité maximale lors du transit d'un mail. Personne à part le destinataire ne pourra en lire le contenu et impossible de le modifier en cours de route.

Eviter la configuration du serveur en Open Relay. Pour ce faire, faire en sorte que le MTA n'accepte de recevoir que des emails uniquement destinés aux domaines qu'il gère, implémenter un mécanisme d'authentification lors de la soumission de mail et enfin limiter la soumission d'email aux adresses IP autorisées incluant le VPN.   

Utiliser SPF pour communiquer les adresse IP autorisées à envoyer du courrier électronique. Ce faisant, le destinataire authentifier l'identité de l'émetteur.

Signer les mails avec DKIM. Ce système permet à nouveau de garantir l'authenticité du message auprès du destinataire. L'émetteur utilise sa clé privée pour signer un mail et le destinataire peut demander la clé publique pour authentifier la signature.

# Mettre en place les contre-mesures

Pour la sécurisation de notre serveur mail, nous avons décidé de le positionner en DMZ. Essentiel pour communiquer avec l'extérieur et protéger les installations internes des menaces qui pourraient accompagner ce trafic mail.

Spamassassin est utilisé pour lutter contre le spam. Nous ajoutons le service sur notre serveur mail et ce dernier ce chargera d'analyser le contenu des mails pour les catégoriser en mail autorisés ou indésirables.

Nous avons choisi d'utiliser également DKIM pour la signature de nos mails afin qu'aucune usurpation d'identité ne sois possible.

Pour finir, nous nous assurons de configurer le serveur optimalement pour ne laisser aucune faille pour une attaque et qu'il n'ait pas la configuration d'un Open Relay.  

# Documenter les risques résiduels

Les communications ainsi que le contenu du mail ne seront pas chiffrés, du moins pas tout de suite. Nous nous sommes focalisés sur l'infrastructure réseau et sur la configuration du serveur pour avoir des bases solides. Nous couplons cela avec une protection contre les spams et un outil qui authentifie notre identité. Grace à ces mesures, nous nous protégeons contre de nombreux dangers comme le spoofing ou phishing.

Il reste cependant des soucis de concernant la confidentialité des informations. S/MIME sera utilisé comme contre-mesure futur pour chiffrer le contenu des messages. Pour mettre en place ce système, il nous faudra obtenir un certificat auprès d'un fournisseur compétent. Il faudra ensuite donner au MUA sa clé privée et le certificat S/MIME.

Pour lutter contre les attaques DDOS, il faudra mettre en place un système de surveillance de charge. NetFlow Analyzer peut servir de solution pour vérifier, visualiser et surveiller le trafic ainsi que l'utilisation du réseau.

Le chiffrement des protocoles SMTP/IMPA/POP avec du TLS reste un indispensable pour rendre le transit d'un mail indéchiffrable. Cette contre-mesure nous protège d'un grand nombre de menaces.


# Assurer la maintenance 

De nombreux outils sont disponible en ligne afin de tester les configurations du serveur mail ainsi que les outils mis en place pour le sécuriser.

Test Email Server établit une connexion SMTP avec le serveur MX et effectue une série de test pour s'assurer qu'il soit bien configuré.

DKIM Lookup permet de vérifier qu'il existe bien une clé publique associée dans le DNS.

Blacklist vérifie que le domaine n'est pas repris dans une DNSBL.

Email deliverability envoie un mail et vérifie que ce dernier arrive correctement à destination.

Régulièrement mettre à jour les clés privées et publiques.


