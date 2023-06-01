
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

* DKIM:
Le fichier `KeyTable`
```
# nom de domaine        nom de domaine  selector   fichier clef priv
l2-4.ephec-ti.be        l2-4.ephec-ti.be:dkim:/etc/opendkim/opendkim.key
```
on définit la clé secrète utilisée pour signer les mails sortants.

La configuration des fichiers `SigningTable` et `TrustedHosts ne doivent pas être modifier mis à part pour le changement de nom de domaine.

les fichiers `opendkim.key` et `opendkim.pub.key` sont les clés privé et publiques créer la première fois du lancement du Dockerfile. Il faut donc les copier une seule fois dans ces fichiers.

Configuration du fichier `opendkim.conf`:
```
# Log to syslog
Syslog                  yes
SyslogSuccess           yes
LogWhy                  yes
UMask                   002

Domain                  l2-4.ephec-ti.be
KeyFile                 /etc/opendkim/opendkim.key
Selector                dkim

Canonicalization        simple
Mode                    sv

X-Header                yes

OversignHeaders         From

Socket                  inet:12345@localhost

KeyTable refile:/etc/opendkim/KeyTable
SigningTable refile:/etc/opendkim/SigningTable

ExternalIgnoreList /etc/opendkim/TrustedHosts
InternalHosts /etc/opendkim/TrustedHosts
```
Si les étapes précédentes on bien été respectées, ne rien changer dans ce fichier.

* Ajout de la sécurité mail à la zone .signed:
```

@ IN TXT "v=spf1 mx ~all"

mail._domainkey  IN    TXT     ( "v=DKIM1; h=sha256; k=rsa; "
          "p=MIICIjANBgkqhkiG9w0BAQEFAAOCAg8AMIICCgKCAgEAlzQ0lw4POzyCvi8NynVXurgMCzTNb1TBXjxo2xKIwum1QkmGChLVkTzSKkz9fo7kmKK7FLQlxlZK22R5P9XXno0tWm5+gyvmmI7WV1GFQfQCsrTkWFHOSU2ubR7YZVUqIeSJ7/yfWT7nMSS8YMkhbKMmoSeB8zxdvcNv07hVVk2oJFkT2o1AQAZDWUnAgDHY26osWvVbCuxSSe"
          "gH3v1Seudm54dC0t38wiQ3e5KHPO0ud9PFn/Jc8JoQzSCKPNT++9madYH4Pa/RaVH2d1+z4uxmoE+CI8R9b6wA0jTPXR5s9EFE0v7801UUkUQe5NJhnJSWXTIGiJpVoiP7ldG6mj8gTJ9Ulys6T3g5oVxm45izleXEZjH6bLzlANu7FIJhTXPcgdfDPLEC13sLjLWbd4wZ2kUWGXe7KV9Zk6zozaurEbcBnJzd5cgnKaqk9yZCgGb3ffN5"
          "QLw+4iYwM0Q6EkX/oGUsRGVByzTj3JgRRbS2caNIaHVic5/RuGUlfmC5t4T3GJxUzRZaAYC1e7pVxidW1Sm2v52g0baicdhHWSsXE+44IIPKZ3eP73ABHBcd7alKI0YyhNSyjhrOOXYqrh1vTgxwiA5V7dRE0nV5Pj6gAEojRKR1nz7lg2tQid+fqvkFEG1m4fDRbeoF/3YImFhu+Xz48iefCsPCxk9whicCAwEAAQ==" )

_dmarc IN TXT "v=DMARC1; p=quarantine; sp=quarantine; rua=mailto:tmpmail@l2-4.ephec-ti.be.; ruf=mailto:tmpmail@l2-4.ephec-ti.be.; fo=1"
```
Ces ressources record permettent de mettre en place spf, dkim et dmarc.
La ligne à modifiée est `mail._domainkey  IN    TXT     ( "v=DKIM1; h=sha256; k=rsa; "votre clé publique")`. Allez simplement chercher cette clé dans le fichier `opendkim.key`


