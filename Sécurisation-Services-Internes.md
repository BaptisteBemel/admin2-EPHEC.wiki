# Identification des risques
Les risques principaux pour un réseau interne sont:
* Attaques par déni de services: Un nombre important de requêtes arrivent simultanément pour surcharger les services
* Phishing: En récupérant les identifiants d'un membre de l'entreprise via un faux site ou formulaire où l'employé aurait insérer ces identifiants, un attaquant peut avoir accès à un compte d'un employé et si celui-ci n'a pas une politique de mot de passe sécurisée, alors ces identifiants pourraient être les mêmes pour différents comptes.
* DNS Cache Poisoning: L'attaquant change les informations du SOA pour rediriger les noms de domaines vers une autre adresse IP et donc être un homme au milieu du réseau.
* Pour le serveur de fichier, en cas de mauvaise configuration, une personne pourrait avoir accès à des fichiers auxquels elle ne devrait pas avoir accès.
# Contre-mesures contrant les risques identifiés
* Mise en place de DNSSEC
* Sensibilisation à la sécurité auprès les employés
* Protection des documents du serveur de fichiers vérifiant les groupes des utilisateurs 
# Choix des contre-mesures et justification
* Mise en place de DNSSEC
La configuration est similaire à celle fait pour le SOA externe:[Ici](https://github.com/BaptisteBemel/admin2-EPHEC/wiki/S%C3%A9curisation-DNS)
* Protection des documents du serveur de fichiers vérifiant les groupes des utilisateurs

Pour chaque groupe, comme par exemple:

````
[direction]
    path = /direction
    guest ok = no
    force group = direction
    create mask = 0664
    force create mask = 0644
    directory mask = 0777
    force directory mode = 0777
    writeable = yes
````

"guest ok = no" Interdit l'accès sans être connecté à un compte

"force group = direction" Oblige de faire partie du groupe "direction"

