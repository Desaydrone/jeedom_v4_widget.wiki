Pour l'installation des différents widget rien de plus simple, copier le code du widget et ensuite dans jeedom via le menu outils -> widget, vous cliquez sur l'icone **code** ensuite sur **nouveau** dans les champs vous choisissez :

* Version : Dashboard
* Type : Info
* Sous-Type : numerique
* Nom : le nom que vous voulez lui donner. 

## Le code 

Est disponible dans le [repository](https://github.com/Desaydrone/jeedom_v4_widget/blob/master/dashboard/tarlak_temp_state.html)

## Paramètres
Ce widget est paramétrable en voici les différents options 

```
nom       Nom personalisé du widget (par défaut le nom de la commande)
couleurch Couleur pour les température chaude (par defaut #fc0303)
couleurfr Couleur pour les température froide (par defaut #6ecfff)
valmin    Valeur minimum retournée par la commande (par defaut celle fournie par jeedom si elle est renseignée)
valmax    Valeur maximum retournée par la commande (par défaut celle fournie par jeedom si elle est renseignée)
```

## Visuel
![Visuel animé du widget dark theme](https://github.com/Desaydrone/jeedom_v4_widget/blob/master/widget_img/temperature_state/2020-03-14_19h57_25.gif) ![Visuel animé du widget light theme](https://github.com/Desaydrone/jeedom_v4_widget/blob/master/widget_img/temperature_state/2020-03-14_20h03_32.gif)