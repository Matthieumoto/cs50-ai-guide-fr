# Semaine 5 : Réseaux de neurones (Neural Networks)

> On découvre comment un programme peut apprendre seul ses propres réglages (les poids) à partir d'exemples, grâce aux réseaux de neurones. On voit aussi comment ils « regardent » des images avec la convolution (convolution) et le pooling.

## Liens
| Ressource | Lien |
|---|---|
| Vidéo du cours (YouTube, sous-titres FR auto possibles) | <https://youtu.be/J1QD9hLDEDY> |
| Page officielle de la semaine | <https://cs50.harvard.edu/ai/weeks/5/> |
| Notes du cours (anglais) | <https://cs50.harvard.edu/ai/notes/5/> |
| Diapositives (PDF) | <https://cdn.cs50.net/ai/2020/spring/lectures/5/lecture5.pdf> |
| Code montré en cours | <https://cdn.cs50.net/ai/2020/spring/lectures/5/src5.zip> |
| Quiz | <https://cs50.harvard.edu/ai/quizzes/5/> |

## Le cours en bref

### 1. Du neurone biologique au neurone artificiel
- Dans le cerveau, un neurone reçoit des signaux. Au-dessus d'un seuil, il s'active et envoie son propre signal.
- Un réseau de neurones artificiel (artificial neural network) est un modèle mathématique qui fait pareil : il transforme des entrées en sorties.
- Sa structure est ajustée par l'entraînement (training) sur des données.
- Un neurone artificiel est une « unité » (unit) reliée à d'autres unités.

### 2. Poids, biais et fonction d'activation
- Chaque entrée est multipliée par un poids (weight). On additionne le tout, puis on ajoute un biais (bias, noté w₀).
- Le résultat passe dans une fonction d'activation (activation function) qui décide de la sortie.

| Fonction | Sortie | Idée |
|---|---|---|
| Échelon (step) | 0 ou 1 | Oui/non selon un seuil |
| Logistique / sigmoïde (logistic / sigmoid) | entre 0 et 1 | Une confiance graduelle |
| ReLU | 0 si négatif, sinon la valeur | Simple et très utilisée |

Exemple du cours : la fonction logique OU se réalise avec deux entrées, des poids de 1 et un biais de -1. Pour ET, le biais vaut -2.

### 3. Descente de gradient (gradient descent)
- Au lieu de choisir les poids à la main, on les calcule.
- On part de poids au hasard, puis on les corrige petit à petit pour réduire l'erreur (la perte, loss).
- Version complète : on regarde toutes les données à chaque pas. C'est lent.
- Version stochastique (stochastic) : un seul point tiré au hasard. C'est rapide mais imprécis.
- Version par mini-lots (mini-batch) : quelques points au hasard. C'est le compromis.

### 4. Perceptron et réseaux multicouches
- Un perceptron ne sait séparer les données qu'avec une ligne droite.
- Quand les données ne sont pas séparables ainsi, on ajoute des couches cachées (hidden layers).
- Vous ne fixez pas ce que font les unités cachées : elles se règlent pendant l'entraînement.
- Plusieurs couches cachées donnent un réseau profond (deep neural network).

### 5. Rétropropagation (backpropagation)
- C'est la méthode qui entraîne un réseau avec couches cachées.
- On mesure l'erreur sur la sortie, puis on la renvoie vers l'arrière, couche par couche, en corrigeant les poids.
- Vous n'avez pas à la programmer : TensorFlow le fait pour vous.

### 6. Surapprentissage (overfitting) et dropout
- Surapprendre, c'est coller trop aux données d'entraînement et mal réussir sur de nouvelles données.
- Le dropout éteint au hasard certaines unités pendant l'entraînement. Le réseau ne dépend plus d'une seule unité.
- Une fois l'entraînement fini, tout le réseau est utilisé.

### 7. TensorFlow et Keras
Le cours montre un exemple (reconnaître de faux billets). Les briques à connaître :

| Élément | Rôle |
|---|---|
| `Sequential` | Modèle où les couches se suivent |
| `Dense` | Couche où chaque unité est reliée à toutes les unités précédentes |
| `compile` | Choisit l'optimiseur, la fonction de perte et la mesure de réussite |
| `fit` | Entraîne le modèle (un tour complet sur les données = une époque, epoch) |
| `evaluate` | Mesure la réussite sur des données de test |

La séparation entraînement / test se fait avec `train_test_split` de scikit-learn.

