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

* `main.cf` : Ce fichier de configuration se trouve dans `/etc/postfix/main.cf`. Le fichier main.cf est le fichier de configuration principal pour le serveur de messagerie électronique Postfix. Il contient des paramètres tels que le nom d'hôte, le domaine, les interfaces réseau, les restrictions de relais, les journaux, les niveaux de débogage et plus encore. Ce fichier permet de personnaliser le comportement de Postfix pour répondre aux besoins spécifiques de l'installation et de l'administration du serveur de messagerie.

```
myhostname = mail.woodytoys.lab
mydomain = woodytoys.lab
myorigin = $mydomain
mydestination = mail.woodytoys.lab, localhost, localhost.$mydomain, $mydomain
inet_interfaces = all

home_mailbox = Maildir/
smtpd_banner = $myhostname ESMTP $mail_name

mynetworks = 192.168.0.0/16 [::1]/128
smtpd_relay_restrictions = permit_mynetworks, reject
maillog_file=/var/log/postfix.log
debug_peer_list = woodytoys.lab
debug_peer_level = 5
```

* `master.cf` :  Ce fichier de configuration se trouve dans `/etc/postfix/master.cf`. Le fichier master.cf est le fichier de configuration des processus de service Postfix. Il décrit les processus utilisés pour la livraison de courriers électroniques, avec des paramètres tels que la sécurité de transport, les restrictions de destinataires et l'authentification SASL via Dovecot.

```
submission inet n       -       -       -       -       smtpd
  -o syslog_name=postfix/submission
  -o smtpd_tls_wrappermode=no
  -o smtpd_tls_security_level=encrypt
  -o smtpd_sasl_auth_enable=yes
  -o smtpd_recipient_restrictions=permit_mynetworks,permit_sasl_authenticated,reject
  -o milter_macro_daemon_name=ORIGINATING
  -o smtpd_sasl_type=dovecot
  -o smtpd_sasl_path=private/auth

```

## Configuration dovecot (MDA)
Dovecot est un logiciel libre de serveur de messagerie électronique pour les clients de messagerie. Il gère le stockage des courriers électroniques et fournit des fonctionnalités telles que la recherche de texte intégral, la gestion des filtres et des dossiers. Dovecot est souvent utilisé avec Postfix pour fournir une solution de messagerie complète. En somme, Dovecot est un outil fiable et performant pour la gestion de la messagerie électronique.

* `dovecot.conf` : Ce fichier de configuration se trouve dans `/etc/dovecot/dovecot.conf`.
Le fichier dovecot.conf est le fichier de configuration du serveur de messagerie Dovecot. Il est utilisé pour définir les protocoles de messagerie pris en charge, les paramètres de sécurité et d'authentification, ainsi que la localisation des boîtes aux lettres et des logs. Les sections "passdb" et "userdb" définissent les sources de données pour l'authentification des utilisateurs et des mots de passe. En somme, ce fichier permet de personnaliser le comportement de Dovecot.

```
protocols = imap pop3

ssl = no
disable_plaintext_auth = no
mail_privileged_group = vmail
mail_location = maildir:/home/%u/Maildir

auth_verbose = yes
auth_mechanisms = plain 
auth_username_format = %u 
auth_socket_path = /var/run/dovecot/auth-client

first_valid_uid = 1000
first_valid_gid = 1000

log_path = /var/log/dovecot.log
info_log_path = /var/log/dovecot-info.log 

pop3_uidl_format = %g


passdb {
  driver = shadow
}

userdb {
  driver = passwd
}

```

## Configuration des utilisateurs mails
Postfix est un logiciel libre de serveur de messagerie électronique, utilisé pour développer un service mail dans les entreprises ou les projets. Contrairement à son prédécesseur historique, sendmail, Postfix est conçu comme une alternative plus rapide, plus facile à administrer et plus sécurisée pour la livraison des courriers électroniques. En d'autres termes, Postfix est une solution de messagerie électronique fiable et performante pour les organisations de toutes tailles.

* `newuser.sh` : Ce script se trouve dans `/usr/local/bin/`.
Il permet de créer des utilisateurs pour le service mail avec Dovecot et Postfix. Celui-ci lit un fichier texte contenant une liste d'utilisateurs et de mots de passe, puis boucle sur chaque ligne pour créer un utilisateur avec un mot de passe crypté. Si l'utilisateur existe déjà, il affiche un message en conséquence. Si l'utilisateur est créé avec succès, il affiche un message de confirmation, sinon il affiche un message d'erreur.

```
#!/bin/bash

# spécification chemin vers le fichier avec les utilisateurs.
USERFILE="/user.txt"

# on boucle sur le fichier et stock les valeurs des utilisateurs et mdp
while read line; do
    # récuperation du mdp et utilisateurs séparés par ":"
    username=$(echo "$line" | cut -d',' -f1)
    password=$(echo "$line" | cut -d',' -f2)

    # Si l'utilisateur existe déjà
    if id -u "$username" >/dev/null 2>&1; then
        echo "L'utilisateur $username existe déja"
    else
        # Ajouter l'utilisateur avec un mdp crypté
        encrypted_password=$(openssl passwd -1 "$password")
        useradd -g vmail -m "$username" -p "$encrypted_password"
        if [ $? -eq 0 ]; then
            echo "L'utilisateur $username a été créer avec succès"
        else
            echo "Erreur: impossible de créer l'utilisateur $username."
            continue
        fi
    fi
done < "$USERFILE"
```

* `user.txt` : Ce script se trouve dans `/usr/local/bin/`. Ce fichier permet au script de créer les différents utilisateurs s'y représentant.

```
simon,simon
sebastien,sebastien
julien,julien


```

## Dockerfile
Fichier de configuration pour définir le conteneur

* `Dockerfile`

```
FROM ubuntu:latest
# installation des dépendances postfix & dovecot
RUN apt update && \
    apt install -y --no-install-recommends \
        net-tools\
        dovecot-core \
        dovecot-imapd \
        dovecot-pop3d \
        postfix
    
# config fichiers postfix
COPY postfix/main.cf /etc/postfix/main.cf

# config fichiers dovecots
COPY dovecot/dovecot.conf /etc/dovecot/dovecot.conf

# nouveaux utilisateurs
COPY users/newuser.sh /usr/local/bin
COPY users/user.txt /

# ajout droits utilisateurs 
RUN chmod +x /usr/local/bin/newuser.sh

RUN mkdir -p /var/spool/postfix/private && chown postfix:postfix /var/spool/postfix/private
RUN chmod 710 /var/spool/postfix/private && \
    groupadd -g 5000 vmail && \
    useradd -u 5000 -g vmail -d /home/vmail -m vmail && \
    chown -R vmail:vmail /var/mail

# on lance le script 
RUN newuser.sh

# Ports "utilisés"
EXPOSE 25 110 143 995 587

# Lancement de postfix et dovecot
CMD /usr/sbin/postfix start && /usr/sbin/dovecot -F

```

