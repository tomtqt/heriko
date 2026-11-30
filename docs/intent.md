# Bot de trading modulaire

## Objectif
Développer un bot de trading léger visant un gain d'environ **150 € par mois**.

## Principes directeurs
- **Léger et simple** : pas de sur-ingénierie, pas de superflu, facile à déployer et à exécuter.
- **Modulaire et extensible** : chaque brique a une responsabilité unique et peut évoluer indépendamment.
- **Multi-stratégies** : la légèreté doit permettre de faire tourner plusieurs stratégies en parallèle.
- **Développement incrémental** : construire et valider le projet étape par étape.
- **Maintenabilité** : veiller à garder une documentation claire et une architecture solide pour garantir une bonne maintenabilité.

## Infrastructure
- **Plateforme** : HyperLiquid (données de marché et passage d'ordres).
- **Hébergement** : un ou plusieurs petits programmes sur un VPS.
- **Technologie** : C# / .NET, en respectant les principes SOLID, avec un code clair et sans commentaires superflus.

## Pipeline de décision
1. **Flux de données** : récupération des prix en temps réel via le stream HyperLiquid.
2. **Indicateurs techniques** : calcul d'indicateurs (MACD, Bandes de Bollinger, etc.).
3. **Sélection** : choix des indicateurs pertinents selon la stratégie.
4. **Analyse statistique** : calculs analytiques sur ces indicateurs.
5. **Prédiction** : un moteur de décision interchangeable (LLM ou JEV) reçoit ce contexte et répond à une seule question : *le prix va-t-il monter à court terme ?*
6. **Gestion du portefeuille** : un gestionnaire dédié décide de passer ou non un ordre selon la stratégie choisie. Le moteur de prédiction n'agit jamais directement sur le portefeuille.

## Gestion des bénéfices
Un réglage permet de choisir la répartition des gains :
- réinvestissement dans le portefeuille de trading ;
- et/ou transfert d'un pourcentage vers un portefeuille externe de stockage.

## Backtesting et reporting
- Outils de backtest simples pour tester et ajuster les stratégies.
- Rapports clairs et faciles à lire, en backtest comme en live.

## Supervision via Telegram
- Notifications sur l'activité du bot (ordres, résultats, alertes).
- Pilotage à distance par commandes (consulter l'état, modifier des paramètres, etc.).