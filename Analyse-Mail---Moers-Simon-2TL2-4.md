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
2. Sendmail: 
3. Exim:
4. Dovecot:
5. Haraka:

# Comparatif
tmp
# Choix, descriptif précis et justification de la solution
* choix
# Eléments de configuration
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
