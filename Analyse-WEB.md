# Besoins techniques

Le client "WoodyToys" souhaite avoir un site web vitrine avec l'adresse "www.woodytoys.be". Il demande également un second site connecté a une base de donnée pour ces revendeur, ce site sera accessible par le nom de domaine "b2b.woodytoys.be". Pour répondre à ce besoin, nous avons besoin des éléments suivants :
* 1 serveur web hébergeant deux sites web (site vitrine + site de ventes).
* Une base de données pour le site de ventes.


# Identification et comparaison des solutions possibles

* Apache : Apache est un logiciel de serveur web gratuit et open-source qui alimente environ 46% des sites web à travers le monde. Le nom officiel est Serveur Apache HTTP et il est maintenu et développé par Apache Software Foundation.
* Nginx : Nginx, prononcé comme « engine-ex », est un serveur web open-source qui, depuis son succès initial en tant que serveur web, est maintenant aussi utilisé comme reverse proxy, cache HTTP, et load balancer.

## Comparatif
### Apache avantages : 
* NGINX ne supporte pas le .htaccess. Toutefois, avec Apache, vous pouvez contrôler l’aspect de votre site librement.
* Les utilisateurs qui n’ont pas d’autorisation privilégiée, ne sont évidemment pas autorisés à éditer la configuration principale.
* À l’aide des fichiers .htaccess, vous pouvez remplacer les paramètres du système pour chaque répertoire.
* Dans un environnement d’hébergement web partagé, Apache est mieux grâce à sa configuration .htaccess.
* NGINX à certains modules de base assez importants, toutefois certaines options sont très limitées. Au cas où certaines limitations ou des modules supplémentaires sont requis, utilisez Apache à la place.

### NGINX avantages : 
NGINX opère mieux lorsqu’il s’agit de prendre en main des contenus et fichiers statiques à partir d’un répertoire spécifique. En plus, les processus de serveur en amont ne sont pas bloqués en raison des lourdes requêtes de contenus statiques, car NGINX peut les traiter simultanément. Cela améliore largement la performance globale des serveurs. Fait pour les sites à fort trafic. Si nous parlons de la vitesse et du nombre de clients qui peuvent être servis, NGINX fera toujours de l’ombre à Apache.


|Critères | Apache | Nginx  |
|---|---|---|
|Support| Unix Linux/Windows |  Tout Unix/Windows  |
|Popularité| Le standard |  Gagne de + en + de popularité  |
|Performances|  Performant mais lourd (configuration centralisée) | Léger et performant (configuration décentralisée)  |
|Prix| Gratuit | Gratuit|
|Documentation| Documentation très fournie | Documentation fournie |


## Solution choisie
Nous nous sommes tournés vers la solution Apache. Pour plusieurs raisons, sa documentation est très complète (même si celle de nginx n'est pas à plaindre), sa facilité d'utilisation (les modules sont bien plus facile sur apache qu'avec nginx), Apache gère les contenu dynamique et statique, là où nginx utilise un processus externe (exemple php-fpm) pour le contenu dynamique. Apache supporte entièrement Windows. L'avantage de nginx concernant sa performance pour les sites à gros trafic ne nous concerne pas étant donné le potentiel trafic ciblé.


# Eléments de configuration
- [ ] installer Apache2
- [ ] Configuration d'Apache2 
- [ ] Mise en place d'https
- [ ] Configuration déployée dur container Docker
- [ ] Liaison avec la base de données

# Références
* https://kinsta.com/fr/blog/nginx-vs-apache/)(https://serverguy.com/comparison/apache-vs-nginx/
* https://www.ibm.com/docs/fr/rational-build-forge/7.1.3?topic=components-apache-http-server-installation-configuration
* https://blog.lws-hosting.com/creation-de-sites-web/installer-et-configurer-serveur-apache
* https://kinsta.com/fr/base-de-connaissances/qu-est-ce-que-nginx/
* https://www.hostinger.fr/tutoriels/quest-ce-quapache-serveur-web-apache/
* https://www.tophebergeur.com/blog/comparatif-apache-vs-nginx/