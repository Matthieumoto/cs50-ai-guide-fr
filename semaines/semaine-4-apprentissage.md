# Semaine 4 : Apprentissage (Learning)

> L'ordinateur apprend à partir de données : avec des exemples déjà étiquetés (apprentissage supervisé), avec des récompenses (apprentissage par renforcement) ou sans étiquette (apprentissage non supervisé). Deux projets : prédire un achat en ligne (shopping) et une IA qui apprend seule le jeu de Nim (nim).

## Liens
| Ressource | Lien |
|---|---|
| Vidéo du cours (YouTube, sous-titres FR auto possibles) | <https://youtu.be/-g0iJjnO2_w> |
| Page officielle de la semaine | <https://cs50.harvard.edu/ai/weeks/4/> |
| Notes du cours (anglais) | <https://cs50.harvard.edu/ai/notes/4/> |
| Diapositives (PDF) | <https://cdn.cs50.net/ai/2020/spring/lectures/4/lecture4.pdf> |
| Code montré en cours | <https://cdn.cs50.net/ai/2020/spring/lectures/4/src4.zip> |
| Quiz | <https://cs50.harvard.edu/ai/quizzes/4/> |

## Le cours en bref

### 1. Apprentissage supervisé (supervised learning)
L'ordinateur reçoit des paires **entrée / sortie** et apprend une fonction qui relie les deux.
La **classification** est le cas où la sortie est une catégorie (valeur discrète).
Exemple : à partir de l'humidité et de la pression, prédire "pluie" ou "pas de pluie".

Il existe une vraie fonction `f` que l'on ne connaît pas. On cherche une fonction `h` (l'hypothèse) qui l'imite le mieux possible, en s'entraînant sur des jours déjà observés.

### 2. Plus proche voisin (nearest-neighbor)
On donne au nouveau point la catégorie du point observé le plus proche.
Limite : un seul point isolé peut tromper la prédiction.
Solution : les **k plus proches voisins (k-nearest-neighbors)**. On regarde les k points les plus proches et on prend la catégorie la plus fréquente. C'est au programmeur de choisir k.
Défaut : mesurer la distance à tous les points coûte cher quand il y a beaucoup de données.

### 3. Perceptron et frontière de décision (decision boundary)
Autre idée : tracer une **frontière** (une droite en 2 dimensions) qui sépare les catégories. Un nouveau point est classé selon son côté.
Les données réelles sont "sales" : la frontière fait parfois des erreurs, c'est normal.

La fonction calcule une somme pondérée des entrées plus une constante. Si le résultat dépasse 0, la sortie est 1, sinon 0.
- Les **poids (weights)** sont ce que l'algorithme apprend.
- À chaque donnée, il ajuste les poids un peu : rien ne change si la prédiction était bonne.
- Le **coefficient d'apprentissage (learning rate)** alpha règle la force de chaque ajustement.

Un seuil "dur" ne donne que 0 ou 1. Une fonction **logistique** donne un nombre entre 0 et 1, ce qui exprime une confiance.

### 4. Machines à vecteurs de support (support vector machines)
Plusieurs frontières peuvent séparer les données sans erreur, mais certaines passent trop près des points.
On choisit la frontière la plus éloignée possible des deux groupes : le **séparateur à marge maximale (maximum margin separator)**.
Cette méthode gère aussi plus de deux dimensions et des frontières non linéaires.

Aucune méthode n'est toujours la meilleure.

### 5. Régression (regression)
La sortie est un nombre continu, pas une catégorie.
Exemple : prévoir le chiffre d'affaires à partir du budget publicitaire. La droite sert à prédire une valeur, pas à séparer des groupes.

### 6. Fonctions de perte (loss functions)
Elles mesurent "combien on perd" quand la prédiction est fausse. Plus l'erreur est grande, plus la perte est grande.
| Perte | Usage | Calcul en mots |
|---|---|---|
| 0-1 | Classification | 0 si la prédiction est bonne, 1 sinon |
| L1 | Valeur continue | Valeur absolue de l'écart |
| L2 | Valeur continue | Écart au carré (punit plus durement les grosses erreurs) |

