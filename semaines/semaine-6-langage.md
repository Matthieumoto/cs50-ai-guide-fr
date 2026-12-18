# Semaine 6 : Langage (Language)

> On voit comment un programme peut traiter le langage humain : structure des phrases (grammaire), statistiques sur les mots, représentation des mots par des nombres. On termine avec l'attention (attention) et les transformers (transformers), à la base des modèles de langage actuels.

## Liens
| Ressource | Lien |
|---|---|
| Vidéo du cours (YouTube, sous-titres FR auto possibles) | <https://youtu.be/QAZc9xsQNjQ> |
| Page officielle de la semaine | <https://cs50.harvard.edu/ai/weeks/6/> |
| Notes du cours (anglais) | <https://cs50.harvard.edu/ai/notes/6/> |
| Diapositives (PDF) | <https://cdn.cs50.net/ai/2023/x/lectures/6/lecture6.pdf> |
| Code montré en cours | <https://cdn.cs50.net/ai/2023/x/lectures/6/src6.zip> |
| Quiz | <https://cs50.harvard.edu/ai/quizzes/6/> |

## Le cours en bref

### 1. Traitement automatique du langage (natural language processing)
Le NLP regroupe toutes les tâches où l'IA reçoit du langage humain en entrée.

| Tâche | Ce que fait l'IA |
|---|---|
| Résumé automatique (automatic summarization) | Produit un résumé d'un texte |
| Extraction d'information (information extraction) | Sort des données d'un ensemble de textes |
| Identification de la langue (language identification) | Dit dans quelle langue est écrit un texte |
| Traduction automatique (machine translation) | Traduit d'une langue à une autre |
| Reconnaissance d'entités nommées (named entity recognition) | Repère les noms d'entreprises, de personnes... |
| Reconnaissance vocale (speech recognition) | Transforme la parole en texte |
| Classification de texte (text classification) | Range un texte dans une catégorie |
| Désambiguïsation (word sense disambiguation) | Choisit le bon sens d'un mot (« bank » : banque ou berge) |

### 2. Syntaxe et sémantique
- La syntaxe (syntax) est la structure de la phrase. Une phrase peut être correcte ou non, et parfois ambiguë (deux structures possibles).
- La sémantique (semantics) est le sens. Deux phrases de structure différente peuvent dire la même chose.

### 3. Grammaire non contextuelle (context-free grammar)
- Une grammaire formelle est un ensemble de règles pour fabriquer des phrases.
- On ignore le sens et on ne garde que la structure.
- Chaque mot reçoit une catégorie : nom (N), verbe (V), déterminant (Det)...
- Des mots se regroupent en groupes : groupe nominal (noun phrase, NP), groupe verbal (verb phrase, VP).
- Une règle se lit « ce symbole peut être remplacé par ceci ». On part du symbole `S` (sentence) jusqu'à obtenir uniquement des mots.
- Résultat : un arbre syntaxique (syntax tree).

