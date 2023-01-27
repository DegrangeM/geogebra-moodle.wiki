<!--
Idée de plan

- Créer le fichier
  - variable, etc.
  - Différentes façon : 
    - calcul du score en temps réel
    - calcul du score via un bouton
- Le sauvegarde sur le cloud
- Partage et récupération d'url
- Configurer la taille
-->

# Création d'un exercice Geogebra

- Créez un compte sur https://www.geogebra.org/ et connectez vous y.

- Ouvrez l'application Geogebra Classique (ou une des autres applications Geogebra).

- Créez votre énoncé, par exemple : 

  - Créez un point M

  - Créez un texte indiquant "Déplacer le point M afin que ses coordonnées soient égales à (2;3)"

- Configurer le calcul du score. Le score qui sera remonté à Moodle est la valeur de la variable `grade`. Par défaut, la note maximal est de 100. Il existe plusieurs façons de faire, en voici deux.

  - **Calcul du score en temps réel :**

      - Créez une variable `grade` égale à `Si(M==(2,3), 100, 0)`.

      Cette commande va vérifier si M est égal à (2,3) et associer à la variable `grade` la valeur `100` si c'est le cas, et la valeur `0` si ce n'est pas le cas. Il serait possible de donner des points partiels avec la formule `Si(M==(2,3), 100, Si(x(M)==2 || y(M) == 3, 25, 0))` par exemple.

  - **Calcul du score lors de l'appuis sur un bouton :**

     - Créez une variable `grade` égale à `0`.

     - Créez un bouton avec pour légende `Valider` et pour script `grade = Si(M==(2,3), 100, 0)`

     Avec cette méthode le score ne sera calculé qu'après appuis sur le bouton au lieu d'être calculé en temps réel (à noter que les boutons ne fonctionnent pas lorsque le menu Propriété est ouvert).

- Sauvegarder votre fichier sur le cloud Geogebra (Fichier > Sauvegarder).

- Vous pouvez maintenant copier l'url de la page actuelle qui devrait désormais être de la forme `https://www.geogebra.org/classic/XXXXX`. Vous pouvez ensuite passer à la [génération du fichier Gift](https://github.com/DegrangeM/geogebra-moodle#g%C3%A9n%C3%A9ration-du-fichier-gift) et utiliser cette url que vous venez de copier.

## Remarques

- Si vous souhaitez configurer certaines options supplémentaires :

  - Rendez-vous sur la page [Mes ressources](https://www.geogebra.org/materials/yours)

  - Trouvez votre activité, cliquez sur les trois petits points en bas à droite et choisissez `Editer l'activité`.

  - Dans la page qui s'ouvre, cliquez sur l'icone de crayon

  - Si besoin faites défilez la page vers le bas et cliquez sur Paramètres avancés.

  - Vous pouvez maintenant modifier la largeur et la hauteur de votre exercice, ainsi que d'autres options utiles.

  - Pensez à appuyer sur Ok puis sur Sauvegarder et Fermer.

- Si vous souhaitez modifier votre exercice, il vous suffit de modifier le fichier Geogebra directement depuis le cloud Geogebra et de le sauvegarder. Vous n'avez pas besoin de regénérer un fichier GIFT.

- Vous pouvez également nommer autrement la variable `grade` et utiliser une autre valeur maximale, il suffira de modifier la configuration par défaut sur la page de génération du Gift (voir étape suivante).

## Voir aussi

- [[Ajout d'une correction]]