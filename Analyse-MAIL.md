
# Besoins techniques
Chaque employé doit posséder une adresse mail suivant le format _nom.prenom@woodytoys.be_.
L'entreprise doit elle posséder 2 adresses génériques à savoir:

* contact@woodytoys.be -> redirigé chez la secrétaire
* b2b@woodytoys.be -> redirigé chez les commerciaux

Les employés doivent pouvoir consulter leur courrier électronique ( service de stockage mail ) et en envoyer depuis un client mail classique donc hors web.
Ils doivent également pouvoir utiliser leurs mail lors d'un déplacement hors usine (On doit pouvoir joindre le serveur DNS de l'entreprise en externe).

Nous allons donc devoir mettre en place 2 serveurs (Mail Transfert Agent & Mail Delivery Agent):

* 1 serveur pour l'envoie des mails.
* 1 serveur pour le stockage et réception des mails.

# Identification et comparaison des solutions possibles
## Descriptif des solutions possibles
* A. Solution PostFix : fondé par Google.
* B. Solution Exim : fondé par l'université de Cambridge.
* C. Solution SendMail : service le plus ancien.
* D. Solution Dovecot : service développé plus récemment avec de bonnes performances et une bonne sécurité.
* E. Solution Procmail : service largement utilisé dans les systèmes UNIX.
## Comparatif
|   | Solution  | Prix par an  | Taille | Backup  | Particularités | Utilisation | Protocol utilisé | Source |
|---|---|---|---|---| --- | --- | --- | --- |
| A  | PostFix  |  Gratuit & Opensource | 4,4MB | Backup MX | Rapide, admin friendly, documentation en français | Mail Transfer Agent | SMTP : 25 & 587 | https://fr.wikipedia.org/wiki/Postfix http://www.postfix.org/start.html https://dade2.net/7-best-linux-mail-servers/ |
|  B |  Exim |  Gratuit & Opensource | 1,8MB  | Backup MX  |  Flexibilité  | Mail Transfer Agent | SMTP 25 | https://dade2.net/7-best-linux-mail-servers/ https://www.exim.org/ |
|   C|  Sendmail | Gratuit & Opensource  | 2,1 MB|  Backup MX   | Très critiqué pour sa lenteur, sa complexité et sa maintenance difficile | Mail Transfer Agent | SMTP 25 | https://dade2.net/7-best-linux-mail-servers/ https://fr.wikipedia.org/wiki/Sendmail |
|   D|  Dovecot| Gratuit & Opensource  | 2,1 MB| Doveadm backup  | Hautes performances, admin friendly et bonne sécurité |  Mail Delivery Agent | IMAP : 143, POP3 : 110, IMAPS : 993, POP3S : 993 | https://www.dovecot.org/ https://fr.wikipedia.org/wiki/Dovecot https://guide.ubuntu-fr.org/server/dovecot-server.html |
|   E|  Procmail| Gratuit & Opensource  | 226 KB| les mails sont redirigés vers Mail/user  | Stable mais n'est plus maintenu depuis 2001 |  Mail Delivery Agent | POP3 : 110 , IMAP : 143 | https://fr.wikipedia.org/wiki/Procmail#:~:text=procmail%20est%20un%20agent%20de,%2C%20filtrer%20par%20exp%C3%A9diteur%2C%20etc http://www.linux-france.org/article/appli/procmail.html |
			
## Choix, descriptif précis et justification de la solution
En ce qui concerne le MTA nous allons partir sur Postfix car ce service est le plus répandu. De plus, la documentation en français nous sera d'une grande utilité surtout qu'il est connu pour être admin friendly. Le fait que le service soit géré par Google nous montre également un certains sérieux dans ce service et il nous assure une certaine qualité. Il est plus lourd que ses concurrents mais la différence n'est pas suffisamment grande pour être un réel obstacle. De plus, PostFix est compatible avec le MDA choisi ci dessous.

Suite à l'analyse, la solution la plus adaptée pour le MDA semble être Dovecot car cette solution propose de nombreux avantages pour un poid de seulement 2,1 Mb. De plus, cette solution est l'une des plus récentes et elle est régulièrement mise à jour. La documentation est en anglais mais elle est très claire et compréhensible. Cette solution fait partie des serveurs IMAP les plus performants tout en conservant les formats standarts mbox et Maildir. Dovecot est optimisé car il possède uniquement le nécessaire pour le client : rien de plus, rien de moins. De plus, cette solution est capable de gérer certaines erreurs par elle même. La maintenance est très facile car les messages d'erreurs ont été adaptés afin d'être le plus admin friendly possible. Dovecot se veut flexible avec une migration des données facile depuis des serveurs IMAP et POP3 existants. De plus, cette solution se vente d'être sécurisée car elle est prête à offrir 1000€ aux personnes qui y trouveront des failles de sécurité. Pour finir de nombreux plugins sont disponibles afin d'améliorer la solution tel qu'un service de backup propre à Dovecot: Doveadm backup.

Ce sont pour ces différentes raisons que nous allons travailler avec ces services qui se veulent fiables, simples, puissants et flexibles.

Lien de la documentation dovecot: https://doc.dovecot.org/

Lien de la documentation postfix : http://x.guimard.free.fr/postfix/

## Eléments de configuration
### Pour installer Postfix, voici les étapes qu'il faudra suivre :
- [ ] S'assurer que le service DNS est fonctionnel.
- [ ] Ajouter le serveur MX pour le DNS dans le SOA.
- [ ]  Installer Postifx puis le configurer en tant que serveur SMTP ou SMTPS pour le chiffrement.
- [ ]  Installer Dovecot et le configurer en tant que serveur POP3 et IMAP voir POP3S et IMAPS pour le chiffrement.
- [ ]  Attribuez une adresse mail à chaque employé.
- [ ]  Créer les addresses contact@woodytoys.be et b2b@woodytoys.be.
- [ ]  Vérifier que les emails soient consultables depuis l'entreprise et depuis l'extérieur.
- [ ]  Vérifier que l'on peut envoyer un email depuis l'entreprise et depuis l'extérieur.

Configurer PostFix avec Dovecot : https://guide.ubuntu-fr.org/server/postfix.html