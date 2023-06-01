## Démarrage
* Démarrage de l'ensemble des conteneurs : Il suffit de lancer la commande `docker-compose -f "docker-compose.yml" up -d --build` en s'assurant de se placer dans le répertoire où se trouve le fichier `docker-compose.yml`
* Démarrage du conteneur mail indépendamment : Dans le répertoire mail, construire l'image grâce à la commande `docker build -t nom_image .` Ensuite, démarrer le conteneur en utilisant la commande suivante : `docker run -d -p 25:25 -p 143:143 -p 587:587 --name nom_conteneur nom_image`

## Etapes de configuration

* Pour la configuration Postfix,il faut d'abord modifier le fichier `main.cf`. 

Ce fichier permet de personnaliser le comportement de Postfix pour répondre aux besoins spécifiques de l'installation et de l'administration du serveur de messagerie.

On retrouve dans ce fichier la définition de myhostname et mydomain sous la forme `mail.domaine-name.zone` et `domain.name`. 

`my destination` indique les domaines pour lesquels cette machine délivrera le courrier localement, au lieu de le transmettre à une autre machine. Ici nous lisons sur toutes les interfaces. 

Il faut ensuite définir le réseau et le chemin des fichiers logs. 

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
* Ensuite, la configuration de `master.cf` qui traite les connexions de courrier électronique soumises par les clients à travers le port SMTP.

Celle-ci va varier en fonction de l'utilisation ou non d'un anti-spam et de certificats ssl.
Ceci est la configuration par défaut a ne pas modifier sauf en cas d'ajout de paramètre pour ssl/spamassassin.

On active l'authentification SASL et restreint les destinataires à ceux du réseau interne ou authentifiés.

Par après, il faut définir le niveau de sécurité SSL/TLS pour les connexions SMTP soumises. 

Il faut également mentionner l'utilisation de Dovecot pour l'authentification SASL.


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


* La prochaine étape est la configuration de `dovecot.conf` ou l'on regroupe les configurations dovecot.
Ce fichier contient les paramètres de configuration pour la manière dont Dovecot doit traiter les connexions IMAP et POP3.

la ligne `protocols` comme son nom l'indique permet de définir les protocoles utilisés et donc dans notre cas imap et pop3.

En fonction de la configuration mail ( avec ssl ou non ), il va falloir changer `ssl = no` par rapport à votre configuration.

Nous définissons après l'utilisateur mail privilégié et le répertoire des mails. Dans notre cas `vmail` et `maildir:/home/%u/Maildir`.

Les prochaines lignes ne doivent pas être modifiée sauf `log_path` qui servira à définir le chemin de répertoire des logs de dovecot.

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

* Ensuite pour permettre la création automatiques des users a partir du fichier texte, la configuration `newuser.sh` est indispensable car nos utilisateurs mails sont pour l'instant générer avec les comptes crées.

Il faut changer la lignes `USERFILE="/user.txt"` par rapport au nom du fichier texte utilisé pour stocker les utilisateurs mails.
 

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

* Le fichier de stockage d'utilisateurs mails est `user.txt`. L'utilisateur et le mot de passes doivent être séparés par une virgules afin que le script crée correctement les utilisateurs mails.

```
simon,simon
sebastien,sebastien
julien,julien
```

* La dernière étapes est d'utiliser/tester l'envoie et la réception de mail. C'est pourquoi il faut utiliser `mutt`. Pour chaques utilisateurs il faut modifier la configuration `.muttrc_user`.

La ligne `set from` définit la boite de l'utilisateur `user@domain_name`.

Les paramètres ssl dépendant de l'absence ou pas de certificats ssl.

La ligne "set smtp_url" définit l'URL du serveur SMTP utilisé pour envoyer des e-mails sortants. Dans notre cas, le serveur SMTP est "mail.woodytoys.lab" sur le port 25.

Les lignes suivantes définissent les paramètres IMAP pour Mutt. "set spoolfile" définit l'emplacement où Mutt stocke les e-mails localement. Dans notre cas, les e-mails sont stockés dans un compte IMAP appartenant à `[simon@mail.woodytoys.lab](mailto:simon@mail.woodytoys.lab)`. 

`set imap_user` et `set imap_pass` définissent le nom d'utilisateur et le mot de passe pour se connecter au compte IMAP. 

La ligne `set folder` définit le dossier IMAP à utiliser pour stocker les e-mails localement.

