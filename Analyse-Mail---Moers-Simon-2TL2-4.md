# fonctionnalités 
L'entreprise souhaite avoir un serveur mail et disposer de trois types d'adresse mail. 
* L'entreprise fournit une adresse mail a chacun de ses employés. Les employés doivent pouvoir consulter et envoyer leur courrier à l'aide d'un client mail classique en déplacement et à domicile:
  * [nom.prenom@wodytoys.be](mailto:nom.prenom@wodytoys.be)
* L'entreprise possède aussi deux adresses mail génériques:
  * [contact@wodytoys.be](mailto:contact@wodytoys.be), redirigé vers le secrétariat.
  * [b2b@wodytoys.be](mailto:b2b@wodytoys.be), redirigé vers les commerciaux.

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