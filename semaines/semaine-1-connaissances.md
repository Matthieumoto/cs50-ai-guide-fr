# Semaine 1 : Connaissances (Knowledge)

> On apprend à représenter ce qu'un programme "sait" avec de la logique, puis à en déduire de nouvelles informations. Les deux projets : résoudre des énigmes de chevaliers et de fripons, et créer une IA qui joue au démineur.

## Liens

| Ressource | Lien |
|---|---|
| Vidéo du cours (YouTube, sous-titres FR auto possibles) | <https://youtu.be/HWQLez87vqM> |
| Page officielle de la semaine | <https://cs50.harvard.edu/ai/weeks/1/> |
| Notes du cours (anglais) | <https://cs50.harvard.edu/ai/notes/1/> |
| Diapositives (PDF) | <https://cdn.cs50.net/ai/2020/spring/lectures/1/lecture1.pdf> |
| Code montré en cours | <https://cdn.cs50.net/ai/2020/spring/lectures/1/src1.zip> |
| Quiz | <https://cs50.harvard.edu/ai/quizzes/1/> |

## Le cours en bref

### 1. Agent à base de connaissances (knowledge-based agent)
C'est un agent qui raisonne à partir d'informations qu'il stocke. Exemple du cours :

1. S'il n'a pas plu, Harry a rendu visite à Hagrid.
2. Harry a vu Hagrid ou Dumbledore, mais pas les deux.
3. Harry a vu Dumbledore.

Aucune phrase ne parle directement de la pluie, pourtant on déduit qu'il a plu : la phrase 3 et la phrase 2 disent que Harry n'a pas vu Hagrid, donc la phrase 1 oblige à conclure qu'il a plu. C'est de la logique.

### 2. Logique propositionnelle
- Une **proposition** est une affirmation vraie ou fausse ("il pleut").
- On la représente par un **symbole** (P, Q, R...).
- Les **connecteurs logiques** relient les symboles :

| Connecteur | Symbole | Se lit | Vrai quand... |
|---|---|---|---|
| Non (Not) | ¬P | "pas P" | P est faux |
| Et (And) | P ∧ Q | "P et Q" | les deux sont vrais |
| Ou (Or) | P ∨ Q | "P ou Q" | au moins un est vrai (ou inclusif) |
| Implication | P → Q | "si P alors Q" | P est faux, ou Q est vrai |
| Équivalence (biconditional) | P ↔ Q | "P si et seulement si Q" | P et Q ont la même valeur |

À retenir : le "ou" du cours est **inclusif** (les deux peuvent être vrais). Le "ou exclusif" (XOR) interdit les deux ensemble.

Piège classique : "si P alors Q" est vrai quand P est faux, quelle que soit la valeur de Q. On ne peut rien en conclure sur Q dans ce cas.

### 3. Modèle (model)
Un modèle attribue vrai ou faux à chaque symbole. C'est une "version possible du monde". Avec n symboles, il y a 2 puissance n modèles. Pour 2 symboles : 4 modèles.

### 4. Base de connaissances (knowledge base, KB)
C'est l'ensemble des phrases que l'agent considère comme vraies. On les relie par un grand `And`.

### 5. Conséquence logique (entailment)
Écrire α ⊨ β veut dire : dans tout monde où α est vrai, β est vrai aussi. Exemple : "on est mardi en janvier" entraîne "on est en janvier".

Ne pas confondre avec l'implication : l'implication est un connecteur dans une phrase, la conséquence logique est une relation entre phrases.

### 6. Vérification de modèles (model checking)
Pour savoir si KB ⊨ α :

- on énumère tous les modèles possibles,
- si dans chaque modèle où la KB est vraie, α est vraie aussi, alors oui.

On ne regarde que les modèles où la KB est vraie : les autres sont des mondes impossibles vu ce que l'on sait. En Python (`logic.py`), la fonction `model_check` fait ce travail pour toi.

Défaut : avec beaucoup de symboles, c'est très lent (2 puissance n modèles). Cette limite est au coeur du projet minesweeper.

### 7. Ingénierie des connaissances (knowledge engineering)
C'est l'art de traduire un problème en phrases logiques. Exemples du cours :

- **Cluedo (Clue)** : un coupable, une arme, un lieu. Chaque carte vue élimine un suspect, chaque hypothèse fausse ajoute une contrainte. À la fin, l'IA déduit la solution.
- **Mastermind** et **énigmes de maisons de Poudlard** : possibles, mais très verbeux en logique propositionnelle (beaucoup de symboles et de règles à écrire).

### 8. Règles d'inférence (inference rules)
Pour éviter d'énumérer tous les modèles, on applique des règles qui fabriquent de nouvelles phrases à partir d'anciennes :