### 7. Surapprentissage (overfitting) et régularisation
Le **surapprentissage** : le modèle colle tellement aux données d'entraînement qu'il se trompe sur de nouvelles données. Une perte de 0 peut donc être trompeuse.

La **régularisation** pénalise les modèles trop compliqués. Le coût d'une hypothèse est sa perte plus sa complexité multipliée par lambda. Plus lambda est grand, plus la complexité coûte cher.

Pour détecter le surapprentissage :
- **Validation par retenue (holdout)** : on coupe les données en un jeu d'entraînement et un jeu de test, jamais vu pendant l'entraînement.
- **Validation croisée en k blocs (k-fold)** : on coupe en k parties, on s'entraîne k fois en laissant une partie de côté chaque fois, puis on fait la moyenne. Aucune donnée n'est perdue.

### 8. La bibliothèque scikit-learn
Elle fournit des modèles prêts à l'emploi (`KNeighborsClassifier`, `svm.SVC`, `Perceptron`, `GaussianNB`).
Le cours l'illustre avec des billets de banque authentiques ou faux. La démarche est toujours la même :
1. Lire les données (CSV).
2. Les séparer en entraînement et test.
3. Entraîner le modèle avec `fit`.
4. Prédire avec `predict`.
5. Compter les bonnes réponses.

Changer de modèle ne change presque rien au reste du code.

### 9. Apprentissage par renforcement (reinforcement learning)
Un **agent** agit dans un **environnement**. Après chaque action, il reçoit une **récompense** (positive) ou une **punition** (négative). Il apprend à répéter ce qui rapporte.
Exemple : un robot qui marche gagne un point par pas et en perd un par chute.

