### Introduction 
Suite à l'analyse concernant les services internes, l'implémentation d'un `résolveur DNS` (-récursif est un serveur DNS qui répond à la requête et recherche le serveur de noms faisant autorité ou un cache de DNS contenant le résultat de la requête), un `SOA` (Lors d'un transfert de zone DNS, nous envoyions des enregistrements DNS d'un serveur principal vers une version secondaire. Nous enverrons d'abord l'enregistrement DNS SOA), de `postes utilisateurs` et un `samba serveur`.  

Plus d'informations sur l'analyse des services internes : [ici](https://github.com/BaptisteBemel/admin2-EPHEC/wiki/Analyse-Services-Internes).  

## Organisation des configurations

### Arborescence Services Internes
```
/
├── FileServer
│   ├── Dockerfile
│   └── conf
│       └── smb.conf
├── PostesUtil
│   ├── commerciaux
│   │   └── Dockerfile
│   ├── direction
│   │   └── Dockerfile
│   └── secretariat 
│       └── Dockerfile
├── Resolveur
│   ├── conf
│   │    ├── named.conf
│   │    ├── named.conf.local
│   │    └── named.conf.options
│   └── Dockerfile
├── SOA Interne
│   ├── conf
│   │    ├── named.conf
│   │    ├── named.conf.default-zones
│   │    ├── named.conf.local
│   │    └── named.conf.options
│   ├── zones
│   │   └── db.intra
│   └── Dockerfile
└── docker-compose.yml 
```

* **`docker-compose.yml`** : [**fichier source**](https://github.com/BaptisteBemel/admin2-EPHEC/blob/main/services_internes/docker-compose.yml).  

```
version: "2.2" # optional since v1.27.0

services:
  soainterne:
    build:
      context: ./SOA Interne
      dockerfile: Dockerfile
    networks:
      local_network:
        ipv4_address: 192.168.0.2
    ports:
      - "53:53/tcp"
      - "53:53/udp"
    volumes:
      - ./SOA Interne/conf/named.conf:/etc/bind/named.conf
      - ./SOA Interne/conf/named.conf.options:/etc/bind/named.conf.options
      - ./SOA Interne/conf/named.conf.local:/etc/bind/named.conf.local
      - ./SOA Interne/zones/db.intra:/etc/bind/zones/db.intra
    container_name: soaInterne

  resolver:
    build:
      context: ./Resolveur
      dockerfile: Dockerfile
    networks:
      local_network:
        ipv4_address: 192.168.0.5
    volumes:
      - ./SOA Interne/conf/named.conf:/etc/bind/named.conf
      - ./SOA Interne/conf/named.conf.options:/etc/bind/named.conf.options
      - ./SOA Interne/conf/named.conf.local:/etc/bind/named.conf.local
    container_name: resolver
...
```
**`docker-compose.yml`** est le fichier YAML définissant les services, les réseaux et les volumes pour la création du container sur docker. Il contient notamment les ports ouverts, les volumes (ils sont le mécanisme préféré pour la persistance des données générées et utilisées par le conteneur Docker), les différentes adresses IP correspondant aux départements de l'entreprise WoodyToys, le résolveur et enfin le file serveur SAMBA.

* **`smb.conf`** : [**fichier source**](https://github.com/BaptisteBemel/admin2-EPHEC/blob/main/services_internes/FileServer/conf/smb.conf).  
```
[global]
   server string= SambaServer
   workgroup = Woodytoys
   hosts allow = 192.168.1.0/24
   log file = /var/log/samba/log.%m
   server role = standalone server
   usershare allow guests = yes

[home]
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
    path = /commerciaux
    guest ok = no
    force group = commericaux
    create mask = 0664
    force create mask = 0644
    directory mask = 0777
    force directory mode = 0777
    writeable = yes
...
```
**`File server SAMBA`**
Une des méthodes les plus courantes pour mettre Ubuntu et Windows en réseau est de configurer `Samba` en serveur de fichiers. Cette section décrit l'installation d'un serveur Samba afin de partager des fichiers avec des clients Windows. Le serveur est configuré pour partager des fichiers avec n'importe quel client sur le réseau interne de l'entreprise Woodytoys.

* **`Postes utilisateurs dockerfiles`** : [**fichier source**](https://github.com/BaptisteBemel/admin2-EPHEC/tree/main/services_internes/PostesUtil). Exemple avec le poste utilisateur `commerciaux`.

```
FROM ubuntu:latest

RUN apt update -y && apt upgrade -y
RUN apt-get install -y mutt dnsutils iputils-ping net-tools nano smbclient cifs-utils

RUN mkdir -p /mnt/sambaFolder/commerciaux
RUN mkdir -p /mnt/sambaFolder/commun
```
Les `postes utilisateur` représentent les employés par département afin de faciliter la communication et le transfert de fichiers entre ceux-ci. L'exemple ci-dessus montre le le code source du dockerfile pour les commerciaux mais il existe également un poste direction et secrétariat.

* **`Résolveur récursif`** : [**fichier source**](https://github.com/BaptisteBemel/admin2-EPHEC/tree/main/services_internes/Resolveur).   
Un résolveur récursif est un serveur DNS qui répond à la requête et recherche le serveur de noms faisant autorité ou un cache de DNS contenant le résultat de la requête. Les fichiers de configurations sont similaires à ceux du service dns / BIND9, nous retrouvons un named.conf, un named.conf.local et named.conf.local.

```
├── Resolveur
│   ├── conf
│   │    ├── named.conf 
│   │    ├── named.conf.local
│   │    └── named.conf.local
│   └── Dockerfile
```
**named.conf** établit le serveur en tant que serveur de noms maître, esclave ou cache uniquement. Il précise également les zones sur lesquelles le serveur a autorité et les fichiers de données qu'il doit lire pour obtenir ses données.  

* **`SOA Interne `** : [**fichier source**](https://github.com/BaptisteBemel/admin2-EPHEC/tree/main/services_internes/SOA%20Interne).   
Le SOA (Start Of Authority) interne est un serveur qui fait autorité sur la zone. Il s’agit d’un serveur contenant la correspondance entre adresses IP et noms de domaine pour la zone correspondante. Il ne renverra donc sur aucun serveur s’il reçoit une requête, contrairement au résolveur DNS.
Les fichiers de configurations sont similaires à ceux du service dns / BIND9, nous retrouvons un named.conf, un named.conf.local, named.conf.default-zones et named.conf.options.
Le code source de la zone `db.intra` se trouve [**ici**](https://github.com/BaptisteBemel/admin2-EPHEC/blob/main/services_internes/SOA%20Interne/zones/db.intra).

## Maintenance

### Modification du service DNS 

### Mise à jour

## Troubleshooting

## Erreurs fréquentes

## Sources
