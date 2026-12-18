# Semaine 2 : Incertitude (Uncertainty)

> On apprend à raisonner avec des probabilités quand on n'a qu'une information partielle : probabilités conditionnelles, règle de Bayes, réseaux bayésiens, échantillonnage et chaînes de Markov. Les deux projets : classer des pages web avec PageRank, et estimer la transmission d'un gène dans une famille.

## Liens

| Ressource | Lien |
|---|---|
| Vidéo du cours (YouTube, sous-titres FR auto possibles) | <https://youtu.be/D8RRq3TbtHU> |
| Page officielle de la semaine | <https://cs50.harvard.edu/ai/weeks/2/> |
| Notes du cours (anglais) | <https://cs50.harvard.edu/ai/notes/2/> |
| Diapositives (PDF) | <https://cdn.cs50.net/ai/2020/spring/lectures/2/lecture2.pdf> |
| Code montré en cours | <https://cdn.cs50.net/ai/2020/spring/lectures/2/src2.zip> |
| Quiz | <https://cs50.harvard.edu/ai/quizzes/2/> |

## Le cours en bref

### 1. Pourquoi des probabilités ?
La semaine dernière, l'IA déduisait des choses certaines. Dans la vraie vie, elle n'a souvent que des informations partielles (la météo de demain, par exemple). On veut quand même qu'elle prenne la meilleure décision possible. On représente l'incertitude avec des **probabilités**.

### 2. Mondes possibles et règles de base
- Chaque situation possible est un **monde** (ω). Lancer un dé donne 6 mondes.
- La probabilité P(ω) est toujours **entre 0 et 1** : 0 = impossible, 1 = certain.
- La somme des probabilités de tous les mondes vaut **1**.
- Dé à 6 faces : P(chaque face) = 1/6. Deux dés : 36 mondes également probables. La somme des deux dés a 11 valeurs possibles (2 à 12), mais elles ne sont pas équiprobables.

### 3. Probabilité conditionnelle
P(a | b) se lit "probabilité de a sachant b". C'est la probabilité que a arrive quand on sait déjà que b est vrai.

- Idée : on restreint les mondes à ceux où b est vrai, puis on regarde dans quelle proportion a y est vrai aussi.
- Formule : P(a | b) = P(a et b) / P(b).
- Exemple : probabilité que la somme de deux dés fasse 12, sachant que le premier dé a donné 6.

### 4. Variables aléatoires et distributions
Une **variable aléatoire** a un ensemble de valeurs possibles. Exemple : `Flight` peut valoir "à l'heure", "retardé" ou "annulé".

Une **distribution de probabilité** donne la probabilité de chaque valeur :

| Valeur | Probabilité |
|---|---|
| à l'heure | 0,6 |
| retardé | 0,3 |
| annulé | 0,1 |

On peut l'écrire en vecteur : P(Flight) = <0,6 ; 0,3 ; 0,1>. La somme fait toujours 1.

### 5. Indépendance
Deux événements sont **indépendants** si l'un n'influence pas l'autre (deux dés lancés séparément). Mathématiquement : P(a et b) = P(a) x P(b).

### 6. Règle de Bayes
Elle permet de retourner une probabilité conditionnelle :

P(b | a) = P(a | b) x P(b) / P(a)

Exemple du cours :
- 80 % des après-midi pluvieux commencent par un matin nuageux,
- 40 % des matins sont nuageux,
- 10 % des après-midi sont pluvieux.

Donc P(pluie | nuages) = 0,1 x 0,8 / 0,4 = 0,2. Utile quand on connaît l'effet visible sachant la cause, et qu'on veut remonter à la cause.

### 7. Probabilité jointe (joint probability)
C'est la probabilité que plusieurs événements arrivent ensemble. On la présente en tableau :

| | Pluie | Pas de pluie |
|---|---|---|
| Nuages | 0,08 | 0,32 |
| Pas de nuages | 0,02 | 0,58 |

