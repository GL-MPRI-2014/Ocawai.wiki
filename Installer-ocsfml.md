Cette page décrit comment installer le binding ocsfml pour faire fonctionner ensemble OCaml et la librairie graphique SFML.

# Avec OPAM
Opam est un gestionnaire de paquet spécifique à l'environnement OCaml.

Pour installer OPAM, voir ici [https://opam.ocaml.org/doc/Quick_Install.html[en]](https://opam.ocaml.org/doc/Quick_Install.html)

**Attention :** Avec Archlinux, il peut y avoir une erreur en installant le paquet *opam* lors de la compilation d'une dépendance. Il faut donc installer le paquet *opam-git*.

N'oubliez pas après l'installation de lancer : 

`opam init`

``eval `opam config env` ``

En particulier, pour conserver cette configuration, il faut rajouter cette dernière commande dans votre fichier de configuration comme *.bashrc*

Ensuite, pour installer ocsfml, rien de plus simple :

`opam install ocsfml`


Attention, les erreurs sont cryptiques, mais ocsfml requiert boost, cmake, et bien entendu .... SFML ! 
* Sur arch, on peut installer tout ça simplement via `sudo pacman -Sy boost sfml cmake` .
* Sur Debian/Ubuntu : `sudo apt-get install libboost-all-dev cmake libsfml-dev`

Note (Victor) : Vérifiez que aptitude installe bien la sfml 2.X. Chez moi (Debian Wheezy), il n'y a pas de packages pour la 2.X, j'ai donc compilé la 2.1 à partir des sources. C'est rapide et bien expliqué même si vous n'avez jamais utilisé CMake. Attention à bien compiler en dynamique et non statique, Ocsfml n'aime pas le linkage statique sous Linux.

# Sans OPAM
Il faut compiler ocsfml soi-même. A venir.


***

## Installer OPAM pour OS X

Je vous conseille de passer par **homebrew** pour gérer vos paquets sur OS X.
http://brew.sh/ explique comment l'installer (rubrique **Install Homebrew**).

Ensuite, il **suffit** de lancer la commande
```bash
brew install opam
```

Cependant, il se peut que vous ne puissiez pas installer correctement `aspcud` comme dépendance.
Dans ce cas, placez le dossier http://www.mediafire.com/download/4bj9d41yuvv196q/aspcud.zip
dans `/usr/local/Cellar/`. Il vous suffit ensuite de faire :
```bash
brew link aspcud
```

Vous pouvez alors relancer la commande d'installation d'opam.