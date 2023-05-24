# configuration générale
Nous avons choisi de regrouper le SOA interne avec le résolveur interne. Ce faisant, le DNS contiendra les fichiers de zone. Il n'aura plus besoin de transférer les requêtes car il sera apte à répondre. 
La configuration du résolveur se trouve dans le fichier named.conf. On y retrouve les lignes de code permettant de préciser qui peut le joindre ou la définition des zones.
Etant un service interne, ce dernier ne pourra être accéder depuis l'extérieur. Il faut alors préciser qui peut le joindre.

![recursion dns](https://user-images.githubusercontent.com/71373002/230860107-ded57651-adb6-4791-8a5f-b311f5bc79cf.png)

En précisant dans la partie "allow-recursion" les adresses souhaités, uniquement ces dernières pourront communiquer avec le résolveur.

La déclaration des zones se fait comme ceci.

![declaration zone](https://user-images.githubusercontent.com/71373002/230871331-5c2fef39-151b-47b6-bf17-5781eab1973b.png)


De cette manière, le résolveur connaitra les zones renseignés et saura trouver leur fichier de zone pour faire aboutir les requêtes. Le type de zone est aussi spécifié. "master" désigne le serveur de noms faisant autorité pour cette zone. "hint" pour que les requêtes récursives puissent accéder aux serveurs racine.

Voila comment est configurer un fichier de zone.


![filezoen](https://user-images.githubusercontent.com/71373002/230871383-11a2ff9e-ab16-48ec-a3e6-6c136cf736bd.png)

Chaque service interne se voit renseigner une adresse ip, permettant au résolveur de pouvoir communiquer cette adresse quand on la lui demande.
 Ce fichier de zone fonctionne dans le sens nom vers adresse. En demandant l'adresse de mail, le résolveur nous répondra 192.168.20.2

Il existe le même principe pour l'autre sens. Donner une adresse au résolveur pour qu'il nous réponde par le nom qui occupe cette dernière. Pour ce faire il nous faut un autre fichier de zone appelé fichier de zone reverse. Voila comment il se configure.

![reverse zone](https://user-images.githubusercontent.com/71373002/230868212-56104517-8adf-4e25-8309-f47bb9ecbcae.png)

Cette fois-ci, on renseigne pour chaque adresse le nom du service qui l'occupe.

Comme nous travaillons avec le système des conteneurs Docker, nous avons réaliser un Dockerfile qui reprend toutes les configurations expliquées plus haut. 

![dfile](https://user-images.githubusercontent.com/71373002/230871875-0bc1cf8f-c203-45be-8d6a-e8c06c80ca3e.png)

La ligne FROM spécifie quelle image utilisée. Dans notre cas, souhaitant faire un résolveur nous utilisons Bind9.

Les lignes RUN servent à installer toutes les mises à jour nécessaires au bon fonctionnement du DNS.
L'avant dernière ligne RUN sert à spécifier l'user et le mot de passe de connexion pour créer un lien avec la base de données.
La dernière ligne RUN définit les permissions sur le répertoire dans lequel on travaille.

Les lignes COPY indiquent quelles fichiers doivent être joints avec le Dockerfile. Ici tous les fichiers de configuration ont été copiés.

La ligne WORKDIR permet de spécifier dans quelle localisation (répertoire) nous souhaitons travailler.

Les lignes EXPOSE indiquent sur quels ports de l'hôte doit se connecter le conteneur et avec quels protocoles. Nous avons décidé d'utiliser le port 53 avec les protocoles UDP et TCP. 

La ligne CMD renseigne les commandes à utiliser lors de la création du conteneur. Si rien n'est renseigner, le conteneur s'arrêtera aussitôt lancé car aucun travail n'a été donné.

# Update le code
Si l'on souhaite rajouter des machines dans un réseau, il faut lui définir une adresse ip et un nom. Il faut ensuite ajouter ses informations dans es fichiers de zone pour pouvoir les joindre. 
Pour ce faire, ajouter cette ligne avec les autres adresses.
"'nom de la machine'            IN      A       'adresse de la machine'"

Pour compléter l'opération il faut faire la même chose pour la zone inverse. Cette fois-ci, aller dans le fichier de zone inverse et entrer cette ligne.
"'dernier octet de l'adresse'       IN      PTR     'nom complet (machine + nom de la zone) associé à l'adresse'".

Si l'on souhaite ajouter ou supprimer des machines pouvant communiquer avec le résolveur, il faut aller changer l'option "allow-recursion" dans le fichier named.conf .

Ajouter les adresses pouvant communiquer avec le DNS dans cette partie.
Si vous ne souhaitez pas qu'une partie du réseau y ait accès, ne la renseigner pas dedans.

Pour éviter tout risques, utiliser "recursion no;". Ce qui empêchera toutes communication avec le résolveur puis définir une "view". Vous pourrez ainsi définir des configurations pour une certaine partie du réseau sans qu'elles n'affectent l'ensemble de vos configurations. Par exemple, isoler la partie publique et interne d'un réseau.  

Voici un exemple de configuration.

![view](https://user-images.githubusercontent.com/71373002/230916374-4d154f34-54fd-482c-8528-8664a639c908.png)

Pour toutes modifications apportés dans le Dockerifle, il sera important d'arrêter le container seul si lancé de cette manière ou tout le Docker-compose, modifier et sauver puis relancer et tester si les changement ont été pris en compte.
1) docker-compose down ou docker stop 'nom du conteneur' 2) modifier et sauver 3) docker compose up -d ou docker run -d 'nom du conteneur'


# Troubleshooting
Si vos requêtes n'aboutissent pas, vérifier la connectivité entre vos machines pour vérifier l'adressage. Il se peut qu'une machine n'ait pas reçu d'adresse et ne peut donc pas communiquer.

Si votre machine peut communiquer, le problème vient peut être des fichiers de zones. Vous pouvez vérifier si la machine que vous cherchez à joindre est bien renseigné dedans. 

Il est aussi possible que vous avez mal renseigné les zones dans le fichier named.conf du résolveur. Si c'est bien le cas, ce dernier ne pourra mener à bien votre requête étant donné qu'il n'aura pas accès au fichier de zone correspondant.

L'outil wireshark vous permet d'analyser les étapes d'une requête et d'identifier si le soucis vient d'une adresse ou fichier de zone introuvable.

Pour tester le bon fonctionnement du résolveur, vous pouvez utiliser dig et dig-x. 
"dig 'nom de l'adresse'" vous permet de connaitre l'adresse ip relatif au nom.
"dig -x 'adresse ip'" vous permet de connaitre le nom derrière l'adresse.
Ces des outils vous permettent de savoir si le résolveur est apte à faire son travail.

La commande "netstat -nlptu" vous permet de vérifier les statistiques de protocole et des connexions réseau TCP/IP actives sur la machine.

Pour vérifier du bon fonctionnement du DNS depuis l'intérieur du conteneur, veuillez utiliser "docker exec -it dns bash -l"

# Exemple utilisation wireshark

Nous pouvons observer sur cette capture d'écran que le résolveur n'a pas réussi à trouver dans le fichier de zone, l'adresse que l'on lui a demandée.

![Wireshark2](https://user-images.githubusercontent.com/71373002/231162638-dc9434e6-696e-482f-86cc-efc15e25aad5.png)

En répétant les étapes de troubleshooting reprises plus haut, j'ai pu identifier que la zone était mal renseigné dans le fichier named.conf de mon résolveur et que le service web était également mal renseigné dans mon fichier de zone.
Une fois le service stoppé et les corrections apportées aux différents fichiers, j'ai relancé mon service et tout à fonctionné correctement.
La preuve avec cette deuxième capture.


![Wireshark3](https://user-images.githubusercontent.com/71373002/231163141-f4c64980-79db-4c88-9d94-96469bedfba4.png)


# Partie publique

## Changement de configuration

![query](https://github.com/thePFLy/EPHEC-Admin-2/assets/71373002/68d78f4b-4322-4c5b-b1d6-ca6d60863e5a)

Cette ligne autorise n'importe qui à joindre notre DNS. Etant publique, n'importe qui peut vouloir nous joindre. Si l'on souhaite empêcher certaines personnes de nous contacter, on peut configurer des listes regroupant les adresses interdites. Il est plus simple d'accepter tout le monde et de faire des whitelists plutôt que l'inverse.  

Il est important pour la sécurité du DNS de posséder ces deux lignes.


![query](https://github.com/thePFLy/EPHEC-Admin-2/assets/71373002/9369e683-338f-4150-be84-1e6b7ea6c0c9)

La première ligne consiste à empêcher quiconque de copier les informations de zone. Malgré que les informations DNS soient publiques, on peut ne pas vouloir partager ses fichiers de zone avec n'importe qui. Surtout qu'en connaissant nos informations aussi facilement, le risque d'attaque DoS grandit.

La deuxième ligne permet de désactiver la récursion. En activant cette option, on permet aux individus externes d'utiliser notre DNS pour leur requête. Notre résolveur décide alors que pour gagner du temps, il enregistre l'adresse de la requête et le sauvegarde dans sa cache pour ne pas devoir calculer de nouveau le chemin emprunté. Cette pratique est dangereuse car elle nous expose à des attaques par déni de service ou de cache poisoning. 

## Sécurité

Pour garantir l'authenticité de nos zones, il faut les faire signer. Nous allons utiliser DNSSEC pour parvenir à cela. 
DNSSEC permet de garantir au destinataire que la réponse est authentique.

D'abord, il faut activer DNSSEC. Ajouter ces deux lignes pour faire cela.

![aa](https://github.com/thePFLy/EPHEC-Admin-2/assets/71373002/175e661d-965c-4b59-98cc-5ca4164ed898)

Ensuite, il faut générer ses paires de clés. Au total, nous disposerons des deux clés nous permettant de signer nos zones et deux clés qui signent les autres clés. Une publique et une privé pour chaque paire. 

Pour les clé ZSK,

![aa](https://github.com/thePFLy/EPHEC-Admin-2/assets/71373002/9dc0054d-bd24-44b7-8f79-19dab97aee04)

Pour les clé KSK,

![aa](https://github.com/thePFLy/EPHEC-Admin-2/assets/71373002/872904b0-1146-45ef-bb3e-b8ce65d0115b)

Par après, il faudra ajouter les clés publiques qui contiennent l' enregistrement DNSKEY au fichier de zone. Créer un script qui se chargera de cette opération.

for key in `ls Kexample.com*.key`
do
echo "\$INCLUDE $key">> example.com.zone
done

Signez la zone cette commande.

"dnssec-signzone -A -3 $(head -c 1000 /dev/random | sha1sum | cut -b 1-16) -N INCREMENT -o example.com -t example.com.zone"

Un nouveau fichier verra le jour sous le nom de "example.com.zone.signed". Il faudra renseigner ce nouveau fichier dans le named.conf lors de la déclaration des zones.


![aa](https://github.com/thePFLy/EPHEC-Admin-2/assets/71373002/a7319c1f-32e8-4a0e-a46f-56654caf649f)

Vous pouvez valider le bon fonctionnement de votre DNS publique ainsi que votre sécurité DNSSEC grâce à ce site : "https://dnssec-analyzer.verisignlabs.com/"
