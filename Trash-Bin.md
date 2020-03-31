Pour l'installation des différents widget rien de plus simple, copier le code du widget et ensuite dans jeedom via le menu outils -> widget vous cliquez sur l'icone **code** ensuite sur **nouveau** dans les champs vous choisissez :

* Version : Dashboard
* Type : Info
* Sous-Type : binaire
* Nom : le nom que vous voulez lui donner. 

## Paramètres
Ce widget est paramétrable en voici les différents options 

```css
nom       Nom personnalisé du widget (par défaut le nom de la commande)
taille    Taille en pixel (ex : 90)
couleurp  Couleur de la poubelle quand elle est pleine / à sortir, par défaut : #017D37
couleurv  Couleur de la poubelle quand elle est vide , par défaut : #4E5156
couleurtp  Couleur des trait verticaux poubelle pleine, par défaut : #05481F
couleurtv  Couleur des trait verticaux poubelle vide,  par défaut : #45484D
```

#### Valeur des couleurs
**Poubelle pleine couleur par défaut** 

![Information des couleurs poubelle pleine](https://github.com/Desaydrone/jeedom_v4_widget/blob/master/widget_img/trash_bin/poubelle_pleine_couleur.png)

**Poubelle vide**

![Information des couleurs poubelle vide](https://github.com/Desaydrone/jeedom_v4_widget/blob/master/widget_img/trash_bin/poubelle_vide_couleur.png)

Pour les couleurs vides vous pouvez mettre  **transparent** si vous ne voulez pas afficher de poubelle et uniquement l'afficher quand elle est pleine

### Le fichier

[Le contenu du widget](https://github.com/Desaydrone/jeedom_v4_widget/blob/master/dashboard/tarlak_trash_bin.html)

### Visuel

#### Exemple de couleur

**Poubelle Jaune**

```
couleurp : #E8C534
couleurtp : #D19D29
```

![Poubelle Jaune](https://github.com/Desaydrone/jeedom_v4_widget/blob/master/widget_img/trash_bin/poubelle_pleine_jaune.png)

**Poubelle Marron** 

```
couleurp : #5F4427
coueurtp : #6F5640
```

![Poubelle Marron](https://github.com/Desaydrone/jeedom_v4_widget/blob/master/widget_img/trash_bin/poubelle_pleine_marron.png)

**Poubelle Rose**

```
couleurp : #AA7788
coueurtp : #AE929B
```

![Poubelle rose](https://github.com/Desaydrone/jeedom_v4_widget/blob/master/widget_img/trash_bin/poubelle_rose.png)

#### Exemple de taille

![100px par defaut](https://github.com/Desaydrone/jeedom_v4_widget/blob/master/widget_img/trash_bin/poubelle_100px.png) ![250px](https://github.com/Desaydrone/jeedom_v4_widget/blob/master/widget_img/trash_bin/poubelle_250px.png) ![300px](https://github.com/Desaydrone/jeedom_v4_widget/blob/master/widget_img/trash_bin/poubelle_300px.png)

