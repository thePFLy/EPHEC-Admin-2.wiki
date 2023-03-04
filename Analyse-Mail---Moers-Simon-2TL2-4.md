# fonctionnalités 
L'entreprise souhaite avoir un serveur mail et disposer de trois types d'adresse mail. 
* L'entreprise fournit une adresse mail a chacun de ses employés. Les employés doivent pouvoir consulter et envoyer leur courrier à l'aide d'un client mail classique en déplacement et à domicile:
  * [nom.prenom@wodytoys.be](mailto:nom.prenom@wodytoys.be)
* L'entreprise possède aussi deux adresses mail génériques:
  * [contact@wodytoys.be](mailto:contact@wodytoys.be), redirigé vers le secrétariat.
  * [b2b@wodytoys.be](mailto:b2b@wodytoys.be), redirigé vers les commerciaux.

# Besoins techniques
* Implémenter un serveur SMTP afin de permettre à l'utilisateur d'envoyer/recevoir ses mails.
* Implémenter un serveur mail IMAP/POP3 afin de permettre la consultation des mails.
* La sécurité des e-mails peut être renforcée en utilisant des logiciels de filtrage pour garantir l'intégrité des messages, en plus de la sécurisation du transfert par chiffrement et traçabilité pour assurer leur confidentialité.
* Il est nécessaire de fournir une adresse mail à chaque employé et de mettre en place les redirections appropriées vers les boîtes de messagerie des secrétariats et des commerciaux.

# Identification et comparaison des solutions possibles
## SMTP
1. Postfix: MTA (transfert d'une boite mail à l'autre) open source qui se charge de la livraison de courriers électroniques. Celui-ci serait une alternative plus rapide et facile à administrer que Sendmail et est apprécié pour sa sécurité, sa simplicité, sa fiabilité et sa stabilité. Postfix est utilisé dans presque tout les cas d'utilisation professionnelle (permet notamment d'éviter les spams).
Il est éco-énergétique car utilise une faible consommation de ressources et conception légère.
2. Sendmail: MTA open source beaucoup utilisé avec des serveurs Linux sur Docker. Celui-ci est très critiquer par sa lenteur, complexitée et sa maintenance difficile mais est connu pour sa capacité à gérer de gros volumes de courrier électronique, ainsi que pour sa sécurité et sa flexibilité. 
3. Exim: MTA open source facile à utiliser et très flexible qui peut être utilisé avec des serveurs Linux sur Docker. Utilisé par des grosses entreprises traitant efficacement plusieurs milliers de messages à l'heure. Il a été conçu pour délivrer les messages tout de suite, sans les mettre en file d'attente mais pas de gestion de file centralisé (à l'inverse de Postfix).
4. Haraka: MTA open source léger et rapide, écrit en Node.js. Il prend en charge plusieurs protocoles de messagerie, notamment SMTP, SMTPS et LMTP, et est facilement extensible grâce à des plugins. Celui-ci est malheureusement peut utilisé donc il existe un manque de documentation.
Haraka possède une architecture modulaire qui permet d'économiser des ressources système, telles que la RAM et le processeur, tout en offrant des performances élevées. De plus, celui-ci a été programmé avec Node.js, qui est connu pour sa faible consommation d'énergie par rapport à d'autres langages de programmation.
5. Microsoft Exchange Server: MTA/MRA (Mail Retrieval Agent) propriétaire qui est utilisée par de nombreuses entreprises pour la gestion des e-mails. Il offre une gamme complète de fonctionnalités de messagerie et de collaboration.
## POP3 et IMAP
1. Dovecot: MDA open source qui prend en charge les protocoles IMAP et POP3. Celui-ci est rapide, évolutif et dispose de fonctionnalités avancées telles que la recherche de texte intégral et la prise en charge de SSL/TLS. Dovecot a été conçu avec pour premier but la sécurité. Il est très populaire et simple d'utilisation/configuration.
Dovecot est également considéré comme relativement éco-énergétique car il a été conçu pour être léger et pour fonctionner avec une faible consommation de ressources.
2. Microsoft Exchange Server: MDA non open source avec une configuration complexe. Cependant, celui-ci est populaire et il existe beaucoup de documentation.
# Comparatif
|Solution|Open source|Protocole|Avantages|Inconvénients|Sécurité|éco-friendly|
|---|---|---|---|---|---|---|
|Postfix|oui|SMTP|Performance, facilité d'utilisation, flexibilité|Documentation limitée, complexité de configuration avancée|très sécurisé, filtres anti-spam, vérification SPF (sert à empêcher la falsification des adresses de l'expéditeur)|oui|
|Sendmail|oui|SMTP|configuration "personnalisable"|difficulté de configuration, vulnérable aux attaques de sécurité, documentation très limitée|Sécurité faible|non|
|Exim|oui|SMTP|configuration flexible, performance, documentation|difficile à mettre en place, vulnérable aux attaques de sécurité|Possibilité de configuration de filtres anti-spam, Sécurité faible|non|
|Haraka|oui|SMTP/IMAP(plugin)/POP3(plugin)|performance (rapide et léger), Facilité d'utilisation|compatibilitée, pas très populaire|très sécurisé, vérification SPF|oui|
|Microsoft Exchange Server|non|IMAP/POP3/SMTP|Fonctionnalités avancées, Capacité a gérer un grand nombre de données|cout, complexitée, dépendance aux produits Microsoft|sécurisé, Protection contre le phishing|non|
|Dovecot|oui|IMAP/POP3|performance, évolutivité (adaptation env de messagerie), populaire(doc)|limitations de stockage|sécurisé|oui|
# Choix, descriptif précis et justification de la solution
Pour ce qui est du choix du MTA, nous avons décidé d'utiliser Postix pour différents raisons.
Tout d'abord, le service est répandu et populaire ce qui nous permettra donc de se documenter facilement. Il existe une grande quantitée de documentation en français/anglais ce qui nous aidera notamment lors de notre configuration.
Par ailleurs, c'est un des services les plus sécurisé et facile a prendre en main. Celui-ci est open source et éco-énergetique, ce qui est un atout pour notre client.
De plus, Postfix est compatible avec le MDA que nous avons choisit.

