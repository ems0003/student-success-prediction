# 🎓 Prédiction de la réussite des étudiants — Machine Learning

## 📌 Présentation

Ce projet consiste à développer un modèle de **Machine Learning** capable de prédire la réussite d'un étudiant à partir de différentes informations liées à son parcours et à son engagement académique.

L'objectif est de mettre en pratique les principales étapes d'un projet de Machine Learning : **exploration des données, préparation, analyse, entraînement des modèles et évaluation des performances**.

---

## 🎯 Objectifs

- Explorer et comprendre les données étudiantes
- Identifier les facteurs pouvant être associés à la réussite
- Préparer les données pour la modélisation
- Mettre en œuvre des modèles de Machine Learning supervisé
- Évaluer les performances des modèles
- Comparer plusieurs modèles afin d'identifier le plus performant

---

## 🛠️ Technologies utilisées

- **Python**
- **Pandas** — manipulation et préparation des données
- **Matplotlib** — visualisation
- **Seaborn** — analyse exploratoire et visualisation
- **Scikit-learn** — Machine Learning et évaluation des modèles

---

## 📊 Étapes du projet

### 1. Exploration des données

La première étape consiste à comprendre la structure du jeu de données :

- aperçu des premières observations
- dimensions du dataset
- types des variables
- recherche des valeurs manquantes
- statistiques descriptives
- répartition de la variable cible `reussite`

### 2. Analyse exploratoire

Plusieurs visualisations ont été réalisées afin d'observer la relation entre certaines variables et la réussite des étudiants.

Les variables étudiées comprennent notamment :

- les heures d'étude par semaine
- les notes de contrôle continu
- le taux de présence
- le temps passé sur la plateforme

L'analyse visuelle suggère notamment une association entre le temps consacré aux études, les résultats au contrôle continu et la réussite.

### 3. Préparation des données

Les valeurs manquantes de certaines variables numériques sont remplacées par leur **médiane**.

La variable cible est ensuite séparée des variables explicatives :

- `X` → variables utilisées pour effectuer les prédictions
- `y` → variable cible `reussite`

Les données sont ensuite divisées en :

- **80 % pour l'entraînement**
- **20 % pour le test**

Une stratification est utilisée afin de conserver une répartition similaire des classes entre les deux ensembles.

---

## 🤖 Modèles de Machine Learning

Deux modèles de classification supervisée ont été utilisés.

### Régression Logistique

La régression logistique est utilisée comme premier modèle de classification afin de prédire si un étudiant réussit ou échoue.

### Random Forest

Un modèle **Random Forest** est ensuite entraîné afin de comparer ses performances avec celles de la régression logistique.

---

## 📈 Évaluation

Les modèles sont évalués à l'aide de plusieurs métriques :

- **Accuracy**
- **Precision**
- **Recall**
- **F1-score**
- **Matrice de confusion**

Ces métriques permettent de mesurer la capacité des modèles à identifier correctement les étudiants en situation de réussite ou d'échec.

Les résultats des deux modèles sont regroupés afin de faciliter leur comparaison.

---

## 📁 Structure du projet

```text
student-success-prediction/
│
├── raw_data.csv
├── student_success_prediction.ipynb
└── README.md
```

---

## 🚀 Installation

Cloner le repository :

```bash
git clone https://github.com/ems0003/student-success-prediction.git
```

Installer les bibliothèques nécessaires :

```bash
pip install pandas matplotlib seaborn scikit-learn
```

Lancer ensuite le notebook avec Jupyter :

```bash
jupyter notebook
```

---

## 💡 Résultat

Ce projet m'a permis de mettre en pratique les différentes étapes d'un workflow de **Machine Learning supervisé**, de la préparation des données jusqu'à l'évaluation et la comparaison des modèles.

Il constitue également une première mise en pratique de **Scikit-learn** dans le cadre de la prédiction d'un phénomène réel : la réussite académique des étudiants.

---

## 👩🏽‍💻 Auteur

**YAO Grace Emmanuella**

Étudiante en Master 2 Big Data Intelligence for Human Augmented Reality (BIHAR)

**Compétences mobilisées :** Python · Pandas · Scikit-learn · Machine Learning · Data Analysis