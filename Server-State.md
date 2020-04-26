**ATTENTION WIDGET EN BETA**

Pour l'installation des différents widget rien de plus simple, copier le code du widget et ensuite dans Jeedom via le menu outils -> widget vous cliquez sur l’icône **code** ensuite sur **nouveau** dans les champs vous choisissez :

* Version : Dashboard
* Type : Info
* Sous-Type : **Autre**
* Nom : le nom que vous voulez lui donner. 

Le fichier est disponible [ici](https://github.com/Desaydrone/jeedom_v4_widget/blob/master/dashboard/tarlak_server_state.html) 

# Prérequis

Deux plugin sont nécessaires : 
* Virtuel (pour assembler les différents widget)
* Network (pour pinger vos serveur)


Ce widget est un peu particulier car c'est un widget multi-commande, c'est a dire qu'il assemble sur son affichage la valeur de plusieurs commande, pour chacune des commandes il faut penser à assigner le widget. Pour ce faire vous devez ajouter 3 commande à un virtuel comme sur l'exemple suivant, attention il faut bien donner au nom de chaque commande celle vu sur l'image. A savoir :

```
server_name    Fourni le nom du serveur, via une commande, soit en toute lettre
server_status  Fourni le status du serveur, récupérer la valeur d'un binaire
server_ip      Fourni l'ip du serveur, via une commande, soit en toute lettre
```

![Exemple valeur virtual](https://github.com/Desaydrone/jeedom_v4_widget/blob/master/widget_img/server_state/01_virtuel.png)

Il vous suffit ensuite d'appliqué le widget à toute les commandes, pour le paramètre il suffit de le mettre sur la première commande, cela suffit

## Paramètres
Ce widget est paramétrable, attention le changement de couleur sur un seul widget affectera tout les autres présent sur votre interface. Je réfléchit encore à la possibilité ou non de gérer cela.

```
server_type       paramètre obligatoire, permet de définir l’icône du serveur disponible ici : https://fontawesome.com/icons?d=gallery&m=free
couleurOnline     Couleur du mot ONLINE n'affecte pas l'icone
couleurOffline    Couleur du mot OFFLINE, affecte aussi l'icone
couleurIntitule   Couleur des intitulés de ligne et de l'adresse ip
couleurNomServeur Couleur du nom du serveur. Egalement de l'icone lorsque le serveur est ONLINE
couleurFond       Couleur de fond
```

Exemple de paramètres:

![Exemple de paramètre](https://github.com/Desaydrone/jeedom_v4_widget/blob/master/widget_img/server_state/05_exemple_parametre.png)


>ATTENTION : Le paramètre server_type est **OBLIGATOIRE**


Seul une partie du nom de l'icône est à récupérer voir l'exemple ci dessous 

![Nom d'icone a récuperer](https://github.com/Desaydrone/jeedom_v4_widget/blob/master/widget_img/server_state/04_nom_icone.png)

|Visuel||
|--|--|
|![Visuel Online](https://github.com/Desaydrone/jeedom_v4_widget/blob/master/widget_img/server_state/03_firewall_online.png)|![Visuel Offline](https://github.com/Desaydrone/jeedom_v4_widget/blob/master/widget_img/server_state/01_firewall_offline.png)|