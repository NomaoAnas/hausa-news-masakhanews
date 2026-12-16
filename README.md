# Classification thématique d'articles de presse en haoussa

Combien d'articles annotés faut-il pour classer correctement des textes en haoussa, et un modèle de langue adapté aux langues africaines réduit-il ce besoin ?

Le haoussa est parlé par des dizaines de millions de personnes, mais il dispose de peu de données annotées. Cette étude compare une méthode classique et AfroXLMR quand on fait varier la quantité de données d'entraînement.

## Données

Corpus **MasakhaNEWS** (2023), partie haoussa : articles de BBC Hausa répartis en 7 thèmes (business, entertainment, health, politics, religion, sports, technology).

| Entraînement | Validation | Test |
|---|---|---|
| 2 219 articles | 317 | 637 |

![Exploration](figures/exploration.png)

## Méthode

- **TF-IDF + régression logistique** : n-grammes de mots (1-2) et de caractères (3-5).
- **AfroXLMR-base** (`Davlan/afro-xlmr-base`) affiné 5 époques, textes tronqués à 256 tokens.
- Chaque méthode est entraînée sur 10 %, 25 %, 50 % et 100 % des données, avec les mêmes sous-ensembles stratifiés.
- Les réglages sont choisis sur la validation. Le test n'est utilisé qu'une fois, pour l'évaluation finale.

## Résultats

F1 macro sur le test :

| Articles d'entraînement | TF-IDF + régression logistique | AfroXLMR-base |
|---|---|---|
| 221 (10 %) | **0,83** | 0,75 |
| 554 (25 %) | 0,87 | 0,87 |
| 1 109 (50 %) | 0,87 | **0,89** |
| 2 219 (100 %) | 0,88 | **0,89** |

![Courbe d'apprentissage](figures/courbe_apprentissage.png)

**Ce qu'on en retient :**
- Avec très peu de données, la méthode classique fait mieux qu'AfroXLMR.
- AfroXLMR la rattrape à partir d'environ 550 articles, puis la dépasse légèrement.
- Avec toutes les données, l'écart reste faible (0,89 contre 0,88). Sur cette tâche, un modèle simple reste un point de comparaison solide.

| TF-IDF (100 %) | AfroXLMR (100 %) |
|---|---|
| ![Confusion TF-IDF](figures/confusion_tfidf.png) | ![Confusion AfroXLMR](figures/confusion_afroxlmr.png) |

Les deux modèles reconnaissent très bien le sport et la santé. Les confusions portent surtout sur **business**, **technology** et **politics**, des thèmes qui se recoupent dans les articles. AfroXLMR classe 12 % des articles de technologie en business.

## Limites

- Une seule source (BBC Hausa) et une seule exécution par fraction : les petits écarts ne sont pas significatifs.
- Articles tronqués à 256 tokens pour AfroXLMR.

## Reproduire

Ouvrir `hausa_news_masakhanews.ipynb` dans Google Colab avec un GPU T4, puis tout exécuter (environ 30 minutes). Les données sont téléchargées depuis le dépôt officiel de MasakhaNEWS.

## Référence

Adelani, D. I. et al. (2023). *MasakhaNEWS: News Topic Classification for African languages.* IJCNLP-AACL 2023.

## Auteur

Hamissou Nomao Anas · [nomao.vercel.app](https://nomao.vercel.app) · [LinkedIn](https://www.linkedin.com/in/hamissou-anas)
