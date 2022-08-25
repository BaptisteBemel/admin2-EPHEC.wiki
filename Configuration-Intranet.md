# SOA interne
* Installation sur le serveur: A partir d'un serveur ubuntu


`apt-get update -y && apt-get upgrade -y`


`apt-get install bind9 -y`

`mkdir -p /etc/bind/zones`
* Configuration du serveur
1. Fichiers de configuration:

named.conf: Reprends tous les fichiers de configuration

```
include "/etc/bind/named.conf.options";
include "/etc/bind/named.conf.local";
```

named.conf.local: Localise le fichier de zone pour la zone "intra.mes-b2.ephec-ti.be"

```
zone "intra.mes-b2.ephec-ti.be" {
    type master;
    file "/etc/bind/zones/db.intra";
};
```

named.conf.options: Configure les options du serveur. Ici, le SOA interne n'autorise les requêtes que en provenance du réseau interne.

```
options {
    directory "/var/cache/bind";
    listen-on-v6{any; };
    listen-on {any; };

   recursion yes;
   allow-query {
       192.168.1.0/24;
       192.168.1.0/27;
       192.168.1.32/27;
       192.168.1.64/27;
       192.168.1.128/27;
       192.168.1.96/27;
       192.168.1.150/27;
   };
   allow-transfer {none;};
};
```


db.intra: Fichier de la zone "intra.mes-b2.ephec-ti.be", il fait le lien entre les adresses IP privés et les sous-domaines de la zone.

```
$ORIGIN intra.mes-b2ephec-ti.be
$TTL    604800
@       IN      SOA     ns.intra.mes-b2.ephec-ti.be. admin.mes-b2.ephec.be. (
                              1         ; Serial
                         604800         ; Refresh
                          86400         ; Retry
                        2419200         ; Expire
                         604800 )       ; Negative Cache 
;

; Name servers
intra.mes-b2.ephec-ti.be.       IN      NS      ns.intra.mes-b2.ephec-ti.be.

; A records for name servers
ns          IN      A       192.168.0.2
resolveur    IN      A       192.168.0.3
samba       IN      A       192.168.0.4
```

# Résolveur
* Installation sur le serveur: A partir d'ubuntu


`apt-get update -y && apt-get upgrade -y`


`apt-get install bind9 -y`
* Configuration du serveur
1. Fichiers de configuration:

named.conf: Reprends tous les fichiers de configuration

```
include "/etc/bind/named.conf.options";
include "/etc/bind/named.conf.local";
```

named.conf.local: Redirige les requêtes vers le SOA interne ou externe en fonction du nom de domaine demandé.

```
zone "intra.mes-b2.ephec-ti.be" {
    type forward;
    forwarders {51.68.190.133;};
    forward only;
};

zone "mes-b2.ephec-ti.be" {
    type forward;
    forwarders {135.125.239.192;};
    forward only;
};
```

named.conf.options: Configure les options du serveur. Le résolveur permet l'accès à internet via la redirection.

```
options {
        directory "/var/cache/bind";
        listen-on-v6{any; };
    listen-on {any; };

   recursion yes;
   allow-recursion{
       192.168.1.0/24;
       192.168.1.0/27;
       192.168.1.32/27;
       192.168.1.64/27;
       192.168.1.128/27;
       192.168.1.160/27;
       192.168.1.96/27;
       127.0.0.1/32:
   }
   forwarders{
       8.8.8.8;
   }
   allow-transfer {none;};
};
```
# Serveur de fichiers Samba
* Installation sur le serveur

`apt-get update -y && apt-get upgrade -y`

`apt-get install samba -y`

Création des dossiers du cloud:

`mkdir -p /etc/samba/partage`

`mkdir -p /etc/samba/partage/direction`

`mkdir -p /etc/samba/partage/commerciaux`

`mkdir -p /etc/samba/partage/secretariat`

`mkdir -p /etc/samba/partage/commun`

Création d'un utilisateur lié au serveur Samba qui fait office d'administrateur:

`useradd --system --no-create-home -s /bin/false samba`

Création des différents groupes:

`groupadd directiongroupe`

`groupadd commerciauxgroupe`

`groupadd secretariatgroupe`

Attribution des différents groupe à l'utilisateur admin:

`usermod -a -G directiongroupe samba`

`usermod -a -G commerciauxgroupe samba`

`usermod -a -G secretariatgroupe samba`

Changement de propriétaire des dossiers avec les groupes:

`chown samba:directiongroupe /etc/samba/partage/direction`

