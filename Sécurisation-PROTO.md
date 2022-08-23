## Identification des risques

### Attaque par déni de service 
Une attaque par déni de service va submerger les ressources d'un systèmes afin que ce dernier ne puisse pas répondre aux demandes du service. Une attaque DDoS vise elle aussi les ressources d'un système, mais est lancée à partir d'un grand nombre d'autres machines hôtes infectées par un logiciel malveillant contrôlé par l'attaquant.

A la différence des attaques qui permettent à un attaquant d'obtenir ou de faciliter des accès, le déni de service ne procure pas d'avantage direct aux attaquants. L'idée est par exemple de mettre hors service les serveurs d'un concurrent potentiel et ainsi avoir le monopole sur une courte / longue durée.

Il existe différents type d'attaques DoS et DDoS ; les plus courantes sont les attaques `SYN flood`, les attaques `par rebond`, les `botnets`, ...

**Solutions :**

   - Mettre à jour les serveurs DNS.
   - Configurer le serveur DNS pour qu'il ne résolve directement que les noms des machines du domaine sur lequel il 
       a autorité.
   - Limiter le cache et vérifier qu'il ne garde pas les enregistrements additionnels.

---

### Interception des paquets : messages uniques non authentifiés

  - **`L'attaque de l'homme du milieu (HDM) ou man-in-the-middle attack (MITM)`** a pour but d'intercepter les communications entre deux entités, sans que ni l'une ni l'autre ne puisse se douter que le canal de communication a été compromis.
Dans ce type d'attaque l'attaquant va donc détourner une session entre un client de confiance et un serveur réseau. L'ordinateur attaquant substitue son adresse IP au client de confiance pendant que le serveur poursuit la session, croyant qu'il communique avec le client. L'attaque pourrait se dérouler ainsi :

    - Un administrateur réseau se connecte à la base de données afin d'ajouter certains produits.
    - L'attaquant (se trouvant entre l'ordinateur et le serveur de base données, prend le contrôle de l'ordinateur .
    - L'ordinateur déconnecte l'administrateur du serveur.
    - L'ordinateur remplace l'adresse IP de l'administrateur par sa propre adresse IP et son propre nom de domaine et usurpe les numéros de séquence de l'administrateur.
    - L'ordinateur de l'attaquant poursuit le dialogue avec le serveur, le serveur croit qu'il communique toujours avec le client.
    - Il va donc pouvoir récupérer toutes sortes d'informations concernant les produits, les noms / prénoms / mots de passe de tous les utilisateurs / clients, ...  

  - **Réponses falsifiées**
    - **`Phishing`** : lors de l'envoi d'une réponse contenant l'adresse IP du site falsifié. Ainsi le fraudeur peut récupérer des informations personnelles de sa victime dans le but d'usurper l'identité de la personne.   
    
      **Solutions :** 
      - Mettre à jour les serveurs DNS.
      - Configurer le serveur DNS pour qu'il ne résolve directement que les noms des machines du domaine sur lequel il a autorité.
      - Limiter le cache et vérifier qu'il ne garde pas les enregistrements additionnels.

---

### Attaque par brute force
Une attaque par brute force est une tentative visant à craquer un mot de passe ou un nom d'utilisateur, ou encore la clé utilisée pour chiffrer un message, via un processus d'essais et d'erreurs pour, en fin de compte, espérer deviner juste. Cette attaque est très connue pour son efficacité. 

Les pirates ont mis au point des outils afin de récupérer ce qu'ils cherchent assez rapidement, tout dépend de la complexité de la recherche. Les dictionnaires sont les outils les plus basiques et répandus. Comme son nom l'indique, une attaque par brute force inversée inverse la stratégie d'attaque en commençant par un mot de passe connu (comme les mots de passe divulgués disponibles en ligne) et recherche des millions de noms d'utilisateur jusqu'à ce qu'un correspondance soit trouvée.

