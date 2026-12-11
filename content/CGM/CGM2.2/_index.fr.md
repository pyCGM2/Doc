---
title: "CGM 2.2"
#date: 2018-12-29T11:02:05+06:00
weight: 4
draft: false
---

{{< notice "info" >}}
**En bref** – S'appuie sur le [CGM2.1]({{< relref "/CGM/CGM2.1" >}}). Les segments sont suivis par cinématique inverse : un modèle de segments rigides articulés est ajusté aux marqueurs mesurés.
{{< /notice >}}

### Proposition

Le **CGM 2.2** calibre un modèle de segments rigides sur les données d'un essai statique, puis utilise la cinématique inverse pour suivre avec ce modèle les trajectoires des marqueurs acquises pendant l'essai de marche. La fonction de coût est la distance quadratique moyenne pondérée entre marqueurs modélisés et mesurés. La pondération de chaque marqueur est choisie pour correspondre au mieux aux sorties du CGM 2.1.

Cette approche risque d'être sensible aux artefacts des tissus mous sur certains marqueurs clés (en particulier le marqueur latéral du genou), ce qui peut dégrader la correspondance avec les sorties du CGM2.1. On prévoit que les modifications du marker set, objet du CGM 2.3, corrigent cela.

### Contexte

Comme indiqué plus haut, les descriptions originales du CGM le présentaient comme « une technique de recueil et de réduction des données » ([Davis, 1981](https://doi.org/10.1016/0167-9457%2891%2990046-Z)) et comme *un algorithme de calcul du mouvement des articulations du membre inférieur* ([Kadaba, 1990](https://doi.org/10.1002/jor.1100080310)). On peut sérieusement soutenir que, tel qu'il a été décrit à l'origine, le CGM n'est pas réellement un modèle biomécanique.

{{< youtube tVvN0p81I >}}

*Modèle biomécanique de corps rigides articulés suivant les positions mesurées des marqueurs (en jaune)*

La plupart des modélisations biomécaniques actuelles utilisent la cinématique inverse pour ajuster un modèle sur un ensemble de trajectoires de marqueurs, en minimisant l'écart quadratique moyen pondéré entre trajectoires modélisées et mesurées. Les principes de base sont anciens (par ex. [Sommer et al. 1980](https://doi.org/10.1115/1.3138228) ; [Lu and O'Connor, 1999](https://doi.org/10.1016/S0021-9290%2898%2900158-4)), mais ce n'est que depuis une dizaine d'années que la puissance de calcul permet de l'utiliser en routine clinique.

Dans la communauté biomécanique, la technique a aussi été appelée fitting cinématique ou optimisation globale ([Lu and O'Connor, 1999](https://doi.org/10.1016/S0021-9290%2898%2900158-4)), mais le terme *[cinématique inverse](https://en.wikipedia.org/wiki/Inverse_kinematics)* est sans doute préférable car beaucoup plus répandu (notamment en robotique).

Une modélisation biomécanique rigoureuse, fondée sur la cinématique inverse, est indispensable pour appliquer des techniques biomécaniques plus avancées comme la modélisation des longueurs musculaires ([Delp et al. 1990](https://doi.org/10.1109/10.102791)), l'estimation des forces musculaires ([Zajac, 1989](https://www.ncbi.nlm.nih.gov/pubmed/2676342)) ou l'analyse des accélérations induites ([Zajac et al. 2002](https://doi.org/10.1016/S0966-6362%2802%2900068-1)). Importer les sorties du CGM dans des logiciels de modélisation musculo-squelettique comme [SIM](https://doi.org/10.1016/0010-4825%2895%2998882-E) ou [OpenSIM](http://opensim.stanford.edu/) demande des procédures assez complexes, en grande partie parce que ce n'est pas un modèle biomécanique rigoureux.

Un autre avantage potentiel de la cinématique inverse est qu'elle offre un cadre pour modéliser les artefacts des tissus mous. Dans la plupart des applications précédentes, les marqueurs modélisés sont supposés fixes dans leur segment, mais l'approche fonctionnerait tout aussi bien si l'on supposait qu'ils bougent par rapport aux segments selon une loi prédéfinie. La cinématique inverse permet aussi de prendre en compte les artefacts des tissus mous à l'aide de procédures statistiques avancées lors de l'ajustement.

### Jeu de marqueurs

{{< fig src="CGM21and22_markerset.png" alt="CGM2.2 marker set" caption="Jeu de marqueurs du CGM2.2." >}}

{{< cgm-markers kad="true" >}}

### Paramètres anthropométriques

{{< cgm-anthropometrics >}}
