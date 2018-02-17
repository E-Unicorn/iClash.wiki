## Ia Random : 

Doit prendre en paramètre les coordonnées de la map et le statut défense (pour pas que l'ia se fasse buter en mode défense).

- Faire un booléen pour le statut de défense.
- Faire plusieurs switch entre choix de mouvement, d'attaque ou de défense. Le mouvement de l'ia random sera aussi aléatoire, faire un switch des 4 directions possible (attention, prendre en compte le fait si l'ia est au bord de la map !).
--> faire une fonction mouvement random pour cette ia

Retourne les nouvelles coordonnées et le statut de défense.


## Ia intelligente : 

Doit prendre les mêmes paramètres que l'ia random et doit renvoyer la même chose.

Plusieurs étapes : 

- Radar : dans un rayon de x cases (à définir, doit peut-être dépendre de la taille de la map).

En fonction du résultat : 

      - Si l'ia est au bord de la map => bouge vers le centre
      - Si l'ia a un joueur dans son rayon du radar, elle l'attaque (dépend de comment on définit la portée des attaques)
      - Si l'ia est ni au bord, ni en "danger", elle joue la défensive (reste immobile en mode défense)


