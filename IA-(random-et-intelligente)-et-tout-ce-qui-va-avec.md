## Ia Random : 

**MAJ :**

**(26/02)**
On enlève le système d'attaque ! On "tue" lorsqu'on va sur la case d'un autre joueur. Il est possible de refaire un système de combats mais c'est assez complexe et je sais pas si on aura le temps. De plus, on est plus obligé d'avoir une ia qui retourne un seul entier, je maintiens donc le système de défense. 
Questions : avec le système de toucher/tué, comment fonctionne la défense ? Est-il possible de se défendre plusieurs coups à la suite (ou obligation de bouger un coup ?)

_______________________________________________________________________________________________________________________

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