### 8. Vision par ordinateur (computer vision)
- Une image est un tableau de pixels. Chaque pixel a trois valeurs de 0 à 255 : rouge, vert, bleu (RVB, RGB).
- Donner tous les pixels en vrac à un réseau fait perdre la structure de l'image et crée énormément d'entrées.

### 9. Convolution d'image (image convolution)
- On fait glisser un petit tableau de nombres, le noyau (kernel), sur l'image.
- Pour chaque pixel, on combine ses voisins selon les valeurs du noyau.
- Selon le noyau, on obtient par exemple une détection de contours (edge detection).
- Dans un réseau convolutif, les noyaux sont appris comme les poids.

### 10. Pooling
- On réduit la taille de l'image en résumant chaque petite zone par une seule valeur.
- Max-pooling : on garde la plus grande valeur de la zone.
- Avantage : moins de calculs, et le réseau devient moins sensible aux petites variations de l'image.

### 11. Réseau convolutif (convolutional neural network, CNN)
Enchaînement typique vu en cours (exemple des chiffres écrits à la main, MNIST) :
1. Convolution, pour extraire des motifs.
2. Pooling, pour réduire la taille.
3. Mise à plat (flatten), pour transformer en une seule liste de valeurs.
4. Couche cachée classique, avec éventuellement du dropout.
5. Couche de sortie avec une unité par catégorie.

On peut répéter convolution et pooling plusieurs fois.
On peut aussi sauvegarder un modèle entraîné dans un fichier pour le réutiliser.

### 12. Réseaux récurrents (recurrent neural networks)
- Un réseau classique (feed-forward) va des entrées vers la sortie, sans retour.
- Un réseau récurrent réutilise sa propre sortie comme entrée.
- Il convient aux séquences de longueur variable : légender une image, analyser une vidéo, traduire une phrase.

## Petit lexique
| Français | Anglais | En une phrase |
|---|---|---|
| Poids | weight | Nombre qui dit l'importance d'une entrée |
| Biais | bias | Nombre ajouté à la somme avant l'activation |
| Fonction d'activation | activation function | Transforme la somme en sortie du neurone |
| Couche cachée | hidden layer | Couche entre l'entrée et la sortie |
| Descente de gradient | gradient descent | Méthode pour réduire l'erreur pas à pas |
| Rétropropagation | backpropagation | Renvoie l'erreur vers l'arrière pour corriger les poids |
| Surapprentissage | overfitting | Le modèle apprend trop par cœur ses exemples |
| Dropout | dropout | Éteindre des unités au hasard pendant l'entraînement |
| Époque | epoch | Un passage complet sur les données d'entraînement |
| Noyau | kernel | Petit tableau de nombres utilisé pour filtrer une image |
| Convolution | convolution | Filtre qui combine chaque pixel avec ses voisins |
| Pooling | pooling | Réduction de la taille d'une image par zones |
| Mise à plat | flatten | Transformer des images en une longue liste de valeurs |

## Projet : traffic

**Objectif :** construire avec TensorFlow un réseau de neurones qui reconnaît le type de panneau routier présent sur une photo.

| | |
|---|---|
| Consigne officielle | <https://cs50.harvard.edu/ai/projects/5/traffic/> |
| Fichiers de départ | <https://cdn.cs50.net/ai/2023/x/projects/5/traffic.zip> (déjà dans `cs50-ai/semaine-5/traffic`) |
| Dépendances | `pip3 install -r requirements.txt` (opencv-python, scikit-learn, tensorflow) |

**Environnement conseillé.** TensorFlow suit les nouvelles versions de Python avec du retard. La consigne recommande Python 3.12 au maximum. Comme votre Mac a Python 3.15, créez un environnement virtuel (virtual environment) en 3.12 :

1. `brew install python@3.12`
2. `python3.12 -m venv .venv`
3. `source .venv/bin/activate`
4. `pip3 install -r requirements.txt`

### Ce qu'on te donne
- `traffic.py` : le programme principal. Il lit les arguments de la ligne de commande, charge les données, les sépare en entraînement et test, entraîne le modèle, l'évalue, puis le sauvegarde si on donne un nom de fichier.
- `requirements.txt` : la liste des bibliothèques à installer.
- Le jeu de données GTSRB (German Traffic Sign Recognition Benchmark) : déjà téléchargé dans `cs50-ai/semaine-5/traffic/gtsrb`.

Format des données : 43 sous-dossiers numérotés de 0 à 42. Chaque dossier est une catégorie de panneau et contient des images de ce panneau.

Variables globales en haut du fichier : `IMG_WIDTH`, `IMG_HEIGHT`, `NUM_CATEGORIES`. Vous pouvez les modifier pour vos tests.

