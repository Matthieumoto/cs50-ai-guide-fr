# Semaine 3 : Optimisation (Optimization)

> On apprend à choisir la meilleure option parmi beaucoup de possibles : recherche locale, programmation linéaire et problèmes de contraintes. Le projet applique les contraintes à la génération de mots croisés.

## Liens
| Ressource | Lien |
|---|---|
| Vidéo du cours (YouTube, sous-titres FR auto possibles) | <https://youtu.be/qK46ET1xk2A> |
| Page officielle de la semaine | <https://cs50.harvard.edu/ai/weeks/3/> |
| Notes du cours (anglais) | <https://cs50.harvard.edu/ai/notes/3/> |
| Diapositives (PDF) | <https://cdn.cs50.net/ai/2020/spring/lectures/3/lecture3.pdf> |
| Code montré en cours | <https://cdn.cs50.net/ai/2020/spring/lectures/3/src3.zip> |
| Quiz | <https://cs50.harvard.edu/ai/quizzes/3/> |

## Le cours en bref

### 1. Optimisation et recherche locale (local search)
Optimiser, c'est trouver la meilleure option parmi un ensemble d'options.
La recherche locale garde **un seul état courant** et le remplace par un voisin.
Elle ne cherche pas un chemin, elle cherche une bonne réponse.
Elle donne souvent une réponse "assez bonne" avec peu de calcul.

Exemple : placer 2 hôpitaux sur une carte pour que chaque maison soit proche d'un hôpital.
- Un **état (state)** = une disposition des maisons et des hôpitaux.
- Le **coût (cost)** = somme des distances (Manhattan) de chaque maison à l'hôpital le plus proche.
- Un **voisin (neighbor)** = le même état avec un hôpital déplacé d'une case.

On parle de **fonction de coût (cost function)** quand on veut minimiser, et de **fonction objectif (objective function)** quand on veut maximiser.

### 2. Escalade (hill climbing)
Principe : on regarde les voisins. Si l'un est meilleur, on s'y déplace. Sinon, on s'arrête.
Problème : l'algorithme est myope. Il peut rester coincé sur :
| Piège | Explication |
|---|---|
| Optimum local (local maximum / minimum) | Meilleur que ses voisins, mais pas le meilleur de tous |
| Optimum global (global maximum / minimum) | Le vrai meilleur état |
| Plateau (flat) | Plusieurs états voisins de même valeur : aucune direction ne s'améliore |
| Épaule (shoulder) | Plateau qui finit par monter d'un côté |

### 3. Variantes de l'escalade
| Variante | Idée |
|---|---|
| Steepest-ascent | Prendre le meilleur voisin (version de base) |
| Stochastic | Choisir au hasard parmi les voisins meilleurs |
| First-choice | Prendre le premier voisin meilleur trouvé |
| Random-restart | Recommencer plusieurs fois depuis un état au hasard, garder le meilleur résultat |
| Local beam search | Suivre les k meilleurs voisins à la fois |

Aucune variante ne garantit d'éviter tous les pièges.

### 4. Recuit simulé (simulated annealing)
Idée venue de la métallurgie : on chauffe, puis on refroidit lentement.
- Au début, la **température** est haute : l'algorithme accepte parfois un voisin **moins bon**.
- Peu à peu, la température baisse : il devient plus strict.
- Un voisin moins bon est accepté avec une probabilité qui baisse quand il est très mauvais ou quand la température est basse.

Cela permet de sortir d'un optimum local.

### 5. Voyageur de commerce (traveling salesman)
Il faut passer par tous les points avec le trajet le plus court (exemple : une livraison).
Tester tous les trajets est trop long : 10 points donnent déjà 3 628 800 trajets.
Le recuit simulé trouve un bon trajet à moindre coût.

### 6. Programmation linéaire (linear programming)
On optimise une expression linéaire (de la forme `a1*x1 + a2*x2 + ...`) sous des contraintes linéaires.
Trois ingrédients :
1. Une fonction de coût à minimiser.
2. Des contraintes (somme inférieure ou égale à une valeur, ou égale à une valeur).
3. Des bornes sur chaque variable (par exemple pas de valeur négative).

