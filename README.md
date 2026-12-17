# Analyse exploratoire des centrales électriques du monde

Équipe : OUEDRAOGO Saïd Osias (travail seul) · Statistiques exploratoires · décembre 2026

Jeu de données : centrales ([fiche](catalogue/centrales/FICHE.md))

## Question

Je voulais savoir comment les centrales électriques du monde se distinguent entre elles. Mes questions de départ étaient les suivantes. La puissance des centrales est-elle différente selon le combustible utilisé ? Le combustible change-t-il selon la région du monde ? Les centrales récentes sont-elles plus puissantes que les anciennes ?

## Jeu de données

Les données viennent de la Global Power Plant Database, publiée en 2021 par le World Resources Institute avec Google, l'institut KTH, Enipedia et le Global Energy Observatory, sous licence CC BY 4.0. Une ligne représente une centrale électrique. Le fichier compte 34 936 centrales, et j'en ai gardé 34 932 après la préparation (4 centrales sans région ont été retirées).

## Reproduire l'analyse

```
git clone https://github.com/Osiasodg/-stats-exploratoires-ouedraogo.git
cd -stats-exploratoires-ouedraogo
pip install -r requirements.txt
jupyter lab notebooks/analyse.ipynb
```

Puis, dans Jupyter : Noyau, Redémarrer et tout exécuter.

## Résultats clés

1. La puissance dépend fortement du combustible. La puissance médiane est de 1 888 MW pour le nucléaire, de 600 MW pour le charbon et de 5,8 MW pour le solaire. Le test de Kruskal-Wallis donne H = 11 278 et une p-valeur inférieure à 0,001, avec une taille d'effet forte (epsilon² = 0,32).
2. Le combustible change selon la région. Le charbon représente 17,9 % des centrales d'Asie, contre 2,5 à 5,2 % dans les autres régions. Le test du khi-deux donne χ² = 5 526 et une p-valeur inférieure à 0,001, avec un lien d'intensité moyenne (V de Cramér = 0,20).
3. Les centrales récentes ne sont pas plus puissantes : le lien est même légèrement négatif (Spearman = -0,26). La part du solaire passe de 0,1 % à 38,0 % parmi les centrales mises en service après 2005, et ces centrales sont petites, ce qui explique en grande partie ce résultat.

![Puissance des centrales selon le combustible](figures/puissance_par_combustible.png)

Lecture de la figure : chaque boîte montre la puissance des centrales d'un combustible, en échelle logarithmique. Le nucléaire est nettement au-dessus des autres, alors que les déchets, le stockage et le solaire sont tout en bas.

## Limites

La base date de 2021, donc les centrales récentes manquent, et la fiche ne dit pas comment les centrales ont été choisies. L'année de mise en service n'est connue que pour la moitié des centrales. L'Afrique et l'Océanie n'ont qu'environ 600 centrales chacune, mes résultats sur ces régions sont donc fragiles. Mes tests montrent des différences, pas des causes. Je compte des centrales et pas de l'électricité produite, et les centrales d'un même pays ne sont pas vraiment indépendantes.

## Répartition du travail

J'ai fait ce projet seule : toutes les parties du notebook, le README et la relecture.

## Usage de l'IA

J'ai utilisé l'assistant Claude pour comprendre les notions du cours, m'aider à écrire le code des graphiques et des tests, et obtenir un premier brouillon de mes textes. J'ai ensuite relu, vérifié les chiffres avec mes résultats et reformulé ce que je voulais dire.

## Sources

- Données : Global Energy Observatory, Google, KTH Royal Institute of Technology in Stockholm, Enipedia, World Resources Institute. Global Power Plant Database, 2021. https://github.com/wri/global-power-plant-database. Licence CC BY 4.0.
- Code : structure du notebook et exemples du modèle du cours.
