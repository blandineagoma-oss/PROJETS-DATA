# 📊 Prédiction du Churn Client & Dashboard Décisionnel CRM (Python & Power BI)

## 🎯 Contexte et Objectif Business
Dans le secteur des télécommunications, l'acquisition d'un nouveau client coûte nettement plus cher que la fidélisation d'un abonné existant. Avec un taux d'attrition (churn) historique de **26,5 %** sur une base de **7 043 clients**, l'enjeu de ce projet est double :
1. **Identifier les facteurs clés de résiliation** à travers une approche *Consumer Insights*.
2. **Déployer un modèle de Machine Learning** permettant de scorer l'appétence au départ de chaque client actif et d'alimenter un **tableau de bord décisionnel sous Power BI** pour guider les campagnes de rétention marketing.

---

## 🛠️ Stack Technique
* **Langage & Manipulation de données :** Python (`Pandas`, `NumPy`)
* **Machine Learning :** `Scikit-Learn` (Régression Logistique, Random Forest, Gradient Boosting)
* **Business Intelligence & Data Storytelling :** Power BI Desktop (Power Query, mesures DAX, modélisation en étoile)

---

## ⚙️ Méthodologie du Projet

### 1. Préparation et Feature Engineering (Python)
* **Nettoyage :** Traitement des valeurs manquantes sur `TotalCharges` (imputation à `0` pour les nouveaux abonnés sans historique de facturation) et encodage des variables catégorielles (*One-Hot Encoding*).
* **Création de variables métiers :**
  * `TotalServices` : Nombre d'options additionnelles souscrites (sécurité en ligne, support technique, streaming) pour mesurer l'attachement à l'écosystème.
  * `PriceIncreaseRatio` : Comparaison entre la facture mensuelle actuelle et la dépense mensuelle moyenne historique afin de détecter d'éventuelles hausses tarifaires.

### 2. Modélisation Prédictive & Choix de la Métrique
Le jeu de données étant déséquilibré (~27 % de résiliations), les modèles ont été entraînés avec une pondération des classes (`class_weight='balanced'`). 

**Pourquoi privilégier le Recall (Rappel) ?**  
En marketing de rétention, ne pas détecter un client sur le point de partir (Faux Négatif) engendre une perte directe de chiffre d'affaires, bien supérieure au coût d'une offre promotionnelle envoyée à un client fidèle (Faux Positif).

| Modèle | Recall (Churn = 1) | F1-Score | ROC-AUC |
| :--- | :---: | :---: | :---: |
| **Régression Logistique** | 0.79 | 0.62 | 0.84 |
| **Random Forest (Retenu)** | **0.78** | **0.63** | **0.84** |
| **Gradient Boosting** | 0.56 | 0.60 | 0.84 |

*(Le modèle **Random Forest** a été retenu pour son équilibre entre capacité de détection et stabilité des probabilités).*

### 3. Restitution Décisionnelle (Power BI)
Les probabilités de départ calculées par le modèle ont été exportées vers Power BI pour segmenter le portefeuille actif (**5 174 clients**) en trois niveaux d'alerte (`1 - Faible`, `2 - Modéré`, `3 - Critique > 70 %`) et calculer le **Revenu Mensuel à Risque** via des mesures DAX dédiées.

---

## 💡 Principaux Insights & Recommandations Marketing

* **L'engagement contractuel est le premier levier de rétention :** Les clients sans engagement (*Month-to-month*) présentent un taux de churn supérieur à **42,7 %**, contre moins de **3 %** pour les contrats de 2 ans.
  * *Action :* Lancer une campagne d'incitation à la migration vers un contrat annuel (remise de 10 % pendant 6 mois) ciblant les abonnés mensuels ayant plus de 6 mois d'ancienneté.
* **La période critique des 6 premiers mois :** Le risque de résiliation est maximal durant le premier semestre d'abonnement, particulièrement chez les abonnés à la **Fibre optique** (qui représentent **69,4 %** du volume total des départs).
  * *Action :* Déployer un parcours d'onboarding renforcé (suivi qualité à J+30 et J+90) pour sécuriser l'expérience des nouveaux clients Fibre.
* **L'effet fidélisant des services additionnels :** Le taux de résiliation chute drastiquement à mesure que le client souscrit à des options (`TechSupport`, `OnlineSecurity`), passant de **45,8 %** (1 service) à **5,3 %** (6 services).
  * *Action :* Offrir 3 mois d'essai gratuit sur ces options aux clients actifs identifiés dans le **Segment Critique** par le modèle.

---

## 🖥️ Aperçu du Dashboard Power BI

### Page 1 : Diagnostic Historique & Consumer Insights
![Dashboard Page 1 - Diagnostic](dashboard_page1.png)

### Page 2 : Scoring Prédictif & Ciblage CRM
![Dashboard Page 2 - Scoring](dashboard_page2.png)

---

## 📁 Structure du Dépôt
* `Telco_Churn_Scoring.ipynb` : Notebook Python complet (nettoyage, feature engineering, modélisation et export CSV).
* `Telco_Churn_Scored_PowerBI.csv` : Base de données enrichie des scores de probabilité et segments de risque.
* `Dashboard_Churn_Telco.pbix` : Fichier source Power BI Desktop.
* `dashboard_page1.png` & `dashboard_page2.png` : Captures d'écran du tableau de bord.
