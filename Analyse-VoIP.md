
# Besoins techniques
Il faut établir un adressage pour le service VOIP ce qui signifie que tout les téléphones IP de l'entreprise devront avoir leur propre adresse.
Premièrement, les clients pourront contacter le bureau de la secrétaire à l'adresse contact@woodytoys.be. Il faut donc que le service soit accessible via internet. En 2ème lieu, les employés doivent être capable de communiquer au sein même de l'entreprise en utilisant ce service tant sur place que en déplacement. Il est possible de voir cette organisation de la façon suivante:

* Les ouvriers disposent d'un poste téléphonie IP afin de communiquer avec les autres départements.
* La secrétaire est capable de contacter n'importe qui via un soft phone sur son ordinateur.
* Le service comptable est divisé en 2 bureaux. Ce département dispose d'un numéro unique qui redirigera les appels vers le premier comptable disponible. Ce département possède également un numéro par bureau. Ils sont capables de communiquer à l'extérieur et avec n'importe qui en interne excepté le directeur.
* Le département des commerciaux se trouve dans 1 seul et même bureau. Ils disposent de smartphones afin de pouvoir communiquer au sein même de l'entreprise même lors de déplacement ainsi que de joindre des personnes externes à l'entreprise. De plus, ils peuvent communiquer avec n'importe qui excepté le directeur.
* Le directeur possède un numéro pouvant joindre l'extérieur et tout le monde en interne. Cependant, son numéro ne peut être accessible que si les appels sont en fait des appels qui ont été redirigé par la secrétaire.

Finalement, les employés doivent tous posséder leur propre boîte vocale.

Attention au fait que Woody Toys est sur le point de racheter une entreprise concurrente. Il faut donc que les 2 réseaux téléphoniques soient accessibles en minimisant les changements dans le plan d'adressage.

Il est également demandé de prévoir un système pour la visio-conférence et un système de passerelles SIP vers la téléphonie classique.

Nous allons donc mettre en place un serveur PBX qui aura comme rôle de faire correspondre un annuaire téléphonique à un appareil. Cela permettra aux différents départements de se joindre. Il faudra bien évidemment sécuriser ce serveur à l'aide d'un firewall. Nous devons aussi faire en sorte que certaines lignes internes soient reliées au réseau public comme par exemple les commerciaux. Le réseau public devra aussi pouvoir joindre certains numéros.

# Identification et comparaison des solutions possibles
## Descriptif des solutions possibles
* A. Solution Freeswitch: services d'interconnexion des protocoles et serveur / PBX.
* B. Solution Asterisk: Serveur / PBX.
* C. Solution 3CX: Basé sur Asterisk.


## Comparatif
|   | Solution  | Prix par an  | Taille | Particularités | Protocoles| OS | Source |
|---|---|---|---|---| --- | --- | --- |
|  A |  Freeswitch|  Gratuit & Opensource | 8,05MB  | VOIP, vidéoconférence avec chat et partage d'écran, connexion avec l'extérieur  | SIP, XMPP  | Linux, MacOS, Windows, FreeBSD | https://freeswitch.com/ https://fr.wikipedia.org/wiki/FreeSWITCH |
|   B|  Asterisk | Gratuit & Opensource OU Propriétaire  | ???| Le plus courant et le plus utilisé, beaucoup de documentation disponible en anglais et français cependant la configuration reste plutôt complexe | IAX, SIP, H320, H323 | Linux, MacOS, Windows, FreeBSD et bien d'autres | https://www.asterisk.org/ https://fr.wikipedia.org/wiki/Asterisk_(logiciel) |
|   C|  3CX| Gratuit pendant 1 an puis 345€/ an  | ???| Basé sur Asterisk |  IAX, SIP, H320, H323 | Linux, Windows | https://www.3cx.fr/ https://en.wikipedia.org/wiki/3CX_Phone_System |

			
## Choix, descriptif précis et justification de la solution
Nous avons décidé de créer notre service VOIP en utilisant Asterisk car non seulement ce service est 100% gratuit mais en plus il est extrêmement répandu dans le monde d'UNIX. De plus bien que l'installation et la configuration de cette solution soit plutôt complexe, la nombreuse documentation est un gros point positif. Ce service a déjà fait ses preuves au sein des entreprises car elle possède une grande flexibilité et propose de nombreux services tel que une boîte vocale ou des appels en conférence. Asterisk est encore régulièrement mis à jour ce qui ne motive une fois de plus à choisir cette solution plutôt qu'une autre car de nombreux services VOIP sont abandonnés tel que Trixbox. Asterisk se veut gratuit, opensource, intuitif, sécurisé, compatible avec de nombreux OS.

## Eléments de configuration
### Pour installer Asterisk, voici les étapes qu'il faudra suivre :

- [ ] Installez Asterisk en root.
- [ ] Modifiez les fichiers de configurations afin d'y répertorier les différents appareils.
- [ ] contact@woodytoys doit renvoyer chez la secrétaire.
- [ ] Donnez un numéro SIP pour chaque département.
- [ ] Configurez le bon port sur le firewall.
- [ ] Vérifiez la bonne communication entre les différents départements.
- [ ] Vérifiez que les appels vers le directeur soient bloqués sauf depuis la secrétaire.
- [ ] Autorisez le réseau publique à communiquer avec les bons postes.
- [ ] Autorisez le service interne à communiquer vers le réseau publique.
- [ ] Attribuez une boîte vocale aux employés.

### Plan de numérotation
 
Le plan ci-dessous devra être mis en place afin d'identifier les différents département au sein de l'entreprise.

| Département | Numéro |
| --- | --- |
| Direction | 110 |
| Secrétaire | 120 |
| Comptabilité | 200 |
| Comptabilité bureau 1 | 210 |
| Comptabilité bureau 2 | 220 |
| Commercial | 310 |
| Commercial en extérieur | 320 |
| Hangar | 410 |
| Atelier | 420 |
| Boite vocal | X99 |


Configuration d'Asterisk en français: https://doc.ubuntu-fr.org/asterisk

Documentation officielle: https://wiki.asterisk.org/wiki/display/AST/Home/
