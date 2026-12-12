# Atelier Saint-Honoré – Qui sont nos clients, et lesquels risque-t-on de perdre ?

Projet d'analyse de données réalisé en équipe pendant notre 3e année de Bachelor IA à l'ECE Paris (novembre 2026).

On est partis d'un cas concret : l'Atelier Saint-Honoré, une maison de luxe fictive qui a 24 boutiques dans le monde (Cannes, Dubaï, Séoul, Shanghai, Paris, Genève, New York, Londres…). La direction a constaté que ses clients dépensent de moins en moins, et elle voulait comprendre trois choses :

1. **Qui sont nos clients ?** Peut-on les regrouper en profils qui ont du sens ?
2. **Qui va partir ?** Peut-on repérer les clients qui ne reviendront pas, et décider qui appeler ?
3. **Où est l'argent ?** Quels clients pèsent vraiment dans le chiffre d'affaires, et lesquels faut-il protéger en priorité ?

---

## Les données

Deux fichiers CSV (dans `data/`) :

| Fichier | Contenu |
|---|---|
| `SaintHonore_clients.csv` | 770 lignes, 13 colonnes : ancienneté, nombre d'achats sur 12 mois, panier moyen, montant total, retours, demandes SAV, carte de fidélité, canal préféré, pays de résidence, montant du prochain achat, et si le client est revenu dans les 6 mois |
| `SaintHonore_boutiques.csv` | 24 boutiques : ville, surface, nombre de vendeurs, ancienneté |

### Le nettoyage (`01_nettoyage.ipynb`)

Le fichier clients n'était pas utilisable tel quel. On a trouvé et corrigé :

- **70 doublons** (même client présent deux fois)
- **21 paniers moyens manquants** et **21 cartes de fidélité manquantes**
- des **valeurs impossibles** : paniers négatifs, clients avec 0 achat mais un montant dépensé
- un montant total stocké **en centimes** (converti en euros)

Au final, on travaille sur **679 clients** et **24 boutiques**. Les fichiers nettoyés sont `client_propre.csv` et `boutiques_propre.csv`.

---

## Ce qu'on a trouvé

### 1. Le panier baisse pour presque tout le monde (`02_q1_q2_descriptif.ipynb`)

