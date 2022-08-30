## Etat de la configuration pour le service MAIL

### Introduction / Explication

Suite à de nombreuses erreurs lors de la configuration du service mail, la partie (texte) configuration du service mail ne peut être écrite.
D'ici le `30 août 2022`, je vais faire tout mon possible afin de résoudre ces différentes erreurs.

Le code source ainsi que les configurations actuelles sont disponibles : [**codes sources / configurations**](https://github.com/Eliott-Lepage/admin2-EPHEC-bis/tree/main/MAIL)

Bien à vous ! 

---

### Modifications apportées au Wiki 

---

#### Explications : fichiers de configuration 

---

#### DATABASE 

* **`config_database`**

  * **`create-db.sql`** : ce fichier .sql correspond aux instructions qui seront exécutées lors de la création du container Docker.
    * Une database au nom de `maildb` est créée. On lui accorde tous les privilèges.  
    * La table `virtual_domains` correspondant au nom de domaine est créée.
    * La table `virtual_user` correspondant à la table contenant les informations des utilisateurs est créée.

```sql
CREATE database maildb;

GRANT ALL PRIVILEGES ON maildb.* to 'mailUser'@'localhost' identified by 'root';

FLUSH PRIVILEGES;

USE maildb;

CREATE TABLE `virtual_domains` (
`id` INT NOT NULL AUTO_INCREMENT,
`name` VARCHAR(50) NOT NULL,
PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

CREATE TABLE `virtual_users` (
`id` INT NOT NULL AUTO_INCREMENT,
`domain_id` INT NOT NULL,
`password` VARCHAR(106) NOT NULL,
`email` VARCHAR(120) NOT NULL,
`maildir` VARCHAR(120) NOT NULL,
PRIMARY KEY (`id`),
UNIQUE KEY `email` (`email`),
FOREIGN KEY (domain_id) REFERENCES virtual_domains(id) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

   * **`create-users.sql`** : Les instructions SQL se trouvant dans ce fichier vont ajouter (INSERT INTO) les informations (id, domain_id, password, email, maildir) de chaque utilisateur.
     * Nous retrouvons les utilisateurs suivants : `eliott@mes-b2.ephec-ti.be`, `baptiste@mes-b2.ephec-ti.be`, `b2b@mes-b2.ephec-ti.be` et `contact@mes-b2.ephec-ti.be`. 

```sql
INSERT INTO `maildb`.`virtual_domains`
(`id` ,`name`)
VALUES
('1', 'mes-b2.ephec-ti.be');

INSERT INTO `maildb`.`virtual_users`
(`id`, `domain_id`, `password` , `email`, `maildir`)
VALUES
('1', '1', ENCRYPT('pass_Eli', CONCAT('$6$', SUBSTRING(SHA(RAND()), -16))), 'eliott@mes-b2.ephec-ti.be', 'mes-b2.ephec-ti.be/eliott/');

INSERT INTO `maildb`.`virtual_users`
(`id`, `domain_id`, `password` , `email`, `maildir`)
VALUES
('3', '1', ENCRYPT('pass_Bap', CONCAT('$6$', SUBSTRING(SHA(RAND()), -16))), 'baptiste@mes-b2.ephec-ti.be', 'mes-b2.ephec-ti.be/baptiste/');

INSERT INTO `maildb`.`virtual_users`
(`id`, `domain_id`, `password` , `email`, `maildir`)
VALUES
('4', '1', ENCRYPT('pass_B2B', CONCAT('$6$', SUBSTRING(SHA(RAND()), -16))), 'b2b@mes-b2.ephec-ti.be', 'mes-b2.ephec-ti.be/b2b/');

INSERT INTO `maildb`.`virtual_users`
(`id`, `domain_id`, `password` , `email`, `maildir`)
VALUES
('5', '1', ENCRYPT('pass_Contact', CONCAT('$6$', SUBSTRING(SHA(RAND()), -16))), 'contact@mes-b2.ephec-ti.be', 'mes-b2.ephec-ti.be/contact/');
```

---

#### CONFIGURATION POSTFIX : (MTA : Mail Transfer Agent)
Postfix est un serveur de **messagerie électronique** et un logiciel libre utilisé pour développer un service mail au sein d'une entreprise ou au sein d'un quelconque projet. Il se charge de la **livraison de courriers électroniques** et a été conçu comme une alternative plus rapide, plus facile à administrer et plus sécurisé que l'historique sendmail.

* **`generic`** : La table facultative generic spécifie un **mappage d'adresse** qui s'applique lorsque le courrier est **distribué**. C'est l'opposé du mappage canonique qui s'applique lors de la réception du courrier.  
Source : [https://www.postfix.org/generic.5.html](https://www.postfix.org/generic.5.html)
```
root@mail   no-reply@mes-b2.ephec-ti.be
@mail       no-reply@mes-b2.ephec-ti.be
```

* **`main.cf`** : Par défaut, les fichiers de configuration de Postfix se trouvent dans le répertoire `/etc/postfix`. Les deux plus importants sont `main.cf` et `master.cf`. A chaque changement des fichiers main.cf ou master.cf, lancez la commande suivante en tant que `root` pour prendre en considération les changements : `postfix reload`. Je me suis basé sur les explications et développement du site web ci-dessous pour affiner mes changements.  
Source : [https://postfix.traduc.org/index.php/BASIC_CONFIGURATION_README.html](https://postfix.traduc.org/index.php/BASIC_CONFIGURATION_README.html)  

```
smtpd_banner = $myhostname ESMTP $mail_name (Ubuntu)
biff = no
append_dot_mydomain = no
readme_directory = no
compatibility_level = 2

# Configuration SSL - Security
smtpd_tls_cert_file=/etc/ssl/certs/ssl-cert-snakeoil.pem
smtpd_tls_key_file=/etc/ssl/private/ssl-cert-snakeoil.key
smtpd_use_tls=yes
smtpd_tls_session_cache_database = btree:${data_directory}/smtpd_scache
smtp_tls_session_cache_database = btree:${data_directory}/smtp_scache

# Configuration SASL
smtpd_sasl_type = dovecot
smtpd_sasl_path = private/auth
smtpd_sasl_auth_enable = yes
smtpd_tls_security_level = may
smtpd_tls_auth_only = yes
smtpd_recipient_restrictions = permit_mynetworks permit_sasl_authenticated reject_unauth_destination

# Configuration Principale
smtpd_relay_restrictions = permit_mynetworks permit_sasl_authenticated defer_unauth_destination

# Nom du serveur mail
myhostname = mail.mes-b2.ephec-ti.be

# Domaine du serveur mail
mydomain = mes-b2.ephec-ti.be
alias_maps = hash:/etc/aliases
alias_database = hash:/etc/aliases
myorigin = mes-b2.ephec-ti.be
mydestination = $myhostname, localhost.localdomain, localhost.mes-b2.ephec-ti.be, localhost
mynetworks = 127.0.0.0/8 [::ffff:127.0.0.0]/104 [::1]/128
mailbox_size_limit = 0

recipient_delimiter = +
inet_interfaces = all
inet_protocols = all

virtual_mailbox_domains = mysql:/etc/postfix/mysql-virtual-mailbox-domains.cf
virtual_mailbox_base = /var/mail/vhosts
virtual_mailbox_maps = mysql:/etc/postfix/mysql-virtual-mailbox-maps.cf
virtual_minimum_uid = 100
virtual_uid_maps = static:5000
virtual_gid_maps = static:5000
smtp_generic_maps = hash:/etc/postfix/generic
```

* **`master.cf`** : 
Le demon master de Postfix lance tous les autres services de Postfix au fur et à mesure qu'ils sont nécessaires. Les différents services et leur mode d'exécution sont spécifiés dans le fichier `master.cf`.  
Source pour le fichier master.cf : [https://www.editions-eni.fr/open/mediabook.aspx?idR=6c4a982b7c9feb5bdcf49e732b6f5b35](https://www.editions-eni.fr/open/mediabook.aspx?idR=6c4a982b7c9feb5bdcf49e732b6f5b35)

```
# Postfix master process configuration file.
# ==========================================================================
# service type  private unpriv  chroot  wakeup  maxproc command + args
#               (yes)   (yes)   (no)    (never) (100)
# ==========================================================================
smtp      inet  n       -       y       -       -       smtpd -o content_filter=spamassassin
submission inet n       -       y       -       -       smtpd
pickup    unix  n       -       y       60      1       pickup
cleanup   unix  n       -       y       -       0       cleanup
qmgr      unix  n       -       n       300     1       qmgr
tlsmgr    unix  -       -       y       1000?   1       tlsmgr
rewrite   unix  -       -       y       -       -       trivial-rewrite
bounce    unix  -       -       y       -       0       bounce
defer     unix  -       -       y       -       0       bounce
trace     unix  -       -       y       -       0       bounce
verify    unix  -       -       y       -       1       verify
flush     unix  n       -       y       1000?   0       flush
proxymap  unix  -       -       n       -       -       proxymap
proxywrite unix -       -       n       -       1       proxymap
smtp      unix  -       -       y       -       -       smtp
relay     unix  -       -       y       -       -       smtp
        -o syslog_name=postfix/$service_name
showq     unix  n       -       y       -       -       showq
error     unix  -       -       y       -       -       error
retry     unix  -       -       y       -       -       error
discard   unix  -       -       y       -       -       discard
local     unix  -       n       n       -       -       local
virtual   unix  -       n       n       -       -       virtual
lmtp      unix  -       -       y       -       -       lmtp
anvil     unix  -       -       y       -       1       anvil
scache    unix  -       -       y       -       1       scache


# Configuration de Maildrop
maildrop  unix  -       n       n       -       -       pipe
  flags=DRhu user=vmail argv=/usr/bin/maildrop -d ${recipient}
```

* **`mysql-virtual-mailbox-domains.cf`** : Ce fichier correspond à un mappage dans Postfix. C'est une table qui contient un côté gauche (LHS) et côté droit (RHS). Pour que Postfix utilise MySQL, il est impératif de créer un fichier `.cf` (fichier de configuration). Il faut donc créer un fichier `/etc/postfix/mysql-virtual-mailbox-domains.cf` pour le mappage `virtual_domains`.  
Source : [https://workaround.org/ispmail/jessie/postfix-mysql](https://workaround.org/ispmail/jessie/postfix-mysql)

```
# Information de connection à la database pour le domaine virtuel
user = mailUser
password = root
hosts = 127.0.0.1
dbname = maildb
query = SELECT 1 FROM virtual_domains WHERE name='%s'
```

* **`mysql-virtual-mailbox-maps.cf`** : Ils mappent les adresses e-mail à l'emplacement de la boîte aux lettres (mailbox) de l'utilisateur.  
Source : [https://workaround.org/ispmail/jessie/postfix-mysql](https://workaround.org/ispmail/jessie/postfix-mysql)

```
# Information de connection et requête pour récupérer les mails liées à un email
user = mailUser
password = root
hosts = 127.0.0.1
dbname = maildb
query = SELECT maildir FROM virtual_users WHERE email='%s'
```

---

#### CONFIGURATION DOVECOT : (MDA : Mail Delivery Agent)
Toutes ces informations concernant les configurations de Dovecot ont été trouvées sur le GitHub officiel de Dovecot : [https://github.com/dovecot/core/tree/main/doc/example-config/conf.d](https://github.com/dovecot/core/tree/main/doc/example-config/conf.d) mais également ce tuto d'installation de Dovecot : [https://guide.ubuntu-fr.org/14.04/server/dovecot-server.html](https://guide.ubuntu-fr.org/14.04/server/dovecot-server.html).

```
/
├── 10-auth.conf
├── 10-mail.conf
├── 10-master.conf
├── 10-ssl.conf
├── 20-lmtp.conf
├── auth-sql.conf.ext
├── default.sieve
├── dovecot-sql.conf.ext
└── dovecot.conf
```

---

#### Les fichiers de configuration les plus importants 

* **`10-mail.conf`** : Création des différentes zones pour les mails (corbeille, brouillon, ...).

```
## Mailbox locations and namespaces

# Localisation des données lier aux boites mail
mail_location = maildir:/var/mail/vhosts/%d/%n

# Création des différentes zones pour les mails (corbeille, brouillon, ...)
namespace inbox {
  inbox = yes
  separator = /

  mailbox "Drafts" {
    auto = subscribe
    special_use = \Drafts
  }
  mailbox "Sent" {
    auto = subscribe
    special_use = \Sent
  }
  mailbox "Trash" {
    auto = subscribe
    special_use = \Trash
  }
}

# Active les privilèges pour les opérations
mail_privileged_group = mail
```

* **`10-master.conf`** :

* **`20-lmtp.conf`** : Local Mail Transfer Protocol est une variante de ESMTP, l'extension de Simple Mail Transfer Protocol. LMTP est défini dans la RFC 2033. LMTP a été conçu comme une alternative aux échanges SMTP normaux dans les situations où la partie réceptrice ne possède pas de file d'attente des messages reçus.

* **`default.sieve`** : Le sieve est un langage de filtrage du courrier électronique. Il permet de filtrer les en-têtes d'un message.

```sieve
require ["fileinto", "mailbox"];

if header :contains "X-Spam-Flag" "YES" {
        fileinto :create "Spam";
}
```

---

#### DATABASE_SCRIPTS : Instructions SQL - SCRIPTS afin de rendre l'utilisation plus claire et lisible

```
/
├── addmailusers
├── delmailusers
├── readmailadmins
├── readmailusers
└── showmailusers
```

* Ces fichiers vont permettre `d'ajouter` un user / `supprimer` un user.
* Lancer le client mail pour les administrateurs.
* Lancer le client mail les utilisateurs.
* Afficher une liste des `id` et les `mails` présent dans la database.

---

#### Dockerfile 

```dockerfile
FROM ubuntu:latest
RUN apt-get update
RUN apt-get upgrade -y

# Installation des outils indispensables
ENV DEBIAN_FRONTEND="noninteractive"
RUN apt-get install -y mutt
RUN apt-get install sudo -y

# Génération du certificat SSL
# RUN openssl req -new -x509 -days 3650 -nodes -newkey rsa:4096 -out /etc/ssl/certs/mailserver.pem -keyout /etc/ssl/private/mailserver.pem -subj "/C=BE/ST=Braban-wallon/L=Wavre/O=Ephec/OU=IT/CN=mail.mes-b2.ephec-ti.be"

# Installation Database
RUN apt update
RUN apt-get install mariadb-server -y

COPY database_scripts/* /usr/bin/
RUN chmod +x /usr/bin/addmailusers
RUN chmod +x /usr/bin/delmailusers
RUN chmod +x /usr/bin/showmailusers
RUN chmod +x /usr/bin/readmailadmins
RUN chmod +x /usr/bin/readmailusers

# Configuration - Database

COPY config_database/create-db.sql config-sql/create-db.sql
COPY config_database/create-users.sql config-sql/create-users.sql


#####################################################
#################### POSTFIX ########################
#####################################################

# Installation de Postfix 
RUN apt-get install -y postfix postfix-mysql 

# Configuration de Postfix
RUN groupadd -g 5000 vhosts && useradd -g vhosts -u 5000 vhosts -d /var/mail/vhosts -s /bin/false -m

COPY config_postfix/main.cf /etc/postfix/main.cf
COPY config_postfix/master.cf /etc/postfix/master.cf
COPY config_postfix/generic /etc/postfix/generic
COPY config_postfix/mysql-virtual-mailbox-domains.cf /etc/postfix/mysql-virtual-mailbox-domains.cf
COPY config_postfix/mysql-virtual-mailbox-maps.cf /etc/postfix/mysql-virtual-mailbox-maps.cf
RUN postmap /etc/postfix/generic

CMD ["mysqld"]
CMD ["postfix", "start-fg"]


#####################################################
#################### DEVECOT ########################
#####################################################

RUN apt-get install -y dovecot-core dovecot-imapd dovecot-mysql
RUN apt-get install -y dovecot-sieve dovecot-managesieved

# Configuration de Dovecot 

COPY config_dovecot/dovecot.conf /etc/dovecot/dovecot.conf
COPY config_dovecot/dovecot-sql.conf.ext /etc/dovecot/dovecot-sql.conf.ext

COPY config_dovecot/10-auth.conf /etc/dovecot/conf.d/10-auth.conf
COPY config_dovecot/10-mail.conf /etc/dovecot/conf.d/10-mail.conf
COPY config_dovecot/10-master.conf /etc/dovecot/conf.d/10-master.conf

COPY config_dovecot/auth-sql.conf.ext /etc/dovecot/conf.d/auth-sql.conf.ext
COPY config_dovecot/10-ssl.conf /etc/dovecot/conf.d/10-ssl.conf

COPY config_dovecot/20-lmtp.conf /etc/dovecot/conf.d/20-lmtp.conf
COPY config_dovecot/default.sieve /var/lib/dovecot/sieve/default.sieve

RUN sievec /var/lib/dovecot/sieve/default.sieve
RUN chown -R vhosts:vhosts /var/lib/dovecot/sieve/*
RUN chmod a+x /var/lib/dovecot

### SPAM ASSASSIN
RUN apt-get install -y spamassassin spamc
RUN groupadd spamd
RUN useradd -g spamd -s /bin/false -d /var/log/spamassassin spamd
RUN mkdir /var/log/spamassassin
RUN chown spamd:spamd /var/log/spamassassin

COPY config_spam/spamassassin /etc/default/spamassassin
COPY config_spam/local.cf /etc/spamassassin/local.cf

### SPF

### DKIM / DMARC

EXPOSE 25 143 465 587 993

CMD ["sh", "-c", "service mysql start; mysql -u root < config-sql/create-db.sql; mysql -u root < config-sql/create-users.sql; service postfix start; service spamassassin start; service dovecot start; tail -F /var/log/mail.log"]
```

