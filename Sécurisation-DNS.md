## Identification des risques

### Interception des paquets : messages uniques non authentifiés  
  - L'attaque de l'homme du milieu (HDM) ou **`man-in-the-middle attack (MITM)`** a pour but d'intercepter les communications entre deux entités, sans que ni l'une ni l'autre ne puisse se douter que le canal de communication a été compromis.  
  - Réponses falsifiés
    - **`Phishing`** : lors de l'envoi d'une réponse contenant l'adresse IP du site falsifié. Ainsi le fraudeur peut récupérer des informations personnelles de sa victime dans le but d'usurper l'identité de la personne.   
    
      **Solutions :** 
      - Mettre à jour les serveurs DNS.
      - Configurer le serveur DNS pour qu'il ne résolve directement que les noms des machines du domaine sur lequel il a autorité.
      - Limiter le cache et vérifier qu'il ne garde pas les enregistrements additionnels.
---

### Corruption des données d'un serveur
  - **`Cache poisoning`** : c'est une technique permettant de leurrer les serveurs DNS afin de leur faire croire qu’ils reçoivent une réponse valide à une requête qu’ils effectuent, alors qu’elle est frauduleuse.

  **Solutions :** Les meilleures méthodes pour empêcher une attaque par empoisonnement du cache DNS incluent la mise à jour régulière du programme et la suppression régulière des caches DNS des machines et des systèmes réseau.

---

