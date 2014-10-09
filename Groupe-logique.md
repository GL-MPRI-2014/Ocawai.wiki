# Groupe des gens qui aiment la logique (du jeu)

Membres du 9 Octobre :
* Paul
* Olivier -> (IA et script, autre chose avant)
* Mathieu -> Logique de jeu (à définir)
* Maxime
* Amir 
* Nicolas
* Damien -> Génération de carte
* Pierre-Léo


Règles du jeu : 
* Grille carrée
* Terrains codés selon des critères prédéfinis (combien de points de déplacement pour passer, taux d'esquive etc) qui s'appliqueront de la même manière à toutes les unitésty
* Présence de bâtiments à la Advance Wars ? Probablement non pour la première version (ou pas, on peut les coder facilement comme des unités)
* Champs des unités : Attaque, Défense, Vie, deux types, champs de vision ?
* Combats "directs" entre deux unités (3 types abstraits d'unités avec un système de triangle à la Fire Emblem, éventuellement découpé en deux niveaux (type d'attaque et type de défense ?))
* Conditions de victoire : détruire toutes les unités (+ d'autres choses par la suite, modularité tout ça tout ça)
* Pas de changement de script au milieu de la partie pour l'instant
* Déroulement de jeu séquentiel à la Advance Wars : A joue une de ses unités, puis une autre puis ... jusqu'à ce qu'il n'en ait plus. Puis B joue une de ses unités, puis ....
     * Recalcul en cas de nouvelle info par le déplacement d'une de ses unités ?

Premier jet d'architecture : 

* L'IA (via son CI) va nous envoyer une suite de case pour son déplacement. Le serveur "compute" son déplacement et renvoie la vraie action : si blocage (traverse une unité cachée), l'unité va s'arrêter juste devant et fin de l'action. Le log contiendra les vrais mouvements.
* Champs de vision pas mis à jour dynamiquement pendant un déplacement
* Méthode dans la classe joueur (CI) pour lui demander sa (ou ses) prochaine(s) action(s). Envoie les informations de terrain / unités _relevant_ et renvoie l'action désirée (<> réelle). Réponse spéciale fin du tour.
* Méthode de confirmation de l'action qui renvoie au joueur la "vraie" action au client qui va mettre à jour sa carte.