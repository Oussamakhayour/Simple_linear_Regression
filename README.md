# 📈 Simple Linear Regression

Ce projet présente une **analyse de régression linéaire simple** visant à étudier la relation entre le **taux de criminalité** et le **prix moyen des logements** dans la région de **Philadelphie**.

---

## 📘 Contenu du notebook

- **Exploration des données** : étude du jeu de données `Philadelphia_Crime_Rate_noNA.csv`
- **Visualisations** : graphiques de dispersion entre taux de criminalité et prix immobiliers
- **Modélisation** :
  - Régression linéaire sur l’ensemble des données
  - Analyse de l’influence des valeurs aberrantes (Center City)
  - Comparaison de modèles avec et sans observations influentes

---

## 💡 Points clés

- Détection des points à fort effet de levier (*high leverage points*)
- Analyse de l’impact des observations influentes sur les coefficients
- Importance de l’analyse des résidus pour évaluer la qualité du modèle

---

## 🧠 Technologies utilisées

- **Python 3.9**
- **Pandas**
- **Matplotlib**
- **Scikit-learn (LinearRegression)**

---

## 📂 Jeu de données

Le fichier `Philadelphia_Crime_Rate_noNA.csv` contient :

| Variable | Description |
|-----------|-------------|
| `HousePrice` | Prix moyen des logements |
| `CrimeRate`  | Taux de criminalité |
| `MilesPhila` | Distance au centre-ville |
| `County`     | Nom du quartier / comté |

---

## ⚙️ Avant publication sur GitHub

1. Modifier le chemin du fichier dans le notebook :
   ```python
   data = pd.read_csv("data/Philadelphia_Crime_Rate_noNA.csv")
