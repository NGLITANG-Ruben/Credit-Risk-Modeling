# 🏦 Credit Risk Modeling – Prédire le défaut de paiement et construire une scorecard

Projet de **modélisation du risque de crédit** en **Python** : à partir de l'historique de 6 000 emprunteurs, le projet prédit la probabilité qu'un client **ne rembourse pas son prêt**, la transforme en **score de crédit (scorecard A à E)** et estime la **perte attendue (Expected Loss)** et le **capital** à immobiliser.

> Le notebook est rédigé en anglais (vocabulaire standard du risque de crédit), ce README en français.

---

## 🎯 1. Le problème

Une institution de crédit accorde des prêts sans savoir à l'avance **quels clients ne rembourseront pas**. Deux erreurs coûtent cher :

- **accorder un prêt à un client qui fera défaut** : le capital prêté est perdu ;
- **refuser un bon client** par prudence excessive : le revenu d'intérêts est perdu.

Sans outil objectif, la décision repose sur l'intuition, elle n'est ni homogène ni auditable.

## ❓ 2. La problématique

> **Comment utiliser les caractéristiques d'un emprunteur (revenu, endettement, score de crédit, situation professionnelle…) pour estimer sa probabilité de défaut, classer les clients par niveau de risque et quantifier la perte financière attendue ?**

Questions traitées :

| # | Question |
|---|----------|
| 1 | Quelles variables expliquent réellement le défaut, et lesquelles n'apportent rien ? |
| 2 | Quel modèle sépare le mieux les bons des mauvais payeurs : régression logistique ou XGBoost ? |
| 3 | Comment transformer une probabilité de défaut en **score** et en **grades de risque** lisibles (A à E) ? |
| 4 | Quels facteurs expliquent la décision du modèle pour un client donné (interprétabilité) ? |
| 5 | Quelle **perte attendue** et quel **capital** cela représente-t-il pour le portefeuille ? |

---

## 📂 3. Les données

- **Fichier** : `credit_risk_dataset.csv`
- **Volume** : **6 000 emprunteurs**, **24 colonnes**
- **Cible** : `default` (1 = défaut, 0 = remboursement) – **13,95 % de défauts** (837 défauts, 5 163 bons payeurs)

| Famille | Variables |
|---------|-----------|
| Profil | `age`, `gender`, `marital_status`, `dependents`, `education_level`, `region` |
| Situation professionnelle et revenus | `employment_status`, `employment_length_years`, `income_monthly`, `home_ownership` |
| Historique de crédit | `credit_score`, `credit_history_years`, `open_accounts`, `delinquencies_2yrs`, `credit_utilization_rate`, `previous_default` |
| Prêt demandé | `loan_purpose`, `loan_amount`, `loan_term_months`, `interest_rate` |
| Ratios d'endettement | `debt_to_income_ratio`, `loan_to_income_ratio` |

Les montants sont exprimés dans la monnaie locale (l'unité n'est pas précisée dans le fichier).

---

## 🛠️ 4. Technologies

| Outil | Rôle |
|-------|------|
| Python, Pandas, NumPy | Préparation et analyse des données |
| Matplotlib, Seaborn | Visualisation |
| Scikit-learn | Découpage train/test, régression logistique, métriques |
| XGBoost | Modèle challenger |
| SHAP | Interprétabilité du modèle |
| SciPy | Calcul du capital (loi normale) |

---

## 🔬 5. Démarche d'analyse (étapes)

| Étape | Contenu |
|-------|---------|
| **1. Environnement** | Importation des bibliothèques |
| **2. Chargement et inspection** | Types, valeurs manquantes, équilibre de la cible |
| **3. Analyse exploratoire (EDA)** | Distributions, analyse croisée avec le défaut, corrélations |
| **4. Feature engineering** | Correction des valeurs manquantes cachées, ratios, découpage en classes, **WOE / IV** pour sélectionner les variables |
| **5. Train / test** | 80 % / 20 % (4 800 / 1 200 lignes), stratifié, `random_state=42` |
| **6. Modèle de référence** | Régression logistique (variables standardisées, `class_weight='balanced'`) |
| **7. Modèle challenger** | XGBoost (200 arbres, profondeur 4, `scale_pos_weight`) |
| **8. Évaluation** | Matrice de confusion, AUC, **Gini**, **KS**, validation croisée à 5 plis |
| **9. Scorecard** | Probabilité de défaut convertie en points (PDO 20, score de base 600), 5 grades de A (meilleur) à E |
| **10. Interprétabilité** | Importance et effet de chaque variable avec **SHAP** |
| **11. Perte attendue et capital** | Expected Loss = PD × LGD × EAD (LGD supposée à 45 %), capital simplifié inspiré de Bâle |
| **12. Conclusion** | Synthèse, limites, recommandations |

---

## 📊 6. Résultats de l'analyse exploratoire

### Équilibre de la cible
![Équilibre de la cible](IMAGES/01_target_balance.png)

**13,95 %** des emprunteurs font défaut : la cible est déséquilibrée mais exploitable. Le découpage train/test est donc **stratifié**, et les modèles pondèrent les défauts.

