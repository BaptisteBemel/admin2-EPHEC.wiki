# Besoins techniques

Le client "WoodyToys" souhaite avoir un site web vitrine avec l'adresse "www.woodytoys.be". Il demande également un second site connecté a une base de donnée pour ces revendeur, ce site sera accessible par le nom de domaine "b2b.woodytoys.be". Pour répondre à ce besoin, nous avons besoin des éléments suivants :
* Un serveur ayant une connection à internet et accessible publiquement depuis internet.
* Un logiciel web permettant de contenir au moins 2 sites web.
* Un logiciel permettant la gestion de bases de données.
* Un logiciel permettant la gestion des api.
* Une indication sur internet pour trouver l'adresse des sites (DNS).

# Identification et comparaison des solutions possibles

* Apache : Le logiciel libre Apache HTTP Server est un serveur HTTP créé et maintenu au sein de la fondation Apache, Appache est conçu pour prendre en charge plusieurs modules lui donnant des fonctionnalités en plus: interprétation de langage , serveur proxy, configuration de serveur.
* Ngnix : NGINX Open Source ou NGINX est un logiciel libre de serveur Web ainsi qu'un proxy inverse.

## Comparatif
La plus grande différence entre Apache et nginx repose sur le design architectural. Ils se discernent par leurs moyen de traiter les connexions, des données sur le trafic et de répondre aux différentes conditions des serveurs. Apache propose une a approche basée sur les processus tandis que nginx opte plus sur une approche basée sur les évènements. Contrairement à Apache, Nginx est moins gourmand en consommation de mémoire et le fait qu'il travaille en asynchrone permet de traiter plus de requêtes à la seconde, même si Nginx n’a pas de système de configuration comme Apache donc, bien qu’il soit beaucoup plus efficace et rapide, ce dernier est moins modulable.

|Critères | Apache | Nginx  |
|---|---|---|
|Support| Unix Linux/Windows |  Tout Unix/Windows  |
|Popularité| Le standard |  Gagne de + en + de popularité  |
|Performances|  Performant mais lourd (configuration centralisée) | Léger et performant (configuration décentralisée)  |
|Prix| Gratuit | Gratuit|
|Documentation| Documentation très fournie | Documentation fournie |


## Solution choisie
La solution pour laquelle nous avons optée sera la solution Nginx. Nginx est réputé pour ses performances et sa faible consommation mémoire. Cela vient de son architecture : au lieu de dédier un processus ou un thread pour traiter chaque requête, il utilise un modèle événementiel. Cela lui permet notamment de tenir un grand nombre de connexions simultanées sans voir sa consommation mémoire s'envoler, des sites populaire comme github, wordpress l'ont choisi pour cette raison. Il est aussi l'un des serveurs web les plus populaire, qui permet de gérer un site web sécurisé sans trop de problèmes.


# Eléments de configuration
- [ ] installer ubuntu et nginx
- [ ] créer un fichier pour chaque site dans /etc/nginx/html
- [ ] copier les fichiers html / css / ... dans le fichier du site
- [ ] copier le fichier nginx.conf dans le fichier /etc/nginx/nginx.conf
- [ ] Mise en place du service php
- [ ] installer et configurer le serveur MySQL
- [ ] mettre/changer mot de passe
- [ ] enlever l'accès anonyme
- [ ] enlever l'accès root depuis d'autre utilisateur

# Références
* https://kinsta.com/fr/blog/nginx-vs-apache/)(https://serverguy.com/comparison/apache-vs-nginx/
* https://www.ibm.com/docs/fr/rational-build-forge/7.1.3?topic=components-apache-http-server-installation-configuration
* https://blog.lws-hosting.com/creation-de-sites-web/installer-et-configurer-serveur-apache