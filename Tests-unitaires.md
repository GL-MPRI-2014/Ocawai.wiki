Cette page explique l'intégration des tests unitaires dans le projet.

Pour le projet, les tests unitaires utilisent la librairie *oUnit* que l'on peut installer facilement avec opam.

L'intégration des tests unitaires n'est pas compliquée avec *oUnit* mais peut s'avérer un poil contraignante dès qu'on voudra faire des tests un peu plus poussés.

L'article résumé très simplement la documentation de *oUnit* que vous trouverez [ici](http://ounit.forge.ocamlcore.org/api-ounit/index.html)


# L'organisation du projet

L'ajout de tests unitaires se fait dans le répertoire **test** à la racine du projet. Si vous voulez tester une classe ou un module en particulier, vous pouvez le faire dans le fichier *<module/classe>_test.ml* . 

Pour des tests plus compliqués, la nomenclature reste à définir.

# Utilisation simple d'oUnit

Un test avec oUnit c'est une fonction qui prend en paramètre un argument et qui renvoie un unit (généralement par une fonction du type `assert_<something` :

    let mon_test test_ctxt = 
        (*DO WHAT YOU WANT*) 
        assert_equal 0 <something>


Principalement on utilise `assert_equal` mais il existe `assert_true` qui prend un argument et qui teste à vrai. Et il y a aussi `assert_string` qui teste la chaîne vide. Si vous voulez renvoyez une erreur directement, il faudrait utiliser `assert_failure`.

Enfin il est possible de tester une commande avec `assert_command` (allez regarder la doc).

A ce stade, on peut donc créer plein de fonctions qui font des tests unitaires. oUnit vous propose de regrouper ces fonctions en utilisant des *suites de test*. Une suite de teste utilise deux opérateurs : `>:::` et `>::` qui permettent respectivement de donner un nom à la suite de tests et un nom aux tests mentionnés précédemment.

Donc la création d'une suite de tests ressemblera à ça : 

    let ma_suite = "nom de la suite" >::: 
    [ "test1">:: fonction_test1;
      "test2">:: fonction_test2;
      ... ]

Avec *fonction_test1*, *fonction_test2* les fonctions de tests décrites juste avant.

Enfin pour lancer votre batterie de test vous avez juste à utiliser la fonction `run_test_tt_main <ma_suite>`  dans votre fonction main.

#Intégrer vos tests unitaires dans le Makefile

Les tests unitaires sont lancés dans le Makefile par la cible "check". Actuellement, ces seules dépendances viennent d'engine, donc si vous faites des tests qui dépendent d'autres parties du projet, pensez à ajouter les dépendances. Par la suite, l'intégration avec travis sera automatique, ce dernier éxécutant déjà la cible check.

