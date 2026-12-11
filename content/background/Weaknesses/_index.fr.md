---
title: "Points faibles"
#date: 2018-12-29T11:02:05+06:00
weight: 4
draft: false
---

{{< notice "info" >}}
**En bref** – Six limites motivent la mise à jour : l'exactitude a rarement été validée, les équations du centre de hanche sont dépassées, le plan frontal du fémur est difficile à définir, le pied est trop simplifié, la longueur des segments n'est pas contrainte, et les tissus mous du bassin comme le haut du corps sont mal pris en compte.
{{< /notice >}}

### Validation de l'exactitude

Presque tous les travaux de validation du CGM ont porté sur sa reproductibilité, très peu sur son exactitude. Les études qui l'ont fait se sont concentrées sur des propriétés très précises, comme la position du centre articulaire de la hanche (
[Sangeux et al. 2011](https://doi.org/10.1016/j.gaitpost.2011.05.019),
[Peters et al. 2012](https://doi.org/10.1016/j.gaitpost.2012.03.011),
[Sangeux et al. 2014](https://doi.org/10.1016/j.gaitpost.2014.01.024))
et l'axe articulaire du genou ([Sauret et al. 2016](https://doi.org/10.1016/j.gaitpost.2016.09.008) ;
[Passmore and Sangeux, 2016](https://doi.org/10.1016/j.gaitpost.2016.02.006)).
Le modèle est censé suivre le mouvement des os, et aucune étude n'a établi avec quelle exactitude il y parvient.

C'est une critique sérieuse, mais c'est une faiblesse commune à tous les modèles biomécaniques actuels pour l'analyse de la marche, qui vient de l'absence d'un gold standard robuste et simple auquel les comparer.

### Position du centre articulaire de la hanche

Tout au long de l'existence du CGM, l'exactitude du centre articulaire de la hanche dans les modèles biomécaniques pour l'analyse clinique de la marche a fait l'objet d'une attention presque obsessionnelle, et de nombreux travaux montrent qu'il existe de meilleures méthodes que celles du CGM (
[Leardini et al. 1999](https://doi.org/10.1016/S0021-9290%2898%2900148-1) ;
[Harrington et al. 2007](https://doi.org/10.1016/j.jbiomech.2006.02.003) ;
[Sangeux et al. 2011](https://doi.org/10.1016/j.gaitpost.2011.05.019) ;
[Peters et al. 2012](https://doi.org/10.1016/j.gaitpost.2012.03.011) ;
[Sangeux et al. 2014](https://doi.org/10.1016/j.gaitpost.2014.01.024)).

Les premières études suggéraient que la calibration fonctionnelle était intrinsèquement supérieure aux équations prédictives, mais des travaux ultérieurs ont montré que le problème venait des équations utilisées, et que de meilleures équations prédictives donnent des résultats au moins aussi valides que les méthodes fonctionnelles chez l'adulte sain (
[Sangeux et al. 2011](https://doi.org/10.1016/j.gaitpost.2011.05.019) ;
[Sangeux et al. 2014](https://doi.org/10.1016/j.gaitpost.2014.01.024))
et meilleurs chez l'enfant en situation de handicap ([Peters et al. 2012](https://doi.org/10.1016/j.gaitpost.2012.03.011)).

### Définition du plan frontal du fémur

L'un des premiers articles du Helen Hayes ([Ramikrishnan et al., 1991](https://doi.org/10.1016/0021-9290%2891%2990175-M)) analysait en détail la sensibilité des sorties du modèle au mauvais placement de la baguette de cuisse. La revue systématique de [McGinley et al. 2009](https://doi.org/10.1016/j.gaitpost.2008.09.003) montre que la rotation de hanche reste presque deux fois plus variable que la moins bonne des autres sorties cinématiques. L'utilisation du KAD et des marqueurs épicondyliens médiaux a apporté une amélioration (restée pour l'essentiel non documentée dans la littérature), mais cela reste considéré comme l'une des principales faiblesses du modèle.

### Modélisation trop simple du pied

Le modèle de pied très simple a été proposé uniquement à cause de l'incapacité des systèmes de mesure des années 1980 à distinguer plus d'un marqueur sur un pied (surtout celui d'un enfant). Cette limite pratique a disparu depuis longtemps, mais aucune évolution du segment pied du CGM n'a été proposée. À la place, divers modèles de pied plus complexes ont été proposés, dont beaucoup dépassent clairement ce que l'on peut mesurer avec des marqueurs cutanés ou des clusters. L'Oxford Foot Model ([Carson et al. 2001](https://doi.org/10.1016/S0021-9290%2801%2900101-4)) est sans doute le plus utilisé en clinique et en recherche, mais ses hypothèses de modélisation sont très différentes de celles du CGM.

### Longueur des segments non contrainte

La différence la plus visible entre le CGM et un modèle biomécanique rigoureux est que la longueur des segments n'est pas fixée. Chez l'adulte, la distance entre les centres articulaires modélisés de la hanche et du genou varie typiquement d'environ 20 mm au cours d'un cycle de marche, à cause des artefacts des tissus mous. Cela a des conséquences cinématiques et cinétiques supposées faibles, mais jamais étudiées systématiquement. Surtout, cela empêche d'utiliser directement le modèle comme base de techniques biomécaniques plus avancées, comme la modélisation des longueurs musculaires ou l'analyse des accélérations induites.

Les techniques modernes de cinématique inverse ([Lu and O'Connor 1999](https://doi.org/10.1016/S0021-9290%2898%2900158-4)) permettent une modélisation cinématique sous contraintes, comme des longueurs de segments fixes. Elles offrent aussi un cadre pour compenser ou modéliser les artefacts des tissus mous ([Leardini et al. 2005](https://doi.org/10.1016/j.gaitpost.2004.05.002)).

### Compensation insuffisante des tissus mous sur les repères du bassin

À mesure que la population, et en particulier les personnes ayant des difficultés à marcher, est plus souvent en surpoids, localiser le bassin sous les tissus mous abdominaux devient un problème de plus en plus important. Plusieurs approches ont été proposées, mais aucune n'est vraiment convaincante ni rigoureusement validée.

### Modèle du haut du corps

Davis et al. ([1991](https://doi.org/10.1016/0167-9457%2891%2990046-Z)) avaient bien proposé de placer deux marqueurs sur les épaules pour donner une indication de l'alignement du tronc, mais cet aspect du CGM n'a jamais été vraiment développé ni validé. Vicon a développé un modèle du haut du corps, mais, bien qu'assez largement utilisé, ses sorties ont été peu validées et aucune donnée normative n'a été publiée.