**Solutions :**

   - Utilisation de mots de passe complexes : ne pas y introduire des informations personnels dans ceux-ci, un mot de passe unique pour chaque compte, plus que 6 caractères avec au moins un chiffre, une majuscule et un caractère spécial.
   - Limiter le nombre d'essai pour le login
   - Utilisation de gestionnaires de mots de passe sécurisés
   - Utilisation de `Two-Factor-Authentification (2FA)`
   - ... 

---

### Malware / virus / ransomware
Le Malicious Software est conçu pour obtenir un accès à l'ordinateur de quelqu'un en le forçant à installer un logiciel. Une fois installé sur l'ordinateur cible, il peut surveiller ce à quoi l'utilisateur accède sur son ordinateur et occasionner des dégâts qui peuvent passer complètement inaperçus. Le Malware apparaît souvent sous forme de `keyloggers` (système d'espionnage de saisie), de `virus`, de `vers` ou de `spyware` (logiciel espion). 

**Solutions :**
   - Vigilance, vigilance et encore vigilance !

---

### Attaque par injection SQL
Elle se produit lorsqu’un malfaiteur exécute une requête SQL sur la base de données via les données entrantes du client au serveur. Des commandes SQL sont insérées dans la saisie du plan de données (par exemple, à la place du nom d’utilisateur ou du mot de passe) afin d’exécuter des commandes SQL prédéfinies. 

Un exploit d’injection SQL réussi peut lire les données sensibles de la base de données, modifier (insérer, mettre à jour ou supprimer) les données de la base de données, exécuter des opérations d’administration de la base de données (par exemple la fermer), récupérer le contenu d’un fichier spécifique.

**Solutions :**
   - Ne faire confiance à personne : supposer que toutes les données soumises par les utilisateurs sont mauvaises.
   - Ne pas utiliser de SQL dynamique lorsqu'il est possible de l'éviter : de préférence des requêtes paramétrées.
   - Firewall.
   - Réduire la surface d'attaque : retirer toutes les fonctionnalités de base de données qui ne sont pas utiles.
   - Utilisation appropriée des privilèges.
   - ...

---

### Le facteur humain : le maillon faible de la cybersécurité
En tant qu'humains, nous faisons inévitablement des erreurs, mais dans le domaine de la sécurité, une erreur mineure peut conduire à une violation majeure des données. La transmission de mot de passe, les téléchargements de logiciels frauduleux, du social engineering, ... Tout ceci résulte à des failles de sécurité au sein de l'entreprise.

## Choix des contres-mesures et justification

### Fail2ban

Fail2ban permet de surveiller les échecs de connexion et de bloquer pour un temps donné les adresses IP à en sont à l'origine. Cela permet de bloquer la plupart des attaques de déni de service (DDOS) et la récupération des mots de passes par brute force.

#### Installation de Fail2ban
Se rendre sur le VPS et exécuter ces différentes commandes :
```
sudo apt-get install fail2ban
sudo fail2ban-client -x start
```
Cette commande ci-dessous permet de vérifier le statut de fail2ban
```
systemctl status fail2ban
systemctl reload fail2ban
systemctl restart fail2ban
systemctl enable fail2ban
```
Il est recommandé de ne pas travailler sur le fichier de configuration d'origine mais sur un fichier nommé `jail.local`. jail.local est automatiquement lu lors de l'initialisation de fail2ban. Pour ce faire nous allons exécuter ces deux lignes de commande :
```
cd /etc/fail2ban
sudo cp jail.conf jail.local
```
Ensuite nous allons effectuer certaines modifications dans les fichiers de configuration de fail2ban afin de sécuriser au maximum le VPS. Par défaut le bantime est initialiser à 600 secondes, nous allons l'augmenter à 3600 (1h)
```
bantime = 3600
```
Ne pas oublier de redémarrer le service + statut :
```
sudo systemctl restart fail2ban
sudo fail2ban-client status
```
D'autres paramètres plus avancés sont disponibles à cette adresse URL : https://www.tutos.eu/8516

---

### UFW
Uncomplicated Firewall est un programme informatique pour gérer un pare-feu netfilter. UFW utilise une interface en ligne de commande avec des commandes simples pour configurer iptables. UFW est disponible par défaut dans toutes les installations Ubuntu post version 8.04 LTS.

#### Installation de UFW
Installation des packages :

```
sudo apt-get install ufw
sudo systemctl status ufw
```

Activer UFW avec la commande :
```
sudo systemctl enable ufw
```
Il est également possible d'afficher les règles de UFW avec la commande :
```
sudo ufw status verbose
```
On autorise le traffic sortant avec sudo ufw default allow outgoing et on interdit le traffic entrant avec sudo ufw default deny incoming.
  - On autorise le port 22 en TCP et UDP pour SSH `sudo ufw allow 22`.
  - On autorise le port 443 pour HTTPS avec `sudo ufw allow 443`.
  - On autorise le port HTTP 80 avec `sudo ufw allow 80`.
  - On n'autorise pas le port 3306 de la database MySQl avec `sudo ufw deny 3306`.

Lorsque cela est fait ne pas oublier de mettre à jour les règles UFW avec la commande : 
```
sudo ufw enable
sudo systemctl restart ufw
```
La configuration peut être modifiée afin de correspondre avec les autres services ( ex: `sudo ufw allow 5060` pour autoriser **SIP** pour le **VOIP** ).

---

### Sécurisation des formulaires

Afin de sécuriser les formulaires, nous devons directement nous rendre dans le code source.
  - Se rendre dans le container `nginxeliott` avec la commande `docker exec -ti nginxeliott /bin/bash`
  - Se rendre dans le code source du site b2b `/var/www/b2b` et ouvrir le fichier `index.php`
  - L'idée est de rajouter `htmlentities()` devant chaque variable PHP faisant référence à un input (exemple : `htmlentities($POST["article"])`). Cela permet d'éviter les **failles XSS**.

```php
<?php
        $article = htmlentities($_POST["article"]);
        $description =htmlentities($_POST["description"]);
        $prix =htmlentities($_POST["prix"]);
        $prix_float =htmlentities(floatval($prix));
```

  - Utilisation de `$mysqli->real_escape_string()` devant les variables faisant référence à un input afin de nous protéger des injections SQL. Cette query protège les caractères spéciaux d'une chaîne pour l'utiliser dans une requête SQL, en prenant en compte le jeu de caractères courant de la connexion.

--- 

### Permissions d'accès à la base de données pour le site b2b
  - La connexion en tant que root à la db depuis le container nginx doit être refusée mais autorisé l'utilisateur `admin`.
  - Il faut se connecter au container de la DB.
  - Modifier le user root afin de n'autoriser qu'une connexion en localhost, cela permettra de refuser tout autre connexion par exemple, celle depuis le container nginx, `ALTER USER 'root'@'localhost' IDENTIFIED BY 'mysqlb2b'`.

---

### Permissions des fichiers
  - Se rendre dans le container docker.
  - Changer le propriétaire root des dossiers et fichiers `/var/www` par **web** (il faut avoir créer le user web) : `sudo adduser web` et `sudo passwd web`et ensuite exécuter cette commande `chown -R web:web /var/www/`.
  - Faire la même chose pour les dossiers et fichiers `/etc/nginx`.
  - Réduire les permissions accordées avec `chmod -R 555 web /var/www` pour n'autoriser que la lecture et l'exécution.

---

### Sources 
- https://www.tutos.eu/8516
- https://doc.ubuntu-fr.org/ufw
- https://www.imperva.com/learn/ddos/ddos-mitigation-services/
- https://www.php.net/manual/fr/mysqli.real-escape-string.php
- https://borntocode.fr/linux-maitriser-les-permissions/

