Cette page décrit comment installer le binding ocsfml pour faire fonctionner ensemble OCaml et la librairie graphique SFML.

# Avec OPAM
Opam est un gestionnaire de paquet spécifique à l'environnement OCaml.

Pour installer OPAM, voir ici [https://opam.ocaml.org/doc/Quick_Install.html[en]](https://opam.ocaml.org/doc/Quick_Install.html)

**Attention :** Avec Archlinux, il peut y avoir une erreur en installant le paquet *opam* lors de la compilation d'une dépendance. Il faut donc installer le paquet *opam-git*.

N'oubliez pas après l'installation de lancer : 
`opam init && opam config env`

Ensuite, pour installer ocsfml, rien de plus simple :

`opam install ocsfml`


Attention, les erreurs sont cryptiques, mais ocsfml requiert boost, cmake, et bien entendu .... SFML ! 
* Sur arch, on peut installer tout ça simplement via `sudo pacman -Sy boost sfml cmake` .
* Sur Debian/Ubuntu : `sudo apt-get install libboost-all-dev cmake libsfml-dev`

# Sans OPAM
Il faut compiler ocsfml soi-même. A venir.