### 4. La bibliothèque nltk
- `nltk` (Natural Language Toolkit) lit une grammaire écrite sous forme de texte.
- Un analyseur (parser) donne ensuite les arbres possibles pour une phrase découpée en mots.
- Le cours montre `pretty_print` (affichage en texte) et `draw` (dessin de l'arbre).
- Si la phrase ne correspond à aucun arbre, on le signale.

### 5. n-grammes (n-grams)
- Un n-gramme est une suite de n éléments consécutifs d'un texte, des mots ou des caractères.
- Unigramme = 1, bigramme = 2, trigramme = 3.
- Exemple : « how often have », « often have I », « have I said ».
- Intérêt : certains mots vont souvent ensemble. On peut donc prédire le mot suivant (c'est le principe de la suggestion de mots sur un téléphone).

### 6. Tokenisation (tokenization)
- C'est découper un texte en morceaux (tokens) : des mots ou des phrases.
- Couper sur les espaces ne suffit pas : on garde la ponctuation collée aux mots (« remains, »).
- Il faut donc traiter la ponctuation à part.

### 7. Modèles de Markov (Markov models)
- Chaque valeur dépend d'un nombre limité de valeurs précédentes.
- Pour générer du texte, on apprend sur un corpus quels mots suivent quels mots, avec quelles probabilités.
- Avec des trigrammes, le mot suivant dépend des deux mots précédents.

### 8. Sac de mots (bag-of-words)
- Le texte est vu comme une collection de mots sans ordre : la grammaire est ignorée.
- Utile pour l'analyse de sentiment (sentiment analysis), par exemple classer des avis en positifs ou négatifs.
- Exemple : « loved », « fun », « best » sont positifs. « broke », « cheap », « flimsy » sont négatifs.

### 9. Naive Bayes
- On cherche la probabilité qu'un avis soit positif sachant ses mots, avec la règle de Bayes vue en semaine 2.
- Hypothèse « naïve » : on suppose que les mots sont indépendants les uns des autres. C'est faux, mais ça marche bien.
- On calcule des valeurs proportionnelles, puis on normalise pour que le total fasse 1.
- Problème : un mot jamais vu dans une catégorie donne une probabilité de 0 qui écrase tout.
- Solution : le lissage additif (additive smoothing), qui ajoute une petite valeur partout.

### 10. Représenter les mots par des nombres
- Représentation « one-hot » : un vecteur avec un seul 1, tout le reste à 0. Elle devient énorme avec 50 000 mots et ne dit rien sur la ressemblance entre « wrote » et « authored ».
- Représentation distribuée (distributed representation) : le sens est réparti sur plusieurs valeurs d'un vecteur plus court. Deux mots proches ont des vecteurs proches.
- Idée de Firth : « on reconnaît un mot aux mots qui l'entourent ».

### 11. word2vec
- Algorithme qui produit ces vecteurs, avec l'architecture « skip-gram » : un petit réseau qui prédit le contexte d'un mot.
- Chaque mot devient une suite de nombres.
- En cherchant les vecteurs les plus proches de « book », on trouve « books », « essay », « memoir », etc.

### 12. Réseaux pour le langage, attention et transformers
- Traduire, c'est passer d'une séquence à une autre de longueur différente. Un réseau récurrent traite les mots un par un et garde un état caché (hidden state). Un encodeur lit, puis un décodeur écrit.
- Problème : tout le sens est comprimé dans un seul état, ce qui est limité pour les longues phrases.
- L'attention permet au réseau de décider quels mots comptent le plus à chaque étape. Pour « What is the capital of Massachusetts », « capital » et « Massachusetts » comptent beaucoup.
- Un transformer traite tous les mots en même temps. Comme l'ordre pourrait se perdre, on ajoute un encodage de position (position encoding).
- Les mots s'observent entre eux grâce à l'auto-attention (self-attention). Le calcul en parallèle est rapide et précis.

## Petit lexique
| Français | Anglais | En une phrase |
|---|---|---|
| Syntaxe | syntax | La structure grammaticale d'une phrase |
| Sémantique | semantics | Le sens d'un mot ou d'une phrase |
| Grammaire non contextuelle | context-free grammar | Règles de réécriture qui décrivent la structure des phrases |
| Groupe nominal | noun phrase (NP) | Un nom et les mots qui s'y rattachent |
| Arbre syntaxique | syntax tree | Schéma de la structure d'une phrase |
| n-gramme | n-gram | Suite de n mots ou caractères consécutifs |
| Tokenisation | tokenization | Découpage d'un texte en mots ou en phrases |
| Sac de mots | bag-of-words | Texte vu comme un ensemble de mots sans ordre |
| Analyse de sentiment | sentiment analysis | Déterminer si un texte est positif ou négatif |
| Lissage additif | additive smoothing | Ajouter une petite valeur pour éviter les probabilités nulles |
| Vecteur de mot | word embedding | Suite de nombres qui représente le sens d'un mot |
| Attention | attention | Capacité à décider quelles parties de l'entrée comptent le plus |
| Auto-attention | self-attention | Les mots d'une même phrase se regardent entre eux |

## Projet : parser

**Objectif :** écrire une grammaire et deux fonctions pour analyser la structure de phrases anglaises et en extraire les groupes nominaux.

| | |
|---|---|
| Consigne officielle | <https://cs50.harvard.edu/ai/projects/6/parser/> |
| Fichiers de départ | <https://cdn.cs50.net/ai/2023/x/projects/6/parser.zip> (déjà dans `cs50-ai/semaine-6/parser`) |
| Dépendances | `pip3 install -r requirements.txt` (nltk) |

### Ce qu'on te donne
- `parser.py` : le programme. Il contient `TERMINALS` (déjà écrit) et `NONTERMINALS` (à compléter).
- Le dossier `sentences/` : des fichiers texte contenant chacun une phrase anglaise. Ton analyseur doit toutes les accepter.
- `requirements.txt` : installe `nltk`.

Catégories de mots déjà définies dans `TERMINALS` :

| Symbole | Catégorie |
|---|---|
| `Adj` | adjectifs |
| `Adv` | adverbes |
| `Conj` | conjonctions |
| `Det` | déterminants |
| `N` | noms |
| `P` | prépositions |
| `V` | verbes |

Au départ, `NONTERMINALS` ne contient que `S -> N V`. Cela accepte « Holmes arrived. » mais rien de plus compliqué.

Le `main` lit une phrase (depuis un fichier ou au clavier), appelle `preprocess`, analyse avec la grammaire, affiche les arbres, puis affiche les groupes nominaux trouvés par `np_chunk`.

### Ce que tu dois écrire
1. `preprocess(sentence)`
   - Reçoit : une phrase (chaîne de caractères).
   - Renvoie : la liste des mots en minuscules.
   - Utilise la fonction `word_tokenize` de `nltk` pour le découpage.
   - Tout mot qui n'a aucune lettre est exclu (par exemple `.` ou `28`).
2. `NONTERMINALS` (une variable, pas une fonction)
   - Remplace-la par un ensemble de règles de grammaire qui, avec `TERMINALS`, acceptent toutes les phrases du dossier `sentences/`.
   - Une règle par ligne, avec `->`, et éventuellement `|` pour proposer plusieurs réécritures.
   - La première règle doit commencer par `S ->`, car `S` est le symbole de départ. Tu peux supprimer `S -> N V`.
   - Tu peux ajouter autant de symboles que tu veux.
   - Utilise le symbole `NP` pour les groupes nominaux (le sujet par exemple).
3. `np_chunk(tree)`
   - Reçoit : un arbre `nltk.tree` dont l'étiquette est `S`.
   - Renvoie : la liste de tous les « groupes nominaux minimaux » (noun phrase chunks), chacun étant un `nltk.tree` d'étiquette `NP`.
   - Un groupe nominal minimal est un `NP` qui ne contient aucun autre `NP` en dessous de lui. Exemple : si « the home » est minimal, alors « the armchair in the home » ne l'est pas, car il contient « the home ».
   - La documentation de `nltk.tree` est utile, notamment `label` et `subtrees`.

### Points d'attention
- Ne modifie rien d'autre dans `parser.py`, et ne touche pas à `TERMINALS`.
- Tu peux ajouter des fonctions à toi et importer des modules de la bibliothèque standard.
- Évite la sur-génération (over-generation) : ta grammaire ne doit pas accepter des phrases absurdes comme « Armchair on the sat Holmes ». Les phrases dénuées de sens mais bien construites, elles, sont tolérées.
- Évite la sous-génération (under-generation) : une règle géante faite pour une seule phrase marche, mais ne généralise à rien.
- La grammaire du cours est volontairement très simple. À toi de la rendre plus générale sans qu'elle accepte n'importe quoi.
- Exemple de cas à réfléchir : « Holmes sat in the armchair. », « ... in the red armchair. » et « ... in the little red armchair. » doivent passer, mais pas « Holmes sat in the the armchair. ».
- Une phrase peut avoir plusieurs arbres : l'anglais est ambigu, c'est normal.
- Astuce pour tester : en attendant d'écrire `np_chunk`, faites-lui renvoyer une liste vide `[]`.

### Tester
Depuis le dossier `parser` :

```
python3 parser.py sentences/1.txt
python3 parser.py
```

- Avec un fichier : le programme analyse la phrase du fichier (essayez les fichiers de `sentences/` un par un).
- Sans argument : il te demande une phrase au clavier.
- Si aucun arbre n'est possible, le programme l'indique : ta grammaire doit être complétée.

### Rendre
- `outils/cs50.sh verifier` (check50), `outils/cs50.sh style` (style50), `outils/cs50.sh rendre` (submit50), depuis le dossier du projet, ou les tâches VS Code « CS50 : ... ».
- Commandes officielles : `check50 ai50/projects/2024/x/parser`, `style50 parser.py`, `submit50 ai50/projects/2024/x/parser`.

### Avant de rendre
- [ ] Toutes les phrases de `sentences/` sont acceptées
- [ ] Des phrases mal construites sont refusées
- [ ] La première règle commence par `S ->`
- [ ] `preprocess` met en minuscules et retire les mots sans lettre
- [ ] `np_chunk` ne renvoie que des `NP` sans `NP` à l'intérieur
- [ ] `TERMINALS` et le reste du fichier sont inchangés
- [ ] `check50` et `style50` sont passés

## Projet : attention

**Objectif :** utiliser le modèle BERT pour deviner un mot masqué, dessiner ses cartes d'attention, puis les analyser par écrit.

| | |
|---|---|
| Consigne officielle | <https://cs50.harvard.edu/ai/projects/6/attention/> |
| Fichiers de départ | <https://cdn.cs50.net/ai/2023/x/projects/6/attention.zip> (déjà dans `cs50-ai/semaine-6/attention`) |
| Dépendances | `pip3 install -r requirements.txt` |

**Environnement conseillé.** Ce projet utilise TensorFlow, qui suit les nouvelles versions de Python avec du retard. Comme votre Mac a Python 3.15, créez un environnement virtuel en 3.12 :

1. `brew install python@3.12`
2. `python3.12 -m venv .venv`
3. `source .venv/bin/activate`
4. `pip3 install -r requirements.txt`

### Notions du projet
- BERT est un modèle de langage de Google, de type transformer. Il a appris à prédire un mot caché (masqué) à partir des mots autour.
- Le modèle de base a 12 couches, avec 12 têtes d'attention (attention heads) par couche, soit 144 têtes.
- Chaque tête produit un diagramme : un tableau où chaque mot (ligne) regarde plus ou moins chaque autre mot (colonne). Plus la case est claire, plus l'attention est forte.
- Chaque morceau de texte est un token avec un numéro d'identifiant. `[MASK]` est le mot à deviner. `[CLS]` est toujours au début. `[SEP]` est à la fin ou sépare deux textes.
- Un mot peut être coupé en plusieurs tokens (par exemple « intelligently » donne `intelligent` et `##ly`).
- La bibliothèque `transformers` (Hugging Face) fournit le modèle.

### Ce qu'on te donne
- `mask.py` : le programme principal. Il demande un texte contenant `[MASK]`, le découpe en tokens (`AutoTokenizer`), prédit le mot masqué avec `TFBertForMaskedLM`, affiche les meilleurs candidats, puis appelle `visualize_attentions`.
- `analysis.md` : le fichier d'analyse à remplir.
- `requirements.txt`.

### Ce que tu dois écrire
1. `get_mask_token_index(mask_token_id, inputs)`
   - Reçoit : l'identifiant du token masque (entier) et les entrées produites par le tokenizer (de type `transformers.BatchEncoding`).
   - Renvoie : la position du token masque dans la séquence, en comptant à partir de 0 (si le troisième identifiant est le masque, on renvoie 2).
   - Renvoie `None` si le masque est absent.
   - On suppose qu'il y a au plus un masque.
   - Regarde dans la documentation `transformers` quels champs contient un `BatchEncoding`.
2. `get_color_for_attention_score(attention_score)`
   - Reçoit : un score entre 0 et 1 inclus.
   - Renvoie : un triplet de trois entiers RVB (rouge, vert, bleu).
   - Score 0 : noir `(0, 0, 0)`. Score 1 : blanc `(255, 255, 255)`.
   - Entre les deux : un gris, donc trois valeurs égales, qui varie proportionnellement au score.
   - Les valeurs doivent être entières. Tu choisis d'arrondir ou de tronquer (pour 0,25, `(63, 63, 63)` et `(64, 64, 64)` sont tous deux acceptés).
3. `visualize_attentions(tokens, attentions)`
   - Reçoit : la liste des tokens (chaînes) et `attentions`, un tuple de tenseurs (tableaux à plusieurs dimensions) avec tous les scores d'attention.
   - Doit : générer un diagramme pour chaque tête de chaque couche, avec `generate_diagram`.
   - Pour une tête précise : `attentions[i][j][k]`, où `i` est la couche, `j` le numéro de faisceau (beam, toujours 0 ici), `k` la tête dans la couche.
   - Le code existant ne génère qu'un diagramme (première tête de la première couche) : tu dois l'étendre à toutes les têtes.
   - Attention : `generate_diagram` attend le numéro de couche et de tête à partir de 1, alors que les indices Python commencent à 0.

### L'analyse écrite : `analysis.md` (à écrire par toi)
Après avoir fait tourner le programme sur des phrases de ton choix, tu complètes les `TODO` de `analysis.md`. Ce qui est attendu :
- Décrire au moins deux têtes d'attention pour lesquelles tu as repéré un lien entre des mots.
- Pour chacune : une ou deux phrases qui disent ce que la tête semble regarder.
- Pour chacune : au moins deux phrases d'exemple que tu as données au modèle pour arriver à cette conclusion.
- Les relations choisies doivent être différentes des deux exemples de la consigne : couche 3 tête 10 (chaque mot regarde le mot suivant) et couche 4 tête 11 (adverbe vers le verbe qu'il modifie).
- Idées de relations possibles : verbe et complément d'objet direct, prépositions, pronoms, adjectifs, déterminants, mots qui regardent le mot précédent.
- Les têtes sont parfois bruitées et ne suivent pas toujours ta relation : c'est normal. On te demande une hypothèse raisonnée, pas une vérité parfaite.
- Astuce : beaucoup de mots regardent surtout `[CLS]` ou `[SEP]` quand aucun mot ne convient. Ne t'y arrête pas.

Ce texte doit venir de tes propres observations.

### Points d'attention
- Ne modifie dans `mask.py` que les trois fonctions demandées.
- N'importe aucun module non autorisé par la consigne.
- `style50` se lance sur `mask.py`.

### Tester
Depuis le dossier `attention`, avec l'environnement virtuel activé :

```
python3 mask.py
```

Le programme demande un texte, par exemple « Then I picked up a [MASK] from the table. ». Il affiche les mots prédits et crée les images des diagrammes. Pour vérifier ton code, regarde la couche 3 tête 10 : chaque mot doit regarder le mot qui le suit, comme dans la consigne.

### Rendre
- `outils/cs50.sh verifier` (check50), `outils/cs50.sh style` (style50), `outils/cs50.sh rendre` (submit50), depuis le dossier du projet, ou les tâches VS Code « CS50 : ... ».
- Commandes officielles : `check50 ai50/projects/2024/x/attention`, `style50 mask.py`, `submit50 ai50/projects/2024/x/attention`.

### Avant de rendre
- [ ] `get_mask_token_index` renvoie un indice à partir de 0, ou `None`
- [ ] `get_color_for_attention_score` donne du noir pour 0, du blanc pour 1, du gris entre les deux
- [ ] `visualize_attentions` génère les 144 diagrammes, numérotés à partir de 1
- [ ] `analysis.md` décrit au moins deux têtes, avec deux phrases d'exemple chacune
- [ ] Les relations décrites diffèrent de celles de la consigne
- [ ] `check50` et `style50` sont passés

---
Adapté et traduit de [CS50's Introduction to Artificial Intelligence with Python](https://cs50.harvard.edu/ai/) (Harvard University), sous licence [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Ce guide n'est pas officiel.

[Retour au sommaire](../README.md)
