<div align="center">

# 🛍️ Plateforme BI e-commerce avec Machine Learning et chatbot

**Des données de vente aux décisions : tableaux de bord, prédictions et questions en langage naturel.**

![React](https://img.shields.io/badge/React-19-8E2F63) ![Flask](https://img.shields.io/badge/Flask-API-4A1538) ![MongoDB](https://img.shields.io/badge/MongoDB-données-D6457F) ![scikit-learn](https://img.shields.io/badge/ML-XGBoost%20%C2%B7%20K--Means-8E2F63) ![Ollama](https://img.shields.io/badge/LLM-local%20(Ollama)-4A1538)

[🎬 Démo](#-démo) · [📊 Résultats](#-résultats-des-modèles) · [🏗️ Architecture](#️-architecture) · [🚀 Installation](#-installation)

</div>

---

## 🎬 Démo

▶️ **[Voir la vidéo de démonstration](https://drive.google.com/drive/folders/17iKCTK0Ij6lecqsiVWmdwQPxxTMCrAKW)**

![Tableau de bord exécutif](docs/dashboard.png)

## 💡 Le projet en bref

Un responsable e-commerce doit suivre ses ventes, anticiper les retards de livraison et comprendre ses clients. Cette plateforme réunit ces besoins à partir du jeu de données public **Olist** (e-commerce brésilien, 2016 à 2018).

Projet réalisé pendant mon stage chez **NETDATA INNOVATION** (juillet et août 2026), selon la méthode CRISP-DM.

## ✨ Fonctionnalités

| Module | Ce qu’il permet |
|---|---|
| 📈 Vue exécutive | Chiffre d’affaires, livraisons à temps, satisfaction, commandes à risque |
| 🛒 Ventes et catalogue | Analyse par catégorie et par État, marges, délais, avis |
| 👥 Clients | Segmentation RFM et répartition géographique |
| 🔮 Prévisions | Chiffre d’affaires, risque de retard, segment d’un client |
| 🤖 Assistant BI | Questions en français sur les données et les avis clients |

## 🖼️ Captures d’écran

| Ventes | Catalogue |
|---|---|
| ![Ventes](docs/ventes.png) | ![Catalogue](docs/produits.png) |

| Clients | Prévisions |
|---|---|
| ![Clients](docs/clients.png) | ![Prévisions](docs/previsions.png) |

**Assistant conversationnel**

![Chatbot](docs/chatbot.png)

## 🏗️ Architecture

```mermaid
flowchart LR
    UI[Interface React] -->|REST et streaming| API[API Flask]
    API --> DB[(MongoDB)]
    API --> ML[Modèles ML]
    API --> AG[Agent : routeur LLM]
    AG --> T[Outils de calcul]
    T --> DB
    AG --> RAG[(ChromaDB : avis clients)]
```

**Choix clé :** le LLM choisit l’outil à appeler, mais les chiffres viennent du code qui interroge les données. Cela limite les réponses inventées. Le modèle tourne en local avec Ollama.

## 📊 Résultats des modèles

**Risque de retard de livraison (XGBoost, classe « retard »)**

| Précision | Rappel | F1-score |
|---|---|---|
| 0,17 | 0,63 | 0,265 |

Les retards sont rares dans les données. Le modèle en détecte une bonne partie, avec beaucoup de fausses alertes : il sert de signal d’attention, pas de décision automatique.

**Prévision du chiffre d’affaires par catégorie**

| Approche | MAE (R$) | MAPE | R² |
|---|---|---|---|
| Référence naïve (mois précédent) | 3 370 | 48,4 % | 0,945 |
| Gradient Boosting | 3 331 | 57,0 % | 0,950 |

Le gain sur la référence est faible, et l’erreur relative est plus élevée sur les petites catégories.

**Segmentation clients (K-Means, 4 segments)** : silhouette de 0,37. Le choix de 4 segments privilégie l’usage métier sur le meilleur score (k = 2).

## 🚀 Installation

**Prérequis :** Python, Node.js, MongoDB, [Ollama](https://ollama.com).

```bash
git clone https://github.com/farahghazouani/olist-ecommerce.git
cd olist-ecommerce
ollama pull qwen2.5:3b-instruct

cd backend
pip install -r requirements.txt
cp .env.example .env              # MONGODB_URI
python scripts/load_data.py
python -m app.rag.import_real_reviews
python -m app.rag.ingest
python -m app.main                # http://localhost:8000
```

Dans un second terminal :

```bash
cd frontend
npm install
npm run dev                       # http://localhost:5173
```

> Les avis clients viennent du fichier `olist_order_reviews_dataset.csv` du [jeu Olist sur Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce). Placer son archive `.zip` dans `backend/`.

## 📡 API

| Préfixe | Rôle |
|---|---|
| `/api/dashboard` | Indicateurs clés |
| `/api/sales`, `/api/products`, `/api/customers` | Données métier |
| `/api/analytics` | Analyses avancées |
| `/api/ml` | Prédictions |
| `/api/chat` | Assistant conversationnel |

## ✅ Tests

Avec le backend lancé :

```bash
cd backend
pip install requests
python test_backend_complet.py    # endpoints de l’API
python test_chatbot_scenarios.py  # scénarios de l’assistant
```

## 🗂️ Structure

```
backend/        API Flask, agent, RAG, scripts et tests
frontend/       interface React (Vite)
data_science/   notebook et modèles
docs/           captures d’écran
```

## 🔭 Pistes d’amélioration

- Ajouter des variables externes (jours fériés, événements commerciaux) à la prévision
- Automatiser le réentraînement des modèles
- Étendre le RAG à d’autres sources que les avis clients

---

**Auteure :** [Farah Ghazouani](https://github.com/farahghazouani) · [LinkedIn](https://www.linkedin.com/in/farah-ghazouani/)
