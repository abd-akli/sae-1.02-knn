# SAÉ 1.02 — Classification par plus proches voisins (k-NN)

Projet de 1re année de BUT Informatique (IUT de Villetaneuse, Université Sorbonne Paris Nord), réalisé en binôme, en Python dans un notebook Jupyter.

## Objectif

Répartir des élèves dans des maisons à partir de leurs réponses à un questionnaire de 10 questions, en les comparant à 40 élèves de référence dont la maison est connue.

## Méthode

1. **Lecture des données** : chaque ligne du fichier de réponses (`nom:r1/r2/.../r10`) devient une liste de 10 entiers.
2. **Distance euclidienne** entre deux profils de réponses.
3. **Plus proche voisin (1-NN)** : chaque élève rejoint la maison de la référence la plus proche.
4. **k plus proches voisins (k-NN)** : les k références les plus proches sont gardées dans une liste triée par insertion, puis la maison majoritaire l'emporte. En cas d'égalité, c'est la maison du voisin le plus proche.

Aucune bibliothèque externe : uniquement `math` et `json`.

## Résultats

- 124 élèves répartis à partir des 40 élèves de référence.
- Les fonctions sont vérifiées par des tests `assert` : tous passent.

## Contenu

- `SAE_1.02_knn.ipynb` : le notebook (fonctions et tests).
- Les fichiers de données fournis par l'IUT ne sont pas inclus.

## Lancer le notebook

Ouvrir `SAE_1.02_knn.ipynb` dans Jupyter, placer les fichiers de données dans le même dossier, puis exécuter les cellules dans l'ordre.
