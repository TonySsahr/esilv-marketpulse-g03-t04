# ESILV MarketPulse — Groupe 03 (Équipe 04)

[![Course: MESIFI472326](https://img.shields.io/badge/course-MESIFI472326-1f6feb.svg)](docs/06_TD_SEQUENCE_AND_LEARNING_PATH.md)
[![ESILV A4](https://img.shields.io/badge/ESILV-A4-111827.svg)](docs/00_MARKETPULSE_FUNCTIONAL_CONTRACT.md)
[![Python](https://img.shields.io/badge/Python-3.x-3776AB.svg)](https://www.python.org/)

**MarketPulse** est une application Python de comparaison financière développée dans le cadre du module **ESILV A4 - Python, Git, Linux**. Elle récupère les séries historiques d'un instrument et d'un indice de référence, les normalise vers un format canonique unique, calcule les rendements et la performance relative, puis expose le même résultat via un résumé terminal et un tableau de bord web **Dash**.

## Périmètre financier et provider actif

- **Instrument :** `AAPL` (Apple Inc. / `AAPL US Equity`)
- **Benchmark :** `SP500` (S&P 500 Index / `SPX Index`)
- **Lookback :** `1mo` (1 mois)
- **Interval :** `1d` (Journalier)
- **Provider / Mode actif :** `Yahoo Finance via yfinance` *(adapter si votre `main.py` utilise `Bloomberg stage - APPROVED_SAMPLE`)*

## Architecture de l'application

```text
providers/ (yahoo_provider.py / bloomberg_provider.py)
   │
   ▼
canonical rows (date, ticker, open, high, low, close, volume)
   │
   ▼
analytics.py (alignement, rendement, base 100, performance relative)
   │
   ▼
build_market_snapshot(...)
   │
   ├──► src/main.py (Affichage terminal)
   └──► src/dashboard.py (Tableau de bord Dash)