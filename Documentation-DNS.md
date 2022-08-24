### Introduction 

Suite à l'analyse DNS, le choix du serveur a été porté pour BIND9 (Berkley Internet Name Daemon). C'est le serveur DNS le plus utilisé sur le WEB, spécialement sur les systèmes de type UNIX (Explication : Famille de systèmes d'exploitation multitâche et multi-utilisateur) et est devenu un standard.  

Plus d'informations sur l'analyse DNS : [ici](https://github.com/BaptisteBemel/admin2-EPHEC/wiki/Analyse-DNS).  

## Organisation des configurations

### Arborescence SOA externe
```
/
├── conf
│   ├── named.conf    
│   ├── named.conf.default-zones
│   ├── named.conf.local
│   └── named.conf.options 
├── zones_dns
│   └── db.mes-b2   
└── Dockerfile  
```

* **`db.mes-b2`**
```
;
; BIND data file for local loopback interface
;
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

; DNSSEC
$INCLUDE /etc/bind/Kmes-b2.ephec-ti.be.+008+27420.key
$INCLUDE /etc/bind/Kmes-b2.ephec-ti.be.+008+06685.key
$INCLUDE /etc/bind/db.mes-b2.signed
```

**`db.mes-b2`** fait référence au fichier de zone relié directement au fichier de configuration. Un fichier zone est un fichier en texte brut stocké dans un serveur DNS qui contient la représentation réelle de la zone et contient tous les enregistrements pour chaque domaine de la zone. Nous pouvons retrouver plusieurs enregistrements dans ce fichier : A, AAAA, CNAME, MX, SOA, NS, ...  
Autre explication du fichier de zone : le fichier de zone va reprendre tous les services du réseau ayant besoin d'un accès distant et les traduire en nom de domaine.  
Pour d'avantages d'informations concernant les enregistrements DNS : [https://www.cloudflare.com/fr-fr/learning/dns/dns-records/](https://www.cloudflare.com/fr-fr/learning/dns/dns-records/).

* **`named.conf`**
```
// This is the primary configuration file for the BIND DNS server named.
//
// Please read /usr/share/doc/bind9/README.Debian.gz for information on the
// structure of BIND configuration files in Debian, *BEFORE* you customize
// this configuration file.
//
// If you are just adding zones, please do that in /etc/bind/named.conf.local

include "/etc/bind/named.conf.options";
include "/etc/bind/named.conf.local";
include "/etc/bind/named.conf.default-zones";

```
Le fichier **`named.conf`**  inclut la configuration globale du service DNS du serveur de noms primaire. De plus, il regroupe les autres fichiers de configuration.

* **`named.conf.default-zones`**
```
// be authoritative for the localhost forward and reverse zones, and for
// broadcast zones as per RFC 1912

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
BIND9 embarque dans ce même fichier les zones forward, reverse et broadcast.  

*  **`named.conf.local`** : ce fichier contient la configuration du serveur DNS local, et c'est là que l'on déclare les zones associées au(x) domaine(s) du serveur.

* **`named.conf.options`** : ce fichier énonce toutes les options de configurations générales du serveur DNS.

## Maintenance

### Modification du service DNS 

Lorsque nous sommes dans le fichier correspondant à la configuration globale, il suffit d'aller ajouter, supprimer ou modifier des lignes de code dans ce fichier. 

* Afin de modifier la zone ou éventuellement en rajouter : aller dans le fichier **`named.conf.local`**.
```
// named.conf.local
// Do any local configuration here
//

// Consider adding the 1918 zones here, if they are not used in your
// organization
// include "/etc/bind/zones.rfc1918";

// Ajout des access list

acl internals { 51.68.190.133; 135.125.239.192; localhost; };

// Ajout de la zone l1-2.ephec-ti


zone "mes-b2.ephec-ti.be" {
       type master;
       # Changement réalisé car ajout du DNSSEC
       # file "/etc/bind/zones/db.mes-b2";
       file "/etc/bind/db.mes-b2.signed";
};

```

* Pour ajouter, supprimer ou modifier une **`RR`** (Ressource Record) il faut se rendre dans le fichier **`db.mes-b2`**. 

**Remarque importante** : lorsque certaines modifications ont été apportées aux fichiers de configuration se trouvant dans le répertoire **`/conf/`**, il faut impérativement exécuter cette série de commandes afin d'observer les changements.

```
named -g
```
**ou**
```
docker stop <nom du conteneur>
docker start <nom du conteneur>
```

### Mise à jour

Afin de mettre à jour le serveur BIND9,  l'exécution des lignes de commande suivantes est nécessaire : 

```
sudo apt update && sudo apt upgrade -y
sudo apt install bind9
```
**Remarque importante** : il est fortement conseillé de copier ses configurations dans un fichier texte avant de faire les manoeuvres !

## Troubleshooting

Différentes commandes permettent de faire du troubleshooting pour le service DNS : 

* **`dig`** permet de faire une requête à un résolveur DNS afin de vérifier qu'il répond.
* **`nmap`** permet de vérifier quels ports sont ouverts.

* **`ipconfig`** permet de : 
  * Vérifier que le client dispose d’une adresse IP, d’un masque de sous-réseau et d’une passerelle par défaut valides pour le réseau auquel il est attaché et utilisé.
  * Vérifier les serveurs DNS répertoriés dans la sortie et vérifier que les adresses IP répertoriées sont correctes.

* **`ping`** permet de vérifier que le client peut contacter un serveur DNS en exécutant une commande ping sur le serveur DNS préféré par son adresse IP.
* **`nslookup`** permet de vérifier si le serveur peut répondre aux clients DNS.
* **`curl`** permet d'aller rechercher l'HTML d'un site en fonction de l'IP ou de son URL.
* **`named-checkzone`** permet de vérifier que le fichier de zone est bien configuré. La commande renvoie OK si la configuration n'a rencontrée aucun problème. 
* **`named-checkzone [nom de zone] [nom du fichier de zone]`**.
* Vérifier les logs dans les fichiers **`queries.log`**, **`config.log`**, **`global.log`**, et enfin **`securite.log`**.

## Erreurs fréquentes

* Configurer le firewall pour permettre l'accès au port 53.
  * Lorsque le firewall est malheureusement mal configuré, il pourrait bloquer le port 53 et donc son accès.
* Des erreurs peuvent survenir lorsqu'un port est déjà utilisé par un container.
* Une mauvaise configuration des fichiers de zone peuvent provoquer des erreurs. Cela fait souvent référence à des erreurs de syntaxe (l'oubli d'un ".").

## Sources

- https://wiki.debian.org/Bind9
- https://debian-facile.org/atelier:chantier:dns-bind9-sur-wheezy
- https://qastack.fr/server/409190/how-to-properly-configure-bind-forward-zone-for-an-internal-dns-server
- http://www.linux-france.org/article/memo/dns.old/node5.html
- https://www.anthedesign.fr/hebergement-web/zone-dns/
- https://www.cloudflare.com/fr-fr/learning/dns/dns-records/
- https://wiki.debian.org/fr/Bind9MasterSlave
- https://www.installerunserveur.com/configuration-bind9