| Règle | Idée |
|---|---|
| Modus ponens | On sait "si P alors Q" et P, donc Q |
| Élimination du Et (And elimination) | "A et B" est vrai, donc A est vrai |
| Double négation | ¬¬P devient P |
| Élimination de l'implication | "P → Q" équivaut à "¬P ∨ Q" |
| Élimination de l'équivalence | "P ↔ Q" équivaut à "P → Q" et "Q → P" |
| Lois de De Morgan | ¬(P ∧ Q) équivaut à ¬P ∨ ¬Q, et ¬(P ∨ Q) équivaut à ¬P ∧ ¬Q |
| Distributivité | On distribue un Et sur un Ou, ou l'inverse |

On peut voir l'inférence comme un problème de recherche (semaine 0) : état de départ = la KB, actions = les règles, but = la phrase à prouver.

### 9. Résolution (resolution)
Règle puissante : si on sait "A ou B" et "non A", alors B. Elle repose sur les **littéraux complémentaires** (P et ¬P).

- Une **clause** est une suite de littéraux reliés par des "ou".
- Une **forme normale conjonctive (CNF)** est une suite de clauses reliées par des "et". On y arrive en éliminant équivalences et implications, puis en poussant les négations vers l'intérieur (De Morgan), puis en distribuant.
- **Preuve par l'absurde** : pour prouver que KB ⊨ α, on ajoute ¬α à la KB. Si la résolution produit la clause vide (une contradiction), alors α est bien une conséquence de la KB.

### 10. Logique du premier ordre (first order logic)
Plus compacte que la logique propositionnelle. Elle utilise :

- des **constantes** (Minerva, Gryffindor),
- des **prédicats** (`Person(Minerva)`, `BelongsTo(Minerva, Gryffindor)`),
- le quantificateur **pour tout** (∀),
- le quantificateur **il existe** (∃).

Exemple : "tout le monde appartient à une maison" s'écrit avec ∀ et ∃ en une seule phrase, au lieu de dizaines de phrases propositionnelles.

## Petit lexique

| Français | Anglais | En une phrase |
|---|---|---|
| Proposition | proposition | Affirmation qui est vraie ou fausse |
| Symbole propositionnel | propositional symbol | Une lettre qui représente une proposition |
| Connecteur logique | logical connective | Not, And, Or, implication, équivalence |
| Table de vérité | truth table | Tableau de toutes les valeurs possibles |
| Modèle | model | Une attribution vrai/faux à tous les symboles |
| Base de connaissances | knowledge base | Les phrases que l'agent tient pour vraies |
| Conséquence logique | entailment | α entraîne β si β est vrai dans tous les mondes où α l'est |
| Inférence | inference | Déduire de nouvelles phrases à partir d'anciennes |
| Vérification de modèles | model checking | Tester tous les modèles pour décider d'une conséquence |
| Résolution | resolution | Règle qui combine des clauses avec un littéral complémentaire |
| Clause | clause | Plusieurs littéraux reliés par "ou" |
| Forme normale conjonctive | conjunctive normal form | Plusieurs clauses reliées par "et" |
| Quantificateur | quantifier | "Pour tout" (∀) ou "il existe" (∃) |
| Prédicat | predicate | Relation qui renvoie vrai ou faux |

## Projet : knights

**Objectif :** traduire quatre énigmes "chevaliers et fripons" en logique pour que l'IA les résolve par vérification de modèles.

| | |
|---|---|
| Consigne officielle | <https://cs50.harvard.edu/ai/projects/1/knights/> |
| Fichiers de départ | <https://cdn.cs50.net/ai/2023/x/projects/1/knights.zip> (déjà dans `cs50-ai/semaine-1/knights`) |
| Dépendances | aucune |

### Ce qu'on te donne
- `logic.py` : les classes logiques (`Symbol`, `Not`, `And`, `Or`, `Implication`, `Biconditional`) et la fonction `model_check(knowledge, query)`. Ces classes s'emboîtent : `And(Not(A), Or(B, C))` veut dire "A est faux, et B ou C est vrai". Tu n'as pas à modifier ce fichier.
- `puzzle.py` : contient
  - six symboles : `AKnight`, `AKnave`, `BKnight`, `BKnave`, `CKnight`, `CKnave`,
  - quatre bases de connaissances vides : `knowledge0` à `knowledge3`,
  - un `main` qui essaie chaque personnage et affiche ce que l'IA peut conclure.

Règle du jeu : un chevalier (knight) dit toujours la vérité, un fripon (knave) ment toujours. Chaque personnage est l'un des deux, jamais les deux.

### Ce que tu dois écrire
Remplir les quatre bases de connaissances (variables, pas des fonctions) :

