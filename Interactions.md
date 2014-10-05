Le but de cette page est d'imaginer comment l'utilisateur (ou un programme) interagit avec le jeu.
Cela permet — je l'espère — d'avoir une vision plus précise du produit fini que l'on vise.

Je propose de distinguer deux versions du client (en ignorant pour le moment le client d'un spectateur), séparant ainsi le client pour humain de celui pour une machine.

# Client terminal

L'objectif de ce client est d'être accessible depuis la console, de cette manière on peut faciliter l'utilisation du jeu par des programmes auxiliaires qui voudraient faire du *machine learning* par exemple.

Voici un exemple d'utilisation du client :
```bash
$ intelwars --deathmatch ia1.iwi ia2.iwi ...
```
Ceci ayant pour effet de lancer un combat à mort entre les différentes `ia*.iwi`.

On peut imaginer également les options suivantes :

* `--log filename`
Met dans `filename` le log du match (les mêmes fichiers que pour les *replays*)

* `--gist filename`
Stocke dans `filename` le *gist* du match, c'est-à-dire les informations qui résument le résultat du match : nombre de tours, vainqueur, etc. (A définir, le but étant de se restreindre aux données nécessaires pour pouvoir déterminer les récompenses pour les *IA*).

* Autres options concernant la génération de la carte par exemple...

# Client graphique

Je présente ici une suite de menu que l'on pourrait envisager.

* **Menu Principal**
  * Partie Rapide
    * Rejoindre une partie sur le réseau
    * Créer une partie
      * Ajout éventuel d'IAs
      * Définition du nombre de joueurs humains
      * Choix des paramètres pour la génération de carte
  * Mode Scénarisé ?
  * Mode Pédagogique (apprend à coder en t'amusant !) ?
  * Tournoi
  * IA Factory
    * Edition Graphique (modèle des gambits)
    * Edition Avancée ? (Ou juste import externe)