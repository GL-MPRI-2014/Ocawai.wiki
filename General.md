# Projet Génie Logiciel

Voilà l'idée de projet dont on avait parlé avec Thomas et François après Prologin l'année dernière. 
L'idée principale est de faire un jeu de stratégie tour par tour du style advance wars, mais avec un combat d'IAs (à la prologin).

Le jeu se déroule comme suit : 
* 	Chaque joueur code une IA dans un langage de script simplifié. Le but de ce langage est d'exposer des primitives d'assez haut niveau pour coder une IA rapidement.
* 	Une carte est générée aléatoirement par un serveur, en fonction du nombre de joueurs et de paramètres réglables.
* 	Les IA s'affrontent sur la carte choisie jusqu'à ce qu'une d'elles gagne.
	
On peut aussi élaborer plusieurs modes de jeu dont je donnerai quelques idées dans la suite. 
Voici les principaux aspects du projet :

1. La gestion client/serveur
	Presque tous les processus sont exécutés sur un serveur (génération des cartes, chargement des IA, déroulement du jeu, ...). Chaque joueur est représenté par un client qui doit être capable d'envoyer son IA au serveur, ainsi que de récupérer les informations nécessaires à l'affichage de la partie. Dans mon idée, l'un des joueurs héberge la partie (et donc le serveur) en même temps que son client. Les autres ne font que s'y connecter. C'est ce joueur qui configurera les paramètres de la carte, du mode de jeu, etc...
	
2. Génération de la carte
	Ici, il y a deux possibilités. Soit la carte est générée procéduralement par le serveur, soit récupérée dans un fichier produit par un éditeur de cartes (on peut éventuellement considérer les deux options, et de choisir dans un menu). La génération procédurale est, selon moi, la plus fun (mais mon avis est totalement biaisé), d'autant plus qu'elle pose certaines difficultés intéressantes. La carte doit non seulement s'adapter aux configurations choisies (peu/beaucoup de ressources, relief, climat, etc...), au nombre de joueurs, mais doit surtout être équilibrée. Un joueur ne doit pas apparaître au milieu d'un champ de ressources et un autre au milieu d'une armée de trolls enragés. Il faut aussi qu'il y ait une possibilité de gagner (éviter de séparer tous les joueurs par des montagnes infranchissables).
	
3. Graphismes
	Comme dit précédemment, chaque client est capable d'observer la partie en temps réel. Il faut qu'il puisse déplacer librement sa caméra sur la carte, et, éventuellement, gérer un brouillard de guerre (côté client donc). Tout l'affichage est en 2D, avec une entité par case (pas de bâtiments de plus d'une case) de manière assez usuelle pour un jeu de stratégie de ce type. Sur ce point, le mieux est de se référer à Advance Wars.
	
4. Gestion des IA
	Le gros point du jeu est bien entendu les IAs et le langage de script. Il y a deux possibilités sur ce point :
	* Soit on fait un langage de script très haut niveau et non Turing-Complet, avec des tests et des procédures haut niveau. 
	* Un tel langage permet de réaliser une IA très facilement en quelques minutes, mais cette IA ne sera que pas ou peu capable de mémoriser et d'anticiper. En gros, elle joue en temps réel et c'est tout. Je vous laisse imaginer la galère en cas de brouillard de guerre. Une solution est le mode temps-réel (voir suggestions plus loin).
	* Soit la langage est beaucoup plus puissant et nous permet notamment de gérer des tableaux/entiers/etc... Dans ce cas, on peut mémoriser les résultats de certaines fonctions et anticiper ou adapter plus facilement le comportement de l'IA selon la situation. Cependant, elle serait beaucoup plus longue à coder...
	
