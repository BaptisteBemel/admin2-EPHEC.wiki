# Arborescence des fichiers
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