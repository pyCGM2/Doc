---
title: "Problèmes à traiter"
#date: 2018-12-29T11:02:05+06:00
weight: 2
draft: false
---

{{< notice "info" >}}
**En bref** – CGM2 doit rester reconnaissable comme le CGM (mêmes définitions de segments, trois rotations par articulation) tout en introduisant de meilleurs centres de hanche, des marqueurs moins sensibles aux artefacts des tissus mous, la cinématique inverse, un code ouvert et la séparation des marqueurs de calibration et de suivi.
{{< /notice >}}

### Rétrocompatibilité et pérennité

Même si la rétrocompatibilité n'est que le huitième critère, l'adoption du nouveau CGM par les utilisateurs actuels dépendra largement du fait qu'il apparaisse comme une évolution du modèle précédent plutôt que comme un nouveau modèle. D'un autre côté, certaines différences seront nécessaires pour tirer parti des progrès technologiques et cliniques des trente années écoulées depuis le développement du modèle. Trouver le bon équilibre entre ces deux exigences apparemment contradictoires est un élément clé de ce projet. Les sections ci-dessous donnent un aperçu de la façon dont ce défi, et d'autres, seront relevés.

Le principal argument pour présenter ce travail comme une évolution du CGM (et non comme un nouveau modèle) est que la définition anatomique des repères des segments du membre inférieur et les degrés de liberté du modèle (trois rotations par articulation) seront préservés. Un pied à deux segments sera introduit de sorte que l'arrière-pied soit proche du pied actuel, et un nouveau segment avant-pied, proche de celui de l'[Oxford Foot Model](https://doi.org/10.1016/S0021-9290%2801%2900101-4), sera ajouté.

Malgré la préservation de la structure générale du modèle, quelques écarts avec les anciennes versions seront inévitables, car la nouvelle version calibrera et suivra mieux ces segments. Par exemple, les équations de Harrington ([Harrington et al. 2007](https://doi.org/10.1016/j.jbiomech.2006.02.003)) seront intégrées pour déterminer les centres articulaires des hanches, la littérature montrant clairement qu'elles sont meilleures que le modèle de Davis. Dans de tels cas, l'effet de ces évolutions sur les résultats sera analysé rigoureusement.

Une autre différence viendra de la meilleure compréhension des artefacts des tissus mous (STA) acquise depuis le développement du CGM. On sait aujourd'hui que le marqueur latéral classique du genou est particulièrement sensible aux STA ([Tasi et al. 2009](https://doi.org/10.4015/S1016237209001283), [Akbarshahi et al. 2010](https://doi.org/10.1016/j.jbiomech.2010.01.002)) et que d'autres marqueurs de suivi du fémur et du tibia sont préférables. Des outils seront développés pour que les données acquises avec l'ancien marker set puissent être retraitées de façon aussi compatible que possible avec le nouveau modèle (par ex. une version du CGM fondée sur l'ancien marker set mais avec les nouvelles équations de régression du centre de la hanche sera fournie).

La continuité avec l'ancien modèle sera aussi renforcée en introduisant les modifications progressivement plutôt qu'en une seule fois. À chaque modification, des données seront recueillies pour comparer l'ancien et le nouveau modèle, et tout écart sera rigoureusement documenté.

La pérennité sera assurée par le passage à une approche de fitting cinématique (cinématique inverse). Les évolutions les plus importantes que le modèle devra probablement intégrer concernent une meilleure compréhension de l'effet des artefacts des tissus mous sur les sorties, et le fitting cinématique permettra d'intégrer ces connaissances au modèle. La cinématique inverse est aussi plus compatible avec le calcul des longueurs et de la fonction musculaires que l'approche actuelle par algèbre vectorielle.

### Transparence et standardisation

Malgré une bonne documentation propriétaire du CGM et des descriptions assez complètes dans la littérature, beaucoup de ses implémentations ont la réputation d'être des boîtes noires. Le nouveau modèle sera développé par l'équipe de l'Université de Salford et du Royal Children's Hospital de Melbourne en [Python](https://www.python.org/), et le code sera à la fois disponible sur [GitHub](https://github.com/) et joint en annexe électronique aux articles décrivant le modèle. Vicon étant partenaire, nous nous concentrerons d'abord sur des implémentations conçues pour la gamme actuelle de produits Vicon (Nexus et Polygon en particulier).

Le modèle lui-même est conçu comme un package standard, avec un minimum d'options, utilisé sans modification par ses utilisateurs cibles. D'autres équipes, capables de travailler avec le code public, pourront évidemment l'adapter comme elles le souhaitent.

### Simplicité d'utilisation et assurance qualité

L'assurance qualité sera améliorée en séparant marqueurs de calibration et marqueurs de suivi (les versions actuelles du CGM utilisent de nombreux marqueurs ayant les deux fonctions). Cela facilite beaucoup les études de reproductibilité pour un même analyste, entre analystes et entre services, car elles peuvent se limiter au placement des marqueurs de calibration de l'essai statique, plutôt qu'à tous les marqueurs des essais statique et de marche. La simplicité d'utilisation sera assurée en réduisant au minimum le nombre de marqueurs nécessaires, en particulier des marqueurs de calibration qui doivent être placés avec précision. Un minimum de paramètres anthropométriques sera nécessaire.

Le nouveau modèle intégrera aussi des mesures de la qualité d'ajustement du modèle, pour aider à l'assurance qualité.

Le projet porte sur le développement du modèle, mais les fabricants seront encouragés et aidés à développer des workflows nouveaux et robustes pour faciliter un recueil simple et fiable de données de qualité.
