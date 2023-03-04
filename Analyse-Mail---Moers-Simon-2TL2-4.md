Pour l'analyse d'un service, le travail consiste à partir du cahier des charges, à relever toutes les fonctionnalités et demandes liées à ce service, et à y proposer une réponse. La démarche d'analyse doit respecter la structure ci-dessous :

    Identification dans le cahier des charges des fonctionnalités et demandes liée au service
    Identification des besoins techniques découlant de l'étape précédente
    Identification des choix architecturaux à poser :
        Discussion des alternatives possibles
            Pour le web : Positionnement et communication serveurs web / DB, utilisation éventuelle de proxy, ...
            Pour le mail : Gestion des identités utilisateurs, stockage des boites mails, ...
        Justification du choix posé
        Traduction du choix d'architecture en schéma réseau
    Choix des solutions logicielles
        Détermination des critères de choix en regard de la demande du client
        Identification des solutions possibles
        Classification des solutions identifiées en regard des critères, sur base d'éléments factuels référencés
        Présentation du choix et justification de la solution sélectionnée
    Synthèse de la solution finale et de son architecture : Description de l'ensemble et identification des éléments importants de la configuration.

Les sources seront bien entendu reprises dans une bibliographie adéquatement présentée et référencées dans le texte aux endroits où elles sont exploitées.

Les aspects Green IT et développement durable ont été mentionnés par le client dans le cahier des charges. C'est un questionnement qu'il est important d'intégrer à vos futures pratiques professionnelles (que ce soit pour des raisons écologiques, éthiques, ou plus prosaïquement économique). Nous vous proposons donc dans le cadre de ces analyses d'intégrer ces critères dans votre argumentation. Vous pouvez ainsi réfléchir en terme de modèle de développement (open source ou propriétaire), en terme de sobriété numérique (choisir la solution nécessaire sans superflu), ou encore en terme de source d'énergie (ex : comment est géré l'alimentation / le refroidissement des datacenters utilisés). 

# Besoins techniques
L'entreprise désire avoir un serveur mail et disposer de trois types d'adresse mail. Chaque email aura un but précis et sera si besoin redirigé vers le bon service. Ces adresses mail sont :
* [contact@wodytoys.be](mailto:contact@wodytoys.be), redirigé vers le secrétariat.
* [b2b@wodytoys.be](mailto:b2b@wodytoys.be), redirigé vers les commerciaux.
* [nom.prenom@wodytoys.be](mailto:nom.prenom@wodytoys.be), une adresse par employé, accessible depuis n'importe où.
# Identification et comparaison des solutions possibles
    1.  Postfix : transfert de mail via SMTP, un des plus utilisé et est le serveur de messagerie par défaut sur plusiseurs systèmes Unix.
    2.  Sendmail : Lent, maintenance assez complexe en comparaison à Postfix.
    3.  Dovecot : Serveur Imap et POP3 conçu pour les système Unix avec pour but premier la sécuité. Simple à utiliser et à configurer
# Comparatif
tmp
# Choix, descriptif précis et justification de la solution
* choix
# Eléments de configuration
### Sources