Enfin, la ligne `set editor` définit l'éditeur de texte par défaut utilisé par Mutt pour composer des e-mails. Ici, l'éditeur est nano.

```
set from="simon@woodytoys.lab"
set ssl_starttls=no
set ssl_force_tls=no
set smtp_url = "smtp://mail.woodytoys.lab:25"

# Imap settings
set spoolfile="imap://simon@mail.woodytoys.lab/"
set imap_user = "simon@woodytoys.lab"
set imap_pass = "simon"
set folder = "imap://simon@mail.woodytoys.lab/"

set editor = "nano"
```

## Ajout de clients mails
Pour ajouter ou modifier la liste des utilisateurs de messagerie et leurs mots de passe, il vous suffit de modifier le fichier `user.txt` en y ajoutant les différents utilisateurs souhaités. 
Ceux-ci sont séparés par une virgule afin que le script puisse les récupérer correctement. Le mot de passe doit être saisi en clair et sera crypté automatiquement lors de la création de l'utilisateur. Assurez-vous que le fichier user.txt est accessible uniquement par les personnes autorisées, car il contient des informations sensibles.


## Envoi et réception des mails
* Lancer les conteneurs `mail` `dns` `pc`et `pc2`au minimum.
* Ouvrir `pc`ou `pc2` et se connecter à la session utilisateur de l'expediteur avec lequel vous voulez envoyer un mail.
* Pour afficher la boite mail de l'utilisateur conecerné, taper `mutt`
* Pour envoyer un mail à un autre utilisateur du réseau, taper `mutt -s "Subject of the Email" destinataire@woodytoys.lab`
* Ensuite appuyer sur `y` pour envoyer le message,`t` pour modifier le destinataire, `a` pour joindre des fichiers, `s` pour modifier le sujet ou encore `q` pour quitter mutt

# Partie publique
La configuration du service de messagerie en public diffère de la configuration interne, mais elle nécessite également des mesures de sécurité supplémentaires et des modifications de fichiers de configuration pour assurer son bon fonctionnement.

* Sécurité : Il va falloir mettre en place des mesures de sécurité robustes pour protéger les données sensibles et prévenir les attaques.Ca inclu l'utilisation de Tls, SPF et autre...

* Fichiers de configuration : Différents fichiers de configuration doivent être modifiés pour configurer le service mail public. De plus certains fichiers et dossier pour la configuration  de la sécurité vont être ajoutés.

* Ports: Il va en effet falloir ouvrir des ports sur le VPS afin d'assurer l'envoi des mails sortant et la réception des mails entrants.

## Changement au niveau de la configuration 
* Appliquer des changements au Dockerfile: Nous allons ajouter plusieurs lignes pour gérer nottamment la sécurité:
```
FROM ubuntu:latest
# installation des dépendances postfix & dovecot
RUN apt update && \
    DEBIAN_FRONTEND=noninteractive\
    apt install -y --no-install-recommends \
        postfix\
        dovecot-core \
        dovecot-imapd \
        dovecot-pop3d \
        openssl\
        ca-certificates\
        net-tools\
        spamassassin\
        opendkim\
        opendkim-tools\
        postfix-policyd-spf-python\
        opendmarc\
        spamc


VOLUME ["/ssl_private", "/ssl_certs"]

# dkim
RUN gpasswd -a postfix opendkim
RUN mkdir -p /etc/opendkim/
RUN mv /etc/opendkim.conf /etc/opendkim/
RUN ln -s /etc/opendkim/opendkim.conf /etc/opendkim.conf

#RUN openssl genrsa -out /etc/opendkim/opendkim.key 1024
#RUN openssl rsa -in /etc/opendkim/opendkim.key -pubout -out /etc/opendkim/opendkim.pub.key
COPY /opendkim/opendkim.key /etc/opendkim/opendkim.key
COPY /opendkim/opendkim.pub.key /etc/opendkim/opendkim.pub.key
RUN chmod "u=rw,o=,g=" /etc/opendkim/opendkim.key
RUN chown opendkim:opendkim /etc/opendkim/opendkim.key

COPY /opendkim/opendkim.conf /etc/opendkim/opendkim.conf

COPY /opendkim/SigningTable /etc/opendkim/SigningTable
COPY /opendkim/TrustedHosts /etc/opendkim/TrustedHosts
COPY /opendkim/KeyTable /etc/opendkim/KeyTable

#dmarc
COPY /opendmarc/opendmarc.conf /etc/opendmarc.conf

# spf
COPY /spf/policyd-spf.conf /etc/postfix-policyd-spf-python/policyd-spf.conf

# ssl script
COPY ssl/init_ssl.sh /usr/local/bin/
RUN chmod +x /usr/local/bin/init_ssl.sh

# spamassassin
COPY spamassassin/local.cf /etc/spamassassin/local.cf
COPY spamassassin/spamassassin /etc/default/spamassassin
RUN adduser spamd --disabled-login
```
Dans le Dockerfile de la partie publique du mail, nous ajoutons les packages `openssl et ca-certificates` afin de générer des certificats TLS. `opendkim et opendkim-tools` vont quant à eu servir à l'ajout de signature sur le courrier sortant. Dernièrement nous avons `opendmarc` et `postfix-policyd-spf-python` à installer.

