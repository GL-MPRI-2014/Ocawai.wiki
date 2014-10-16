# Schéma simple d'une partie côté moteur

* Création Joueurs
* Création terrain
* Création armées (instantiation des Unit.t initiaux)
* Création condition de victoire (permet de définir différentes règles du jeu)
* Choix de l'ordre des joueurs
* Lancement de la boucle principale, sous la forme : 

    `while (!win_condition) do
        get_player ();
        (* Player plays his turn *)
        done;
    send_terminate_log ()`