### Distributions des variables clés
![Distributions](IMAGES/02_distributions.png)

- `credit_score` suit une courbe en cloche centrée autour de 650.
- `income_monthly` et `loan_amount` sont fortement asymétriques (longue queue vers les grosses valeurs).
- `debt_to_income_ratio` présente un petit pic artificiel vers 1,5, qui ressemble à un plafonnement des données plutôt qu'à un vrai comportement.

### Taux de défaut par catégorie
![Taux de défaut par statut d'emploi et par objet du prêt](IMAGES/03_default_rate_by_category.png)

- **Les chômeurs font défaut à environ 61 %**, contre moins de 12 % pour toutes les autres catégories : c'est l'un des signaux les plus forts du jeu de données.
- L'objet du prêt (`loan_purpose`) change très peu le risque : les taux restent entre 13 % et 15 %.

### Score de crédit et endettement selon le défaut
![Boxplots du score de crédit et du taux d'endettement](IMAGES/04_boxplots_by_default.png)

- Les emprunteurs en défaut ont un **score de crédit médian plus bas** (environ 590 contre 660).
- Leur **ratio d'endettement médian est plus de deux fois plus élevé** (environ 0,50 contre 0,22).

### Corrélations
![Matrice de corrélation](IMAGES/05_correlation_heatmap.png)

Les variables numériques les plus corrélées au défaut sont `debt_to_income_ratio` (**0,54**), `credit_score` (**−0,27**) et `income_monthly` (**−0,23**). Aucune paire de variables explicatives n'est dangereusement colinéaire.

### Un piège de données corrigé
La modalité d'éducation **"None"** (aucune formation) était lue par Pandas comme une valeur manquante : **449 clients** valides apparaissaient donc comme « sans information ». Elle a été reconvertie en `No_Formal_Education`.

---

## 🧮 7. Sélection des variables par Information Value (IV)

L'IV mesure le pouvoir de chaque variable pour séparer bons et mauvais payeurs.

| Variable | IV | Décision |
|----------|----|----------|
| `debt_to_income_ratio` | 1,154 | ✅ retenue |
| `loan_to_income_ratio` | 1,018 | ✅ retenue |
| `employment_status` | 0,810 | ✅ retenue |
| `income_monthly` | 0,670 | ✅ retenue |
| `credit_score` | 0,549 | ✅ retenue |
| `loan_amount` | 0,186 | ✅ retenue |
| `credit_utilization_rate` | 0,041 | ❌ faible |
| `previous_default` | 0,030 | ❌ faible |
| `delinquencies_2yrs` | 0,028 | ❌ faible |
| `education_level`, `region`, `age`, `credit_history_years`, `loan_purpose`, `interest_rate`, `open_accounts`, `gender`, `home_ownership` | < 0,016 | ❌ sans signal |

Le **score de crédit** découpé en 5 classes montre un risque qui baisse régulièrement : le taux de défaut passe de **29,5 %** (scores les plus bas) à **3,9 %** (scores les plus hauts).

Le modèle final utilise **6 variables** : les 5 premières du tableau et `loan_amount`.

---

## 🤖 8. Modèles, scorecard et perte attendue

### Résultats des modèles (jeu de test, 1 200 emprunteurs)

> 📌 **À compléter après avoir exécuté le notebook** : le fichier `results_summary.md`, généré automatiquement à la fin du notebook, contient ces tableaux déjà remplis. Copiez-les ici.

| Métrique | Régression logistique | XGBoost |
|----------|----------------------|---------|
| AUC | _à compléter_ | _à compléter_ |
| Gini | _à compléter_ | _à compléter_ |
| KS | _à compléter_ | _à compléter_ |
| Rappel (défauts détectés) | _à compléter_ | _à compléter_ |
| Précision (défauts) | _à compléter_ | _à compléter_ |

![Courbes ROC](IMAGES/06_roc_curves.png)

### Scorecard : 5 grades de risque

Le score est calculé avec **PDO = 20** (+20 points = chances de bon remboursement doublées), **score de base = 600** pour un risque de 1 mauvais payeur pour 50 bons. Les emprunteurs sont répartis en 5 groupes égaux : **E** (le plus risqué) à **A** (le plus sûr). Un bon score doit produire un **taux de défaut décroissant de E vers A**.

| Grade | Emprunteurs | Taux de défaut | Score moyen |
|-------|-------------|----------------|-------------|
| E | _à compléter_ | _à compléter_ | _à compléter_ |
| D | _à compléter_ | _à compléter_ | _à compléter_ |
| C | _à compléter_ | _à compléter_ | _à compléter_ |
| B | _à compléter_ | _à compléter_ | _à compléter_ |
| A | _à compléter_ | _à compléter_ | _à compléter_ |

![Scorecard et grades de risque](IMAGES/07_scorecard_risk_grades.png)

### Interprétabilité (SHAP)

![Importance des variables (SHAP)](IMAGES/08_shap_importance.png)

![Effet des variables sur le risque (SHAP)](IMAGES/09_shap_beeswarm.png)

Le premier graphique classe les variables selon leur poids moyen dans la décision ; le second montre dans quel sens chaque variable pousse le risque (par exemple : un score de crédit élevé réduit la probabilité de défaut).

### Perte attendue et capital

**Expected Loss = PD × LGD × EAD**, avec PD = probabilité de défaut (calibrée), LGD = 45 % (hypothèse), EAD = montant du prêt.

| Indicateur | Valeur |
|------------|--------|
| Exposition totale (EAD) | _à compléter_ |
| Perte attendue prédite | _à compléter_ |
| Perte réellement observée | _à compléter_ |
| Rapport prédit / observé | _à compléter_ |
| Capital (perte inattendue) | _à compléter_ |

![Perte prédite et perte observée par grade](IMAGES/10_expected_vs_actual_loss.png)

---

## ✅ 9. Conclusion

- **Le défaut est expliqué par un petit nombre de variables** : l'endettement (`debt_to_income_ratio`, `loan_to_income_ratio`), le statut d'emploi, le revenu et le score de crédit. L'âge, le sexe, la région ou l'objet du prêt n'apportent presque rien.
- **Le statut « chômeur » est le signal le plus net** : environ 61 % de défauts contre moins de 12 % ailleurs.
- **Le risque est ordonné** : plus le score de crédit est bas, plus le taux de défaut est élevé (de 29,5 % à 3,9 % entre le premier et le dernier cinquième).
- Le projet livre une chaîne complète : **données propres → sélection des variables → modèles comparés → scorecard A à E → explication des décisions → perte attendue et capital**.

## 💡 10. Recommandations

| Axe | Recommandation |
|-----|----------------|
| **Choix du modèle** | Si XGBoost ne bat pas nettement la régression logistique sur l'AUC et la validation croisée, **retenir la régression logistique** : elle est transparente, auditable et directement convertible en scorecard. |
| **Politique d'octroi** | S'appuyer sur les grades : accélérer le traitement des grades **A et B**, exiger garanties, apport ou taux majoré pour **D**, et refuser ou envoyer en revue manuelle le grade **E**. |
| **Clients sans emploi** | Traiter cette catégorie à part (garantie, co-emprunteur, plafond de montant) vu son taux de défaut. |
| **Surveillance** | Suivre l'endettement (`debt_to_income_ratio`) et le score de crédit à l'octroi : ce sont les deux leviers de décision les plus efficaces. |
| **Provisions et capital** | Provisionner la perte attendue et comparer chaque trimestre perte prédite et perte observée pour recalibrer le modèle. |
| **Données** | Ajouter de l'historique dans le temps (date d'octroi) pour valider le modèle sur une période postérieure, et enrichir les données de remboursement. |

---

## ⚠️ 11. Limites et choix méthodologiques

- **Valeurs d'IV très élevées** : plusieurs variables dépassent 0,5, ce qui est inhabituel sur des données de crédit réelles et suggère des données générées avec des règles simples. Sur un portefeuille réel, les performances seraient plus faibles.
- **Fuite de données évitée** : le WOE de `employment_status` est **recalculé sur le jeu d'entraînement uniquement** avant l'évaluation. La sélection des variables par IV a, elle, utilisé toutes les données.
- **Probabilités recalibrées** : l'option `class_weight='balanced'` gonfle les probabilités de défaut. Pour la scorecard et la perte attendue, elles sont **corrigées avec le taux de défaut réel** afin d'obtenir de vraies PD.
- **LGD fixe à 45 %** (hypothèse) et non modélisée.
- **Capital simplifié** : la formule inspirée de Bâle (détail « autres expositions de détail », seuil 99,9 %) est une illustration pédagogique, pas un calcul réglementaire.
- Pas de test **hors période** (aucune variable temporelle dans les données).

---

## 📁 12. Structure du dépôt

```text
Credit-Risk-Modeling/
├── Credit_Risk_Modeling.ipynb    # Notebook complet (12 étapes)
├── credit_risk_dataset.csv       # Données (6 000 emprunteurs)
├── model_ready_features.csv      # Table finale, générée par le notebook
├── results_summary.md            # Résultats chiffrés, générés par le notebook
├── requirements.txt              # Dépendances Python
├── IMAGES/                       # Graphiques utilisés dans ce README
└── README.md
```

## ⚙️ 13. Exécuter le projet

```bash
git clone https://github.com/NGLITANG-Ruben/Credit-Risk-Modeling.git
cd Credit-Risk-Modeling
pip install -r requirements.txt
jupyter notebook
```

Ouvrez `Credit_Risk_Modeling.ipynb` depuis ce dossier (le fichier `credit_risk_dataset.csv` doit être à côté), puis **Kernel → Restart & Run All**. Les graphiques sont enregistrés dans `IMAGES/` et les résultats chiffrés dans `results_summary.md`.

---

## 📧 Contact

**NGLITANG Ruben** – [GitHub](https://github.com/NGLITANG-Ruben)

---

⭐ Si ce projet vous est utile, n'hésitez pas à lui donner une étoile !
