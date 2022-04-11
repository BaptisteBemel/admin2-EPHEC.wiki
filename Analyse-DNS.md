# Besoins techniques
L'entreprise WoodyToys voudrait que ses postes puissent accéder au site web internes et à leurs sites web en lignes. Pour ce faire nous allons devoir mettre en place un serveur DNS externe (SOA) qui ai autorité sur le sous-domaine de wtl1-3 du domaine ephec-ti.be

Pour ce faire, il faut :

Un serveur disposant d'une connection à internet,
Un logiciel DNS

# Identification et comparaison des solutions possibles
## Descriptif des solutions possibles
* BIND9 : Bind9 est un logiciel libre et Opensource. Possède comme options le DNSSEC, prend en charge IPV6 et permet de limiter le taux de réponse (RLL) et enfin.
* Unbound : Unbound est un logiciel de résolution DNS gratuit et Open Source, Possède comme option le DNS-over-TLS, multiplateforme fonctionne aussi bien sur Windows que Linux et ne peut être utilisé que comme serveur de noms récursif.
* PowerDNS: PowerDNS est un logiciel gratuit et OpenSource, Prend en charge IPv4 et IPv6, UDP / TCP, Peut répondre à la fois aux besoins petits et grands client et Grâce à l'utilisation de techniques de programmation intelligentes, PowerDNS offre des performances de résolution de domaine très élevées.
* Dnsmasq : Dnsmasq est un logiciel qui permet de faire du DNS et DHCP sur les petits réseaux, fournit un support IPv6 complet, Il est conçu pour être léger et avoir un faible encombrement et posséde DNSSEC.

# Identification et comparaison des solutions possibles
## Descriptif des solutions possibles
* A. Solution Bind9.
* B. Solution Unbound.
* C. Solution PowerDNS.

## Comparatif
|   | Solution  | Prix par an  | Taille | Backup  | Particularités | Utilisation | Protocol utilisé | Source |
|---|---|---|---|---| --- | --- | --- | --- |
| A  | PostFix  |  Gratuit & Opensource | 4,4MB | Backup MX | Rapide, admin friendly, documentation en français | Mail Transfer Agent | SMTP : 25 & 587 | https://fr.wikipedia.org/wiki/Postfix http://www.postfix.org/start.html https://dade2.net/7-best-linux-mail-servers/ |
|  B |  Exim |  Gratuit & Opensource | 1,8MB  | Backup MX  |  Flexibilité  | Mail Transfer Agent | SMTP 25 | https://dade2.net/7-best-linux-mail-servers/ https://www.exim.org/ |
|   C|  Sendmail | Gratuit & Opensource  | 2,1 MB|  Backup MX   | Très critiqué pour sa lenteur, sa complexité et sa maintenance difficile | Mail Transfer Agent | SMTP 25 | https://dade2.net/7-best-linux-mail-servers/ https://fr.wikipedia.org/wiki/Sendmail |


