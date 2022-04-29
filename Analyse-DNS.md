# Besoins techniques

L'entreprise WoodyToys a pour objectif d'avoir un site web interne et des sites web en lignes accessibles par leur postes. La mise en place d'un serveur DNS externe (SOA) autoritaire sur le sous domaine mes-b du domaine ephec-ti.be.

Pour ce faire, il faut :

Un serveur disposant d'une connection à internet, un logiciel DNS.

# Identification et comparaison des solutions possibles
## Descriptif des solutions possibles
* BIND9 : Bind9 est un logiciel libre et Opensource. Possède comme options le DNSSEC, prend en charge IPV6 et permet de limiter le taux de réponse (RLL) et enfin.
* Unbound : Unbound est un logiciel de résolution DNS gratuit et Open Source, possède comme option le DNS-over-TLS, multiplateforme fonctionne aussi bien sur Windows que Linux et ne peut être utilisé que comme serveur de noms récursif.
* PowerDNS: PowerDNS est un logiciel gratuit et OpenSource, Prend en charge IPv4 et IPv6, UDP / TCP, Peut répondre à la fois aux besoins petits et grands client et Grâce à l'utilisation de techniques de programmation intelligentes, PowerDNS offre des performances de résolution de domaine très élevées.

## Comparatif
|Critères | Bind9 | PowerDNS  | Unbound |
|---|---|---|---|
|Fonctionnalités| SOA/RESOLVEUR |  SOA/RESOLVEUR/DNSDIST | SOA/RESOLVEUR |
|Popularité| Logiciel DNS le plus répandu |  Assez populaire | Assez populaire  |
|Prix|  Gratuit | Gratuit  | Gratuit |
|Sécurité| DNSSEC | DNSSEC | DNSSEC |
|Documentation|  Documentation très fournie | Documentation très fournie | Documentation fournie |
|Plateforme|  Multiplateforme | LINUX | Multiplateforme |

## Notre choix
Pour notre projet, notre choix se portera sur Bind9. Il répond bien à nos demandes et propose de nombreuses fonctionnalités pour le DNS.

L'avantage de BIND9, c'est que c'est le logiciel DNS le plus utilisé, ce qui rend sa documentation et ses réponses aux demandes d'aides beaucoup plus fournies que les autres alternatives. Etant encore en apprentissage, je risque d'être souvent confronté à la DOC et à des problèmes. C'est donc un avantage à ne pas négliger sans oublier qu'il répond parfaitement à nos besoins. 

# Eléments de configuration
- [ ] Identifier les différentes machines dont le nom doit être traduit ainsi que rechercher leurs adresses IP
- [ ] Installation d'un serveur Bind
- [ ] Création du fichier de zone pour la zone du NS
- [ ] Communiquer la configuration pour la délégation à l'administrateur de la zone parente
- [ ] Modification de bind.conf pour répondre que aux requêtes concernés et écouter que les ports udp/tcp 53
- [ ] Sécuriser l'accès au serveur
- [ ] Communication à l'hébergeur de la zone parent le record ressource du serveur NS

# Références
* https://stackshare.io/stackups/bind9-vs-powerdns
* https://computingforgeeks.com/bind-vs-dnsmasq-vs-powerdns-vs-unbound/
* https://www.gdm-pixel.fr/tutoriel/configurer-son-dns/
* https://korben.info/installer-serveur-dns-unbound.html
* https://doc.ubuntu-fr.org/bind9#:~:text=Le%20serveur%20BIND9%20est%20configur%C3%A9,conf.
