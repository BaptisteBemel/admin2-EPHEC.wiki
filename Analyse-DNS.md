# Besoins techniques

L'entreprise WoodyToys a pour objectif d'avoir un site web interne et des sites web en lignes accessibles par leur postes. La mise en place d'un serveur DNS externe (SOA) autoritaire sur le sous domaine mes-b du domaine ephec-ti.be.

Pour ce faire, il faut :

Un serveur dns qui fera office de SOA interne et externe et d'un résolveur.

# Identification et comparaison des solutions possibles
## Descriptif des solutions possibles
* BIND9 : Bind9 est un logiciel libre et Opensource. Possède comme options le DNSSEC, prend en charge IPV6 et permet de limiter le taux de réponse (RLL) et enfin. De plus, il est multiplateforme.
* Unbound : Unbound est un logiciel de résolution DNS gratuit et Open Source, possède comme option le DNS-over-TLS, multiplateforme fonctionne aussi bien sur Windows que Linux et ne peut être utilisé que comme serveur de noms récursif.
* PowerDNS: PowerDNS est un logiciel gratuit et OpenSource, Prend en charge IPv4 et IPv6, UDP / TCP, répond aux besoins petits et grands client. PowerDNS offre des performances de résolution de domaine très élevées.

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

L'avantage de BIND9, c'est que c'est le logiciel DNS le plus utilisé, ce qui rend sa documentation et ses réponses aux demandes d'aides beaucoup plus fournies que les autres alternatives. Etant encore en apprentissage, je risque d'être souvent confronté à la DOC et à des problèmes. C'est donc un avantage à ne pas négliger sans oublier qu'il répond parfaitement à nos besoins. Il permet de définir qui à accès à quelles informations via les access-lists, il sert de SOA interne et externe + résolveur.


# Eléments de configuration
- [ ] Installation de Bind9 sur le serveur
- [ ] Configurer correctement le fichier named.conf
- [ ] Configurer le fichier de zone du réseau (mes-b.ephec-ti.be)
- [ ] Mettre le serveur DNS sur un container Docker

# Références
* https://stackshare.io/stackups/bind9-vs-powerdns
* https://computingforgeeks.com/bind-vs-dnsmasq-vs-powerdns-vs-unbound/
* https://www.gdm-pixel.fr/tutoriel/configurer-son-dns/
* https://korben.info/installer-serveur-dns-unbound.html
* https://doc.ubuntu-fr.org/bind9#:~:text=Le%20serveur%20BIND9%20est%20configur%C3%A9,conf.
* https://bind9.readthedocs.io/en/latest/introduction.html
