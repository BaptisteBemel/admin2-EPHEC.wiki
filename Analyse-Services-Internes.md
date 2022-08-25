# Besoins techniques
Pour implémenter les services internes seront nécessaires:
Le réseau interne se divise en deux sous-réseaux principaux : 
* Trusted zone : C’est là où se trouve les serveurs qui ne doivent être accessible que depuis le réseau interne de l’entreprise. 
* LAN : Ce sous-réseau est à nouveau divisé en sous-réseaux. On y retrouve les différents départements de l’entreprise. A savoir : La direction, les commerciaux, la comptabilité, le secrétariat, le hangar et l’atelier. Chaque sous-réseau de la LAN a 30 IP disponibles pour les différents appareils connectés. Parmi ceux-ci, les postes clients des employés de l’entreprise. 

Les postes clients doivent avoir accès à internet ainsi qu’aux serveurs situés dans la Trusted zone et notamment le serveur de fichier sur lequel se base le cloud interne de l’entreprise. 
Pour ce service, il faut donc implémenter :
* SOA interne pour gérer la zone intra.mes-b2.ephec-ti.be
* Résolveur pour gérer les requêtes DNS
* Serveur de fichier pour la mise en place d’un cloud interne

# Identification et comparaison des solutions possibles
Pour le DNS interne:
* Bind9: La nouvelle version de Bind est gratuite, open-source et un DNS très largement utilisé. Il permet la configuration du SOA et du résolveur et comprend des fonctionnalités de sécurité tel TSIG et DNSSEC. Il supporte IPv6 et permet de limiter le taux de réponse.
* PowerDNS: C'est un DNS puissant avec des options de sécurité, de monitoring et supporte IPv6. 
* unbound: Unbound est un résolveur DNS open-source et gratuit. Il comprend des options pour la sécurité et la confidentialité. Il n'est pas utilisable pour un serveur SOA.
* dnsmasq: Dnsmasq est un DNS léger qui gère aussi TFTP, PXE et DHCP ce qui lui permet de faire de l'automatisation de réseaux. Il comprend un petit cache pour répondre au requêtes DNS sinon il doit transférer la requête à un autre serveur DNS.

Pour le serveur de fichiers:

Pour le choix d'une technologie pour un serveur de fichiers, il existe des possibilités très différentes les unes des autres en voici quelques unes:


* Filezilla: C'est gratuit et open-source. Filezilla utilise la technologie FTP. L'outil implémente aussi la possibilité d'utiliser des protocoles sécurisés. Le serveur doit tourner sous Windows.
* Samba: C'est un logiciel gratuit et open-source qui utilise le protocole SMB/CIFS. Ca permet la compatibilité entre les machines Windows et Linux et il est possible d'avoir pour serveur Samba un serveur Linux.
* Cerberus FTP: C'est un ancien serveur FTP, toujours d'actualité, qui permet la connection avec un active Directory ou LDAP et utilise les protocoles FTP, SFTP et HTTPS. Il ne peut être installé que sur un serveur Windows.
* OneDrive: OneDrive est une solution privée et payante. Ca permet l'accès à ses fichiers via un client connecté à internet. Le serveur est hébergé par la plateforme.
* OpenMediaVault: C'est un NAS (Network Attached Software) open-source et gratuit. Basé sur debian, ce système d'exploitation est fait pour fonctionner comme serveur de fichier. Il comprend les technologies FTP, SFTP, SMB/CIFS et d'autres encore.

## Choix, descriptif précis et justification de la solution
DNS: 

Notre choix s'est tourné vers Bind9. L'intranet ayant besoin d'un petit SOA et d'un résolveur, Bind9 permet de s'occuper des deux services. Sa gratuité, ses options et son importante communauté sont aussi un plus qui facilite la mise en place, l'amélioration et la maintenance du service DNS interne. De plus, comme Bind9 est à la fois adapté pour les services internes et pour le SOA externe, la maintenance des services DNS interne et externe se voit facilitée par sa similarité.

Serveur de fichier: 

Pour le serveur de fichiers, nous utiliserons Samba. Le protocole SMB/CIFS convient au besoins du client et la compatibilité entre les machines Windows et Linux avec la possibilité de configurer le serveur Samba sur un serveur Linux est tout à fait adapté à l'environnement du réseau.

# Eléments de configuration
- Configuration du SOA Interne: 

Mise en place d'un serveur Bind9: Configuration des fichiers de configuration "named.conf", "named.conf.local", "named.conf.options" et du fichier de zone locale "db.intra" qui gère la zone "intra.mes-b2.ephec-ti.be".

- Configuration du résolveur:

Mise en place d'un serveur Bind9: Configuration des fichiers de configuration "named.conf", "named.conf.local", "named.conf.options". 
- Configuration du serveur de fichiers Samba:

Paramétrage du fichier smb.conf
- Configuration de l'adressage réseau:

Suivant le schéma réseau, configuration du réseau interne 
- Configuration des postes utilisateurs:

Installation de outils nécessaires. 

# Références
https://computingforgeeks.com/bind-vs-dnsmasq-vs-powerdns-vs-unbound/

https://geekflare.com/fr/ftp-server-software/

https://www.microsoft.com/fr-be/microsoft-365/onedrive/onedrive-for-business

https://www.openmediavault.org/

https://www.techno-science.net/definition/1460.html