On le modélise par un **processus de décision markovien (Markov decision process)** :
- un ensemble d'états S ;
- des actions possibles dans chaque état ;
- un modèle de transition (où l'on arrive après une action) ;
- une fonction de récompense.

### 10. Q-learning
Une fonction Q(s, a) estime la valeur de faire l'action `a` dans l'état `s`.
- Au départ, toutes les valeurs valent 0.
- Après chaque action, on mélange l'ancienne estimation et une nouvelle estimation.
- La nouvelle estimation = la récompense reçue + la meilleure valeur future possible depuis le nouvel état.
- Alpha règle la part de nouveauté : alpha = 1 remplace l'ancienne valeur, alpha = 0 ne la change jamais.

Compromis **exploration / exploitation (explore vs exploit)** :
- Un agent **glouton (greedy)** choisit toujours la meilleure action connue. Il ne découvre jamais mieux.
- L'**algorithme epsilon-glouton (epsilon-greedy)** joue au hasard avec la probabilité epsilon, et la meilleure action connue sinon.

Récompense à la fin : dans un jeu comme Nim, on donne 1 pour une victoire et -1 pour une défaite. Après 10 000 parties d'entraînement, l'IA est déjà difficile à battre.
Pour les jeux géants (échecs), on ne peut pas stocker une valeur par couple état-action : on utilise une **approximation de fonction (function approximation)**.

### 11. Apprentissage non supervisé (unsupervised learning)
Les données n'ont pas d'étiquette : l'algorithme cherche seul des motifs.
Le **regroupement (clustering)** range les objets similaires dans un même groupe (gènes proches, segmentation d'image).

L'algorithme **k-moyennes (k-means)** :
- on place k centres au hasard ;
- chaque point rejoint le centre le plus proche ;
- chaque centre se déplace au milieu de son groupe ;
- on répète jusqu'à ce que plus rien ne bouge.

## Petit lexique
| Français | Anglais | En une phrase |
|---|---|---|
| Apprentissage supervisé | Supervised learning | Apprendre à partir d'exemples avec la bonne réponse |
| Classification | Classification | Prédire une catégorie |
| Régression | Regression | Prédire un nombre continu |
| k plus proches voisins | k-nearest-neighbors | Voter parmi les k points les plus proches |
| Perceptron | Perceptron | Modèle à poids qui sépare par une frontière |
| Frontière de décision | Decision boundary | Ligne qui sépare deux catégories |
| Fonction de perte | Loss function | Mesure de l'erreur d'une prédiction |
| Surapprentissage | Overfitting | Modèle trop collé aux données d'entraînement |
| Régularisation | Regularization | Pénaliser la complexité du modèle |
| Validation croisée | Cross-validation | Tester sur des données non utilisées pour apprendre |
| Apprentissage par renforcement | Reinforcement learning | Apprendre par récompenses et punitions |
| Q-learning | Q-learning | Apprendre la valeur de chaque couple état-action |
| Epsilon-glouton | Epsilon-greedy | Parfois au hasard, sinon la meilleure action connue |
| Non supervisé | Unsupervised learning | Apprendre sans étiquettes |
| Regroupement | Clustering | Ranger les objets similaires ensemble |

## Projet : shopping

**Objectif :** construire un classifieur des k plus proches voisins qui prédit si un visiteur d'un site marchand va acheter.

| | |
|---|---|
| Consigne officielle | <https://cs50.harvard.edu/ai/projects/4/shopping/> |
| Fichiers de départ | <https://cdn.cs50.net/ai/2023/x/projects/4/shopping.zip> (déjà dans `cs50-ai/semaine-4/shopping`) |
| Dépendances | `pip3 install scikit-learn` |

### Ce qu'on te donne
| Fichier | Rôle |
|---|---|
| `shopping.csv` | Environ 12 000 sessions de visite, une ligne par session. Ne pas le modifier. |
| `shopping.py` | `main` lit les données, sépare entraînement et test, entraîne, prédit, évalue et affiche. Trois fonctions sont vides. |

Le CSV a 17 colonnes de **preuves (evidence)**, puis une dernière colonne `Revenue` qui est l'**étiquette (label)** à prédire.
| Colonnes | Sens |
|---|---|
| `Administrative`, `Informational`, `ProductRelated` | Nombre de pages de chaque type visitées |
| Les colonnes `_Duration` associées | Temps passé sur ces pages |
| `BounceRates`, `ExitRates`, `PageValues` | Données Google Analytics de la page |
| `SpecialDay` | Proximité d'un jour spécial (Saint-Valentin...) |
| `Month` | Mois (abréviation) |
| `OperatingSystems`, `Browser`, `Region`, `TrafficType` | Entiers décrivant l'utilisateur |
| `VisitorType` | `Returning_Visitor` ou autre texte |
| `Weekend` | `TRUE` ou `FALSE` |
| `Revenue` | `TRUE` si achat, `FALSE` sinon |

### Ce que tu dois écrire
1. `load_data(filename)`
   - Reçoit : le nom du fichier CSV.
   - Rend : un couple `(evidence, labels)`.
   - `evidence` : liste de listes, une par ligne du CSV (sans l'en-tête), dans le même ordre. Chaque sous-liste contient 17 valeurs, dans l'ordre des colonnes.
   - `labels` : liste de 0 et de 1, dans le même ordre.
   - Types exigés :

| Colonnes | Type |
|---|---|
| `Administrative`, `Informational`, `ProductRelated`, `OperatingSystems`, `Browser`, `Region`, `TrafficType` | `int` |
| `Month`, `VisitorType`, `Weekend` | `int` (voir règles plus bas) |
| Les trois `_Duration`, `BounceRates`, `ExitRates`, `PageValues`, `SpecialDay` | `float` |

   - `Month` : 0 pour janvier, 1 pour février, jusqu'à 11 pour décembre.
   - `VisitorType` : 1 pour un visiteur qui revient, 0 sinon.
   - `Weekend` : 1 si week-end, 0 sinon.
   - Étiquette : 1 si achat, 0 sinon.
   - Exemple donné par la consigne : la première ligne de `evidence` vaut `[0, 0.0, 0, 0.0, 1, 0.0, 0.2, 0.2, 0.0, 0.0, 1, 1, 1, 1, 1, 1, 0]` et la première étiquette vaut `0`.

2. `train_model(evidence, labels)`
   - Reçoit : les preuves et les étiquettes d'entraînement.
   - Rend : un classifieur scikit-learn des k plus proches voisins avec **k = 1**, déjà entraîné sur ces données.
   - `KNeighborsClassifier` est déjà importé.

3. `evaluate(labels, predictions)`
   - Reçoit : les vraies étiquettes et les prédictions.
   - Rend : deux flottants `(sensitivity, specificity)` entre 0 et 1.
   - `sensitivity` (taux de vrais positifs) : part des vrais acheteurs correctement repérés.
   - `specificity` (taux de vrais négatifs) : part des non-acheteurs correctement repérés.
   - Tu peux supposer qu'il y a au moins une étiquette 0 et une étiquette 1.

Pourquoi deux mesures et pas la précision globale ? Si 15 % des visiteurs achètent, un programme qui répond toujours "non" a 85 % de réussite sans être utile. Il aurait une spécificité de 1.0 et une sensibilité de 0.0.

### Points d'attention
- Ne modifie rien d'autre dans `shopping.py` que ces trois fonctions (tu peux ajouter des fonctions et importer la bibliothèque standard).
- `numpy`, `pandas` et scikit-learn sont autorisés, pas d'autre module tiers.
- Ne modifie pas `shopping.csv`.
- Tout doit être numérique pour que les voisins soient calculables.
- Respecte l'ordre des colonnes et les types exacts.
- Pour lire un CSV, la documentation Python du module `csv` donne des exemples.

### Tester
```
python3 shopping.py shopping.csv
```
Exemple de sortie de la consigne (tes chiffres varient car les données sont mélangées) :
```
Correct: 4088
Incorrect: 844
True Positive Rate: 41.02%
True Negative Rate: 90.55%
```
Vise une sensibilité et une spécificité raisonnables toutes les deux, pas une seule.

### Rendre
- `outils/cs50.sh verifier` (check50), `outils/cs50.sh style` (style50), `outils/cs50.sh rendre` (submit50), depuis le dossier du projet, ou les tâches VS Code "CS50 : ...".
- Commandes officielles :
  - `check50 ai50/projects/2024/x/shopping`
  - `style50 shopping.py`
  - `submit50 ai50/projects/2024/x/shopping`

### Avant de rendre
- [ ] `evidence` a une liste de 17 valeurs par ligne, avec les bons types.
- [ ] Les valeurs de `Month`, `VisitorType`, `Weekend` et `labels` suivent les règles.
- [ ] `train_model` renvoie un classifieur k = 1 entraîné.
- [ ] `evaluate` renvoie `(sensitivity, specificity)`.
- [ ] `check50` et `style50` sont passés.

## Projet : nim

**Objectif :** écrire les fonctions qui permettent à une IA d'apprendre seule la stratégie du jeu de Nim par Q-learning.

| | |
|---|---|
| Consigne officielle | <https://cs50.harvard.edu/ai/projects/4/nim/> |
| Fichiers de départ | <https://cdn.cs50.net/ai/2023/x/projects/4/nim.zip> (déjà dans `cs50-ai/semaine-4/nim`) |
| Dépendances | aucune |

### Ce qu'on te donne
**Le jeu :** il y a plusieurs tas d'objets. À tour de rôle, un joueur retire un nombre d'objets d'**un seul** tas non vide. Celui qui retire le dernier objet **perd**.

**Représentation :**
| Notion | Forme en Python | Exemple |
|---|---|---|
| État (state) | Liste de la taille des tas | `[1, 1, 3, 5]` |
| Action | Couple `(i, j)` : prendre `j` objets dans le tas `i` | `(3, 5)` appliquée à `[1, 1, 3, 5]` donne `[1, 1, 3, 0]` |
| Récompense | Défaite : -1. Victoire de l'adversaire : 1. Partie qui continue : 0 (plus des récompenses futures) | |

**Fichiers :**
| Fichier | Rôle |
|---|---|
| `nim.py` | Classes `Nim` et `NimAI`, fonctions `train` et `play`. Seule `NimAI` a des fonctions à compléter. |
| `play.py` | Entraîne l'IA (10 000 parties) puis te fait jouer contre elle. Tu peux le modifier pour tes tests. |

La classe `Nim` gère les piles, le joueur courant, le gagnant, `available_actions`, `other_player`, `switch_player` et `move`. Elle est déjà écrite.

Dans `NimAI`, `self.q` est un dictionnaire vide au départ. Il associe un couple (état, action) à une valeur. Comme une liste ne peut pas servir de clé de dictionnaire, l'état est converti en tuple. Par exemple : `self.q[(0, 0, 0, 2), (3, 2)] = -1`.
`alpha` (taux d'apprentissage) et `epsilon` sont des attributs de l'objet.

La fonction `update` est déjà écrite. Elle appelle dans l'ordre `get_q_value`, `best_future_reward`, puis `update_q_value`.

### Ce que tu dois écrire
Quatre fonctions dans `NimAI` (l'état est une liste d'entiers, l'action un couple d'entiers) :

1. `get_q_value(self, state, action)`
   - Rend : la valeur Q de ce couple (état, action).
   - Règle : les clés de `self.q` sont de la forme `(état en tuple, action en tuple)`. Si le couple n'existe pas, rends 0.

2. `update_q_value(self, state, action, old_q, reward, future_rewards)`
   - Rend : rien. Met à jour `self.q` pour ce couple.
   - Règle : formule du Q-learning vue en cours. La nouvelle estimation est la somme de la récompense actuelle et de la récompense future estimée. L'ancienne estimation est `old_q`. `alpha` vient de l'objet.

3. `best_future_reward(self, state)`
   - Rend : la meilleure valeur Q parmi toutes les actions disponibles dans cet état.
   - Règle : une action absente de `self.q` vaut 0. S'il n'y a aucune action disponible, rends 0.

4. `choose_action(self, state, epsilon=True)`
   - Rend : une action disponible dans cet état.
   - Règle si `epsilon` vaut `False` : mode glouton, l'action avec la plus haute valeur Q (0 si inconnue).
   - Règle si `epsilon` vaut `True` : avec la probabilité `self.epsilon`, une action au hasard, sinon la meilleure.
   - En cas d'égalité de valeurs Q, n'importe laquelle convient.

### Points d'attention
- Ne modifie rien d'autre dans `nim.py` que ces quatre fonctions (tu peux ajouter des fonctions et importer la bibliothèque standard).
- `numpy` et `pandas` sont autorisés, pas d'autre module tiers.
- Les clés de `self.q` doivent être des tuples, jamais des listes.
- Indice de la consigne : `tuple(lst)` convertit une liste en tuple.
- `Nim.available_actions` donne les actions possibles. Par exemple pour `[2, 1, 0, 0]` : `{(0, 1), (1, 1), (0, 2)}`.

### Tester
```
python3 play.py
```
Le programme joue d'abord 10 000 parties d'entraînement, puis tu joues contre l'IA :
```
Playing training game 1
...
Done training

Piles:
Pile 0: 1
Pile 1: 3
Pile 2: 5
Pile 3: 7

AI's Turn
AI chose to take 1 from pile 2.
```
Si l'IA a bien appris, elle devient très difficile à battre.

### Rendre
- `outils/cs50.sh verifier` (check50), `outils/cs50.sh style` (style50), `outils/cs50.sh rendre` (submit50), depuis le dossier du projet, ou les tâches VS Code "CS50 : ...".
- Commandes officielles :
  - `check50 ai50/projects/2024/x/nim`
  - `style50 nim.py`
  - `submit50 ai50/projects/2024/x/nim`

### Avant de rendre
- [ ] Les clés de `self.q` sont bien `(tuple d'état, tuple d'action)`.
- [ ] Une valeur inconnue vaut 0 partout.
- [ ] `choose_action` fonctionne avec `epsilon=False` et `epsilon=True`.
- [ ] Seules les quatre fonctions de `NimAI` ont été modifiées.
- [ ] `check50` et `style50` sont passés.

---
Adapté et traduit de [CS50's Introduction to Artificial Intelligence with Python](https://cs50.harvard.edu/ai/) (Harvard University), sous licence [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Ce guide n'est pas officiel.

[Retour au sommaire](../README.md)