Les lignes `RUN openssl genrsa -out /etc/opendkim/opendkim.key 1024 et RUN openssl rsa -in /etc/opendkim/opendkim.key -pubout -out /etc/opendkim/opendkim.pub.key` doivent être uncomment la première fois que vous lancer le Dockerfile, lorsque vous l'avez lancé copiez les ces clés dans le dossier ssl.

La copie des différents fichiers de configuration de sécurité font aussi partie des ajouts pour la partie publique.

* Appliquer des changements au fichier main.cf:
```
mydestination = $myhostname localhost.$mydomain localhost $mydomain
inet_interfaces = all

home_mailbox = Maildir/
smtpd_banner = $myhostname ESMTP $mail_name

mynetworks = 0.0.0.0/0
smtpd_relay_restrictions = permit_mynetworks, reject

smtpd_tls_cert_file=/etc/ssl/certs/server.crt
smtpd_tls_key_file=/etc/ssl/private/server.key
smtpd_use_tls=yes
smtpd_tls_session_cache_database = btree:${data_directory}/smtpd_scache
smtp_tls_session_cache_database = btree:${data_directory}/smtp_scache
smtpd_tls_cert_file=/etc/ssl/certs/server.crt
smtpd_tls_key_file=/etc/ssl/private/server.key
smtpd_tls_auth_only = yes
smtp_tls_security_level = may
smtpd_tls_security_level = may

milter_default_action = accept
milter_protocol = 6
smtpd_milters = inet:localhost:12345
non_smtpd_milters = inet:localhost:12345

smtpd_recipient_restrictions =
        permit_mynetworks
        reject_unauth_destination
        reject_unknown_sender_domain
        reject_unknown_recipient_domain
        check_policy_service unix:private/policy-spf
```

Le bout de code ou sont défini tout les paramètres de configuration avec smtp et smtpd servent à définir le chemin des certificats ssl `smtpd_tls_cert_file=/etc/ssl/certs/server.crt et smtpd_tls_key_file=/etc/ssl/private/server.key`, on définit aussi l'utilisation de tls/ssl "obligatoire". Les autres paramètre de ce code ne sont pas à modifier.

Nous avons ensuite les lignes "milter":
`milter_default_action = accept` spécifie l'action par défaut pour le filtre Milter. Ici je l'ai définie sur "accept", ce qui signifie que le courrier électronique est accepté si aucune autre action n'est spécifiée par les filtres Milter.

`milter_protocol = 6` spécifie la version du protocole utilisée par le filtre Milter.

`smtpd_milters et non_smtpd_milters` spécifient les adresses des filtres utilisés respectivement pour les connexions SMTPD. Ici le filtre Milter est configuré pour écouter en local sur le port 12345.

la dernière partie est la configuration de spf. La ligne définit les restrictions lors du traitement des destinataires par le serveur de messagerie

