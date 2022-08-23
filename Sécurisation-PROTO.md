## Identification des risques

### Attaque par déni de service 
Une attaque par déni de service va submerger les ressources d'un systèmes afin que ce dernier ne puisse pas répondre aux demandes du service. Une attaque DDoS vise elle aussi les ressources d'un système, mais est lancée à partir d'un grand nombre d'autres machines hôtes infectées par un logiciel malveillant contrôlé par l'attaquant.

A la différence des attaques qui permettent à un attaquant d'obtenir ou de faciliter des accès, le déni de service ne procure pas d'avantage direct aux attaquants. L'idée est par exemple de mettre hors service les serveurs d'un concurrent potentiel et ainsi avoir le monopole sur une courte / longue durée.

Il existe différents type d'attaques DoS et DDoS ; les plus courantes sont les attaques `SYN flood`, les attaques `par rebond`, les `botnets`, ...

---

### Interception des paquets : messages uniques non authentifiés : Man in the Middle
L'attaque de l'homme du milieu (HDM) ou man-in-the-middle attack (MITM) a pour but d'intercepter les communications entre deux entités, sans que ni l'une ni l'autre ne puisse se douter que le canal de communication a été compromis.
Dans ce type d'attaque l'attaquant va donc détourner une session entre un client de confiance et un serveur réseau. L'ordinateur attaquant substitue son adresse IP au client de confiance pendant que le serveur poursuit la session, croyant qu'il communique avec le client. L'attaque pourrait se dérouler ainsi :

  - Un administrateur réseau se connecte à la base de données afin d'ajouter certains produits.
  - L'attaquant (se trouvant entre l'ordinateur et le serveur de base données, prend le contrôle de l'ordinateur .
  - L'ordinateur déconnecte l'administrateur du serveur.
  - L'ordinateur remplace l'adresse IP de l'administrateur par sa propre adresse IP et son propre nom de domaine et usurpe les numéros de séquence de l'administrateur.
  - L'ordinateur de l'attaquant poursuit le dialogue avec le serveur, le serveur croit qu'il communique toujours avec le client.
  - Il va donc pouvoir récupérer toutes sortes d'informations concernant les produits, les noms / prénoms / mots de passe de tous les utilisateurs / clients, ...

---

### Attaque par brute force
Une attaque par brute force est une tentative visant à craquer un mot de passe ou un nom d'utilisateur, ou encore la clé utilisée pour chiffrer un message, via un processus d'essais et d'erreurs pour, en fin de compte, espérer deviner juste. Cette attaque est très connue pour son efficacité. 

Les pirates ont mis au point des outils afin de récupérer ce qu'ils cherchent assez rapidement, tout dépend de la complexité de la recherche. Les dictionnaires sont les outils les plus basiques et répandus. Comme son nom l'indique, une attaque par brute force inversée inverse la stratégie d'attaque en commençant par un mot de passe connu (comme les mots de passe divulgués disponibles en ligne) et recherche des millions de noms d'utilisateur jusqu'à ce qu'un correspondance soit trouvée.

---

### Malware / virus / ransomware
Le Malicious Software est conçu pour obtenir un accès à l'ordinateur de quelqu'un en le forçant à installer un logiciel. Une fois installé sur l'ordinateur cible, il peut surveiller ce à quoi l'utilisateur accède sur son ordinateur et occasionner des dégâts qui peuvent passer complètement inaperçus. Le Malware apparaît souvent sous forme de `keyloggers` (système d'espionnage de saisie), de `virus`, de `vers` ou de `spyware` (logiciel espion). 

---

## Contre-mesures contrant les risques identifiés et justifications

### DNSSEC   
**`DNSSEC`** permet de sécuriser l'authenticité de la réponse DNS. Lorsque le navigateur envoie une requête, celle-ci revient avec une clé d'authentification qui atteste que l'IP renvoyée est la bonne. L'utilisateur est alors assuré d'accéder au bon site lorsqu'il reçoit une IP validée par DNSSEC. Si un hacker tente de modifier la table contenue dans le serveur DNS protégé par DNSSEC, ce dernier refuse ses requêtes, l'information envoyée n'étant pas signée.  

**Configuration : plus d'info : [ref](https://blog.apnic.net/2019/05/23/how-to-deploying-dnssec-with-bind-and-ubuntu-server/)**.

La première étape consiste à modifier le fichier de configuration **`named.conf`** afin d'activer le service DNSSEC. Pour ce faire il faut y ajouter les lignes suivantes dans ce même fichier.  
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

- 


