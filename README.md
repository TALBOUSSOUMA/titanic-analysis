Analyse Exploratoire des Données – Titanic

I-/ OBJECTIF DU PROJET
L’objectif de ce projet est d’analyser le dataset du Titanic afin d’identifier les facteurs ayant influencé les chances de survie des passagers lors du naufrage.
Nous cherchons notamment à comprendre l’impact de :
-Le sexe
-La classe sociale
-L’âge
-Les inégalités sociales

II-/ EXPLORATION DES DONNÉES
A-/ Aperçu général
Le dataset contient 891 passagers et 12 variables décrivant :
-L'identité du passager
-La classe sociale (Pclass)
-Le sexe
-L’âge
-Le nombre de proches à bord (SibSp, Parch)
-Le prix du billet (Fare)
-La cabine
-Le port d’embarquement
-Le statut de survie (Survived)

B-/ Qualité des données
Certaines variables contiennent des valeurs manquantes :
-Age : 177 valeurs manquantes
-Cabin : grand nombre de valeurs manquantes
-Embarked : 2 valeurs manquantes
Le dataset reste néanmoins exploitable pour une analyse exploratoire.

III-/ ANALYSE ET RÉSULTATS
1. Analyse globale de la survie
Sur les 891 passagers :
-549 n’ont pas survécu (approximativement 62 %)
-342 ont survécu (approximativement 38 %)
La majorité des passagers ont donc perdu la vie lors du naufrage.

2. Impact du sexe sur la survie
A-/ Observation en effectifs:
-Il y a davantage d’hommes parmi les non survivants.
-Il y a davantage de femmes parmi les survivants.

B-/ Analyse en taux:
-Taux de survie des femmes : approximativement égal à 74 %
-Taux de survie des hommes : approximativement égal à 19 %
Le sexe est le facteur le plus déterminant dans la survie. Les femmes ont été très largement favorisées.

3. Impact de la classe sociale
A-/ Observation en effectifs
-En première classe, il y a plus de survivants que de non survivants.
-En troisième classe, le nombre de non survivants est très élevé.

B-/ Analyse en taux
-1ère classe : approximativement égal à 62 % de survie
-2ème classe : approximativement égal à 47 % de survie
-3ème classe : approximativement égal à 24 % de survie
Plus la classe sociale est élevée, plus les chances de survie augmentent. Cela révèle une forte inégalité sociale.

4. Impact de l’âge
A-/ Distribution de l’âge:
-L’âge moyen est d’environ 30 ans.
-La majorité des passagers sont des jeunes adultes.
Peu de personnes âgées étaient présentes.
B-/ Taux de survie par tranche d’âge
-0–10 ans : approximativement égal à 59 %
-10–30 ans : baisse autour de 36–38 %
-30–60 ans : variations modérées
-60+ ans : forte baisse (approximativement égal à 20–24 %)
Les enfants ont eu davantage de chances de survie.
Les personnes âgées ont eu les chances les plus faibles.

5. Analyse combinée : Sexe et Classe
Parmi les survivants :
Les femmes sont majoritaires dans toutes les classes.
Même en troisième classe, les femmes survivent davantage que les hommes.
Le sexe semble avoir eu un impact plus fort que la classe sociale.

6. Synthèse des facteurs d’influence
Facteur	                    Impact sur la survie
Sexe	                       Très fort
Classe                         sociale	Fort
Âge	                           Modéré

IV-/ CONCLUSION GÉNÉRALE
L’analyse exploratoire montre que la survie des passagers du Titanic n’était pas aléatoire.
Les résultats mettent en évidence :
1-Une forte priorité donnée aux femmes
2-Un avantage significatif pour les passagers de première classe
3-Un avantage pour les enfants
4-Une forte inégalité sociale
Le facteur le plus déterminant reste le sexe, suivi de la classe sociale, puis de l’âge.
Cette analyse illustre comment les décisions humaines, les normes sociales et les inégalités structurelles ont influencé les chances de 
survie lors de cette catastrophe.


V-/ DIFFICULTÉS RENCONTRÉES
1. Compréhension des statistiques
Au début, j’ai eu des difficultés à interpréter :
-Les moyennes
-Les taux
-Les différences entre effectifs et proportions
SOLUTION:
J’ai appris à distinguer clairement les effectifs (nombre brut) des taux (proportions), ce qui m’a permis de produire une analyse plus rigoureuse.

2. Interprétation des graphiques
Je ne savais pas toujours quoi écrire comme observation.
SOLUTION:
J’ai appris à structurer mon interprétation en répondant à trois questions simples :
-Combien ?
-Est-ce beaucoup ou peu ?
-Pourquoi ?
Cela m’a permis d’avoir une lecture plus logique et progressive des résultats.

3. Compréhension des données manquantes
Certaines colonnes comme Age et Cabin contenaient des valeurs manquantes.
SOLUTION:
J’ai identifié les variables affectées et compris leur impact potentiel sur l’analyse.

A-/ Ce que ce projet m'a appris
Ce projet m’a permis de développer :
-Une meilleure compréhension de l’analyse exploratoire (EDA)
-Une capacité à interpréter des statistiques simples
-Une approche structurée de la visualisation
-Une réflexion critique sur les inégalités sociales dans les données
J’ai également appris que :
Une bonne analyse repose davantage sur la clarté et la logique que sur la complexité.

B-/ Améliorations possibles
Pour aller plus loin, le projet pourrait être amélioré par :
-Une gestion avancée des valeurs manquantes
-Une analyse multivariée plus poussée
-L’utilisation de modèles de Machine Learning pour prédire la survie
-Une analyse statistique plus formelle (tests d’hypothèses)

C-/ Conclusion personnelle
Ce projet constitue une étape importante dans mon apprentissage en data analysis.
Il m’a permis de passer :
-D’une simple visualisation
-À une véritable interprétation structurée des données
Il m’a également appris à transformer des chiffres en information exploitable.

VI-/ TECHNOLOGIES UTILISÉES:
-Python
-Pandas
-Matplotlib
-Seaborn

VII-/ CONCLUSION DU PROJET
Ce projet permet de comprendre comment effectuer :
-Une exploration de données
-Une analyse descriptive
-Une interprétation statistique
-Une visualisation claire des résultats
-Il constitue une première approche solide en analyse de données.