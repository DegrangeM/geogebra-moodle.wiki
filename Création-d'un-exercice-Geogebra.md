A rédiger ...


Idée de plan

- Créer le fichier
  - variable, etc.
  - Différentes façon : 
    - calcul du score en temps réel
    - calcul du score via un bouton
- Le sauvegarde sur le cloud
- Partage et récupération d'url
- Configurer la taille


----

- Créez un compte sur https://www.geogebra.org/ et connectez vous y.

- Ouvrez l'application Geogebra Classique (ou une des autres applications Geogebra).

- Créez votre énoncé, par exemple : 

  - Créez un point M

  - Créez un texte indiquant "Déplacer le point M afin que ses coordonnées soient égales à (2;3)"

- Configurer le calcul du score. Le score qui sera remonté à Moodle est la valeur de la variable `grade`. Par défaut, la note maximal est de 100. Il existe plusieurs façons de faire, en voici deux.

  - **Calcul du score en temps réel :**

      - Créer une variable `grade` égale à `Si(M==(2,3), 100, 0)`.

      Cette commande va vérifier si M est égal à (2,3) et associer à la variable `grade` la valeur `100` si c'est le cas, et la valeur `0` si ce n'est pas le cas. Il serait possible de donner des points partiels avec la formule `Si(M==(2,3), 100, Si(x(M)==2 || y(M) == 3, 25, 0))` par exemple.

  - **Calcul du score lors de l'appuis sur un bouton :**

     - Créer une variable `grade` égale à `0`.

     - Créer un bouton avec pour légende `Valider` et pour script `grade = Si(M==(2,3), 100, 0)`

     Avec cette méthode le score ne sera calculé qu'après appuis sur le bouton au lieu d'être calculé en temps réel (à noter que les boutons ne fonctionnent pas lorsque le menu Propriété est ouvert).