On peut en tirer des probabilités conditionnelles. Quand on calcule P(C | pluie), la division par P(pluie) revient à "remettre à l'échelle" les valeurs pour que le total fasse 1. C'est la **normalisation** (le coefficient α dans les notes).

### 8. Règles de calcul utiles

| Règle | Idée |
|---|---|
| Négation | P(non a) = 1 - P(a) |
| Inclusion-exclusion | P(a ou b) = P(a) + P(b) - P(a et b) (on ne compte pas deux fois le cas "les deux") |
| Marginalisation | P(a) = P(a, b) + P(a, non b) : on "somme" sur les valeurs de b |
| Conditionnement | P(a) = P(a \| b) P(b) + P(a \| non b) P(non b) |

### 9. Réseau bayésien (Bayesian network)
Un graphe orienté qui montre comment des variables dépendent les unes des autres :

- chaque **noeud** est une variable aléatoire,
- une flèche de X vers Y veut dire que X est **parent** de Y (la distribution de Y dépend de X),
- chaque noeud X a une distribution P(X | parents de X).

Exemple du cours : Pluie, Maintenance des voies, Train (à l'heure ou retardé) et Rendez-vous (assisté ou manqué).

- Pluie est un noeud racine (pas de parent).
- Train a deux parents : Pluie et Maintenance.
- Rendez-vous n'a que Train pour parent. Les parents ne sont que les relations **directes**.

Pour une situation précise (par exemple pluie légère, pas de maintenance, train retardé, rendez-vous manqué), on multiplie les probabilités de chaque noeud sachant ses parents.

### 10. Inférence dans un réseau
Vocabulaire :

- **Requête X** : la variable qu'on veut connaître.
- **Variables d'évidence E** : celles qu'on a observées.
- **Variables cachées Y** : ni observées ni demandées.
- But : calculer P(X | e).

**Inférence par énumération** : on additionne les probabilités jointes sur toutes les valeurs des variables cachées, puis on normalise. C'est exact, mais lent quand il y a beaucoup de variables. La bibliothèque Python `pomegranate` le fait dans le cours.

### 11. Échantillonnage (sampling)
Inférence **approximative** : on perd un peu de précision mais on gagne en vitesse.

- Comme lancer un dé 600 fois pour estimer ses probabilités, on "tire" une valeur pour chaque variable selon sa distribution, en commençant par les racines.
- On répète beaucoup de fois, puis on compte.
- Pour une probabilité conditionnelle : on **rejette** les échantillons qui ne correspondent pas à l'évidence (rejection sampling), puis on compte dans ceux qui restent.
- **Pondération par la vraisemblance (likelihood weighting)** : on évite de jeter des échantillons. On fixe les variables d'évidence à leur valeur observée et on pondère chaque échantillon par la vraisemblance de cette évidence.

### 12. Modèles de Markov
Pour introduire le **temps**, on ajoute une variable qui change avec le temps (météo jour après jour).

- **Hypothèse de Markov** : l'état actuel ne dépend que d'un nombre fixe d'états précédents (souvent le dernier seulement). C'est simplificateur, mais calculable.
- **Chaîne de Markov** : suite de variables qui suivent cette hypothèse. Il faut un **modèle de transition** : par exemple "si aujourd'hui est ensoleillé, demain l'est avec 0,8 de probabilité ; si aujourd'hui est pluvieux, demain l'est avec 0,3".
- Avec elle, on répond à des questions comme "quelle est la probabilité d'avoir quatre jours de pluie d'affilée ?".

### 13. Modèles de Markov cachés (hidden Markov models)
Parfois, on n'observe pas directement l'état du monde. On a seulement des **observations** qui en dépendent.

| Situation | État caché | Observation |
|---|---|---|
| Robot qui explore | sa position | ses capteurs |
| Reconnaissance vocale | les mots prononcés | le signal audio |
| Cours : météo | pluie ou soleil | nombre de parapluies vus dans un bâtiment |

On utilise un **modèle de capteur (sensor model)** pour relier état et observation, avec l'hypothèse que l'observation ne dépend que de l'état courant.

Tâches possibles :

- **Filtrage (filtering)** : probabilité de l'état actuel.
- **Prédiction (prediction)** : probabilité d'un état futur.
- **Lissage (smoothing)** : probabilité d'un état passé.
- **Explication la plus probable** : la meilleure suite d'états (utile en reconnaissance vocale).

## Petit lexique

| Français | Anglais | En une phrase |
|---|---|---|
| Probabilité | probability | Nombre entre 0 et 1 qui mesure la chance qu'un événement arrive |
| Monde possible | possible world | Une situation possible parmi d'autres |
| Probabilité conditionnelle | conditional probability | Probabilité de a quand on sait que b est vrai |
| Variable aléatoire | random variable | Variable qui prend plusieurs valeurs avec une certaine probabilité |
| Distribution de probabilité | probability distribution | Liste des probabilités de chaque valeur, de somme 1 |
| Indépendance | independence | Un événement n'influence pas l'autre |
| Règle de Bayes | Bayes' rule | Permet de retourner une probabilité conditionnelle |
| Probabilité jointe | joint probability | Probabilité que plusieurs événements arrivent ensemble |
| Normalisation | normalization | Remettre des valeurs à l'échelle pour que leur somme soit 1 |
| Réseau bayésien | Bayesian network | Graphe de variables qui dépendent les unes des autres |
| Évidence | evidence | Variables dont on a observé la valeur |
| Variable cachée | hidden variable | Variable ni observée ni demandée |
| Échantillonnage | sampling | Estimer une probabilité en tirant beaucoup de valeurs au hasard |
| Chaîne de Markov | Markov chain | Suite d'états où chacun ne dépend que du précédent |
| Modèle de Markov caché | hidden Markov model | Modèle où l'état est caché et seules des observations sont visibles |

## Projet : pagerank

**Objectif :** estimer l'importance de pages web de deux façons : en simulant un internaute qui clique au hasard, et en appliquant la formule de PageRank de manière itérative.

| | |
|---|---|
| Consigne officielle | <https://cs50.harvard.edu/ai/projects/2/pagerank/> |
| Fichiers de départ | <https://cdn.cs50.net/ai/2023/x/projects/2/pagerank.zip> (déjà dans `cs50-ai/semaine-2/pagerank`) |
| Dépendances | aucune |

### Comprendre le principe
Une page est **importante** si des pages importantes pointent vers elle. Compter simplement les liens ne marche pas (on pourrait tricher en créant plein de pages qui pointent vers la sienne). PageRank pondère donc chaque lien par l'importance de la page qui le porte.

Deux façons de le calculer :

1. **Internaute aléatoire (random surfer)** : il part d'une page au hasard puis clique sur un lien au hasard. Le PageRank d'une page est la proportion du temps passé dessus. C'est une chaîne de Markov : chaque page est un état.
2. **Formule itérative** : on part du même rang pour toutes les pages, puis on recalcule les rangs à partir des rangs précédents, jusqu'à ce que les valeurs ne bougent presque plus (convergence). La formule exacte est dans la section "Iterative Algorithm" de la consigne officielle.

Le **facteur d'amortissement (damping factor)** `d` (0,85 par défaut) évite que l'internaute reste coincé dans une boucle de pages. Avec la probabilité `d`, il suit un lien de la page courante. Avec la probabilité `1 - d`, il saute vers n'importe quelle page du corpus, y compris celle où il se trouve.

Règles de la consigne sur les liens : les liens en double ne comptent qu'une fois, et un lien d'une page vers elle-même est ignoré.

### Ce qu'on te donne
- `pagerank.py` avec :
  - `DAMPING = 0.85`,
  - `SAMPLES = 10000`,
  - `main`, qui prend en argument le nom du dossier du corpus, appelle `crawl`, puis `sample_pagerank` et `iterate_pagerank`, et affiche les deux résultats pour comparaison,
  - `crawl`, qui lit les fichiers HTML d'un dossier et renvoie le corpus.
- Dossiers `corpus0`, `corpus1`, `corpus2` : de petits ensembles de pages web pour tester.
- Format du **corpus** : un dictionnaire dont les clés sont les pages (`"2.html"`) et les valeurs sont des ensembles (set) de pages vers lesquelles elles pointent (`{"1.html", "3.html"}`).

### Ce que tu dois écrire
La consigne insiste : beaucoup d'étudiants échouent à cause de dictionnaires mal construits. Respecte exactement les formats.

1. `transition_model(corpus, page, damping_factor)`
   - Reçoit : le corpus, la page courante (chaîne) et le facteur d'amortissement (nombre décimal).
   - Renvoie : un dictionnaire avec **une clé par page du corpus**. Chaque valeur est la probabilité que l'internaute aille sur cette page ensuite. La somme vaut 1.
   - Règles : avec la probabilité `damping_factor`, il choisit un lien de la page au hasard (équiprobable). Avec la probabilité `1 - damping_factor`, il choisit n'importe quelle page du corpus (équiprobable).
   - Cas particulier : une page sans lien sortant est traitée comme si elle pointait vers toutes les pages (elle-même comprise).
   - Exemple de la consigne : pour le corpus `{"1.html": {"2.html", "3.html"}, "2.html": {"3.html"}, "3.html": {"2.html"}}`, la page `"1.html"` et `0.85`, le résultat attendu est `{"1.html": 0.05, "2.html": 0.475, "3.html": 0.475}`.
2. `sample_pagerank(corpus, damping_factor, n)`
   - Reçoit : le corpus, le facteur d'amortissement et le nombre `n` d'échantillons (au moins 1).
   - Renvoie : un dictionnaire page vers PageRank estimé (proportion des échantillons tombés sur cette page). La somme vaut 1.
   - Règles : le premier échantillon est une page au hasard. Chaque échantillon suivant est tiré selon le modèle de transition de l'échantillon précédent.
3. `iterate_pagerank(corpus, damping_factor)`
   - Reçoit : le corpus et le facteur d'amortissement.
   - Renvoie : un dictionnaire page vers PageRank, précis à 0,001 près. La somme vaut 1.
   - Règles : au départ, chaque page a le rang `1 / N` (N = nombre de pages). On recalcule ensuite les rangs avec la formule de la consigne, jusqu'à ce qu'aucune valeur ne change de plus de 0,001 d'une étape à l'autre.
   - Cas particulier : une page sans aucun lien est traitée comme si elle avait un lien vers chaque page du corpus (elle-même comprise).

### Points d'attention
- Ne modifie rien d'autre dans `pagerank.py` que ces trois fonctions. Tu peux ajouter des fonctions et importer des modules de la bibliothèque standard.
- `numpy` et `pandas` sont autorisés. Aucun autre module externe.
- Les dictionnaires renvoyés doivent avoir **toutes** les pages comme clés, et des valeurs qui somment à 1.
- Le module `random` de Python peut t'aider à faire un tirage au sort avec des probabilités.
- Les résultats de `sample_pagerank` et `iterate_pagerank` doivent être proches l'un de l'autre sur le même corpus.

### Tester
```
python3 pagerank.py corpus0
python3 pagerank.py corpus1
python3 pagerank.py corpus2
```
Le programme affiche les deux estimations, page par page. Compare-les : elles doivent être proches, et chaque série doit sommer à environ 1. Teste aussi `transition_model` seule avec l'exemple de la consigne.

### Rendre
- `outils/cs50.sh verifier` (check50), `outils/cs50.sh style` (style50), `outils/cs50.sh rendre` (submit50), depuis le dossier du projet, ou les tâches VS Code "CS50 : ...".
- Commandes officielles : `check50 ai50/projects/2024/x/pagerank`, `style50 pagerank.py`, `submit50 ai50/projects/2024/x/pagerank`.

### Avant de rendre
- [ ] Les trois fonctions renvoient des dictionnaires avec toutes les pages comme clés
- [ ] Les valeurs de chaque dictionnaire somment à 1
- [ ] Une page sans lien sortant est bien traitée comme liée à toutes les pages
- [ ] Les résultats des deux méthodes sont proches sur les trois corpus
- [ ] `check50` et `style50` passent

## Projet : heredity

**Objectif :** estimer, pour chaque personne d'une famille, la probabilité d'avoir 0, 1 ou 2 copies d'un gène et la probabilité de présenter le trait qui y est lié.

| | |
|---|---|
| Consigne officielle | <https://cs50.harvard.edu/ai/projects/2/heredity/> |
| Fichiers de départ | <https://cdn.cs50.net/ai/2023/x/projects/2/heredity.zip> (déjà dans `cs50-ai/semaine-2/heredity`) |
| Dépendances | aucune |

### Comprendre le principe
Contexte : le gène GJB2 est une cause fréquente de surdité chez les nouveau-nés. Chacun porte 0, 1 ou 2 copies de la version altérée. Le nombre de copies est une **information cachée** : on observe seulement le trait (la surdité), et certains porteurs n'ont pas le trait alors que d'autres non porteurs l'ont.

Règles du modèle (réseau bayésien) :

- chaque personne a une variable `Gene` (0, 1 ou 2) et une variable `Trait` (oui ou non),
- `Gene` influence `Trait`,
- les `Gene` des parents influencent le `Gene` de l'enfant,
- l'enfant reçoit une copie de chaque parent. Un parent à 2 copies la transmet, un parent à 0 copie ne la transmet pas, un parent à 1 copie la transmet une fois sur deux,
- après transmission, le gène peut muter (passer de "version altérée" à "version normale", ou l'inverse), avec une petite probabilité.

Le calcul à faire reprend le cours : on additionne les probabilités jointes compatibles avec l'évidence, puis on **normalise**.

### Ce qu'on te donne
- `heredity.py` contient :
  - `PROBS` : dictionnaire des constantes de probabilité.
    - `PROBS["gene"]` : probabilité d'avoir 0, 1 ou 2 copies quand on ne connaît pas les parents.
    - `PROBS["trait"]` : trois distributions (une par nombre de copies) de probabilité d'avoir le trait ou non.
    - `PROBS["mutation"]` : probabilité de mutation.
  - `main` : lit un fichier de données, crée le dictionnaire `people` et le dictionnaire `probabilities` (tout à 0 au départ), puis utilise tes trois fonctions pour le remplir.
- Dossier `data/` : fichiers CSV de familles (`family0.csv`, `family1.csv`, ...).
- Colonnes d'un CSV : `name`, `mother`, `father`, `trait`. Une cellule vide pour les parents veut dire "pas de parent dans les données". Pour `trait` : `1` = a le trait, `0` = ne l'a pas, vide = inconnu.
- Dictionnaire `people` : nom vers un dictionnaire avec `name`, `mother`, `father` et `trait` (`True`, `False` ou `None`).
- Dictionnaire `probabilities` : par exemple `probabilities["Harry"]["gene"][1]` est la probabilité que Harry ait 1 copie, `probabilities["Lily"]["trait"][False]` est la probabilité que Lily n'ait pas le trait.

### Ce que tu dois écrire
1. `joint_probability(people, one_gene, two_genes, have_trait)`
   - Reçoit : `people` (dictionnaire de personnes), `one_gene` (ensemble des personnes avec 1 copie), `two_genes` (ensemble des personnes avec 2 copies) et `have_trait` (ensemble des personnes ayant le trait).
   - Renvoie : la probabilité jointe que toute cette situation arrive.
   - Pour quelqu'un qui n'est ni dans `one_gene` ni dans `two_genes` : 0 copie. Pour quelqu'un qui n'est pas dans `have_trait` : pas de trait.
   - Sans parents dans les données : utiliser `PROBS["gene"]`.
   - Avec parents : chaque parent transmet une copie au hasard, avec une chance `PROBS["mutation"]` de mutation.
   - Pour le trait : utiliser `PROBS["trait"]`.
   - La consigne donne un exemple détaillé de calcul avec Harry, James et Lily : lis-le sur la page officielle avant de coder.
2. `update(probabilities, one_gene, two_genes, have_trait, p)`
   - Reçoit : le dictionnaire `probabilities`, les trois ensembles de la situation courante et `p`, la probabilité jointe de cette situation.
   - Ne renvoie rien : elle ajoute `p` à la bonne valeur de la distribution `gene` et de la distribution `trait` de chaque personne. Les autres valeurs ne bougent pas.
   - Exemple de la consigne : si Harry est dans `two_genes` et dans `have_trait`, on ajoute `p` à `probabilities["Harry"]["gene"][2]` et à `probabilities["Harry"]["trait"][True]`.
3. `normalize(probabilities)`
   - Reçoit : le dictionnaire `probabilities`.
   - Ne renvoie rien : pour chaque personne et chacune de ses deux distributions (`gene`, `trait`), elle remet les valeurs à l'échelle pour que leur somme fasse 1, en gardant les proportions.
   - Exemple de la consigne : `trait[True] = 0.1` et `trait[False] = 0.3` deviennent `0.25` et `0.75`.

### Points d'attention
- Ne modifie rien d'autre dans `heredity.py` que ces trois fonctions. Tu peux ajouter des fonctions et importer des modules de la bibliothèque standard. `numpy` et `pandas` sont autorisés, aucun autre module externe.
- Tu peux supposer que `mother` et `father` sont tous les deux vides ou tous les deux renseignés (et qu'ils existent dans `people`).
- `joint_probability` renvoie un nombre, `update` et `normalize` modifient le dictionnaire sur place sans rien renvoyer.
- L'ordre dans lequel tu traites les personnes n'a pas d'importance, tant que tu multiplies les bonnes valeurs.
- Pour un enfant, la probabilité d'avoir un certain nombre de copies dépend des gènes de ses parents. Un nombre de copies peut s'obtenir de plusieurs façons : pense à toutes les additionner.
- Les nombres que tu obtiens peuvent être très petits : cela est normal.

### Tester
```
python3 heredity.py data/family0.csv
python3 heredity.py data/family1.csv
python3 heredity.py data/family2.csv
```
Le programme affiche, pour chaque personne, la distribution du gène et du trait. Vérifie que chaque distribution somme à 1, que les personnes avec trait connu ont des résultats cohérents, et compare avec l'exemple numérique de la consigne officielle pour `joint_probability`.

### Rendre
- `outils/cs50.sh verifier` (check50), `outils/cs50.sh style` (style50), `outils/cs50.sh rendre` (submit50), depuis le dossier du projet, ou les tâches VS Code "CS50 : ...".
- Commandes officielles : `check50 ai50/projects/2024/x/heredity`, `style50 heredity.py`, `submit50 ai50/projects/2024/x/heredity`.

### Avant de rendre
- [ ] `joint_probability` donne le même résultat que l'exemple de la consigne
- [ ] `update` ne renvoie rien et ajoute `p` aux bonnes valeurs
- [ ] `normalize` ne renvoie rien et chaque distribution somme à 1
- [ ] Testé sur plusieurs fichiers de `data/`
- [ ] `check50` et `style50` passent

---
Adapté et traduit de [CS50's Introduction to Artificial Intelligence with Python](https://cs50.harvard.edu/ai/) (Harvard University), sous licence [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Ce guide n'est pas officiel.

[Retour au sommaire](../README.md)