1. `knowledge0` : un personnage A dit "Je suis à la fois chevalier et fripon."
2. `knowledge1` : A et B. A dit "Nous sommes tous les deux des fripons." B ne dit rien.
3. `knowledge2` : A et B. A dit "Nous sommes du même type." B dit "Nous sommes de types différents."
4. `knowledge3` : A, B et C.
   - A dit soit "Je suis un chevalier", soit "Je suis un fripon" (on ne sait pas lequel).
   - B dit "A a dit : je suis un fripon." puis "C est un fripon."
   - C dit "A est un chevalier."

### Points d'attention
- **Il faut obtenir 100 %** pour valider ce projet. Pour les autres projets, 70 % suffit.
- Ne modifie pas `logic.py`.
- Chaque base doit contenir deux sortes d'informations : (1) les règles du problème (ce qu'est un chevalier ou un fripon) et (2) ce que chaque personnage dit.
- Réfléchis à ceci : quand une phrase prononcée est-elle vraie ? Quand est-elle fausse ? Comment l'écrire en logique ?
- Il y a plusieurs bases correctes. Choisis la traduction la plus directe et la plus courte de l'énoncé, sans faire le raisonnement toi-même.
  - Exemple de la consigne : écrire directement `knowledge0 = AKnave` donnerait le bon affichage, mais ce serait contraire à l'esprit du projet. C'est l'IA qui doit raisonner.
- Pour l'énigme 3, A a prononcé une phrase dont on ignore laquelle : traduis cette incertitude telle quelle.

### Tester
```
python3 puzzle.py
```
Le programme affiche, pour chaque énigme, les personnages dont l'IA a pu déterminer le type. Si une énigme n'affiche rien ou affiche trop de choses, ta base est incomplète ou trop faible. Vérifie aussi que les solutions affichées sont cohérentes avec ton propre raisonnement sur papier.

### Rendre
- `outils/cs50.sh verifier` (check50), `outils/cs50.sh style` (style50), `outils/cs50.sh rendre` (submit50), depuis le dossier du projet, ou les tâches VS Code "CS50 : ...".
- Commandes officielles : `check50 ai50/projects/2024/x/knights`, `style50 puzzle.py`, `submit50 ai50/projects/2024/x/knights`.

### Avant de rendre
- [ ] Les quatre énigmes affichent une conclusion pour chaque personnage
- [ ] Aucune réponse n'est écrite "en dur" : l'IA fait le raisonnement
- [ ] `logic.py` n'est pas modifié
- [ ] `check50` donne 100 %
- [ ] `style50` passe

## Projet : minesweeper

**Objectif :** écrire une IA qui joue au démineur en déduisant quelles cases sont sûres et lesquelles sont des mines.

| | |
|---|---|
| Consigne officielle | <https://cs50.harvard.edu/ai/projects/1/minesweeper/> |
| Fichiers de départ | <https://cdn.cs50.net/ai/2023/x/projects/1/minesweeper.zip> (déjà dans `cs50-ai/semaine-1/minesweeper`) |
| Dépendances | `pip3 install -r requirements.txt` |