Exemple du cours : deux machines avec un coût horaire, une main-d'oeuvre limitée et une production minimale à atteindre.
Une contrainte "supérieur ou égal" se réécrit en "inférieur ou égal" en multipliant par -1.
On ne code pas l'algorithme soi-même : on utilise des méthodes toutes faites (Simplex, Interior-Point), par exemple `scipy.optimize.linprog`.

### 7. Problèmes de satisfaction de contraintes (constraint satisfaction)
Un tel problème a trois éléments :
- des **variables** ;
- un **domaine (domain)** de valeurs possibles pour chaque variable ;
- des **contraintes (constraints)**.

Exemples : le sudoku (cases = variables, chiffres 1 à 9 = domaine) ou un planning d'examens (matières = variables, jours = domaine, deux matières suivies par le même étudiant ne peuvent pas tomber le même jour).
On le dessine comme un graphe : un noeud par variable, une arête entre deux variables liées par une contrainte.

| Type de contrainte | Sens |
|---|---|
| Dure (hard) | Doit absolument être respectée |
| Souple (soft) | Exprime une préférence |
| Unaire (unary) | Porte sur une seule variable (ex. A n'est pas lundi) |
| Binaire (binary) | Porte sur deux variables (ex. A et B sont différentes) |

### 8. Cohérence de noeud et d'arc
- **Cohérence de noeud (node consistency)** : chaque valeur du domaine d'une variable respecte ses contraintes unaires.
- **Cohérence d'arc (arc consistency)** : pour rendre X cohérente avec Y, toute valeur de X doit avoir au moins une valeur compatible dans Y. Les valeurs sans partenaire sont retirées du domaine de X.

Exemple : A vaut mardi ou mercredi, B vaut seulement mercredi, et A doit différer de B. Mercredi pour A ne laisse rien à B. On retire donc mercredi du domaine de A.

L'algorithme **AC-3** applique cette idée à tout le problème avec une file d'arcs à vérifier :
- Si un domaine est modifié, des arcs voisins sont à revérifier.
- Si un domaine devient vide, le problème est impossible.

AC-3 simplifie le problème mais ne le résout pas toujours : il ne regarde que des paires de variables.

### 9. Recherche avec retour arrière (backtracking search)
Le problème peut se voir comme une recherche : on part d'une affectation vide, et chaque action donne une valeur à une variable. Mais le faire naïvement est très lent.

Le **retour arrière** est une fonction récursive :
- elle affecte une valeur à une variable ;
- elle continue tant que les contraintes sont respectées ;
- si elle tombe dans une impasse, elle revient en arrière et essaie autre chose.

Vocabulaire : une **affectation (assignment)** est complète quand toutes les variables ont une valeur, et cohérente quand aucune contrainte n'est violée.

### 10. Inférence et heuristiques
**Inférence (inference)** : on peut refaire une passe de cohérence d'arc après chaque nouvelle affectation. Cela détecte les impasses plus tôt. On le fait en ne vérifiant que les arcs liés à la variable qui vient d'être affectée.

Une **heuristique** est une règle pratique : souvent efficace, jamais garantie.
| Heuristique | Sert à | Règle |
|---|---|---|
| MRV (Minimum Remaining Values) | Choisir la variable | Prendre celle qui a le moins de valeurs restantes |
| Degré (degree) | Départager les égalités | Prendre celle qui a le plus de voisins |
| LCV (Least Constraining Values) | Choisir la valeur | Prendre celle qui gêne le moins les variables voisines |

## Petit lexique
| Français | Anglais | En une phrase |
|---|---|---|
| Optimisation | Optimization | Choisir la meilleure option parmi plusieurs |
| Recherche locale | Local search | Recherche qui garde un seul état et passe à un voisin |
| Fonction de coût | Cost function | Valeur à minimiser |
| Fonction objectif | Objective function | Valeur à maximiser |
| Escalade | Hill climbing | Se déplacer vers le meilleur voisin tant que ça améliore |
| Optimum local | Local maximum / minimum | Meilleur que ses voisins mais pas que tous les états |
| Recuit simulé | Simulated annealing | Accepter parfois un pas en arrière, de moins en moins avec le temps |
| Contrainte | Constraint | Règle que la solution doit respecter |
| Domaine | Domain | Ensemble des valeurs qu'une variable peut prendre |
| Cohérence de noeud | Node consistency | Le domaine respecte les contraintes unaires |
| Cohérence d'arc | Arc consistency | Chaque valeur a un partenaire compatible chez le voisin |
| Retour arrière | Backtracking | Revenir en arrière après une impasse |
| Affectation | Assignment | Dictionnaire variable vers valeur |
| Heuristique | Heuristic | Règle pratique, souvent utile, non garantie |

## Projet : crossword

**Objectif :** écrire une IA qui remplit une grille de mots croisés avec une liste de mots donnée.

| | |
|---|---|
| Consigne officielle | <https://cs50.harvard.edu/ai/projects/3/crossword/> |
| Fichiers de départ | <https://cdn.cs50.net/ai/2023/x/projects/3/crossword.zip> (déjà dans `cs50-ai/semaine-3/crossword`) |
| Dépendances | `pip3 install Pillow` (pour créer l'image de la grille) |

### Ce qu'on te donne
| Fichier | Rôle |
|---|---|
| `crossword.py` | Déjà complet. Ne pas le modifier. Définit `Variable` et `Crossword`. |
| `generate.py` | Classe `CrosswordCreator` avec des fonctions à compléter. Contient aussi `print`, `save`, `letter_grid` et `solve`. |
| `data/structure1.txt` à `3` | Forme de la grille : `_` = case à remplir, autre caractère = case bloquée. |
| `data/words1.txt` à `3` | Vocabulaire : un mot par ligne. |

Une `Variable` est un emplacement de mot. Elle est décrite par :
- sa ligne de départ `i` et sa colonne de départ `j` ;
- sa direction : `Variable.ACROSS` (horizontal) ou `Variable.DOWN` (vertical) ;
- sa longueur.

Sur un objet `crossword`, tu trouves :
| Attribut | Contenu |
|---|---|
| `height`, `width` | Taille de la grille |
| `structure` | Liste 2D de booléens : `True` si la case est à remplir |
| `words` | Ensemble des mots du vocabulaire |
| `variables` | Ensemble des `Variable` |
| `overlaps` | Dictionnaire : `overlaps[v1, v2]` vaut `None` si pas de croisement, sinon un couple `(i, j)` |
| `neighbors(v)` | Méthode qui renvoie les variables qui croisent `v` |

Le couple `(i, j)` se lit : la lettre à l'indice `i` du mot de `v1` doit être égale à la lettre à l'indice `j` du mot de `v2`.

Dans `CrosswordCreator`, `self.domains` est un dictionnaire : variable vers ensemble de mots possibles. Au départ, chaque variable a tous les mots du vocabulaire.
Une affectation (assignment) est un dictionnaire variable vers mot.
La fonction `solve` appelle pour toi, dans l'ordre : `enforce_node_consistency`, `ac3`, puis `backtrack` avec une affectation vide.

Les contraintes du problème :
- **unaire** : un mot doit avoir la longueur de sa variable ;
- **binaire** : au croisement de deux variables, la lettre doit être la même ;
- **en plus** : tous les mots doivent être différents.

### Ce que tu dois écrire
Huit fonctions dans `generate.py` :

1. `enforce_node_consistency(self)`
   - Reçoit : rien (agit sur `self.domains`).
   - Rend : rien.
   - Règle : à la fin, chaque mot d'un domaine a la bonne longueur pour sa variable. Pour retirer un mot : `self.domains[v].remove(x)`.

2. `revise(self, x, y)`
   - Reçoit : deux variables `x` et `y`.
   - Rend : `True` si le domaine de `x` a été modifié, sinon `False`.
   - Règle : rendre `x` cohérente en arc avec `y` (notion vue en cours). Le domaine de `y` ne doit pas changer. Utilise `self.crossword.overlaps`.

3. `ac3(self, arcs=None)`
   - Reçoit : une liste facultative d'arcs `(x, y)`. Si `arcs` vaut `None`, on part de tous les arcs du problème.
   - Rend : `False` si un domaine est devenu vide, sinon `True`.
   - Règle : c'est l'algorithme AC-3 vu en cours. Tu peux t'appuyer sur `revise`. Pas besoin de gérer l'unicité des mots ici.

4. `assignment_complete(self, assignment)`
   - Reçoit : une affectation.
   - Rend : `True` si chaque variable du puzzle a une valeur, sinon `False`. La valeur elle-même n'est pas examinée.

5. `consistent(self, assignment)`
   - Reçoit : une affectation, éventuellement incomplète.
   - Rend : `True` si elle respecte toutes les contraintes, sinon `False`.
   - Règle : les mots sont tous distincts, chaque mot a la bonne longueur, aucun conflit de lettre entre voisins.

6. `order_domain_values(self, var, assignment)`
   - Reçoit : une variable et l'affectation en cours.
   - Rend : une liste de toutes les valeurs du domaine de `var`, triée selon l'heuristique LCV.
   - Règle : pour chaque valeur, on compte combien de choix elle élimine chez les voisins non encore affectés. Ordre croissant. En cas d'égalité, l'ordre est libre. Les voisins déjà affectés ne comptent pas.

7. `select_unassigned_variable(self, assignment)`
   - Reçoit : une affectation incomplète.
   - Rend : une seule variable non affectée.
   - Règle : celle qui a le moins de valeurs restantes (MRV). En cas d'égalité, celle qui a le plus de voisins (degré). Encore égalité : libre.

8. `backtrack(self, assignment)`
   - Reçoit : une affectation, éventuellement incomplète.
   - Rend : une affectation complète qui satisfait tout, ou `None` si c'est impossible.
   - Règle : recherche avec retour arrière (vue en cours). Tu peux ajouter de l'inférence avec `ac3` (d'où l'argument `arcs`), mais ce n'est pas obligatoire.

Tu peux ajouter tes propres fonctions et importer la bibliothèque standard Python.

### Points d'attention
- Ne modifie **pas** `crossword.py`.
- Dans `generate.py`, ne modifie que les fonctions demandées (et ajoute des fonctions si besoin).
- Seule exception de bibliothèque : `numpy` et `pandas` sont autorisés, aucun autre module tiers.
- `self.domains` contient des ensembles (`set`). Pense à ce qui arrive si tu modifies un ensemble pendant que tu le parcours.
- Pour `ac3`, un domaine vide doit faire renvoyer `False`.
- Pour `order_domain_values` et `select_unassigned_variable`, la consigne conseille de commencer sans heuristique (ordre quelconque), puis d'ajouter l'heuristique une fois que tout marche. Le résultat reste correct, seulement plus lent.
- Pour trier une liste selon un critère, Python propose `sorted` et `list.sort` avec l'argument `key`.

### Tester
```
python3 generate.py data/structure1.txt data/words1.txt
python3 generate.py data/structure1.txt data/words1.txt output.png
```
Remplace `1` par `2` ou `3` pour les autres grilles. Si une solution existe, la grille s'affiche dans le terminal. Avec un troisième argument, une image est créée. Si aucune solution n'existe, le programme l'indique.

### Rendre
- `outils/cs50.sh verifier` (check50), `outils/cs50.sh style` (style50), `outils/cs50.sh rendre` (submit50), depuis le dossier du projet, ou les tâches VS Code "CS50 : ...".
- Commandes officielles :
  - `check50 ai50/projects/2024/x/crossword`
  - `style50 generate.py`
  - `submit50 ai50/projects/2024/x/crossword`

### Avant de rendre
- [ ] Les trois grilles se résolvent (ou signalent qu'il n'y a pas de solution).
- [ ] `crossword.py` n'a pas été modifié.
- [ ] Seules des bibliothèques autorisées sont importées.
- [ ] Les huit fonctions sont complétées.
- [ ] `check50` est vert.
- [ ] `style50` ne signale rien d'important.

---
Adapté et traduit de [CS50's Introduction to Artificial Intelligence with Python](https://cs50.harvard.edu/ai/) (Harvard University), sous licence [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Ce guide n'est pas officiel.

[Retour au sommaire](../README.md)
