# Fichiers de configuration

## Arborescence 
/EPHEC-Admin-2    
&nbsp;├──/mail        
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├──/dovecot    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└──dovecot.conf <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├──/postfix   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└──main.cf <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└──master.cf <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├──/users    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└──newuser.sh <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└──user.txt <br>
&nbsp;├──Dockerfile   

## Configuration postfix (MTA)
Postfix est un logiciel libre de serveur de messagerie électronique, utilisé pour développer un service mail dans les entreprises ou les projets. Contrairement à son prédécesseur historique, sendmail, Postfix est conçu comme une alternative plus rapide, plus facile à administrer et plus sécurisée pour la livraison des courriers électroniques. En d'autres termes, Postfix est une solution de messagerie électronique fiable et performante pour les organisations de toutes tailles.

* `main.cf`

* `master.cf`

## Configuration dovecot (MDA)
Dovecot est un logiciel libre de serveur de messagerie électronique pour les clients de messagerie. Il gère le stockage des courriers électroniques et fournit des fonctionnalités telles que la recherche de texte intégral, la gestion des filtres et des dossiers. Dovecot est souvent utilisé avec Postfix pour fournir une solution de messagerie complète. En somme, Dovecot est un outil fiable et performant pour la gestion de la messagerie électronique.

* `dovecot.conf`

## Configuration des utilisateurs mails
Postfix est un logiciel libre de serveur de messagerie électronique, utilisé pour développer un service mail dans les entreprises ou les projets. Contrairement à son prédécesseur historique, sendmail, Postfix est conçu comme une alternative plus rapide, plus facile à administrer et plus sécurisée pour la livraison des courriers électroniques. En d'autres termes, Postfix est une solution de messagerie électronique fiable et performante pour les organisations de toutes tailles.

* `newuser.sh`

* `user.txt`

## Dockerfile
Fichier de configuration pour définir le conteneur

* `Dockerfile`

