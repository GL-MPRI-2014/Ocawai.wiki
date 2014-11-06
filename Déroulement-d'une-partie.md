# Schéma simple d'une partie côté moteur

Ce billet décrit le fonctionnement général d'une partie du jeu.
On commence par instancier les différents éléments de jeu,
puis on lance une boucle de jeu jusqu'à atteindre une condition de victoire
`win_condition : unit -> bool`.

* Création des Joueurs
* Création du Terrain
* Création des Armées (instantiation des `Unit.t` initiaux)
* Création de la condition de victoire (permet de définir différentes règles du jeu)
* Choix de l'ordre des joueurs
* Lancement de la boucle principale, sous la forme : 

    ```
    while ( !(win_condition () ) ) do
        get_player ();
        (* Player plays his turn *)
        done;
    send_terminate_log ()
    ```