# ESILV MarketPulse — Groupe 03 (Équipe 04)

![Course: MESIFI472326](https://img.shields.io/badge/course-MESIFI472326-1f6feb.svg)
![ESILV A4](https://img.shields.io/badge/ESILV-A4-111827.svg)
![Python](https://img.shields.io/badge/Python-3.x-3776AB.svg)

**MarketPulse** est une application Python de comparaison financière développée dans le cadre du module **ESILV A4 - Python, Git, Linux**. Elle récupère les séries historiques d'un instrument et d'un indice de référence, les normalise vers un format canonique unique, calcule les rendements et la performance relative, puis expose le même résultat via un résumé terminal et un tableau de bord web **Dash**.

## Périmètre financier et provider actif

- **Instrument :** `AAPL` (Apple Inc. / `AAPL US Equity`)
- **Benchmark :** `SP500` (S&P 500 / `SPX Index`)
- **Lookback :** `1 month` (`1mo`)
- **Interval :** `Daily` (`1d`)
- **Provider / Mode actif :** `Bloomberg stage APPROVED_SAMPLE` *(utilise `data/sample/bloomberg_reference_sample.json` ; la connectivité Bloomberg LIVE n'est pas démontrée)*

## Architecture de l'application

```text
providers/ (bloomberg_provider.py / yahoo_provider.py)
   │
   ▼
canonical rows (date, ticker, open, high, low, close, volume)
   │
   ▼
analytics.py (alignement, rendement, base 100, performance relative)
   │
   ▼
build_market_snapshot() (src/main.py)
   │
   ├──► src/main.py (Affichage terminal)
   └──► src/dashboard.py (Tableau de bord Dash)
```

## Installation et exécution

Toutes les commandes doivent être exécutées depuis la **racine du dépôt** :

```bash
python -m pip install -r requirements.txt
python src/main.py
python src/dashboard.py
```

Le tableau de bord Dash est accessible sur `http://127.0.0.1:8050/` (ou via l'onglet **Ports** sur GitHub Codespaces).

## Contraintes d'environnement

- Python 3.x avec les dépendances directes listées dans `requirements.txt` (`yfinance`, `dash`, `plotly`).
- Les chemins de données (`data/sample/...`) sont relatifs à la racine du dépôt.
- En mode `APPROVED_SAMPLE`, aucune connexion à un terminal Bloomberg ni aucun identifiant n'est requis ; les données proviennent du jeu de référence approuvé.
- Le mapping des champs Bloomberg est documenté dans `docs/BLOOMBERG_FIELD_MAPPING.md`.

## Preuves (Checkpoints)

Les preuves individuelles des membres de l'équipe sont stockées dans `evidence/` (notamment `evidence/checkpoint-b/<github-username>/` et `evidence/checkpoint-c/<github-username>/`), ainsi que les comptes-rendus des TDs dans `rendu/`.
