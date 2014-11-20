# Initialisation des connexions
L'initialisation des connexions est exactement la création d'une liste de personne connecté au jeu. On peut imaginer que l'on commence par appeler la fonction _open_n_connections_ qui va lister les n joueurs en ligne puis que l'on appel la fonction _open_connections_timeout_ qui va lister un nombre quelconque de spectateurs du jeu. Il faut avoir à l'esprit qu'il n'y a plus vraiment de serveur de jeu car une fois l'initialisation faite, ce dernier est détruit ! Toutefois, un serveur parallèle va être lancer afin de récupérer les clients qui aurait perdu leurs connexion. L'idée est très simple, le client à une clé qu'il envois au _server_recovery_ et celui-ci s'occupe d'échanger la socket du client.

##1. Ecoute
+ Pour établir une connexion entre deux machines, il est nécessaire qu'une unique d'entre elle se prépare à recevoir la seconde. Celle-ci est souvent appeler par abus de langage _serveur_ et l'autre _client_. La préparation que doit réaliser le _serveur_ consiste notamment à la création d'une socket d'écoute. Lors de la connexion d'un _client_, la fonction `accept` appeler sur la socket d'écoute va créer une nouvelle socket au _serveur_ : Celle qui sera effectivement utilisé pour la communication.


##2. Scrutation
+ Sachez tout d'abord que ce ne pas parce que l'on veux écrire (respectivement lire) que le descripteur de fichier (socket) est prêt à écrire (respectivement lire). En l'occurrence, s'il ne l'est pas, en générale, l'appel block le programme. Le principe de la scrutation est précisément d'éviter le blocage des fonctions d'écriture (comme `write`) et de lecture (comme `read`). Pour ce faire, une boucle va véritablement scruter les descripteurs de fichiers pour savoir qui est effectivement disponible (en écriture et ou en lecture et ou en exception). <br \>
+ Ce principe est très utiliser pour concevoir la base de serveur performant. Pour les intéressés, je vous conseil de jeter un coup d'œil sur la partie 4 de ce cours très visuel. http://www.auresoft.com/reseaumarseille/Cours/cours6.pdf


##3. open_n_connexions
+ si la liste de socket a la taille souhaitée alors <br \>
  + on retourne la liste <br \>
+ sinon <br \>
  + on appel la fonction `accept` qui va attendre le prochain client <br \>
  + puis on lance la récursion


##4. open_connections_alarm
+ Préalablement, on s'envois un signal `SIGALRM` au temps souhaité <br \>
+ Tant que l'on n'a pas reçu `SIGALRM` faire <br \>
  + un appel à la fonction `accept` qui va attendre le prochain client


##5. open_connections_timeout
+ On calcul l'heure à laquelle la recherche de client doit cesser avec le fonction `time` <br \>
+ On lance une scrutation sur le temps restant avec `select` <br \>
+ si un client se connecte alors la scrutation est stopée <br \>
+ on doit donc la relancer sur le nouveau temps restant


# Server Recovery
Le _server_recovery_, a présent, n'est qu'un serveur qui reçois une chaine de caractère d'un client, vérifie si elle corresponds à une clé, affiche _accept_ ou _reject_ et tue le client dans tout les cas.


# Client
Pour le moment, le client ne fait que de ce connecter au serveur puis ce déconnecte aussitôt.


#Lien Réseaux & Communications
* [Cours](http://www.auresoft.com/reseaumarseille/Cours/cours0.pdf) de Janusz Malinowski --> Ses cours sont très visuel et simplifie grandement les bidouilles de la programmation C !
* [Cours](http://www.pps.univ-paris-diderot.fr/~jch/enseignement/reseaux/) de Juliusz Chroboczek --> Ses cours ont probablement le meilleur rapport simplicité / réalité que je connaisse.
* [Cours](http://www.pps.univ-paris-diderot.fr/Livres/ora/DA-OCAML/book-ora195.html) de réseau en Ocaml --> C'est une vrai usine à code, utile pour des exemples concrets.