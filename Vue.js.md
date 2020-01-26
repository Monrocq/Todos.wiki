Enfin, ce fichier est le V dans MVC, c'est notre vue qui va gérer ce qui sera généré à l'écran.

Les deux principales fonctions sont mis en avant par : 
* bind ![](https://da-front.da-php.fr/img/bind.png)
Qui va ajouter un évenement sur chaque fonctionnalités pour pouvoir les déclencher (grâce au fichier helper)

* render ![](https://da-front.da-php.fr/img/render.png)
Pour chaque action appelé par le controller, il va paradoxalement servir de router pour appeler les méthodes de la vue selon chaque situation.

Concernant les autres méthodes, elles sont décrites par la documentation