`chown samba:commerciauxgroupe /etc/samba/partage/commerciaux`

`chown samba:secretariatgroupe /etc/samba/partage/secretariat`

Permision pour écrire dans les dossiers:

`chmod g+w /etc/samba/partage/direction`

`chmod g+w /etc/samba/partage/commerciaux`

`chmod g+w /etc/samba/partage/secretariat`

Creation de 3 utilisateurs dans 3 différents groupes:

`useradd --group directiongroupe directionUser1`

`echo directionUser1:directionPassword | chpasswd`

`useradd --group commerciauxgroupe commercialUser1`

`echo commercialUser1:commercialPassword | chpasswd`

`useradd --group secretariatgroupe secretariatUser1`

`echo secretariatUser1:secretariatPassword | chpasswd`
* Configuration
La configuration se fait dans le fichier smb.conf. 

Configuration globale: 

Cette configuration est attribué à tous les groupes.

```
[global]
   server string= SambaServer
   workgroup = Woodytoys
   hosts allow = 192.168.1.0/24
   log file = /var/log/samba/log.%m
   server role = standalone server
   usershare allow guests = yes
```

Chaque groupe a une configuration additionnelle spécifique.

```[home]
    path = /home/usr
    guest ok = no
    create mask = 0664
    force create mask = 0644
    directory mask = 0777
    force directory mode = 0777
    writeable = yes

[direction]
    path = /direction
    guest ok = no
    force group = direction
    create mask = 0664
    force create mask = 0644
    directory mask = 0777
    force directory mode = 0777
    writeable = yes

[commerciaux]
    path = /commericaux
    guest ok = no
    force group = commericaux
    create mask = 0664
    force create mask = 0644
    directory mask = 0777
    force directory mode = 0777
    writeable = yes

[secretariat]
    path = /secretariat
    guest ok = no
    force group = secretariat
    create mask = 0664
    force create mask = 0644
    directory mask = 0777
    force directory mode = 0777
    writeable = yes

[commun]
    path = /commun
    guest ok = yes
    create mask = 0664
    force create mask = 0644
    directory mask = 0777
    force directory mode = 0777
    writeable = yes
```

Après avoir modifié smb.conf, il faut exécuter la commande: `testparm` pour vérifier la configuration.

# Postes utilisateurs
Les postes utilisateurs se crée avec un Dockerfile comme suit:
````
FROM ubuntu:latest

RUN apt update -y && apt upgrade -y
RUN apt-get install -y mutt dnsutils lynx iputils-ping net-tools nano smbclient cifs-utils

RUN mkdir -p /mnt/sambaFolder/commerciaux
RUN mkdir -p /mnt/sambaFolder/commun
````

Les différents outils nécessaires à l'employé sont installés à savoir: 
* mutt: Le client mail
* Les outils dns et de réseaux 
* lynx: le navigateur

Les répertoires correspondant aux répertoires du serveur de fichiers sont installés et sont télécharger grâce à cifs et les identifiants de l'utilisateur. Pour ce faire, exécutez ces commandes:
````
mount -t cifs //samba/home -o username=commerciauxUser1,password=commerciauxPassword /home/usr
mount -t cifs //samba/commerciaux -o username=commerciauxUser1,password=commerciauxPassword /mnt/sambaFolder/commerciaux
mount -t cifs //samba/commun /mnt/sambaFolder/commun
````

# Installation avec docker-compose
Pour ce service, nous avons utilisé docker-compose afin de configurer tous les serveurs du services internes d'une traite. De plus, docker-compose permet la configuration de réseau, ce qui est nécessaire pour l'adressage réseau des adresses IP privées du réseau interne.

Pour l'adressage réseau, veuillez voir l'analyse du prototype: [Ici](https://github.com/BaptisteBemel/admin2-EPHEC/wiki/Analyse-Prototype)

Pour chaque service, il faut build le Dockerfile du service en le localisant dans le docker-compose.yml, entrer les ports nécessaires pour ce service et localiser les fichiers nécessaires à la création de l'image par le Dockerfile. 

Il faut aussi entrer l'adresse IP privée du serveur et donner un nom au conteneur.
Enfin, une fois les informations des services entrées, il faut préparer le réseau interne en définissant les différents sous-réseaux, leurs masques de sous-réseau et leurs passerelles.

Quand le docker-compose.yml est fini, il suffit de le faire tourner avec la commande:

`docker-compose up -d`

Ce qui génèrera les images des différents services. Ceux-ci peuvent maintenant être envoyer vers dockerhub puis installer sur les serveurs.