5. Entités
	Tout ce qui apparaît sur la carte est une entité. Les ressources, les bâtiments, les unités, les terrains sont des entités. C'est probablement la plus grosse partie du moteur du jeu. Il faut gérer les déplacements à portée variable selon l'unité et le terrain (un tank ne roule pas en montagne...). Chaque unité a des avantages et des inconvénients pour équilibrer (non, on ne crée pas un méga-tank à portée infinie capable de one-shot n'importe quelle unité). Il faut aussi gérer les différents bâtiments : pour aller vraiment loin, il faut pouvoir en construire, certains doivent produire certains types d'unités, d'autres doivent récolter une ressource, etc...

6. L'audio
	Cette partie n'a pas vraiment besoin d'être expliquée, cependant, pour que ça reste un projet de GL, le mieux serait quand même de générer les musiques/sons de manière au moins partiellement procédurale. (Et éviter de le faire sur le serveur...)
	
7. La modularité !! (parce qu'il fallait en parler) 
	Ce n'est pas vraiment une partie, mais plutôt quelque chose qui se rapporte à tout le reste. L'idéal serait d'avoir un système suffisamment modulaire pour pouvoir ajouter aisément une unité/un bâtiment/une ressource (idéalement à partir d'un XML). Comme ça, on pourrait tester le jeu façon prologin avec une unité et un bâtiment (tourelle) et éventuellement en ajouter plus. En gros, il y aurait une partie dédiée au parsing du XML (CDuce FTW).
	
8. Les fleurs et les rivières
	Là je crois que je n'ai même pas besoin d'expliquer l'importance CAPITALE de cette section. Il vaudrait quand même mieux que le jeu ne crashe pas si l'IA décide de ramasser une fleur. Ah, et il faudrait ajouter un cheat code pour faire pop un AK-47.
	
Voilà, trève de trolls, je crois que j'ai fini. Je vais maintenant balancer quelques idées en vrac qu'il faudra surement trier.

* Possibilité d'observer la partie en temps x2,x4,...
* Ajout de spectateurs (qui ne voient pas le brouillard de guerre)
* Différents modes de jeu :
	* jeu normal (2 à 4 IA)
	* jeu temps-réel : possibilité de modifier son IA en temps réel (par exemple, le jeu recharge les IA toutes les 5min, et on est libre de modifier le code). A noter que ceci corrigerait en partie le problème d'un langage de script "trop simple", et que les joueurs participeraient activement à la baston.
	* tournoi (8,16,32 IA)
* Possibilité pour chaque client de choisir si il veut jouer ou faire jouer son IA (mais ça implique de coder une interface utilisateur)
* Gestion de plusieurs ressources, plusieurs types de bâtiments (j'en ai déjà un peu parlé), possibilité de capturer/détruire les bâtiments adverses/neutres, etc... D'ailleurs, j'avais dans l'idée que la condition de victoire serait de détruire le QG adverse.

 
TL;DR : Goto(1)


- Moteur     		~ 4 personnes
	
- Affichage + GUI       ~ 3 ou 4 personnes
	
- Client / Serveur      ~ 2 personnes
	
- Génération cartes 	~ 1 personne
	
- Scripting / parsing   ~ 1 personne
	
- Audio 		~ 1 Théis
	
- Éditeur(s)		~ 2 personnes


Pour ensuite, 
	réfléchir à une première version (minimale jusqu’à l’absurde) du jeu
	réfléchir à la hiérarchie de classes / types
	
Effectivement séparation client / serveur

Suggestion de David : upload des IAs sur le serveur, pas forcément pour l’exécution, mais pour le partage.

MAJ d’avant, on ne peut pas modifier une IA au cours d’une partie. 

API entre client et serveur (ce qui semble raisonnable) :
	-> envoi d’une IA quand même
	<- update de la carte

Client :

* Rendering
    * Live
    * Replay
 
* UI
    * Log in
    * Vue de la map / Configuration
    * Scripting ? Script ——— API —-—> Serveur
    * Observation du jeu
    * Interface hors-temps (replay)
	
	

* Serveur : 

	* Génération de la carte

	* Moteur du jeu
		* Logique du jeu
		* Maintien de l’environnement (et envois aux joueurs) (désolé, là ça déconne un peu niveau affichage)
                         * Interfaces communications A/B (API (.mli) (travailler sans code réseau dans un premier temps, juste une interface))
                         * Interfaces clients qui interagissent (A) avec les joueurs et avec les IAs
                                 * Coup "direct" d'un joueur : recoder par l'envoi d'une IA (quasi-)triviale ?
                         * Interface spectateurs qui interagit (B) avec .. les spectateurs (A faire plus tard)

	* Gestion des IAs

	* Logging (maintien d’un lot) (à transmettre aux spectateurs et joueurs à la fin de la partie)

	* Serveur (« logique », dans le serveur physique)
	* IAs des joueurs (qui interagissent avec le serveur logique et les clients humains)
		* On a deux types d’API, Action et mod(ification)-IA. mod-IA c’est entre les clients humains
		* et le serveur logique, Action entre IA et moteur
	