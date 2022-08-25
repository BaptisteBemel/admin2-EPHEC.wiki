Dans le cadre de ce projet nous avons choisi NGINX. C'est un serveur web open-source mais il est également utilisé comme reverse proxy, cache proxy et load balancer. 
> Ses avantages
+ Faible utilisation de la mémoire
+ Comprend un large éventail en terme de documentation
+ Vitesse de traitement rapide
+ Grande prise en charge de connexions simultanées
+ ...

_Sources : [https://kinsta.com/fr/base-de-connaissances/qu-est-ce-que-nginx/](https://kinsta.com/fr/base-de-connaissances/qu-est-ce-que-nginx/)_

_Documentation sur NGINX : [http://nginx.org/en/docs/](http://nginx.org/en/docs/)_

_Documentation sur la sécurité : [http://nginx.org/en/security_advisories.html](http://nginx.org/en/security_advisories.html)_

## Étapes de la configuration du service WEB
La configuration du service WEB comprend l'implémentation de deux pages web (ne tenant pas compte des pages d'erreurs 40x et 50x)
+ Le site statique sert de site vitrine pour les clients : [https://www.mes-b2.ephec-ti.be/](https://www.mes-b2.ephec-ti.be/) : 
![site_statique.png](https://github.com/BaptisteBemel/admin2-EPHEC/blob/main/WEB/www.png)

+ Le site de vente en ligne réservés aux revendeurs (B2B) : [https://b2b.mes-b2.ephec-ti.be/](https://b2b.mes-b2.ephec-ti.be/)
![site_b2b.png](https://github.com/BaptisteBemel/admin2-EPHEC/blob/main/WEB/B2B.png)

### Configurations

1. Cette directive va créer une image nginx sur base du Dockerfile ([ url ](https://github.com/Mathis-Dory/projet-admin/blob/main/WEB/Dockerfile))    
`docker build -t nginx .`   
2. La commande docker run crée un container docker à partir d'une image donnée, dans ce cas ci l'image 'nginx' et va le démarrer   
`docker run --name nginx -p 80:80 -p 443:443 -d nginx (local)`  
2. Ceci est la version de la commande pour le vps   
`docker run --name nginxeliott -p 80:80 -p 443:443 -d baptistebemel/projet-admin2:nginxeliott (vps)`   
3. Permet de créer un tag qui sera push et accessible par tous les membres du groupe sur Docker Hub  
`docker tag nginx baptistebemel/projet-admin2:nginxeliott`  

4. Ensuite on va exécuter le container souhaité et cela va permettre de rentrer dans le container
`sudo docker exec -ti nginx bash`` 
- i => interactive
- t => tty = pseudo terminal

_**Remarque**_ : Afin de connaître l'adresse IP du container nginx ou du container MySQL:   
`sudo docker network inspect bridge`   
=> Nous pouvons trouver des informations utiles comme : "MacAddress", "IPv4Address", "IPv6Address".   
On peut également utiliser la commande : `sudo docker inspect [nom du container] | grep IPAddress`    

### Configurations de la base de données MySQL  

1. Création de la base de données MYSQL   
`docker pull mysql:latest`  

2. La commande docker run crée un container docker à partir d'une image donnée, dans ce cas ci l'image MySQL   
`sudo docker run --name mysqlb2bMES -e MYSQL_ROOT_PASSWORD=my-secret-pw -d mysql:latest`  

3. Afin de rentrer dans le container, on tape la commande suivante  
`sudo docker exec -ti mysqlb2bMES bash`  

4. Lorsque cela est terminé, on va créer une base de données et y insérer les données souhaitées :    
`ALTER USER 'root'@'localhost' IDENTIFIED BY 'eliott'; ` : Cette commande va modifier le mot de passe pour l'utilisateur root.   
`CREATE DATABASE b2b CHARACTER SET 'utf8';` : Cette instruction va crée une base de données appelée b2b.   

5. `SHOW DATABASES;`  

Cette commande permet de changer de base de données, dans ce cas-ci il n'y a que une base de données crée.   
6. `USE b2b;`  

Création d'une table dans la base de données b2b :   
7. `CREATE TABLE b2bboutique (ID int not null auto_increment, ARTICLE varchar(30) not null, DESCRIPTION varchar(100) not null, PRIX DECIMAL(5,2) not null, primary key(ID));`  
On va insérer des données dans la table b2bboutique  
8. `INSERT INTO b2bboutique (ARTICLE, DESCRIPTION, PRIX) values ("La guerre des clans", "Retour a l'état sauvage", 12.99);`  
9. `INSERT INTO b2bboutique (ARTICLE, DESCRIPTION, PRIX) values ("Jouet de guerre en bois", "Elaborer un champ de guerre avec ces magnifiques petits soldats en bois", 45.99);`  
10. `INSERT INTO b2bboutique (ARTICLE, DESCRIPTION, PRIX) values ("Schtroumpf", "Peluche rouge et blanche représentant le chef de la tribu des schtroumpfs", 10.99);`  

Connexion avec utilisateur souhaité :  
`mysql -u [nom de l'utilisateur] -p; `

Afin de vérifier la création de la table et les données qui y sont insérées :    
`SHOW TABLES;`  
`DESCRIBE b2bboutique;`   
`SELECT * from b2bboutique;`   

Afin de sauvegarder, faire un back-up de la base de données :  
`mysqldump -u root -p b2b -P 3306 > b2b_save.sql`  

Commandes utiles :  
`service nginx reload` : Cela permet de reload nginx  
`nmap -p 3306 172.17.0.3`  

Le compte directeur ne peut se connecter seulement depuis 172.17.0.2 donc depuis le container nginx :  
`mysql -h 172.17.0.3 -u root -p;`  
`select user, host from mysql.user;`  
`delete from mysql.user where user='directeur';`  






