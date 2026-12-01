# 📈 Analyse du marché boursier S&P 500 (2013–2018)

Projet d'analyse de données réalisé avec Python (pandas, matplotlib, seaborn, scikit-learn) sur 5 ans de cours boursiers journaliers de 505 entreprises du S&P 500.

## 🎯 Objectif

Explorer et nettoyer un jeu de données boursières réel, en extraire des tendances et insights (performance, volatilité, corrélations), et construire un modèle simple de machine learning pour prédire la direction du cours du lendemain.

## 🗂️ Données

- **Source :** [S&P 500 stock data — plotly/datasets](https://github.com/plotly/datasets/blob/master/all_stocks_5yr.csv)
- **Contenu :** cours journaliers (open, high, low, close, volume) pour 505 entreprises
- **Période :** 08/02/2013 → 07/02/2018
- **Volume :** ~619 000 lignes

## 🔍 Analyses réalisées

1. **Nettoyage des données** — traitement des valeurs manquantes, typage des dates
2. **Vue d'ensemble du marché** — volume d'échange total dans le temps
3. **Tendances des grandes valeurs tech** (AAPL, GOOGL, AMZN, MSFT, FB, NFLX) avec moyennes mobiles 20j/50j
4. **Rendements journaliers et volatilité** — distribution et comparaison entre entreprises
5. **Corrélations** entre les rendements des grandes entreprises tech
6. **Top 10 / Flop 10** — meilleures et pires performances sur 5 ans, parmi les 505 entreprises
7. **Modèle prédictif** — régression logistique pour prédire la hausse/baisse du cours d'Apple le lendemain

## 📊 Aperçu des résultats

| Analyse | Résultat clé |
|---|---|
| Volatilité | Netflix et Amazon nettement plus volatils qu'Apple/Microsoft |
| Corrélations | Rendements des grandes tech fortement corrélés positivement |
| Top performeur (5 ans) | Gains de plusieurs centaines de % |
| Modèle prédictif (AAPL) | ~52% de précision — proche du hasard, cohérent avec l'hypothèse d'efficience des marchés à court terme |

## 🛠️ Stack technique

`Python` · `pandas` · `numpy` · `matplotlib` · `seaborn` · `scikit-learn` · `Jupyter Notebook`

## 📁 Structure du projet

```
├── data/
│   └── all_stocks_5yr.csv        # Dataset source
├── figures/                       # Graphiques générés (PNG)
├── notebook/
│   └── analyse_sp500.ipynb       # Notebook principal
├── requirements.txt
└── README.md
```

## ▶️ Reproduire l'analyse

```bash
pip install -r requirements.txt
jupyter notebook notebook/analyse_sp500.ipynb
```

## 👤 Auteur

**Samna Wadia** — Étudiant ingénieur en Robotique et IoT
[LinkedIn](https://linkedin.com/in/wadia-samna) · [GitHub](https://github.com/theogreson)
