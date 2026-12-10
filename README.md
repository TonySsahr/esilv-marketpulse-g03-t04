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