* Ajout de configuration au niveau du fichier postfix `master.cf`:
```
submission inet n       -       -       -       -       smtpd
  -o content_filter=spamassassin
  -o syslog_name=postfix/submission
  -o smtpd_tls_wrappermode=no
  -o smtpd_tls_security_level=encrypt
  -o smtpd_sasl_auth_enable=yes
  -o smtpd_recipient_restrictions = permit_mynetworks,permit_sasl_authenticated,reject
  -o milter_macro_daemon_name=ORIGINATING
  -o smtpd_sasl_type=dovecot
  -o smtpd_sasl_path=private/auth

spamassassin unix -     n       n       -       -       pipe
user=spamd argv=/usr/bin/spamc -f -e
/usr/sbin/sendmail -oi -f ${sender} ${recipient}

policyd-spf  unix  -       n       n       -       0       spawn
    user=policyd-spf argv=/usr/bin/policyd-spf
```
Ces lignes de configuration définissent les paramètres pour SMTP dans Postfix. Il y'a les fonctionnalités comme le filtrage des courriels avec SpamAssassin, l'authentification SASL, les restrictions des destinataires et l'intégration avec Dovecot pour l'authentification des utilisateurs. Il est recommandé de ne pas modifier cette configuration.

* Ajout du fichier opendmarc.conf dans le dossier `opendmarc` 
`Socket  inet:8893@localhost`
Nous définissons ici seulement le socker utilisé par dmarc.

## Sécurisation pour la partie publique
* COnfiguration Spamassassin:
1. `local.cf`:
```
rewrite_header Subject ***** SPAM _SCORE_ *****
report_safe             0
required_score          5.0
use_bayes               1
use_bayes_rules         1
bayes_auto_learn        1
skip_rbl_checks         0
use_razor2              0
use_dcc                 0
use_pyzor               0

logfile /var/log/spamassassin/spamd.log
logformat raw
```
Il n'y a rien a changer mis à part si vous voulez modifier le seuil de score nécessaire pour qu'un courrier soit considéré comme spam: `required_score 5.0`.

2. spamassassin
```
ENABLED=1
SPAMD_HOME="/home/spamd/"
OPTIONS="--create-prefs --max-children 5 --username spamd --helper-home-dir ${SPAMD_HOME} -s ${SPAMD_HOME}spamd.log"
PIDFILE="${SPAMD_HOME}spamd.pid"
CRON=1spamc -t < /home/user/message.txt 
```
Ce fichier de configuration permet de définir les paramètres et chemins nécessaires pour lancer le service spamd avec les options souhaités.

* SPF
`policyd-spf.conf`: vérification pour le connexions entrantes
```
debug_level = 1
TestOnly = 1
skip_addresses = 127.0.0.0/8, ::1, ::ffff:127.0.0.0/104
HELO_reject = Fail
Mail_From_reject = Fail
PermError_Defer = False
TempError_Defer = False
PermError_reject = False
TempError_reject = False
HELO_softfail = SoftFail
Mail_From_softfail = SoftFail
```

`debug_level = 1` active le niveau de débogage pour les logs du service SPF. et `TestOnly = 1` active le mode de test, ce qui signifie que les actions SPF ne seront pas bloquantes.
`skip_addresses = 127.0.0.0/8, ::1, ::ffff:127.0.0.0/104` spécifie les adresses IP qui seront ignorées lors de la vérification SPF, notamment les adresses locales.

Le reste ne doit pas être modifié.

## Maintenance
### commandes utiles

* Afficher le status du service Postfix : `postfix status`


* Lancer le service Postfix : `postfix start`


* Arrêter le service Postfix : `postfix stop`


* Lancer le service dovecot : `service dovecot start`


* Arrêtez le service dovecot : `service dovecot stop`


* Mettez à jour Postfix et Dovecot : `apt-get update && apt-get upgrade Dovecot && apt-get upgrade postfix`

## Logs

* Dovecot and Postfix: Les logs de Dovecot et Postfix sont conservé dans le même fichier log `/var/log/maillog`. Pour afficher les logs depuis la ligne de commande vous pouvez utiliser la commande `cat /var/log/maillog` .


## Erreurs fréquentes

* `Relay access denied`: Se produit lorsqu'un utilisateur tente d'envoyer un email via le serveur Postfix à une adresse e-mail externe sans autorisation pour le faire.

Solution: Vérifiez le fichier de configuration principal de Postfix (/etc/postfix/main.cf) et assurez-vous que la directive "mydestination" contient tous les noms d'hôte et de domaine auxquels vous souhaitez accepter des e-mails.

* Une erreur fréquente est l'erreur `"Error: Failed to initialize SSL server context"` qui se produit lorsqu'une connexion SSL échoue.

Vérifiez que les fichiers de configuration de Dovecot (/etc/dovecot/dovecot.conf et /etc/dovecot/conf.d/*.conf) sont correctement configurés pour les paramètres SSL.