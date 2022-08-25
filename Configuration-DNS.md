# SOA interne
* Installation sur le serveur: A partir d'un serveur ubuntu


`apt-get update -y && apt-get upgrade -y`


`apt-get install bind9 -y`

`mkdir -p /etc/bind/zones`
* Configuration du serveur
1. Fichiers de configuration:

named.conf: Reprends tous les fichiers de configuration

```include "/etc/bind/named.conf.options";
include "/etc/bind/named.conf.local";
include "/etc/bind/named.conf.default-zones";
````

named.conf.local: Localise le fichier de zone pour la zone "mes-b2.ephec-ti.be"

```zone "mes-b2.ephec-ti.be" {
    type master;
    file "/etc/bind/zones/db.mes-b2";
};
```

named.conf.options: Configure les options du serveur. Ici, le SOA interne n'autorise les requêtes que en provenance du réseau interne.

```
options {
        directory "/var/cache/bind";
        auth-nxdomain no;

        listen-on { any; };
        listen-on-v6 { none; };
        allow-query {any; };
        allow-recursion {
                none;
        };
        allow-transfer {
                none;
        };
        allow-update {
                none;
        };
};
```

named.conf.default-zones: Fichiers définissant les zone défauts

```
zone "localhost" {
        type master;
        file "/etc/bind/db.local";
};

zone "127.in-addr.arpa" {
        type master;
        file "/etc/bind/db.127";
};

zone "0.in-addr.arpa" {
        type master;
        file "/etc/bind/db.0";
};

zone "255.in-addr.arpa" {
        type master;
        file "/etc/bind/db.255";
};
```


db.mes-b2: Fichier de la zone "mes-b2.ephec-ti.be", il fait le lien entre les adresses IP des serveurs et les sous-domaines de la zone.

```
$TTL    604800
@       IN      SOA     ns.mes-b2.ephec-ti.be. admin.mes-b2.ephec-ti.be. (
                              5         ; Serial
                         604800         ; Refresh
                          86400         ; Retry
                        2419200         ; Expire
                         604800 )       ; Negative Cache TTL
;

; Name servers
mes-b2.ephec-ti.be.      IN      NS      ns.mes-b2.ephec-ti.be.

; A records for name servers
ns             IN      A       135.125.239.192


; WWW A records
@               IN      A       135.125.239.192
www             IN      A       135.125.239.192
b2b             IN      A       135.125.239.192


;mail CNAME
smtp            IN      CNAME   mail
pop3            IN      CNAME   mail
imap            IN      CNAME   mail

;MX record
mes-b2.ephec-ti.be.      IN      MX      10 mail

;mail A record
mail            IN      A    135.125.239.192



; VOIP record
_sip._udp	SRV     0       0       5060        sip 
_sip._tcp	SRV     0       0       5060        sip
sip		          IN      A	      135.125.239.192
```
# Mise en place du service
* Dans le dossier où se trouve le Docker file:

`docker build -t bind9`

* Création d'un volume

`docker volume create dnsVol`

* Démarrage du conteneur en ouvrant les ports 

`docker run -d -p 53:53/tcp -p 53:53/udp -v dnsVol:/etc/bind --name bind9Conteneur bind9`

* Test du service
L'outil dig permet le test de service DNS. Il peut être installé avec la commande: 
`apt-get install dig`

En exécutant la commande: `dig <NomDeDomaine>`, vous pouvez voir le résultat d'une requête DNS à votre serveur.

Idéalement, vous recevez au moins une réponse et un statut NOERROR.