Suite à l'analyse, la solution la plus adaptée pour le MDA semble être Dovecot car cette solution propose de nombreux avantages pour un poid de seulement 2,1 Mb. De plus, cette solution est l'une des plus récentes et elle est régulièrement mise à jour. La documentation est en anglais mais elle est très claire et compréhensible. Cette solution fait partie des serveurs IMAP les plus performants tout en conservant les formats standarts mbox et Maildir. Dovecot est optimisé car il possède uniquement le nécessaire pour le client : rien de plus, rien de moins. De plus, cette solution est capable de gérer certaines erreurs par elle même. La maintenance est très facile car les messages d'erreurs ont été adaptés afin d'être le plus admin friendly possible. Dovecot se veut flexible avec une migration des données facile depuis des serveurs IMAP et POP3 existants. De plus, cette solution se vente d'être sécurisée car elle est prête à offrir 1000€ aux personnes qui y trouveront des failles de sécurité. Pour finir de nombreux plugins sont disponibles afin d'améliorer la solution tel qu'un service de backup propre à Dovecot: Doveadm backup.

Ce sont pour ces différentes raisons que nous allons travailler avec ces services qui se veulent fiables, simples, puissants et flexibles.
# Eléments de configuration
Comment configurer la solution 
### Sources
* [Postfix](https://www.formatux.fr/formatux-services/module-070-postfix/index.html)
* [Postfix ubuntu doc](https://doc.ubuntu-fr.org/postfix) 
* [Postfix wiki](https://fr.wikipedia.org/wiki/Postfix)
* [Sendmail wiki](https://fr.wikipedia.org/wiki/Sendmail)
* [Sendmail oracle](https://docs.oracle.com/cd/E56338_01/html/E53879/mailrefer-46.html)
* [Exim wiki](https://fr.wikipedia.org/wiki/Exim)
* [Exim](https://www.exim.org/index.html)
* [Dovecot wiki](https://fr.wikipedia.org/wiki/Dovecot)
* [Dovecot doc](https://doc.dovecot.org/admin_manual/submission_server/)
* [Dovecot Avantages](https://www.liveagent.fr/integrations/dovecot/)
* [Haraka](https://fr.wikipedia.org/wiki/Haraka)
* [Microsoft Exchange Server](https://www.microsoft.com/fr-be/microsoft-365/exchange/email)
* [Microsoft Exchange Server wiki](https://fr.wikipedia.org/wiki/Microsoft_Exchange_Server)
* [ChatGpt](https://openai.com/blog/chatgpt) -> Cette source a été utilisée afin de générer une liste de différents services mail et de savoir si ce sont des solutions éco-énergétiques.
