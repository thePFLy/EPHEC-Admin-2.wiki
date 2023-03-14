# fonctionnalités 
L'entreprise souhaite avoir un serveur mail et disposer de trois types d'adresse mail. 
* L'entreprise fournit une adresse mail à chacun de ses employés. Les employés doivent pouvoir consulter et envoyer leur courrier à l'aide d'un client mail classique en déplacement et à domicile:
  * [nom.prenom@wodytoys.be](mailto:nom.prenom@wodytoys.be)
* L'entreprise possède aussi deux adresses mail génériques:
  * [contact@wodytoys.be](mailto:contact@wodytoys.be), redirigé vers le secrétariat.
  * [b2b@wodytoys.be](mailto:b2b@wodytoys.be), redirigé vers les commerciaux.

# Besoins techniques
* Implémenter un serveur SMTP afin de permettre à l'utilisateur d'envoyer/recevoir ses mails.
* Implémenter un serveur mail IMAP/POP3 afin de permettre la consultation des mails.
* La sécurité des e-mails peut être renforcée en utilisant des logiciels de filtrage pour garantir l'intégrité des messages, en plus de la sécurisation du transfert par chiffrement et traçabilité pour assurer leur confidentialité.
* Il est nécessaire de fournir une adresse mail à chaque employé et de mettre en place les redirections appropriées vers les boîtes de messagerie des secrétariats et des commerciaux.

# Agencement du service mail dans l'infrastructure
Le service mail de Woodytoys sera agencé de manière a ce que en plus des employés, les utilisateurs externes aient accès à celui-ci. C'est pourquoi il sera dans la DMZ au côté du DNS et service web.
La DMZ sera quant à elle protégée par un firewall pour empêcher le trafic/mail indésirable d'accéder à d'autres parties du réseau ainsi que la gestion de spams et protection contre les attaques bruteforce. 

La base de donnée sera accessible au service mail pour différents raisons:
* La vérification des identifiants des utilisateurs : Lorsqu'un utilisateur va envoyer un e-mail à partir de son compte de messagerie, le serveur mail doit vérifier si les identifiants fournis sont corrects. Pour cela, le serveur mail doit interroger la base de données pour vérifier si l'utilisateur est authentifié.
* Gestion des boîtes : Les boîtes aux lettres sont généralement stockées dans une base de données. Le serveur de messagerie doit accéder à la base de données pour lire ou écrire des messages dans la boîte aux lettres.
* Filtrage de spam : Les serveurs de messagerie utilisent souvent des filtres de spam pour bloquer les messages indésirables. Les filtres de spam peuvent utiliser des listes noires et des listes blanches pour déterminer quels messages sont autorisés ou bloqués. Ces listes seraient stocké dans la base de données.

Les ports utilisés par le service mail sont les ports 25 et 587 pour SMTP, le port 143 pour IMAP et finalement l'utilisation du port 465 SSL qui permet d'assurer que les informations sensibles telles que les noms d'utilisateur, les mots de passe et les messages électroniques sont chiffrées et protégées contre les interceptions malveillantes

