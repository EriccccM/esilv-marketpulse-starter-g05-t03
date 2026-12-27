# Répartition du travail — TD07 / TD08

Objectif : finaliser le socle Analytics (TD07), puis intégrer la récupération des données Yahoo Finance (TD08).

## Hokmeng — Finalisation TD07 / Analytics
- Vérifier et corriger les imports dans `src/main.py`.
- Vérifier la conversion et la normalisation des champs numériques CSV.
- Intégrer et tester `align_series()`, `calculate_period_return()`, `calculate_base_100()` et `calculate_relative_performance()`.
- Afficher les rendements de l'instrument et du benchmark, la performance relative et les séries base 100.
- Lancer `python src/main.py` et documenter le résultat.
- Relecteur proposé : Paul.

## Maxence — Provider Yahoo Finance (TD08)
- Créer `src/providers/__init__.py` et `src/providers/yahoo_provider.py`.
- Récupérer AAPL et le S&P 500 via le symbole Yahoo `^GSPC`.
- Normaliser les données vers le schéma `date,ticker,open,high,low,close,volume`.
- Conserver le ticker interne `SP500` pour le benchmark.
- Gérer explicitement les erreurs réseau et l'absence de données.
- Dépendance : s'appuyer sur le socle Analytics TD07 une fois stabilisé.
- Relecteur proposé : Eric.

## Eric — Intégration Yahoo Finance (TD08)
- Adapter `src/main.py` pour appeler le provider Yahoo Finance pour l'instrument et le benchmark.
- Réutiliser les fonctions Analytics du TD07.
- Afficher les résultats et distinguer clairement les données locales des données distantes.
- Dépendance : attendre l'interface du provider développée par Maxence.
- Relecteur proposé : Hokmeng.

## Paul — Dépendances, documentation et tests
- Ajouter `yfinance` à `requirements.txt` si elle n'y figure pas déjà.
- Documenter l'installation, la configuration et le lancement.
- Préciser que `yfinance` est une bibliothèque communautaire et non une API officielle Yahoo Finance.
- Préparer une checklist de validation : AAPL, benchmark S&P 500, période 1 mois, fréquence quotidienne.
- Relecteur proposé : Maxence.

## Règles de collaboration
- Chacun travaille sur une branche dédiée.
- Faire des commits courts et explicites.
- Ouvrir une Pull Request vers `main` et demander une relecture.
- Ne pas fusionner une tâche dont les tests échouent.
- Les dépendances entre tâches doivent être respectées : stabiliser TD07 avant l'intégration complète de TD08.

Cette répartition est une proposition de travail ; chaque membre doit confirmer sa tâche et son avancement dans le groupe.
