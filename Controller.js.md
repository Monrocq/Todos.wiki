![](https://da-front.da-php.fr/img/controller.png)

Le fichier Controller est le C de MVC, c'est un peu le GPS de notre application. Ici nous allons décrire pour chaque action, quel fonction dans fichier doit être pour réalisé la feat attendue.

Chaque fonction a une explication documenté, en plus d'avoir une description sur les paramètres attendus comme pour vous pouvez le constater par exemple de la ligne 4 à 10.
De la ligne 10 à 45, nous décrivons le squelette de notre Class puisque le projet est orienté objet. Pour chaque action attendu, nous décrivons la **méthode** appelé.

![](https://da-front.da-php.fr/img/methode.png)
Si nous prenons un fonction de ce fichier par exemple, nous pouvons observer qu'elles sont toutes construites plus ou moins de la même manière.
Ici, à la ligne 65, nous redéfinissons la variable self, puis à la ligne 66 on appelle une méthode du Model et lui passe un callback avec la vue attendue à générer

N'hésitez pas à lire la doc sur chaque méthode afin de trouver la méthode à modifier.