### Ce que tu dois écrire
1. `load_data(data_dir)`
   - Reçoit : le chemin du dossier des données.
   - Renvoie : un tuple `(images, labels)`.
   - `images` : liste de toutes les images, chacune sous forme de `numpy.ndarray` redimensionné en `IMG_WIDTH` x `IMG_HEIGHT`.
   - `labels` : liste d'entiers, le numéro de catégorie de chaque image, dans le même ordre que `images`.
   - On peut supposer qu'il y a un dossier par catégorie, de 0 à `NUM_CATEGORIES - 1`.
   - Lecture et redimensionnement des images : avec le module `cv2` (OpenCV).
   - Le code doit marcher sur tous les systèmes : utilisez `os.sep` et `os.path.join` plutôt qu'un `/` ou `\` écrit à la main.
2. `get_model()`
   - Ne reçoit rien.
   - Renvoie : un réseau de neurones déjà compilé (compiled).
   - Entrée du réseau : forme `(IMG_WIDTH, IMG_HEIGHT, 3)` (largeur, hauteur, trois couleurs).
   - Sortie : une couche avec `NUM_CATEGORIES` unités, une par type de panneau.
   - Entre les deux, vous choisissez librement.

Pistes à explorer (liste donnée par la consigne) :
- nombre de couches de convolution et de pooling ;
- nombre et taille des filtres ;
- taille des zones de pooling ;
- nombre et taille des couches cachées ;
- dropout.

### Le README.md d'expériences (à écrire par toi)
Le projet demande un fichier `README.md` séparé, dans le dossier du projet. Il doit faire au moins un ou deux paragraphes et décrire ta démarche d'expérimentation. Il doit répondre à ces questions :
- Qu'as-tu essayé ?
- Qu'est-ce qui a bien marché ?
- Qu'est-ce qui a mal marché ?
- Qu'as-tu remarqué ?

Conseil : note tes essais au fur et à mesure (réglage changé, précision obtenue). Ce sera facile à rédiger ensuite. Ce texte doit venir de tes propres essais.

### Points d'attention
- Ne modifie rien d'autre dans `traffic.py` que les deux fonctions demandées. Tu peux ajouter des fonctions à toi et importer des modules de la bibliothèque standard Python.
- Tu peux aussi importer `numpy` ou `pandas`. Aucune autre bibliothèque tierce n'est autorisée.
- Un module non autorisé empêche `check50` et `submit50` de fonctionner.
- Après redimensionnement, `img.shape` doit valoir `(30, 30, 3)` si la largeur et la hauteur sont à 30.
- Pour s'entraîner plus vite, il existe une version réduite du jeu de données avec seulement 3 types de panneaux (lien dans la consigne officielle).
- Si tu rends avec Git directement, n'envoie pas le dossier `gtsrb` (trop lourd). `submit50` l'exclut tout seul.
- La consigne montre un exemple d'affichage : la précision monte au fil des époques, jusqu'à environ 95 % sur le test. C'est un ordre de grandeur, pas une obligation.

### Tester
Depuis le dossier `traffic`, avec l'environnement virtuel activé :

```
python3 traffic.py gtsrb
python3 traffic.py gtsrb mon_modele.keras
```

Le second exemple sauvegarde en plus le modèle entraîné. Pendant l'entraînement, regarde les valeurs `loss` (perte, doit baisser) et `accuracy` (précision, doit monter). La dernière ligne donne le résultat sur les données de test.

### Rendre
- `outils/cs50.sh verifier` (check50), `outils/cs50.sh style` (style50), `outils/cs50.sh rendre` (submit50), depuis le dossier du projet, ou les tâches VS Code « CS50 : ... ».
- Commandes officielles : `check50 ai50/projects/2024/x/traffic`, `style50 traffic.py`, `submit50 ai50/projects/2024/x/traffic`.

### Avant de rendre
- [ ] `load_data` renvoie bien des images de la bonne taille et des labels entiers
- [ ] `get_model` renvoie un modèle compilé avec `NUM_CATEGORIES` unités en sortie
- [ ] Le programme tourne sur le jeu complet `gtsrb`
- [ ] Rien d'autre n'a été modifié dans `traffic.py`
- [ ] Seuls des modules autorisés sont importés
- [ ] Le `README.md` d'expériences est écrit (au moins un ou deux paragraphes)
- [ ] `check50` et `style50` sont passés

---
Adapté et traduit de [CS50's Introduction to Artificial Intelligence with Python](https://cs50.harvard.edu/ai/) (Harvard University), sous licence [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Ce guide n'est pas officiel.

[Retour au sommaire](../README.md)
