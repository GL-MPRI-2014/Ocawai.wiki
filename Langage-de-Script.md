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

  * selected_building : building

    `selected_building` n'est exposée que dans les points d'entrée build. Elle contient le bâtiment sélectionné.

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

  * list_sort : ('a -> 'a -> int) -> 'a list -> 'a list

    Comme la fonction ocaml List.sort. Utilisable avec compare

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

  * dist2D : int *int -> int * int -> int
    
    `dist2D p1 p2` calcule la distance de manhattan entre p1 et p2

* Map associative (actuellement implémenté sous forme de liste associative)

  * On dénote par ('a, 'b) assoc le type considéré comme abstrait d'une map associative avec des clefs de type 'a et des valeurs de type 'b

  * assoc_create : unit -> ('a, 'b) assoc

    `assoc_create ()` créé une map vide

  * assoc_get : ('a, 'b) assoc -> ('b -> 'c) -> (unit -> 'c) -> 'a -> 'c

    `assoc_get m bound unbound key` appelle bound sur la valeur associé à `key`, ou unbound sur unit s'il n'y a pas de valeur associée

  * assoc_set : ('a, 'b) assoc -> 'a -> 'b -> unit

    `assoc_set m key value` associe dans `m` la valeur `value` à la clef `key`; si une association existait, elle est remplacée

* Fonctions diverses

  * rand : int -> int
  
    `rand n` renvoie un entier aléatoire entre 0 (inclus) et n (exclus)

  * compare : 'a -> 'a -> int

    Comme la fonction ocaml compare

* Fonctions de gameplay

  * unit_has_played : soldier -> bool
  
    `unit_has_played s` renvoie `true` ssi l'unité `s` a déjà joué ce tour

  * unit_position : soldier -> int * int
  
    `unit_position s` renvoie la paire correspondant à la position de l'unité `s`

  * unit_range : soldier -> int * int

    `unit_range u` renvoie la portée de l'unité `u`

  * life_of : soldier -> int

    `life_of u` renvoie la vie de l'unité `u`

  * accessible_positions : soldier -> (int * int) list
  
    `accessible_positions s` renvoie la liste correspondant aux positions accessibles par l'unité `s`

  * dijkstra_to : soldier -> int * int -> (int * int) list
  
    `dijkstra_to s p` renvoie la liste correspondant au déplacement le plus court de l'unité `s` jusqu'en `p`

  * army_of : player -> soldier list
  
    `army_of p` renvoie la liste des unités du joueur `p`

  * buildings_of : player -> building list

    `buildings_of p` renvoie la liste des bâtiments du joueur `p`

  * unit_count : player -> string -> int
    
    `unit_count p s` renvoie le nombre d'unités de nom `s` appartenant au joueur `p`

  * building_count : player -> string -> int

    `building_count p s` renvoie le nombre de bâtiments de nom `s` appartenant au joueur `p`

  * producible_units : building -> string list
 
    `producible_units b` renvoie la liste des unités pouvant être produites par le bâtiment `b`

  * funds_of : player -> int

    `funds_of p` renvoie la quantité de ressources dont le joueur `p` dispose

  * price_of : string -> int

    `price_of u` renvoie le coût de l'unité `u`. Renvoie une exception si `u` ne représente pas une unité valide

  * is_valid_unit : string -> bool
  
    `is_valid_unit s` renvoie `true` ssi `s` représente une unité valide

  * ennemies_in_range : (int * int) -> (int * int) -> soldier list

    `ennemies_in_range p r` renvoie la liste des unités ennemies à portée `r` de la position `p`

  * expected_damage : soldier -> soldier -> int

    `expected_damage from to` calcule l'espérance du dommage infligé si `from` attaque `to`

  * end_turn : unit -> 'a

    `end_turn ()` termine instantanément le tour 

  * do_nothing : unit -> 'a

    `do_nothing ()` termine le tour de l'unité actuelle (ne doit être appelée que dans attack/move)