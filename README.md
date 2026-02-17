# Demographic Data Analyzer

Projet réalisé dans le cadre du cursus **Data Analysis with Python** de freeCodeCamp.

L’objectif est d’analyser un dataset démographique issu du recensement américain de 1994 en utilisant **Pandas**.  
Le fichier `demographic_data_analyzer.py` contient la fonction principale `calculate_demographic_data()` qui calcule plusieurs statistiques démographiques.

---

## 📊 Objectifs du projet

À partir du fichier `adult.data.csv`, le programme doit calculer :

- Le nombre de personnes par race.
- L’âge moyen des hommes.
- Le pourcentage de personnes ayant un diplôme *Bachelors*.
- Le pourcentage de personnes ayant une éducation avancée (Bachelors, Masters, Doctorate) et gagnant >50K.
- Le pourcentage de personnes sans éducation avancée gagnant >50K.
- Le nombre minimum d’heures travaillées par semaine.
- Le pourcentage de personnes travaillant ce minimum et gagnant >50K.
- Le pays ayant le pourcentage le plus élevé de personnes gagnant >50K.
- Le métier le plus populaire en Inde parmi les personnes gagnant >50K.

Toutes les valeurs sont arrondies à une décimale lorsque nécessaire.

---

## 📁 Structure du projet

```
demographic_data_analyzer.py   # Fonction principale à compléter
adult.data.csv                 # Dataset du recensement
main.py                        # Script pour exécuter les tests
test_module.py                 # Tests unitaires freeCodeCamp
README.md                      # Documentation du projet
```

---

## 🚀 Exécution

Pour lancer les tests :

```bash
python3 main.py
```

Assurez-vous d’avoir installé Pandas :

```bash
pip install pandas
```

---

## 🧠 Exemple d’utilisation

```python
from demographic_data_analyzer import calculate_demographic_data

results = calculate_demographic_data(print_data=True)
```

---

## 📚 Source du dataset

Dua, D. and Graff, C. (2019).  
UCI Machine Learning Repository — Adult Dataset.

---

## 👩‍💻 Auteur

**Honnygloire MBOMBOTO TO HOUNDA**  
