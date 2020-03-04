Pour l'installation des différents widget rien de plus simple, copier le code du widget et ensuite dans jeedom via le menu outils -> widget vous cliquez sur l'icone **code** ensuite sur **nouveau** dans les champs vous choisissez :

* Version : Dashboard
* Type : Info
* Sous-Type : binaire
* Nom : le nom que vous voulez lui donner. 

**ATTENTION**

Si vous constatez un décalage du cercle central il faudra dans le code du widget modifier dans cette partie : 

```
   .led_cercle#id# .spot#id# {
      border-radius: 50%;
      width: 90%;
      height: 90%;
      margin: auto;
      background-color: var(--couleuractualisee#id#);
   }
```
Les informations **width** et **height** en augmentant ou diminuant le pourcentage.

### Visuel

Lorsque la pastille est rouge celle-ci clignote: 

![Visuel des dots en action](https://github.com/Desaydrone/jeedom_v4_widget/blob/master/widget_img/dot_binary_state/2020-03-03_17h21_42.gif)