Dans un premier temps, une génération un peu naive est envisagée : 
 - on remplit aléatoirement la carte en associant une certaine probabilité aux tuiles
 - on choisit deux cases aléatoirement, si les échanger augmente "l'homogénéité" globale (a quel point une case et ses voisins sont identiques), on le fait
 - on itère un nombre arbitraire de fois, plus ce nombre est grand, plus les zones homogènes seront grosses, et plus la génération sera longue a l'execution

Evolution prévue : 
 - vérification de la viabilité de la map (les deux camps sont dans la meme composante connexe de tuiles non "water" ni "mountain")
 - choix des spawns des deux armées