# TP/TD 1 — Le Perceptron de Frank Rosenblatt (1958)

Ce dépôt contient le notebook Jupyter du TP consacré au **Perceptron de Rosenblatt**, un modèle de base de l'apprentissage automatique utilisé pour la classification binaire.

## Objectifs du TP

- Comprendre le fonctionnement du perceptron et son modèle mathématique.
- Implémenter la prédiction avec des boucles Python, puis avec NumPy.
- Ajouter le biais au vecteur des caractéristiques.
- Mesurer les erreurs de classification et l'accuracy.
- Programmer l'algorithme d'apprentissage de Rosenblatt.
- Étudier l'influence du taux d'apprentissage et de l'initialisation des poids.
- Observer l'effet de la normalisation des caractéristiques (*Feature Scaling*).
- Comprendre la limite du perceptron simple avec le problème XOR.
- Résoudre XOR par *Feature Engineering* et par un réseau multicouche.
- Comparer, en option, l'implémentation manuelle avec celle de Scikit-learn.

## Contenu du dépôt

| Fichier | Description |
|---|---|
| `Solution TP1 Perceptron Rosenblatt.ipynb` | Notebook Jupyter contenant les exercices, les explications et leur implémentation Python. |
| `README.md` | Présentation du TP et instructions d'installation et d'exécution. |

## Organisation des exercices

1. **Représentation du perceptron** : données d'entraînement, ajout du biais, fonction d'activation et prédiction.
2. **Mesure des performances** : calcul des erreurs et du taux d'exactitude.
3. **Apprentissage de Rosenblatt** : entraînement du perceptron et suivi de la convergence.
4. **Taux d'apprentissage et initialisation** : observation de l'influence de `eta` et des poids initiaux.
5. **Normalisation des caractéristiques** : comparaison de l'apprentissage sur données brutes et normalisées.
6. **Limites du perceptron** : portes logiques ET, OU et XOR, ajout d'une caractéristique polynomiale et réseau multicouche.
7. **Scikit-learn (optionnel)** : comparaison avec la classe `Perceptron` de la bibliothèque.

## Prérequis

- Python 3.9 ou version ultérieure
- Jupyter Notebook ou JupyterLab
- NumPy
- Matplotlib
- Scikit-learn (uniquement pour l'exercice optionnel)

## Installation

### 1. Cloner le dépôt

```bash
git clone https://github.com/Itzamax/Perceptron_Rosenblatt
cd Perceptron_Rosenblatt
```

Remplacez l'adresse par l'URL de votre propre dépôt GitHub.

### 2. Créer un environnement virtuel (recommandé)

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Sous Windows :

```powershell
.venv\Scripts\activate
```

### 3. Installer les bibliothèques

```bash
python -m pip install numpy matplotlib jupyter scikit-learn
```

## Exécution du TP

Lancer Jupyter Notebook :

```bash
jupyter notebook
```

Ouvrir ensuite le fichier `TP_PR.ipynb` et exécuter les cellules dans l'ordre, de haut en bas.

Dans JupyterLab, vous pouvez également utiliser :

```bash
jupyter lab
```

## Résultat de référence

Pour l'exercice d'entraînement sur les données du TD1, avec une initialisation nulle et un taux d'apprentissage `eta = 0.2`, le notebook indique une convergence à l'époque **15**, avec les poids finaux suivants :

```text
w = [-2.4, -1.2, 0.0, 1.6]
```

Le premier poids correspond au biais. Ce résultat sert de référence pour vérifier l'implémentation.

## Notions abordées

- Perceptron et classification binaire
- Biais et poids synaptiques
- Fonction d'activation signe
- Règle d'apprentissage de Rosenblatt
- Convergence
- Taux d'apprentissage
- Normalisation (*Z-score*)
- Séparabilité linéaire
- Problème XOR
- *Feature Engineering*
- Perceptron multicouche (MLP)

## Auteur

IS

## Licence

GNU General Public License (GPL)
