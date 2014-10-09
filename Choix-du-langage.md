# OCAML WINS

Nous devons choisir un ou plusieurs langages afin de réaliser ce projet. Le choix se restreint principalement à deux langages à savoir **Ocaml** et **Scala**.

Le but de cette page est de résumer dans un premier temps les avantages et les désavantages de chaque langage et d'indiquer les préférences de chacun.

# Avantages et désavantages d'Ocaml/Scala

*Listes à compléter*

## Ocaml
### Avantages
* Efficacité : le code est produit et compilé plus rapidement que du Scala, c'est moins une usine à gaz
* On peut utiliser la SFML qui permet du code assez simple : [exemple](http://ocaml-sfml.forge.ocamlcore.org/first.ml.html)
* Sans doute plus facile à maîtriser — dans les grandes lignes — que Scala.
* Système d'interfaces puissant, notamment pour les types abstraits. Ajoute une couche de sécurité.
* Le typage évite de nombreux bugs. L'inférence de types est totale (en contrepartie, on ne peut pas surcharger les fonctions).
* Possibilité d'utiliser les modules et les foncteurs (pour plus de modularité) ou les classes selon les gouts, voire les deux à la fois.
* Les (G)ADTs, puissants et généralement plus rapides que des case classes.

### Désavantages
* Moins facile de produire du code pour Android (?)
* Syntaxe pour l'objet moins agréable
* Outils externes plus difficiles à mettre en place
* Pas d'exécution réellement parallèle, surtout ennuyeux pour le serveur

## Scala
### Avantages
* Le langage est *multi-paradigme*, en particulier il a des traits POO et des traits fonctionnels
* Le langage propose des fonctionnalités *uniques* qui peuvent être exploitées pour ce projet : Les *objets companions*, les *extracteurs*, les *clôtures*, les *annotations*.
* Une librairie standard énorme qui contient celle de Java dont la documentation est très claire
* On peut utiliser — par exemple — [libGDX](http://libgdx.badlogicgames.com/) qui permet de produire du code pour Android/iOS/HTML5 également tout en conservant une grande partie "core" qui est indépendante des plateformes
* Un écosystème complet
* Propose des fonctionnalités pour le *parsing* assez poussées pour lire des fichiers de configurations (qui peuvent être au format *XML* ou autre)
* Il existe une extension d'**Eclipse** pour développer avec Scala et qui évite des heures de configurations avec **Emacs** ou **Vim**


### Désavantages
* Un peu verbeux
* Les outils autour de **Scala** sont propres au langage
* Assez peu de ressources en ligne
* Compilation un peu lente


 
# Préférences des personnes
|Scala | Ocaml |
| ----- | -----|
| François | |
| Maxime | Maxime |
| Pierre-Léo | Pierre-Léo |
| | Louis |
| | Victor |
| | Olivier |
| ----- | -----|
| | David |
| ----- | -----|