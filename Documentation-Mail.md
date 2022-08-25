# Arborescence des fichiers
Voir configuration
# Maintenance
* Ajout d'un utilisateur
`adduser userName`

Ensuite, ajoutez: `userName@mes-b2.ephec-ti.be` dans le fichier

Mettez à jour le service avec:
````
postmap /etc/postfix/nom_table
service postfix restart
````
* Suppression d'un utilisateur et des répertoires qui y sont liés
`userdel -r userName`

Mettez à jour le service avec:
````
postmap /etc/postfix/nom_table
service postfix restart
````
# Troubleshooting
* Mise à jour
````
apt-get update && upgrade
apt-get install postfix
apt-get install dovecot
````
* Vérification du service
````
apt-get install systemctl
systemctl status dovecot
systemctl status postfix
````
* Si le service est sur un conteneur docker, vérifiez si le conteneur tourne correctement:
````
docker ps -a
````

* Vérifiez si les ports sont correctement ouverts avec la commande:
````
apt-get install net-tools
netstat -ab
````
* Vérifiez si les fichiers sont à la bonne place, si le nom de domaine est enregistré dans le SOA. Test avec 