- Pour **76,7 % des clients**, le prochain achat prévu est plus faible que leur panier moyen. La baisse médiane est de **-23,2 %**.
- Seuls les clients **carte Or** résistent : leur panier augmente (+9,6 % en médiane), alors qu'il baisse d'environ 27 % pour les cartes Argent et les clients sans carte.
- **78 % des clients sont des touristes** (ils n'habitent pas dans le pays de leur boutique). La baisse les touche autant que les clients locaux.

### 2. Trois profils de clients (`q7_kmeans.ipynb`)

On a fait une segmentation K-Means sur l'ancienneté, le nombre d'achats et le panier moyen (variables standardisées). On a choisi k = 3 avec la méthode du coude et le score de silhouette (0,46).

| Profil | Clients | Ancienneté | Achats / an | Panier moyen |
|---|---|---|---|---|
| **Gros acheteurs VIP** | 93 (13,7 %) | 15 mois | 9,4 | 6 407 € |
| **Fidèles historiques** | 219 (32,3 %) | 61 mois | 3,5 | 1 752 € |
| **Occasionnels récents** | 367 (54,1 %) | 17 mois | 2,3 | 2 221 € |

### 3. Où est l'argent (`q8_ca.ipynb`)

C'est le résultat qui a le plus surpris :

> **Les VIP représentent 13,7 % des clients, mais 63,4 % du chiffre d'affaires.**

Les occasionnels, plus de la moitié des clients, ne font que 20,8 % du CA. Les fidèles historiques en font 15,8 %.

On a aussi croisé les profils avec les départs : 38,7 % des VIP ne reviennent pas dans les 6 mois. Ça paraît faible à côté des occasionnels (68,1 %), mais en euros c'est **2 M€ de CA à risque**, de loin le plus gros montant. Notre recommandation : un suivi dédié et des avant-premières pour les VIP, une relance ciblée pour les occasionnels.

### 4. Prévoir le montant du prochain achat (`entrainement.ipynb`)

Une régression linéaire sur le panier moyen donne :

- **R² = 0,80** et **RMSE = 469 €** sur le jeu de test (0,81 et 507 € sur l'entraînement, donc pas de surapprentissage)

Le modèle se trompe surtout sur les **clients carte Or** : il sous-estime leurs achats d'environ 740 €. C'est logique, puisque ce sont les seuls dont le panier augmente.

### 5. Qui appeler pour éviter un départ (`q5_knn.ipynb`, `q6.ipynb`)

59,1 % des clients ne reviennent pas dans les 6 mois. On a entraîné un **KNN** (k = 21, variables standardisées) pour prédire les départs :

- exactitude de **0,59** sur le test, avec **86 vrais départs détectés sur 120**
- la standardisation fait passer l'exactitude en validation croisée de 0,58 à 0,63

Le modèle seul ne suffit pas : le service client ne peut passer que **960 appels par mois** pour 6 400 clients, soit 15 % de la base. On a donc cherché le seuil de probabilité qui respecte cette capacité. Avec un seuil de 0,725, on obtient **82 clients à appeler (12,1 %)**, en priorité les clients récents avec peu d'achats.

### 6. Les dossiers anormaux (`q9.ipynb`)

Avec **DBSCAN** (eps = 1,25, réglé à partir du graphe des distances aux k plus proches voisins), on isole **23 clients atypiques**. En les regardant un par un :

| Type d'anomalie | Dossiers | CA concerné |
|---|---|---|
| Revente parallèle suspectée (retours en série) | 15 | 718 k€ |
| Erreur de saisie probable (plus de retours que d'achats) | 5 | 42 k€ |
| Très gros clients VIP (rien d'anormal) | 2 | 227 k€ |
| Fréquence anormale à petit panier | 1 | 4 k€ |

Les 15 cas de revente suspectée méritent une vérification par l'équipe fraude.

---

## Le tableau de bord Power BI

On a restitué les résultats dans un tableau de bord Power BI, pour que la direction puisse les consulter sans ouvrir de notebook.

*Captures du tableau de bord à venir.*

<!--
**Vue d'ensemble : les 3 profils et leur part du CA**
![Vue d'ensemble](images/powerbi_vue_ensemble.png)

**Clients à risque de départ et CA menacé**
![Clients à risque](images/powerbi_risque_depart.png)
-->

---

## Organisation du dépôt

```
data/                         fichiers bruts
notebooks/
  01_nettoyage.ipynb          nettoyage et fichiers propres
  02_q1_q2_descriptif.ipynb   évolution du panier, touristes, cartes de fidélité
  entrainement.ipynb          régression du prochain achat
  q5_knn.ipynb                prédiction des départs (KNN)
  q6.ipynb                    seuil d'appel selon la capacité du service client
  q7_kmeans.ipynb             segmentation en 3 profils
  q8_ca.ipynb                 poids de chaque profil dans le CA
  q9.ipynb                    détection d'anomalies (DBSCAN)
```

## Lancer le projet

```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
jupyter notebook notebooks/
```

Commencer par `01_nettoyage.ipynb`, qui génère les fichiers propres utilisés par les autres notebooks.

## Limites et pistes

- Le KNN reste moyen (0,59). Une forêt aléatoire, ou plus de variables comme l'historique des visites, ferait sûrement mieux.
- La régression n'utilise qu'une variable. Ajouter la carte de fidélité corrigerait l'erreur sur les clients Or.
- Les données sont fictives : les conclusions servent à montrer la démarche, pas à décrire une vraie maison.

## L'équipe

Projet réalisé à plusieurs dans le cadre du Bachelor IA de l'ECE Paris : Jean Maurel Monne N'cho, Yanh Makembi, Mathéo Dossa et nos camarades de groupe.
