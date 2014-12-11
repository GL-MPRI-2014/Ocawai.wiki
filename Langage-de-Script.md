Il nous faut définir une syntaxe pour notre langage de script.
Il communiqueras avec le programma à l'aide de l'API.
Le but est d'avoir une syntaxe adaptée au jeu.

# API
* Variables exposées

  * self : player

    `self` contient le joueur exécutant le script

  * players : player list

    `players` contient la liste des joueurs

  * map : map

    `map` contient la carte actuelle

  * selected_unit : soldier

    `selected_unit` n'est exposée que dans les points d'entrée attack et move. Elle contient l'unité sélectionnée.

  * selected_pos : (int * int)

    `selected_pos` n'est exposée que dans les points d'entrée attack. Elle contient la position de l'unité attaquante.

* Fonctions d'affichage 

  * print_string : string -> unit
    
    `print_string s` affiche la chaîne de charactère `s`

  * print_int : int -> unit
  
    `print_int i` affiche l'entier `i` 

* Fonctions sur les listes

  * list_hd : 'a list -> 'a
  
    `list_hd l` renvoie la tête de la liste `l`

  * list_tl : 'a list -> 'a list
  
    `list_tl l` renvoie la queue de la liste `l`

  * list_empty : 'a list -> bool
  
    `list_empty l` renvoie `true` ssi `l` est vide

  * list_mem : 'a list -> 'a -> bool
  
    `list_mem l e` renvoie `true` ssi `e` appartient à `l`

  * list_nth : 'a list -> int -> 'a
  
    `list_nth l i` renvoie le ieme élément de la liste `l`

  * list_length : 'a list -> int
  
    `list_length l` renvoie la taille de la liste `l`

  * list_map : ('a -> 'b) -> 'a list -> 'b list

    `list_map f l` renvoie la liste `f(l)`

  * list_iter : ('a -> unit) -> 'a list -> unit

    `list_iter f l` itère `f` sur `l`

  * list_filter : ('a -> bool) -> 'a list -> 'a list

    `list_filter p l` renvoie la liste des éléments de `l` qui vérifient le prédicat `p`

  * list_append : 'a -> 'a list -> 'a list

    `list_append x l` renvoie la liste formée de x suivi de l

  * list_concat : 'a list -> 'a list -> 'a list

    `list_concat l l'` renvoie la liste formée de l puis de l'

  * list_flatten : 'a list list -> 'a list

    `list_flatten l` concatène les listes de l et renvoie le résultat

* Fontions sur les paires 

  * fst : 'a * 'b -> 'a
  
    `fst (a,b)` renvoie `a`

  * snd : 'a * 'b -> 'b
  
    `snd (a,b)` renvoie `b`

  * add2D : int * int -> int * int -> int * int
  
    `add2D p1 p2` calcule la somme `p1 + p2`

  * sub2D : int * int -> int * int -> int * int
  
    `sub2D p1 p2` calcule la différence `p1 - p2`

  * prop2D : int -> int * int -> int * int
    
    `prop2D k p` calcule la paire `k * p`

* Fonctions diverses

  * rand : int -> int
  
    `rand n` renvoie un entier aléatoire entre 0 (inclus) et n (exclus)

* Fonctions de gameplay

  * unit_has_played : soldier -> bool
  
    `unit_has_played s` renvoie `true` ssi l'unité `s` a déjà joué ce tour

  * unit_position : soldier -> int * int
  
    `unit_position s` renvoie la paire correspondant à la position de l'unité `s`

  * unit_range : soldier -> int

    `unit_range u` renvoie la portée de l'unité `u`

  * accessible_positions : soldier -> player -> player list -> map -> (int * int) list
  
    `accessible_positions s p pl m` renvoie la liste correspondant aux positions accessibles par l'unité `s`, appartenant au joueur `p`. 
  `pl` est la liste des joueurs et `m` la carte actuelle.
  Note : cette fonction changera probablement plus tard.

  * dijkstra_to : soldier -> map -> int * int -> (int * int) list
  
    `dijkstra_to s m p` renvoie la liste correspondant au déplacement le plus court de l'unité `s` jusqu'en `p`.
  `m` est la carte actuelle.
  Note : cette fonction changera probablement plus tard.

  * army_of : player -> soldier list
  
    `army_of p` renvoie la liste des unités du joueur `p`

  * ennemies_in_range : (int * int) -> int -> player -> player list -> soldier list

    `ennemies_in_range p r self pl` renvoie la liste des unités ennemies de `self` à portée `r` de la position `p`, parmi les joueurs `pl` 

  * end_turn : unit -> 'a

    `end_turn ()` termine instantanément le tour 

  * do_nothing : unit -> 'a

    `do_nothing ()` termine le tour de l'unité actuelle (ne doit être appelée que dans attack/move)