### Déni de service
  - **`Les attaques DDoS`** se produisent généralement à l’aide d’un botnet (explications : [botnet](https://www.kaspersky.fr/resource-center/threats/botnet-attacks)). L’attaquant utilise un réseau d’ordinateurs infectés par des logiciels malveillants pour envoyer de grandes quantités de trafic vers une cible, comme un serveur. Le but est de surcharger la cible et de ralentir ou de l’écraser.

---

### DNS ID spoofing

L'objectif de cette attaque est de rediriger des internautes (à leur insu) vers des sites pirates. Pour la mener à bien, le pirate utilise des faiblesses du protocole DNS et/ou de son implémentation au travers des serveurs de nom de domaine.

---

## Contre-mesures contrant les risques identifiés et justifications

### DNSSEC   
**`DNSSEC`** permet de sécuriser l'authenticité de la réponse DNS. Lorsque le navigateur envoie une requête, celle-ci revient avec une clé d'authentification qui atteste que l'IP renvoyée est la bonne. L'utilisateur est alors assuré d'accéder au bon site lorsqu'il reçoit une IP validée par DNSSEC. Si un hacker tente de modifier la table contenue dans le serveur DNS protégé par DNSSEC, ce dernier refuse ses requêtes, l'information envoyée n'étant pas signée.  

**Configuration : plus d'info : [ref](https://blog.apnic.net/2019/05/23/how-to-deploying-dnssec-with-bind-and-ubuntu-server/)**.

La première étape consiste à modifier le fichier de configuration **`named.conf.options`** afin d'activer le service DNSSEC. Pour ce faire il faut y ajouter les lignes suivantes dans ce même fichier.  
- _Source configuration named.conf : [ref](https://blog.apnic.net/2019/05/23/how-to-deploying-dnssec-with-bind-and-ubuntu-server/)._

```
allow-transfer { 
	none;
};

dnssec-enable yes;
dnssec-validation auto;
```

La deuxième étape consiste à générer des clés **`KSK (Key Signing Key)`** et **`ZSK (Zone Signing Key)`** dans bind.  
 - _Source configuration keys : [ref](https://www.geeksforgeeks.org/dnssec-keygen-command-in-linux-with-examples/#:~:text=dnssec%2Dkeygen%20command%20is%20used,authentication%20for%20the%20DNS%20data.)._
```
dnssec-keygen -a RSASHA256 -b 2048 -f KSK mes-b2.ephec-ti.be
dnssec-keygen -a RSASHA256 -b 1024 mes-b2.ephec-ti.be
```

Pour plus d'information concernant les clés KSK : [https://csrc.nist.gov/glossary/term/key_signing_key](https://csrc.nist.gov/glossary/term/key_signing_key) et les clés ZSK : [https://csrc.nist.gov/glossary/term/zone_signing_key](https://csrc.nist.gov/glossary/term/zone_signing_key).

La prochaine étape consiste à indiquer au fichier de zone quelles sont les clés publiques qui viennent tout juste d'être créées.  
Pour ce faire nous devons rajouter ces deux lignes de code à la fin de la configuration : 

```
$INCLUDE /etc/bind/Kmes-b2.ephec-ti.be.+008+27420.key
$INCLUDE /etc/bind/Kmes-b2.ephec-ti.be.+008+06685.key
$INCLUDE /etc/bind/db.mes-b2.signed
```

La prochaine étape consiste à signer la zone : pour ce faire nous devons utiliser la commande **`dnssec-signzone`**.
- _Source configuration signature : [ref](https://www.bortzmeyer.org/4033.html)._

```
dnssec-signzone -o mes-b2.ephec-ti.be -N INCREMENT -t -k <KSK.key> db.mes-b2 <ZSK.key>
```

La commande va générer un fichier signé du fichier de zone. Il faut donc le référer à la place de l'ancien dans le fichier de configuration bind :

```
nano named.conf.local
```

```
zone "mes-b2.ephec-ti.be" IN {
   type master;
   file "db.mes-b2.signed";
}
```

Lorsque toutes ces modifications ont été effectuées, il suffit de redémarrer le container qui va redémarrer le service DNS. 
```
docker restart container
```

Afin de vérifier que le DNSSEC soit bien implémenté :
```
dig DNSKEY mes-b2.ephec-ti.be +multiline
dig DNSKEY mes-b2.ephec-ti.be +noadditional +dnssec +multiline
```

### Désactiver le transfert de zone
Cette précaution de sécurité permet d'éviter un quelconque envoi des fichiers de zones à un autre serveur.  
- _Pour ce faire :_    
On ajoute la commande `allow-transfer { none; }` dans le fichier `named.conf.options`. Cette commande disable le transfert de fichiers de zone.

### Cacher la version de BIND installée sur le serveur
Cette précaution de sécurité permet d'entraver les recherches de failles sur le serveur.  
- _Pour ce faire :_   
On ajoute `version "unknown"`; dans le fichier `named.conf.options` ce qui va camoufler la version de Bind installée sur le serveur. 

```
dig +short @mes-b2.ephec-ti.be version.bind txt chaos
Output : 'unknown'
```

### Architecture DNS sécurisée 
Une forme de sécurité pour le service DNS est d'implémenter une architecture sécurisée. En voici un exemple :  

![alt tag](https://github.com/Mathis-Dory/projet-admin/blob/main/Architecture_DNS_s%C3%A9curis%C3%A9e.png) 

## Sources

- https://www.icann.org/resources/pages/dnssec-what-is-it-why-important-2019-03-20-fr
- https://docs.ovh.com/fr/domains/securiser-votre-domaine-avec-dnssec/#:~:text=Pour%20cela%2C%20dans%20le%20cadre,vous%20devrez%20valider%20la%20modification.
- https://docs.gandi.net/fr/noms_domaine/utilisateurs_avances/dnssec.html#:~:text=Pour%20activer%20cette%20option%2C%20rendez,ce%20service%20sur%20votre%20domaine.
- https://csrc.nist.gov/glossary/term/key_signing_key
- https://csrc.nist.gov/glossary/term/zone_signing_key
- https://docs.plesk.com/fr-FR/onyx/reseller-guide/g%C3%A9rer-des-sites-web/sites-web-et-domaines/domaines-et-dns/configurer-dnssec-pour-un-domaine.76433/
- https://www.afnic.fr/wp-media/uploads/2021/01/afnic-dnssec-howto-fr-v2.pdf
- https://www.skyminds.net/serveur-dedie-mettre-en-place-dnssec-pour-securiser-les-dns-du-domaine/


