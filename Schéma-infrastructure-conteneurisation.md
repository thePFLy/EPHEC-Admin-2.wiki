
![cont](https://user-images.githubusercontent.com/71373002/225331521-182d5906-772c-4d28-b1bc-380708b948a9.png)



# Disposition :  
Nous nous sommes basés sur notre schéma d'infrastructure réseau et avons partagé les différents services en fonction de la zone qu'ils occupaient. 
Ainsi, les services regroupés dans la trusted zone partageront le même réseau et idem pour la DMZ.
Nous avons malgré cette logique, choisi d'isoler la Base de sonnées dans une DMZ à part.
# Connexion extérieur :  
L'utilisation d'un VPN est nécessaire pour accéder au cloud depuis l'extérieur pour assurer la sécurité. Sans ce tunnel crypté pour atteindre nos données, ces dernières seraient exposés et risqueraient d'êtres interceptées.
# DB et Volume :  
Le stockage des informations d'une base de données nécessite un certain espace de stockage, qui peut varier en fonction de la taille et de la complexité de la base de données. Le volume est utilisé pour stocker les fichiers de données et de journalisation. Ces fichiers sont utilisés pour stocker les informations de manière persistante et pour garantir la cohérence et l'intégrité des données en cas de panne du système ou d'erreur.
# Firewall :  
Il est important que chaque réseau possède son propre pare-feu. Dans un environnement cloud, il est possible d'avoir plusieurs réseaux qui interagissent les uns avec les autres. Chaque réseau peut avoir ses propres règles de sécurité et ses propres besoins en termes de pare-feu. Par exemple, le réseau qui héberge une base de données peut nécessiter des règles de sécurité plus strictes que le réseau qui héberge des applications web.
# Exposition des ports
L'exposition des ports des conteneurs est nécessaire pour permettre aux applications qui s'exécutent dans les conteneurs d'être accessibles depuis l'extérieur et de communiquer avec d'autres applications et services. Cependant, cela doit être fait de manière sécurisée en limitant l'accès aux ports exposés aux utilisateurs autorisés.