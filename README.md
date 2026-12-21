# IDS multi-classes sur CIC-IDS2017

Projet de TP – Module *Machine Learning pour la sécurité des réseaux* – Sujet 1 : système de détection d'intrusions.

Objectif : construire et évaluer un classifieur qui range chaque flux réseau dans l'une de 7 familles
(Normal, DoS, DDoS, PortScan, Brute Force, Web Attack, Bot), puis analyser de façon critique ses
performances et sa capacité à être déployé.

## Structure du dépôt

```
Projet_AASR/
├── data/                       # non versionné (1,6 Go)
│   ├── MachineLearningCVE/     # les 8 CSV de CIC-IDS2017
│   └── donnees_propres.pkl     # produit par le notebook 1
├── notebooks/
│   ├── 01_exploration.ipynb    # exploration, nettoyage, familles, visualisations
│   └── 02_modeles.ipynb        # déséquilibre, sélection de variables, 3 modèles, évaluation, vérifications
├── rapport/
│   ├── latex/                  # source LaTeX du rapport
│   ├── figures/                # toutes les figures (png) produites par les notebooks
│   └── resultats/              # toutes les tables (csv) produites par les notebooks
├── models/                     # modèle final (.joblib), non versionné
├── requirements.txt
└── README.md
```

## Données

Jeu de données CIC-IDS2017, version *MachineLearningCVE* (flux CICFlowMeter, 78 variables) :
https://www.unb.ca/cic/datasets/ids-2017.html

Télécharger les 8 fichiers `*.pcap_ISCX.csv` et les placer dans `data/MachineLearningCVE/`.

## Installation

```bash
python -m venv .venv
source .venv/bin/activate        # Windows : .venv\Scripts\activate
pip install -r requirements.txt
```

## Exécution

Lancer les notebooks dans l'ordre, depuis le dossier `notebooks/` :

1. `01_exploration.ipynb` : lit les 8 CSV, nettoie, crée `data/donnees_propres.pkl` (environ 5 min).
2. `02_modeles.ipynb` : entraîne et évalue les modèles, écrit les figures, les tables et `models/ids_modele_final.joblib` (environ 15 à 25 min selon la machine).

Ou en ligne de commande :

```bash
cd notebooks
jupyter nbconvert --to notebook --execute --inplace 01_exploration.ipynb
jupyter nbconvert --to notebook --execute --inplace 02_modeles.ipynb
```

## Protocole d'évaluation (résumé)

1. Exploration : classes, déséquilibre, doublons, valeurs infinies, visualisations (notebook 1).
2. Prétraitement : retrait des valeurs infinies, des doublons exacts, des classes trop rares (Heartbleed, Infiltration) ; regroupement en 7 familles ; séparation stratifiée 75 / 25. Déséquilibre : plafonnement à 30 000 flux par famille à l'entraînement + pondération des classes.
3. Sélection de variables : retrait des colonnes constantes et dupliquées, puis ANOVA (`f_classif`) dans le pipeline, 50 % des variables conservées.
4. Comparaison de 3 algorithmes en validation croisée stratifiée à 5 plis : régression logistique, Random Forest, Extra Trees.
5. Évaluation orientée sécurité sur le jeu de test : précision, rappel, F1, PR-AUC, taux de faux positifs, taux de faux négatifs, temps d'inférence.
6. Analyse critique : faux positifs / faux négatifs, fuite de données, vérification des scores proches de 100 % (arbre de profondeur 3), biais du dataset, généralisation à un jour jamais vu.
7. Déploiement : modèle final sauvegardé et rechargé, débit d'inférence mesuré.

## Sources et outils

- Données : Sharafaldin, Habibi Lashkari, Ghorbani, *Toward Generating a New Intrusion Detection Dataset and Intrusion Traffic Characterization*, ICISSP 2018.
- Bibliothèques : pandas, NumPy, scikit-learn, matplotlib, seaborn.
- Le code des notebooks a été écrit avec l'aide d'un assistant de programmation (Claude), puis relu, exécuté et vérifié par le binôme.
