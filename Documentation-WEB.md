# Arborescence des fichiers
![arbo](https://user-images.githubusercontent.com/63234160/186619044-77816e76-d97e-4e2c-85fb-c5c58181d1ca.PNG)

# Maitenance
##  Mise à jour du logiciel:

````
apt-get update && upgrade -y
apt-get install nginx
````

## Modification d'un site
Pour la modification d'un site déjà existant, il suffit de modifier les fichiers de ce site qui se trouve dans le dossier /sites/dossierDuSite et de relancer nginx avec la commande:
`systemctl restart nginx`
## Suppression d'un site
Pour la suppression d'un site, vous pouvez simplement supprimer le fichier de configuration qui y est lié, supprimer les fichiers du site et son répertoire, enlever le A record du SOA et si le site avait des informations dans la base de données qui n'étaient liées que à ce site, supprimer ces informations. Vous pouvez ensuite relancer nginx.
## Ajout d'un site
Pour l'ajout d'un site, vous devez créer un nouveau fichier de configuration, localiser les fichiers du site et ajouter les nom de sous-domaine au SOA externe avec un A Records. Vous pouvez ensuite relancer nginx.
# Troubleshooting

* Vérifiez si le service fonctionne correctement:
````
apt-get install systemctl
systemctl status nginx
````

* Si le service est sur un conteneur docker, vérifiez si le conteneur tourne correctement:
````
docker ps -a
````

* Vérifiez si les ports sont correctement ouverts (80:80, 443:443) avec la commande:
````
apt-get install net-tools
netstat -ab
````

* Vérifiez les logs du serveur
Elles se trouvent dans les fichiers `/var/log/nginx/error.log`, `/var/log/nginx/access.log` et pour un conteneur docker avec la commande `docker logs nginxConteneur`

* Exécutez la commande `nginx -t` pour vérifier les configurations

* Vérifiez si les fichiers sont à la bonne place, si le nom de domaine est enregistré dans le SOA