# Identification et comparaison des solutions possibles
## SMTP¹
1. Postfix²: MTA (transfert d'une boite mail à l'autre) open source qui se charge de la livraison de courriers électroniques. Celui-ci serait une alternative plus rapide et facile à administrer que Sendmail et est apprécié pour sa sécurité, sa simplicité, sa fiabilité et sa stabilité(précision lors de la comparaison des services). Postfix est utilisé dans presque tout les cas d'utilisation professionnelle (permet notamment d'éviter les spams).
Il est éco-énergétique car utilise une faible consommation de ressources et conception légère.
2. Sendmail³: MTA open source beaucoup utilisé avec des serveurs Linux sur Docker. Celui-ci est très critiquer par sa lenteur, complexitée et sa maintenance difficile mais est connu pour sa capacité à gérer de gros volumes de courrier électronique, ainsi que pour sa sécurité et sa flexibilité. 
3. Exim⁴: MTA open source facile à utiliser et très flexible qui peut être utilisé avec des serveurs Linux sur Docker. Utilisé par des grosses entreprises traitant efficacement plusieurs milliers de messages à l'heure. Il a été conçu pour délivrer les messages tout de suite, sans les mettre en file d'attente mais pas de gestion de file centralisé (à l'inverse de Postfix).
4. Haraka⁵: MTA open source léger et rapide, écrit en Node.js. Il prend en charge plusieurs protocoles de messagerie, notamment SMTP, SMTPS et LMTP, et est facilement extensible grâce à des plugins. Celui-ci est malheureusement peut utilisé donc il existe un manque de documentation.
Haraka possède une architecture modulaire qui permet d'économiser des ressources système, telles que la RAM et le processeur, tout en offrant des performances élevées. De plus, celui-ci a été programmé avec Node.js, qui est connu pour sa faible consommation d'énergie par rapport à d'autres langages de programmation.
5. Microsoft Exchange Server⁶: MTA/MRA (Mail Retrieval Agent) propriétaire qui est utilisée par de nombreuses entreprises pour la gestion des e-mails. Il offre une gamme complète de fonctionnalités de messagerie et de collaboration.
## POP3 et IMAP
1. Dovecot⁷: MDA open source qui prend en charge les protocoles IMAP et POP3. Celui-ci est rapide, évolutif et dispose de fonctionnalités avancées telles que la recherche de texte intégral et la prise en charge de SSL/TLS. Dovecot a été conçu avec pour premier but la sécurité. Il est très populaire et simple d'utilisation/configuration.
Dovecot est également considéré comme relativement éco-énergétique car il a été conçu pour être léger et pour fonctionner avec une faible consommation de ressources.
2. Microsoft Exchange Server⁶: MDA non open source avec une configuration complexe. Cependant, celui-ci est populaire et il existe beaucoup de documentation.
# Liste des solutions par protocole
|Solution|Open source|Protocole|
|---|---|---|
|Postfix|non|SMTP|
|Sendmail|oui|SMTP|
|Exim|oui|SMTP|
|Haraka|oui|SMTP/IMAP(plugin)/POP3(plugin)|
|Microsoft Exchange Server|non|IMAP/POP3/SMTP|
|Dovecot|oui|IMAP/POP3|

# Comparatif
Afin de définir le service le plus approprié pour Woodytoys nous avons pris plusieurs critères en compte:
1. Fiabilité et rapidité de la transmission:
Le service doit être fiable et garantir une disponibilité élevée pour éviter toute interruption de service.
2. Sécurité des données Fonctionnalités additionnelles (filtrage anti-spam, etc.):
Le service doit offrir un niveau de sécurité élevé pour protéger les données confidentielles de l'entreprise et de ses clients.
3. Coûts: impact significatif sur le budget de l'entreprise. Si le coût du service est élevé, cela peut réduire la marge bénéficiaire de l'entreprise et affecter sa rentabilité.
4. Développement durable: Le service doit être conforme aux critères de développement durable de l'entreprise, tels que l'utilisation d'énergie verte et les pratiques de recyclage pour réduire l'impact environnemental.
5. Facilité d'administration: Permettrait de gagner du temps et de l'efficacité dans la gestion du service.
Pour Woodytoys, une administration facile et intuitive permet de réduire les coûts liés à la formation et à l'emploi de personnel qualifié pour gérer le service de messagerie. Cela permet également d'optimiser le temps des administrateurs, qui peuvent ainsi se concentrer sur d'autres tâches importantes pour l'entreprise.

|Critères de sélection|Postfix|Sendmail|Exim|
|---|---|---|---|
|Fiabilité et rapidité de transmission|Selon les statistiques de W3Techs en février 2023, Postfix est utilisé comme serveur de messagerie par 32,6% des sites web dans le monde. Cela en fait le deuxième serveur de messagerie le plus utilisé après Microsoft Exchange. De plus, dans une enquête réalisée par la société de recherche de marché IDC en 2020, Postfix a été classé comme l'un des trois serveurs de messagerie les plus utilisés par les grandes entreprises dans le monde. Sa configuration par défaut est conçue pour minimiser les risques d'interruption de service. Postfix possède aussi une gestion de la file d'attente² de messagerie et son support intégré de la compression de messages ce qui lui permet d'être rapide et efficace.|Sendmail a été développé à l'origine en 1982, ce qui en fait l'un des serveurs de messagerie les plus anciens et les plus établis. Il est également encore pris en charge par de nombreuses distributions Linux et Unix populaires, ce qui témoigne de sa stabilité et de sa fiabilité à long terme, offrant une grande stabilité et une gestion efficace des erreurs³|Selon de nouveau les statistiques de W3Techs en février 2023, Exim est utilisé comme serveur de messagerie par 12,5% des sites web dans le monde, ce qui en fait le troisième serveur de messagerie le plus utilisé après Postfix et Microsoft Exchange. De nombreux utilisateurs et administrateurs système ont rapporté leur expérience positive avec Exim en termes de fiabilité, de stabilité et de récupération automatique en cas de panne ou d'erreur, ainsi que de performances élevées en termes de vitesse de traitement et de délivrance des messages.|
|Sécurité des données|Offre des fonctionnalités de sécurité solides, telles que la prise en charge des protocoles SSL/TLS et la possibilité de configurer des restrictions d'accès en fonction de l'IP ou du user.²|possède des mécanismes de sécurité intégrés pour protéger contre les attaques de sécurité.³|Possibilité de configuration de filtres anti-spam mais sécurité tout de même assez faible
|Cout|Solution open-source gratuite, ce qui la rend très abordable pour les petites et moyennes entreprises.|tout comme postfix, open source gratuit|Logiciel libre et gratuit, pas de coûts de licence.⁴|
|Développement durable⁸|Postfix est fait pour utiliser moins de ressources matérielles et énergétiques que d'autres solutions de messagerie électronique, ce qui contribue à réduire l'impact environnemental de l'entreprise.|Sendmail ne se concentre pas spécifiquement sur le développement durable. |Conçu pour être un serveur de messagerie efficace en termes d'utilisation des ressources,utilise peu de ressources système et énergétiques pour fonctionner. Il est développé par une communauté de contributeurs qui partagent des valeurs durables.|
|Facilité d'administration|Documentation complète et configuration par défaut raisonnable/assez simple, ce qui facilite la gestion et la configuration.²|Difficile à administrer et à configurer. Cependant, avec une configuration appropriée, il peut être configuré pour fonctionner de manière efficace et fiable. Nécessite des connaissances approfondies³|Documentation complète et beaucoups d'outils d'administration.configuration peut être complexe pour les personnes peu expérimentées.⁴|

|Critères de sélection|Haraka⁸|Microsoft Exchange Server|Dovecot|
|---|---|---|---|
|Fiabilité et rapidité de transmission|Haraka est conçu pour être rapide mais les données sur son utilisation sont limitées| Dans un rapport publié en 2020, Microsoft a déclaré que la disponibilité moyenne de Microsoft Exchange Server était de 99,95% pour les clients utilisant Exchange Online, qui est la version cloud de la solution. Ce taux de disponibilité élevé indique que les clients peuvent s'attendre à une très faible probabilité d'interruption de service. Il utilise une technologie de clustering pour la haute disponibilité.⁶| Faible taux de pannes et une haute disponibilité grâce à la réplication des données.⁷|
|Sécurité des données|validation SPF, DKIM et DMARC, ainsi que la protection contre les attaques de force brute.|Protection contre les virus, les spams et les attaques de phishing, ainsi que la protection des données avec le chiffrement et les droits d'accès.⁶|Dispose de l'authentification et la vérification des mots de passe, la protection contre les attaques de force brute et la surveillance des journaux d'erreurs pour détecter les activités suspectes.⁷|
|Cout|open-source et gratuit, mais peut nécessiter des coûts supplémentaires pour la mise en place et la configuration.|Produit commercial et nécessite une licence payante. Le coût peut varier en fonction de la version choisie et du nombre d'utilisateurs.|Open-source et gratuit|
|Développement durable|Faible consommation de ressources mais pas spécialement impliqué dans le développement durable.|Microsoft s'est engagé à réduire son empreinte carbone et utilise des sources d'énergie renouvelables pour alimenter ses centres de données. Cependant, la consommation d'énergie de Microsoft Exchange Server dépendra de la configuration de l'infrastructure.|Dovecot est optimisé pour la faible consommation de ressources et est conçu pour être performant sur des machines à faible puissance ce qui en fait une option respectueuse de l'environnement.|
|Facilité d'administration|Facilement configurable et personnalisable via des fichiers de configuration.|Mise en place assez complexe mais disposition d'outils d'administrations documentés.⁶|Dovecot est facile à configurer et une grande quantité de documentation est disponible.⁷|

# Choix, descriptif précis et justification de la solution
## Choix pour l'entreprise
Après avoir analysé les différents critères de sélection pour le service mail de l'entreprise WoodyToys, il semble que Postfix et Dovecot soient les options les plus adaptées.

En termes de fiabilité et de rapidité de transmission, les deux solutions sont performantes et répondent aux besoins de l'entreprise. En ce qui concerne le coût du service, Postfix est une solution open source qui ne nécessite pas de frais de licence, tandis que Dovecot est également une solution open source, mais qui nécessite une configuration plus avancée. Cependant, étant donné que WoodyToys possède déjà une infrastructure informatique pour le support de la production et des services comptables et commerciaux, l'équipe informatique de l'entreprise peut facilement gérer cette configuration.

En termes de facilité d'administration, Dovecot offre une interface d'administration plus conviviale, ce qui pourrait être un avantage pour l'équipe informatique. Enfin, en termes de développement durable, les deux solutions sont respectueuses de l'environnement, avec une empreinte carbone réduite et une consommation d'énergie optimisée.

## Choix technique
Pour ce qui est du choix du MTA, nous avons donc décidé d'utiliser Postix pour différents raisons.
Tout d'abord, le service est répandu et populaire ce qui nous permettra donc de se documenter facilement. Il existe une grande quantitée de documentation en français/anglais ce qui nous aidera notamment lors de notre configuration.
Par ailleurs, c'est un des services les plus sécurisé et facile a prendre en main. Celui-ci est open source et éco-énergetique, ce qui est un atout pour notre client.
De plus, Postfix est compatible avec le MDA que nous avons choisit.

En ce qui concerne la solution pour le MDA, Dovecot apparaît comme la solution la plus adaptée en raison de ses nombreux avantages. Cette solution est continuellement mise à jour et est l'une des plus récentes sur le marché. Bien que la documentation soit la plupart du temps en anglais, de nombreux articles/tutoriel sont disponibles. Dovecot est en plus considéré comme l'un des serveurs IMAP/POP3 le plus performant tout en étant relativement léger. De plus, il a été également conçu avec pour premier but la sécurité ce qui nous garanti une sécuritée élevée, la sécurité est un point important pour notre client qui possède une entreprise. Dovecot est considéré comme relativement éco-énergétique car il a été conçu pour être léger et pour fonctionner avec une faible consommation de ressources.
La consommation d'énergie est un atout de Dovecot et notre client apprécie cela, c'est aussi pourquoi Dovecot reste pour nous la solution la plus appropriée.
De plus, les comptes utilisateurs et les boîtes mail peuvent être gérés à l'aide de bases de données et d'outils de gestion de serveur de messagerie dans un réseau d'entreprise utilisant Postfix et Dovecot.

C'est pourquoi notre choix s'est orienté vers ces 2 services fiables.

### Sources
1. * Wikipedia, [listes des services mails](https://en.wikipedia.org/wiki/List_of_mail_server_software), 18 février 2023, consulté le 14/03/2023
2. * Nicolas Kovacs, [Serveur de messagerie Postfix](https://www.formatux.fr/formatux-services/module-070-postfix/index.html), consulté le 14/03/2023
   * Moths-art, [Postfix : agent de transfert de courriel](https://doc.ubuntu-fr.org/postfix), 11 novembre 2022, consulté le 14/03/2023
   * Wikipedia, [Postfix wiki](https://fr.wikipedia.org/wiki/Postfix), 22 avril 2022, consulté le 14/03/2023
   * Ciksiti, [Postfix vs. Sendmail – Indice Linux](https://ciksiti.com/fr/chapters/3976-postfix-vs-sendmail--linux-hint), 31 juillet 2021, consulté le 14/03/2023
   * Lucia Sims, [Exim vs Postfix: A Comparison](https://www.liquidweb.com/kb/exim-vs-postfix/), 21 septembre 2021, consulté le 14/03/2023
   * Elvis Plesky ,[postfix-vs-sendmail-vs-exim](https://www.plesk.com/blog/various/postfix-vs-sendmail-vs-exim/), 25 juin 2021, consulté le 12/03/2023
   * Stackshare,[Who uses Postfix?](https://stackshare.io/postfix),consulté le 12/03/2023
   * Zilkos, [Postfix gestion file d'attente](https://www.unixmail.fr/informatique/postfix-demon-gestion-file-attente/), 31 aout 2014, consulté le 14/03/2023
   * Postfix.org - Xavier Guimard [Optimisation des performances de Postfix](https://postfix.traduc.org/index.php/TUNING_README.html), consulté le 14/03/2023
   * Postfix.org , [Récuperation en cas d'erreurs](https://www.postfix.org/postconf.5.html), consulté le 14/03/2023
   * AssazziN, [Postfix sécuritée](https://stackoverflow.com/questions/67027627/why-postfix-more-secure-than-sendmail), 10 avril 2021, consulté le 14/03/2023
3. * Wikipedia, [Sendmail](https://fr.wikipedia.org/wiki/Sendmail), 01 janvier 2022, consulté le 12/03/2023
   * Oracle ,[Gestion des services sendmail](https://docs.oracle.com/cd/E56338_01/html/E53879/mailrefer-46.html), juillet 2014,consulté le 14/03/2023
   * Ciksiti, [Postfix vs. Sendmail](https://ciksiti.com/fr/chapters/3976-postfix-vs-sendmail--linux-hint), 31 juillet 2021,consulté le 14/03/2023
   * Elvis Plesky, [Sendmail avantages/désavantages (2)](https://www.plesk.com/blog/various/postfix-vs-sendmail-vs-exim/), 21 juin 2021, consulté le 14/03/2023
   * Proofpoint, [Benefits of Sendmail](https://www.proofpoint.com/us/threat-reference/sendmail), 21 mars 2022, consulté le 14/03/2023
4. * Wikipedia, [Exim](https://fr.wikipedia.org/wiki/Exim), 9 avril 2022, consulté le 12/03/2023
   * Exim org, [Exim](https://www.exim.org/index.html), consulté le 14/03/2023
   * Lucia Sims, [Exim vs Postfix](https://www.liquidweb.com/kb/exim-vs-postfix/), 27 septembre 2021, consulté le 14/03/2023
   * Elvis Plesky, [Exim avantages/désavantages (2)](https://www.plesk.com/blog/various/postfix-vs-sendmail-vs-exim/), 25 juin 2021, consulté le 14/03/2023
5. * Wikipedia, [Haraka](https://fr.wikipedia.org/wiki/Haraka),24 juillet 2018, consulté le 14/03/2023
6. * Microsoft, [Microsoft Exchange Server](https://www.microsoft.com/fr-be/microsoft-365/exchange/email)consulté le 14/03/2023
   * Wikipedia, [Microsoft Exchange Server wiki](https://fr.wikipedia.org/wiki/Microsoft_Exchange_Server), 20 novembre 2022, consulté le 14/03/2023
   * Expert exchange ,[Top 4 Advantages and Disadvantages of Microsoft Exchange Server](https://exchange-server-guide.blogspot.com/2016/05/advantages-and-disadvantages-of-exchange-server.html), 15 mai 2016, consulté le 14/03/2023
7. * Wikipedia, [Dovecot](https://fr.wikipedia.org/wiki/Dovecot), 26 janvier 2021, consulté le 14/03/2023
   * Dovecot, [Dovecot doc](https://doc.dovecot.org/admin_manual/submission_server/), consulté le 14/03/2023
   * Live agent, [Dovecot avantages/désavantages](https://www.liveagent.fr/integrations/dovecot/), consulté le 14/03/2023
   * stackshare, [Dovecot Alternatives & Comparisons](https://stackshare.io/dovecot), consulté le 14/03/2023
8. * Chatgtp a été utile pour les services peu documentés tel que Haraka. Aussi utile pour les informations liés au développement durable de chaques services.
