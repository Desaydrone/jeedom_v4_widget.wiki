Pour l'installation des différents widget rien de plus simple, copier le code du widget et ensuite dans jeedom via le menu outils -> widget vous cliquez sur l'icone **code** ensuite sur **nouveau** dans les champs vous choisissez :

* Version : Dashboard
* Type : Info
* Sous-Type : Numerique
* Nom : le nom que vous voulez lui donner. 

## Paramètres
Ce widget est paramétrable en voici les différents options 

```css
nom       Nom personnalisé du widget (par défaut le nom de la commande)
taille    Taille en pixel (ex : 90)
couleur   Définit les couleurs de chaque poubelle à séparer par des virgules (ex : #4E5156,#E8C534,#5F4427,#017D37)
```

Chaque couleur saisie en paramètre va définir le nombre de "status" de poubelle que vous pourrez avoir sur un widget, sachant que la première couleur correspond toujours à la valeur vide, voici un exemple 

![Exemple de liste de couleur et des valeurs](https://github.com/Desaydrone/jeedom_v4_widget/blob/master/widget_img/trash_bin/couleur_poubelle.png)

Ce qui donne au final

| Valeur | Illustration|
|--------|-------------|
| 0 | ![Valeur 0](https://github.com/Desaydrone/jeedom_v4_widget/blob/master/widget_img/trash_bin/valeur00.png) |
| 1 | ![Valeur 0](https://github.com/Desaydrone/jeedom_v4_widget/blob/master/widget_img/trash_bin/valeur01.png) |
| 2 | ![Valeur 0](https://github.com/Desaydrone/jeedom_v4_widget/blob/master/widget_img/trash_bin/valeur02.png) |
| 3 | ![Valeur 0](https://github.com/Desaydrone/jeedom_v4_widget/blob/master/widget_img/trash_bin/valeur03.png) |
| 4 | ![Valeur 0](https://github.com/Desaydrone/jeedom_v4_widget/blob/master/widget_img/trash_bin/valeur04.png) |

### Visuel

_Exemple de couleur_

**Poubelle Jaune**

```
couleurp : #E8C534
```

![Poubelle Jaune](https://github.com/Desaydrone/jeedom_v4_widget/blob/master/widget_img/trash_bin/poubelle_pleine_jaune.png)

**Poubelle Marron** 

```
couleurp : #5F4427
```

![Poubelle Marron](https://github.com/Desaydrone/jeedom_v4_widget/blob/master/widget_img/trash_bin/poubelle_pleine_marron.png)

**Poubelle Rose**

```
couleurp : #AA7788
```

![Poubelle rose](https://github.com/Desaydrone/jeedom_v4_widget/blob/master/widget_img/trash_bin/poubelle_rose.png)

#### Exemple de taille

![100px par defaut](https://github.com/Desaydrone/jeedom_v4_widget/blob/master/widget_img/trash_bin/poubelle_100px.png) ![250px](https://github.com/Desaydrone/jeedom_v4_widget/blob/master/widget_img/trash_bin/poubelle_250px.png) ![300px](https://github.com/Desaydrone/jeedom_v4_widget/blob/master/widget_img/trash_bin/poubelle_300px.png)

