# Semaine 0 : Recherche (Search)

> On apprend comment un programme trouve un chemin ou un bon coup à jouer : parcours de graphes (profondeur, largeur, A*) puis jeux à deux joueurs (Minimax). Les deux projets : trouver le lien le plus court entre deux acteurs, et créer une IA imbattable au morpion.

## Liens

| Ressource | Lien |
|---|---|
| Vidéo du cours (YouTube, sous-titres FR auto possibles) | <https://youtu.be/WbzNRTTrX0g> |
| Page officielle de la semaine | <https://cs50.harvard.edu/ai/weeks/0/> |
| Notes du cours (anglais) | <https://cs50.harvard.edu/ai/notes/0/> |
| Diapositives (PDF) | <https://cdn.cs50.net/ai/2020/spring/lectures/0/lecture0.pdf> |
| Code montré en cours | <https://cdn.cs50.net/ai/2020/spring/lectures/0/src0.zip> |
| Quiz | <https://cs50.harvard.edu/ai/quizzes/0/> |

## Le cours en bref

### 1. Qu'est-ce que l'IA dans ce cours ?
L'IA regroupe des techniques qui donnent au programme un comportement "intelligent". Le cours en voit sept familles :

| Semaine | Thème | Exemple |
|---|---|---|
| 0 | Recherche | Un GPS qui trouve le meilleur trajet |
| 1 | Connaissances | Déduire des faits à partir de règles |
| 2 | Incertitude | Raisonner avec des probabilités |
| 3 | Optimisation | Chercher la meilleure solution, pas juste une solution |
| 4 | Apprentissage | Un filtre anti-spam qui apprend |
| 5 | Réseaux de neurones | Structure inspirée du cerveau |
| 6 | Langage | Comprendre le langage humain |

### 2. Problème de recherche : le vocabulaire
Un problème de recherche, c'est : un point de départ, un but, et il faut trouver comment aller de l'un à l'autre.

- **Agent** : celui qui perçoit et agit (dans un GPS : la voiture).
- **État (state)** : une situation possible. Dans un taquin (15 puzzle), c'est une disposition des cases.
- **État initial** : d'où on part.
- **Actions** : les choix possibles dans un état (glisser une case du taquin).
- **Modèle de transition (transition model)** : l'état obtenu après une action.
- **Espace d'états (state space)** : tous les états atteignables. On peut le dessiner comme un graphe : états = points, actions = flèches.
- **Test de but (goal test)** : "suis-je arrivé ?"
- **Coût du chemin (path cost)** : ce que coûte un trajet (temps, distance...).
- **Solution optimale** : celle qui a le coût le plus bas.

### 3. Le noeud (node)
Un noeud est une petite fiche qui retient :

