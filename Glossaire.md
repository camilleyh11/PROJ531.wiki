Nous allons définir ici les termes propres au domaine du projet:


## le principe de l'échiquier en programmation: 
Un jeu d'échecs comporte 32 pièces, 16 blanches et 16 noires.
Chaque camp possède les pièces suivantes : 1 roi, 1 dame, 2 cavaliers, 2 fous, 2 tours et 8 pions

Une pièce ne peut jamais passer par-dessus une autre pièce excepté le cavalier. 
Une pièce peut être prise par l'adversaire : une pièce est capturée quand une pièce arrive sur la même case qu'une pièce adverse. Dans ce cas la pièce capturée est retirée du jeu. 

## les rôles des pièces et leurs spécificités en programmation: 
#### **le pion:**
***


Le pion peut avancer uniquement avancer de 2 cases lors de son premier déplacement. Pour son deuxième mouvement, il peut seulement avancer d'une case devant lui mais jamais reculer.
La prise d'une pièce adverse se fait en diagonale, et d'une case. 
> **La  prise en passant** obéit à des règles strictes:  Lorsqu’un pion se trouve sur la cinquième rangée et que l’adversaire avance de deux cases un pion d’une colonne voisine (les deux pions se retrouvent alors côte-à-côte sur la même rangée), le premier pion peut prendre le second. 
Le joueur avance ensuite son pion en diagonale sur la sixième rangée et la colonne du pion adverse, et ôte ce dernier de l’échiquier. 
**La promotion** se manifeste lorsque le pion a traversé tout l'échiquier et se transforme en l'une des pièces suivantes : cavalier, tour, fou ou dame.

#### **la tour:**
***


La tour se déplace verticalement et horizontalement. Elle peut se déplacer tant qu'elle n'est pas bloquée par une autre pièce du jeu.

#### **le cavalier:**
***


Le cavalier est la seule pièce qui peut passer par-dessus   d'autres pièces.

#### **le fou:**
***


Le fou se déplace en diagonale. Il peut se déplacer tant qu'il n'est pas bloqué par une autre pièce.

#### **le roi:**
***

Il peut se déplacer dans les 8 directions possibles.
Le **roque** est le seul coup qui permet de déplacer 2 pièces simultanément.
Il a pour but de mettre le Roi à l'abri et de centraliser la Tour avec laquelle il a "Roqué".

Il existe 2 sortes de Roque: 	
##### **Le petit Roque :**
Entre le Roi et sa Tour 2 Cases sont vides.
Le Roi se déplace de 2 cases vers sa Tour.
  	 
##### **Le Grand Roque:**
Entre le Roi et sa Tour 3 cases sont vides.
Le Roi se déplace de 2 cases vers sa Tour .
  	 
Pour que le ROQUE soit réalisable:
> 1. Ni le Roi, ni la Tour ne doivent avoir bougé.
> 2. Le Roi ne doit pas être en échec.
> 3. Le Roi ne doit pas traverser une case où il serait en échec.
> 4. Les cases le reliant à sa Tour doivent être vides.
> 5. Si le Roi durant la partie a subi des échecs, mais les a parés sans bouger de place, le Roque est possible.

##### **le pat:** 
C'est une position dans laquelle le roi de la défense ne peut plus jouer sans se mettre en danger.        La partie est alors déclarée nulle (Il n'y a ni vainqueur, ni vaincu).                                   Le pat met donc immédiatement fin à la partie. 
> Le Pat est parfois le seul recours pour ne pas perdre la partie. 

#### **la reine:**
***

La dame est une pièce à longue portée. C'est à dire qu'elle est capable de se déplacer en ligne droite, verticalement, horizontalement, et diagonalement, sur un nombre quelconque de cases inoccupées. 
Au final, pour connaitre ses déplacements, il suffit de combiner les cases atteignables par un fou et d'une tour. 

## La règle des 50 coups:
Cette règle autorise qu’un des joueurs peut demander la partie nulle si 50 coups se sont écoulés depuis la dernière capture ou l'avancée d’un pion. 
Au cas où l’un des joueurs continuerait à jouer indéfiniment sans progresser vers un mat, cette règle permet de mettre fin à une partie.