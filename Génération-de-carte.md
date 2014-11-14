Dans un premier temps, une génération un peu naive est envisagée : 
 - on remplit aléatoirement la carte en associant une certaine probabilité aux tuiles
 - on choisit deux cases aléatoirement, si les échanger augmente "l'homogénéité" globale (a quel point une case et ses voisins sont identiques), on le fait
 - on itère un nombre arbitraire de fois, plus ce nombre est grand, plus les zones homogènes seront grosses, et plus la génération sera longue a l'execution
 - on place des plages en isoland un pourcentage des voisins d'eau viables, que l'on nomme graines, et on fait grandir des plages sur la côte autours de ces graines
 - on fait spawner les armées pas trop près les unes des autres, pas trop près des bords, a partir d'un carré 3*3 de plaine
 - on vérifie la viabilité de la map (les armées sont dans la meme composante connexe de tuiles où on peut marcher)
