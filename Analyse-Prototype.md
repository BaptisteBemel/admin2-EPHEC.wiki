# Prototype
L'ensemble du réseau est implémenté sur deux VPS. L'un reprend les services dans la DMZ et l'autre ceux de la Trusted Zone ainsi que la LAN.


![Proto](https://user-images.githubusercontent.com/63234160/186461523-2d31dc3a-f4e3-499b-a9b3-bdf2135c3f3d.png)

# Schéma Réseau
L'adressage IP est basé sur le réseau 192.168.0.0/16.
Ce réseau est divisé en deux réseaux principaux;
* Trusted Zone 192.168.0.0/24
* LAN 192.168.1.0/24

La LAN est elle-même divisé en différents sous-réseaux. Il faut qu'il y ait suffisament d'IP disponibles pour chaque sous-réseaux et suffisament de sous-réseaux pour chaque département de l'entreprise.


En divisant le réseau 192.168.1.0/24 en sous-réseaux /27, chaque sous-réseaux a droit à 30 adresses IP pour des objets connectés et il y a de quoi créer plus de sous-réseaux qu'il n'en faut si l'entreprise désire s'étendre à l'avenir.


![Schéma_Réseau_WT](https://user-images.githubusercontent.com/63234160/186462634-d0faaaff-9b9c-424c-91f1-3b594e67e59f.png)