1. un état,
2. son parent (le noeud d'où on vient),
3. l'action qui a mené ici,
4. le coût depuis le départ.

Grâce au parent, une fois le but trouvé, on remonte la chaîne pour reconstituer le chemin. Un noeud ne cherche pas : il stocke seulement de l'information.

### 4. La frontière (frontier) et l'ensemble exploré
La frontière est la liste des noeuds "à visiter". Le principe général, vu en cours :

- On part avec le noeud initial dans la frontière.
- Frontière vide : il n'y a pas de solution.
- Sinon, on retire un noeud. Si c'est le but, c'est fini. Sinon on ajoute ses voisins à la frontière.
- On garde un ensemble des états déjà explorés (explored set) pour ne pas tourner en rond.

La seule différence entre les algorithmes : **quel noeud retirer en premier ?**

### 5. Parcours en profondeur (DFS, depth-first search)
La frontière est une **pile** (stack) : dernier entré, premier sorti. On va le plus loin possible dans une direction avant d'essayer les autres.

- Image : chercher ses clés en vidant chaque poche du pantalon une par une avant d'aller voir ailleurs.
- Avantage : peut être très rapide si on a de la chance.
- Défaut : la solution trouvée n'est pas forcément la meilleure, et dans le pire cas on explore tout.

### 6. Parcours en largeur (BFS, breadth-first search)
La frontière est une **file** (queue) : premier entré, premier sorti. On fait un pas dans toutes les directions, puis un deuxième pas partout, etc.

- Image : regarder une poche, puis un tiroir, puis la table, avant de revenir à l'autre poche.
- Avantage : trouve toujours le chemin le plus court (en nombre de pas).
- Défaut : souvent plus long à s'exécuter, et il garde beaucoup de noeuds en mémoire.

### 7. Recherche informée : gloutonne et A*
DFS et BFS sont **non informés** : ils n'ont aucune idée de la direction du but. Une recherche **informée** utilise une estimation, l'**heuristique** h(n).

- Exemple : dans un labyrinthe, la **distance de Manhattan** compte les pas en haut/bas/gauche/droite jusqu'au but, en ignorant les murs.
- **Recherche gloutonne (greedy best-first)** : on développe le noeud qui semble le plus proche du but. Rapide, mais l'heuristique peut se tromper.
- **A\*** : on regarde "coût déjà payé + estimation du reste". Elle abandonne un chemin dès qu'un autre devient plus prometteur.
- A* est optimale si l'heuristique est **admissible** (ne surestime jamais le vrai coût) et **cohérente** (consistent).

### 8. Recherche adversariale : Minimax
Ici, un adversaire veut le contraire de nous (morpion, échecs). On donne une valeur à la fin de partie : +1 si X gagne, -1 si O gagne, 0 pour une égalité.

- Le joueur **maximisant** (X) cherche le score le plus haut.
- Le joueur **minimisant** (O) cherche le score le plus bas.
- Minimax simule toutes les parties possibles à partir de l'état actuel, par récursion, en supposant que l'adversaire joue au mieux.

Pour modéliser le morpion, on utilise ces notions : état initial, `Player(s)` (à qui le tour), `Actions(s)` (coups légaux), `Result(s, a)` (plateau après un coup), `Terminal(s)` (partie finie ?), `Utility(s)` (valeur finale).

### 9. Élagage alpha-bêta (alpha-beta pruning)
Une optimisation de Minimax. Si on voit qu'une branche donnera forcément un résultat pire qu'une option déjà connue, on arrête de l'étudier. On gagne beaucoup de calculs sans changer le résultat.

### 10. Minimax à profondeur limitée
Il y a 255 168 parties de morpion possibles, mais un nombre énorme aux échecs. On limite donc le nombre de coups simulés et on utilise une **fonction d'évaluation** qui estime la valeur d'une position sans aller jusqu'à la fin.

## Petit lexique

| Français | Anglais | En une phrase |
|---|---|---|
| Agent | agent | Ce qui perçoit son environnement et agit dessus |
| État | state | Une configuration possible du problème |
| Action | action | Un choix possible dans un état |
| Modèle de transition | transition model | Dit quel état on obtient après une action |
| Espace d'états | state space | Tous les états atteignables depuis le départ |
| Test de but | goal test | Vérifie si on est arrivé |
| Coût du chemin | path cost | Valeur numérique d'un trajet |
| Noeud | node | État + parent + action + coût |
| Frontière | frontier | Liste des noeuds qu'il reste à explorer |
| Pile / File | stack / queue | Dernier entré premier sorti / premier entré premier sorti |
| Heuristique | heuristic | Estimation de la distance au but |
| Minimax | minimax | Algorithme de jeu à deux joueurs aux objectifs opposés |
| Fonction d'utilité | utility | Valeur d'une partie terminée (-1, 0 ou 1) |
| Élagage alpha-bêta | alpha-beta pruning | Ignorer les branches qui ne peuvent pas être meilleures |

## Projet : degrees

**Objectif :** trouver le plus court enchaînement de films qui relie deux acteurs (le jeu "Six degrés de Kevin Bacon").

| | |
|---|---|
| Consigne officielle | <https://cs50.harvard.edu/ai/projects/0/degrees/> |
| Fichiers de départ | <https://cdn.cs50.net/ai/2023/x/projects/0/degrees.zip> (déjà dans `cs50-ai/semaine-0/degrees`) |
| Dépendances | aucune |

### Ce qu'on te donne
- `degrees.py` : le programme principal. Il charge les données, demande deux noms, appelle `shortest_path` et affiche le chemin.
- `util.py` : contient `Node`, `StackFrontier` et `QueueFrontier` vus en cours. Tu peux les utiliser (et les modifier si tu veux).
- Dossiers `small/` et `large/` : mêmes fichiers, `small` est beaucoup plus petit, idéal pour tester.
  - `people.csv` : id (celui d'IMDb), nom, année de naissance.
  - `movies.csv` : id, titre, année.
  - `stars.csv` : paires `person_id` / `movie_id` ("cette personne a joué dans ce film").
- Dans `degrees.py`, trois structures sont déjà remplies :
  - `names` : nom vers ensemble d'ids (plusieurs personnes peuvent avoir le même nom).
  - `people` : id vers nom, naissance et films.
  - `movies` : id vers titre, année et acteurs.
- `neighbors_for_person` est fournie : elle prend l'id d'une personne et renvoie un ensemble de couples `(movie_id, person_id)` pour tous ceux qui ont joué avec elle.

Le problème est un problème de recherche : les **états** sont des personnes, les **actions** sont des films. La consigne indique d'utiliser la recherche en largeur, vue en cours, pour obtenir le chemin le plus court.

### Ce que tu dois écrire
1. `shortest_path(source, target)`
   - Reçoit : l'id de la personne de départ et l'id de la personne cible.
   - Renvoie : une liste de couples `(movie_id, person_id)`, chaque couple étant le prochain pas du chemin de `source` vers `target`. Chaque couple est un tuple de deux chaînes.
   - Exemple de format : `[(1, 2), (3, 4)]` veut dire que la source a joué dans le film 1 avec la personne 2, qui a joué dans le film 3 avec la personne 4, qui est la cible.
   - S'il y a plusieurs chemins de même longueur minimale, n'importe lequel convient.
   - S'il n'existe aucun chemin, renvoie `None`.

### Points d'attention
- Ne modifie rien d'autre que `shortest_path` dans `degrees.py`. Tu peux ajouter des fonctions et importer des modules de la bibliothèque standard Python.
- Pas de module externe : ça empêcherait `check50` de fonctionner.
- Astuce de la consigne : au lieu de tester le but quand on retire un noeud de la frontière (comme en cours), on peut le tester dès l'ajout du noeud. Si c'est le but, on peut répondre tout de suite.
- Rappelle-toi que l'ensemble exploré sert à ne pas repasser par les mêmes personnes.
- Attention au cas où la source et la cible sont la même personne, ou ne sont pas reliées.

### Tester
```
python3 degrees.py small
python3 degrees.py large
```
Sans argument, le programme utilise `large`. Il te demande deux noms, par exemple :
```
Name: Jennifer Lawrence
Name: Tom Hanks
```
Sur `small`, tu peux comparer avec les chemins attendus de l'exemple de la consigne (Jennifer Lawrence et Tom Hanks sont à 2 degrés via Kevin Bacon).

### Rendre
- `outils/cs50.sh verifier` (check50), `outils/cs50.sh style` (style50), `outils/cs50.sh rendre` (submit50), depuis le dossier du projet, ou les tâches VS Code "CS50 : ...".
- Commandes officielles : `check50 ai50/projects/2024/x/degrees`, `style50 degrees.py`, `submit50 ai50/projects/2024/x/degrees`.
- Si tu envoies avec Git à la main, n'inclus pas les dossiers `large` et `small`.

### Avant de rendre
- [ ] `shortest_path` renvoie bien une liste de tuples `(movie_id, person_id)`
- [ ] Elle renvoie `None` quand il n'y a pas de chemin
- [ ] Testé sur `small` puis sur `large`
- [ ] Aucun autre morceau de `degrees.py` modifié
- [ ] `check50` et `style50` passent

## Projet : tictactoe

**Objectif :** programmer une IA de morpion qui joue toujours le meilleur coup grâce à l'algorithme Minimax.

| | |
|---|---|
| Consigne officielle | <https://cs50.harvard.edu/ai/projects/0/tictactoe/> |
| Fichiers de départ | <https://cdn.cs50.net/ai/2023/x/projects/0/tictactoe.zip> (déjà dans `cs50-ai/semaine-0/tictactoe`) |
| Dépendances | `pip3 install -r requirements.txt` |

### Ce qu'on te donne
- `tictactoe.py` : la logique du jeu, à compléter.
  - Trois constantes : `X`, `O` et `EMPTY`.
  - `initial_state` : renvoie le plateau de départ.
- `runner.py` : déjà écrit, lance l'interface graphique (pygame). Tu n'y touches pas.
- `OpenSans-Regular.ttf` : la police utilisée par l'interface.
- `requirements.txt` : les modules à installer.

Le plateau est une liste de 3 listes (les 3 lignes). Chaque case contient `X`, `O` ou `EMPTY`.

### Ce que tu dois écrire
1. `player(board)`
   - Reçoit un plateau, renvoie à qui est le tour (`X` ou `O`).
   - `X` joue en premier, ensuite on alterne.
   - Sur un plateau terminal, n'importe quelle valeur est acceptée.
2. `actions(board)`
   - Renvoie un ensemble (set) de tous les coups possibles.
   - Un coup est un tuple `(i, j)` : `i` = ligne (0, 1 ou 2), `j` = colonne (0, 1 ou 2).
   - Un coup possible = une case encore vide.
   - Sur un plateau terminal, n'importe quelle valeur est acceptée.
3. `result(board, action)`
   - Renvoie le nouveau plateau obtenu quand le joueur dont c'est le tour joue `action`.
   - Le plateau d'origine ne doit **pas** être modifié (Minimax essaie plein de coups hypothétiques).
   - Si l'action n'est pas valide, lève une exception.
4. `winner(board)`
   - Renvoie `X` ou `O` s'il y a un gagnant, sinon `None`.
   - Trois symboles alignés : en ligne, en colonne ou en diagonale.
   - On suppose qu'il y a au plus un gagnant.
5. `terminal(board)`
   - Renvoie `True` si la partie est finie (victoire ou plateau plein), sinon `False`.
6. `utility(board)`
   - Pour un plateau terminal : `1` si X a gagné, `-1` si O a gagné, `0` en cas d'égalité.
7. `minimax(board)`
   - Renvoie le meilleur coup `(i, j)` pour le joueur dont c'est le tour.
   - Si plusieurs coups sont aussi bons, n'importe lequel convient.
   - Si le plateau est terminal, renvoie `None`.

### Points d'attention
- Ne change pas la signature des fonctions (nombre et ordre des arguments).
- `result` ne doit pas modifier le plateau reçu : pense à une copie profonde (`copy.deepcopy`) avant de changer une case.
- On peut ajouter des fonctions utilitaires, à condition que leur nom n'entre pas en conflit avec ceux du module.
- Tu peux supposer que les plateaux reçus sont valides (3 lignes de 3 valeurs).
- L'élagage alpha-bêta est facultatif mais rend l'IA plus rapide.
- Au morpion, le meilleur jeu des deux côtés donne une égalité : tu ne dois jamais battre ton IA.
- Pour tester tes fonctions dans un autre fichier : `from tictactoe import initial_state`.

### Tester
```
pip3 install -r requirements.txt
python3 runner.py
```
Joue contre ton IA. Elle ne doit jamais perdre. Teste aussi chaque fonction séparément sur de petits plateaux écrits à la main (plateau vide, presque plein, victoire en ligne, en colonne, en diagonale, égalité).

### Rendre
- `outils/cs50.sh verifier` (check50), `outils/cs50.sh style` (style50), `outils/cs50.sh rendre` (submit50), depuis le dossier du projet, ou les tâches VS Code "CS50 : ...".
- Commandes officielles : `check50 ai50/projects/2024/x/tictactoe`, `style50 tictactoe.py`, `submit50 ai50/projects/2024/x/tictactoe`.

### Avant de rendre
- [ ] Les 7 fonctions sont écrites avec les bons types de retour
- [ ] `result` ne modifie pas le plateau d'origine
- [ ] `minimax` renvoie `None` sur un plateau terminal
- [ ] L'IA ne perd jamais dans `runner.py`
- [ ] `check50` et `style50` passent

---
Adapté et traduit de [CS50's Introduction to Artificial Intelligence with Python](https://cs50.harvard.edu/ai/) (Harvard University), sous licence [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Ce guide n'est pas officiel.

[Retour au sommaire](../README.md)
