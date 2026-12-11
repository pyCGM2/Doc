---
title: "CGM 2.4"
#date: 2018-12-29T11:02:05+06:00
weight: 6
draft: false
---

{{< notice "info" >}}
**En bref** – S'appuie sur le [CGM2.3]({{< relref "/CGM/CGM2.3" >}}). Ajoute un pied à deux segments : un arrière-pied adapté du pied du CGM et un avant-pied inspiré de l'Oxford Foot Model.
{{< /notice >}}

### Proposition

Un modèle de pied à deux segments est introduit : le segment arrière est une adaptation du segment pied du CGM, et l'avant-pied une adaptation de celui de l'Oxford Foot Model.

{{< fig src="CGM24foot.png" caption="Le pied à deux segments du CGM2.4." >}}

* Vu la difficulté de suivre de petits segments dans le pied, seuls deux segments sont définis.
* Par souci de rétrocompatibilité, le segment arrière-pied est une adaptation du segment pied du CGM1, obtenue en recommandant un placement proximal du marqueur de l'avant-pied (au niveau des cunéiformes). Le marqueur du talon donne une indication de la rotation autour de l'axe longitudinal de ce segment.
* Un segment avant-pied, relié à l'arrière-pied par une rotule, est ajouté. Il est défini principalement par des marqueurs sur les têtes des premier et cinquième métatarsiens.
* L'axe longitudinal de ce segment va de l'articulation médio-tarsienne vers le deuxième orteil, à l'aide d'un marqueur de calibration placé sur la 2e articulation métatarso-phalangienne.

### Contexte

À cause des limites de la technologie d'acquisition, le CGM original n'a jamais considéré le pied que comme un segment de droite, renseignant sur l'orientation de son axe longitudinal mais pas sur la rotation autour de cet axe. Pendant le développement du PiG, le marqueur du talon (s'il est laissé en place pendant les essais dynamiques) a commencé à servir au calcul de la rotation autour de l'axe longitudinal, mais cela n'a jamais été correctement validé. Il y a aussi une certaine variabilité dans le placement du marqueur de l'orteil. La plupart des laboratoires le placent assez distalement, vers l'articulation métatarso-phalangienne, pour refléter l'alignement global du pied ; d'autres le placent plus proximalement, au niveau des cunéiformes, pour refléter plutôt l'alignement de l'arrière-pied ([Baker 2013](https://www.mackeith.co.uk/book/measuring-walking/)).

De nombreux modèles de pied ont été développés au fil des années ([Deschamps et al. 2011](https://doi.org/10.1016/j.gaitpost.2010.12.018)), dont l'Oxford Foot Model ([Carson et al. 2001](https://doi.org/10.1016/S0021-9290%2801%2900101-4) ; [Stebbins et al. 2006](https://doi.org/10.1016/j.gaitpost.2005.03.002)) et celui des <em>Istituti Ortopedici Rizzoli</em> (IOR, [Leardini et al. 1999](https://doi.org/10.1016/S0268-0033%2899%2900008-X)) sont probablement les plus utilisés. Aucun d'eux ne s'intègre facilement au CGM ni ne suit sa philosophie de conception.

Un problème propre aux modèles de pied est que, les segments étant petits, les marqueurs sont proches les uns des autres, ce qui rend la définition des segments très sensible aux petites erreurs de placement. C'est particulièrement gênant car la variabilité inter-sujets de l'alignement des segments du pied et l'amplitude de mouvement entre segments sont toutes deux faibles : il faut donc des mesures précises pour détecter une anomalie. En conséquence, les modèles de pied servent le plus souvent en clinique à donner une indication générale de déformations assez importantes.

### Jeu de marqueurs

{{< fig src="CGM24_markerset.png" alt="CGM2.4 marker set" caption="Jeu de marqueurs du CGM2.4." >}}

{{< cgm-markers kad="true" >}}

### Paramètres anthropométriques

{{< cgm-anthropometrics >}}