### Comprendre le principe
Dans le démineur, quand on découvre une case sûre, elle affiche le nombre de mines parmi ses voisines (jusqu'à 8, en comptant les diagonales).

Écrire tout ça en logique propositionnelle classique donnerait des phrases énormes, et la vérification de modèles serait impossible (sur une grille 8x8 : 2 puissance 64 modèles). On utilise donc une représentation plus simple. Chaque phrase de connaissance a deux parties :

- un **ensemble de cases**,
- un **nombre** : combien de ces cases sont des mines.

Exemple : `{A, B, C, D, E, F, G, H} = 1` veut dire que, parmi ces 8 cases, exactement une est une mine.

Ce que cette représentation permet de déduire :

| Situation | Conclusion |
|---|---|
| Le nombre est 0 | Toutes les cases de la phrase sont sûres |
| Le nombre est égal au nombre de cases | Toutes les cases sont des mines |
| On apprend qu'une case est sûre | On la retire de la phrase, le nombre ne change pas |
| On apprend qu'une case est une mine | On la retire de la phrase, le nombre diminue de 1 |
| Un ensemble est inclus dans un autre | On crée la phrase "grand ensemble moins petit ensemble = grand nombre moins petit nombre" |

Exemple de la dernière ligne : de `{A, B, C} = 1` et `{A, B, C, D, E} = 2`, on déduit `{D, E} = 1`.

### Ce qu'on te donne
- `minesweeper.py` contient trois classes :
  - `Minesweeper` : le jeu lui-même, déjà complet. Une case est un couple `(i, j)` : `i` = ligne (de 0 à `height - 1`), `j` = colonne (de 0 à `width - 1`).
  - `Sentence` : une phrase (un ensemble de cases + un nombre de mines). Elle a déjà besoin que tu complètes quatre méthodes.
  - `MinesweeperAI` : l'IA. Elle garde en mémoire :
    - `self.moves_made` : cases déjà jouées,
    - `self.mines` : cases connues comme mines,
    - `self.safes` : cases connues comme sûres,
    - `self.knowledge` : liste des `Sentence` connues.
  - `mark_mine` et `mark_safe` de l'IA sont déjà écrites : elles ajoutent la case à `mines` ou `safes` et préviennent chaque phrase.
- `runner.py` : l'interface graphique (pygame), déjà écrite. Tu n'y touches pas.
- `assets/` : images pour l'interface.
- `requirements.txt` : modules à installer.

### Ce que tu dois écrire
Dans la classe `Sentence` :

1. `known_mines(self)` : renvoie l'ensemble des cases de `self.cells` qui sont à coup sûr des mines.
2. `known_safes(self)` : renvoie l'ensemble des cases de `self.cells` qui sont à coup sûr sûres.
3. `mark_mine(self, cell)` : si `cell` est dans la phrase, la retire en gardant une phrase logiquement correcte (sachant que c'est une mine). Sinon, ne fait rien.
4. `mark_safe(self, cell)` : pareil, mais pour une case sûre.

Dans la classe `MinesweeperAI` :

5. `add_knowledge(self, cell, count)` : reçoit une case `(i, j)` qui vient d'être jouée (donc sûre) et le nombre de mines voisines. Elle doit mettre à jour `moves_made`, `safes`, `mines` et `knowledge` :
   - noter la case comme jouée,
   - la marquer comme sûre (et mettre à jour les phrases qui la contiennent),
   - ajouter une nouvelle phrase pour ses voisines, en ne gardant que les cases dont l'état est encore inconnu,
   - marquer comme sûres ou comme mines les cases que les phrases permettent maintenant d'identifier,
   - ajouter les nouvelles phrases déductibles par la règle "ensemble inclus dans un autre".
   - Chaque changement de connaissance peut permettre de nouvelles déductions : n'oublie pas de les exploiter.
6. `make_safe_move(self)` : renvoie une case `(i, j)` connue comme sûre et pas encore jouée. S'il n'y en a aucune, renvoie `None`. Elle ne doit modifier ni `moves_made`, ni `mines`, ni `safes`, ni `knowledge`.
7. `make_random_move(self)` : renvoie une case au hasard, qui n'a pas déjà été jouée et qui n'est pas une mine connue. S'il n'y en a plus, renvoie `None`.

### Points d'attention
- Ne change pas la définition (nom, arguments) des fonctions existantes. Tu peux ajouter de nouvelles méthodes.
- Dans `add_knowledge`, ne mets dans la nouvelle phrase que les voisines dont on ne sait pas encore si ce sont des mines ou des cases sûres.
- Attention aux voisines hors de la grille : les cases du bord ont moins de 8 voisines.
- Ne modifie jamais un ensemble pendant que tu boucles dessus (cela provoque une erreur). Pense à boucler sur une copie.
- `add_knowledge` sera la fonction la plus longue : avance étape par étape et teste à chaque fois.
- L'IA ne gagnera pas toujours : parfois elle n'a pas assez d'information et doit deviner. C'est normal. `runner.py` indique dans le terminal si le coup est jugé sûr ou aléatoire.
- Aides officielles : la documentation Python sur les [classes](https://docs.python.org/fr/3/tutorial/classes.html) et sur les [ensembles (sets)](https://docs.python.org/fr/3/library/stdtypes.html#set-types-set-frozenset).

### Tester
```
pip3 install -r requirements.txt
python3 runner.py
```
Dans la fenêtre :

- clique sur "AI Move" pour que l'IA joue un coup,
- tu peux aussi jouer toi-même : clic gauche pour révéler, clic droit pour poser un drapeau,
- regarde le terminal pour savoir si l'IA joue un coup sûr ou au hasard.

### Rendre
- `outils/cs50.sh verifier` (check50), `outils/cs50.sh style` (style50), `outils/cs50.sh rendre` (submit50), depuis le dossier du projet, ou les tâches VS Code "CS50 : ...".
- Commandes officielles : `check50 ai50/projects/2024/x/minesweeper`, `style50 minesweeper.py`, `submit50 ai50/projects/2024/x/minesweeper`.

### Avant de rendre
- [ ] Les 4 méthodes de `Sentence` sont écrites
- [ ] `add_knowledge`, `make_safe_move` et `make_random_move` sont écrites
- [ ] `make_safe_move` ne modifie pas l'état de l'IA
- [ ] Aucune boucle ne modifie un ensemble en le parcourant
- [ ] Testé en jouant avec "AI Move" sur plusieurs parties
- [ ] `check50` et `style50` passent

---
Adapté et traduit de [CS50's Introduction to Artificial Intelligence with Python](https://cs50.harvard.edu/ai/) (Harvard University), sous licence [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Ce guide n'est pas officiel.

[Retour au sommaire](../README.md)
