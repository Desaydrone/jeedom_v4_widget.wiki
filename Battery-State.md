Pour l'installation des différents widget rien de plus simple, copier le code du widget et ensuite dans jeedom via le menu outils -> widget vous cliquez sur l'icone **code** ensuite sur **nouveau** dans les champs vous choisissez :

* Version : Dashboard
* Type : Info
* Sous-Type : Numérique
* Nom : le nom que vous voulez lui donner. 

Un paramétrage minimum est possible en début de script vous pouvez modifier deux valeurs, celles-ci sont les bornes afin de définir quand l'affichage passe en rouge et quand il passe en orange.

```
    var niv_alert = 16; //Valeur rouge
    var niv_warm = 32; // Valeur orange
```
Vous pouvez également modifier les couleurs assez facilement dans la section suivante, 

```
  		:root {
        	--warn: #efaf13; 
          	--alertniveau: #da3037;
          	--vert: #30b455;
          	--noir: #000000;
          	--gris: #838383;
          	--blanc: #ffffff;
          	--lightning-size: 18px;
		}
```


### Visuel des différents états d'une batterie 

* Visuel sur le thème light et légacy :

![Etat de la batterie à 10%](https://github.com/Desaydrone/jeedom_v4_widget/blob/master/widget_img/battery_state/battery_01.png)![Etat de la batterie à 10%](https://github.com/Desaydrone/jeedom_v4_widget/blob/master/widget_img/battery_state/battery_02.png)![Etat de la batterie à 10%](https://github.com/Desaydrone/jeedom_v4_widget/blob/master/widget_img/battery_state/battery_03.png)![Etat de la batterie à 10%](https://github.com/Desaydrone/jeedom_v4_widget/blob/master/widget_img/battery_state/battery_04.png)![Etat de la batterie à 10%](https://github.com/Desaydrone/jeedom_v4_widget/blob/master/widget_img/battery_state/battery_06.png)![Etat de la batterie à 10%](https://github.com/Desaydrone/jeedom_v4_widget/blob/master/widget_img/battery_state/battery_07.png)![Etat de la batterie à 10%](https://github.com/Desaydrone/jeedom_v4_widget/blob/master/widget_img/battery_state/battery_08.png)

* Visuel sur le thème Dark :

![Etat de la batterie à 10%](https://github.com/Desaydrone/jeedom_v4_widget/blob/master/widget_img/battery_state/battery_black_01.png)![Etat de la batterie à 10%](https://github.com/Desaydrone/jeedom_v4_widget/blob/master/widget_img/battery_state/battery_black_02.png)![Etat de la batterie à 10%](https://github.com/Desaydrone/jeedom_v4_widget/blob/master/widget_img/battery_state/battery_black_03.png)