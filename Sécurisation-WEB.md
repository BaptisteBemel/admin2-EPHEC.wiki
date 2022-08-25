# Identification des risques
En reprenant le classement OWASP Top 10, nous pouvons identifier les principaux risques de sécurités.
1. **Broken Access Control**: Elevation de privilèges de la part d'un attaquant à cause d'une mauvaise configuration des permissions.
2. **Cryptographic Failures**: Mauvais, voir inexistant, chiffrement des données.
3. **Injection**: Possibilité d'exécuter des commandes ou des requêtes via une entrée d'un utilisateur malveillant.
4. **Insecure Design**: Mauvaise implémentation du système laissant place à des usages non voulu de la part d'attaquants.
5. **Security Misconfiguration**: Si une configuration n'a pas d'éléments de sécurité ou si ceux-ci ont été mal implémentés.
6. **Vulnerable and Outdated Components**: Utilisation, au sein d'une application, d'outils qui n'ont pas été mis à jour et présentent des vulnérabilités.
7. **Identification and Authentication Failures**: Vulnérabilités liées aux systèmes d'authentification
8. **Software and Data Integrity Failures**: Mauvaise protection des données
9. **Security Logging and Monitoring Failures**: Mauvaise, voir inexistante, détection de vulnérabilités ou d'exploitation d'une vulnérabilité sur le système.
10. **Server-Side Request Forgery**: Redirection d'un utilisateur vers un système malveillant en dehors du système initial.
# Contre-mesures contrant les risques identifiés
* Mise en place du chiffrement et de l'authentification avec SSL/TLS via HTTPS
* Mise à jour régulière des outils
* Bonnes pratiques de développement de configuration
* Sécurisation du serveur
* Backups des données
* Monitoring et vérification régulière des logs
# Choix des contre-mesures et justification
Les différents points cités ci-dessus doivent être respectés mais dans le cadre de la sécurisation du service WEB, nous allons mettre en place HTTPS. La sécurisation des serveurs est également importante, la mise en place d'un firewall et de fail2ban est réalisée: [Ici](https://github.com/BaptisteBemel/admin2-EPHEC/wiki/S%C3%A9curisation-PROTO)

Pour mettre en place HTTPS, nous utilisons Certbot.
* Mise en place de Certbot
Dans le conteneur nginx:

`apt-get install python3-certbot-nginx`

Configuration du certificat HTTPS pour les site www.mes-b2.ephec-ti.be et b2b.mes-b2.ephec-ti.be:

`certbot --nginx -d www.mes-b2.ephec-ti.be -d b2b.mes-b2.ephec-ti.be`

Ensuite, il faut que le serveur écoute sur le port 443 et plus le port 80.

````
ufw deny 80
ufw allow 443
````

La seconde sécurité à mettre en place est la sécurisation des entrées sur le site b2b.mes-b2.ephec-ti.be.

Pour cela, les entrées sont protégées par la fonction php: `mysqli_real_escape_string()`