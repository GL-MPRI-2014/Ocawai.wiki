3 couches : Player, Serveur et Moteur. Le player sera au final éventuellement divisé entre "son" moteur (cf. la classe player) et son client pour les transferts d'info, mais ce dernier pourrait en fait juste être les getters, setters et adds. A voir plus tard.

Dans un premier temps, test bidon qui ne fera que faire passer les commandes (et qui sera éventuellement dans un des autres fichiers (moteur ?))

## Warning, le dessin passe pas du tout en mode lecture. Passez en _edit_ pour bien le voir. 

Player <-------> Serveur <-------> Moteur

* get_parameters : <br \>
<------------- appel <------------- <br \>
-------------> retour ------------> <br \>

* get_next_action : <br \>
<------------- appel <------------- <br \>
-------------> retour ------------> <br \>

* send_vraie_action : <br \>
<------------- appel <------------- <br \>

* send_log : <br \>
<------------- appel <------------- <br \>
