---
title: "Théorie du comblement de trous par filtre de Kalman"
date: 2018-10-01
icon: "ti-credit-card" # themify icon pack : https://themify.me/themify-icons
description: "Estimer la position des marqueurs manquants par lissage de Kalman en faible dimension"
Authors: Mickael Burke
# type dont remove or customize
weight: 1
---

<p class="text-muted small"><i class="ti-user"></i> Mickael Burke &nbsp;·&nbsp; <i class="ti-calendar"></i> octobre 2018</p>

{{< notice "info" >}}
**En bref :** MoGapFill apprend comment les marqueurs bougent ensemble à partir des frames où tous les marqueurs sont visibles, puis s'en sert pour combler les trous longs. Utilisez une interpolation simple pour les trous courts (< 1 s), et vérifiez toujours les trajectoires comblées.
{{< /notice >}}

De nombreux algorithmes de comblement de trous en capture du mouvement ont été développés, et il peut être difficile de choisir le plus adapté à son étude. Ce billet présente brièvement [MoGapFill](https://www.sciencedirect.com/science/article/pii/S0021929016304766?via%3Dihub) (Burke and Lasenby 2016) et donne aux utilisateurs de cet outil quelques repères sur les situations où il est le plus pertinent.

Les marqueurs manquants sont fréquents dans les études utilisant la capture du mouvement. Un marqueur peut tomber, ce qui peut compromettre toute une expérimentation, ou simplement disparaître brièvement quand les mouvements du participant le masquent aux caméras. Plusieurs options permettent alors de réparer la séquence. Elles se rangent en trois grandes catégories :

{{< cards >}}
{{< card icon="ti-layers" title="Méthodes fondées sur un modèle" >}}Utilisent la connaissance du placement des marqueurs et de la dynamique attendue des membres pour prédire où les marqueurs manquants ont pu se déplacer (par ex. Aristidou and Lasenby, 2013).{{< /card >}}
{{< card icon="ti-pencil-alt" title="Interpolation simple" >}}Comble les trous en ajustant un polynôme ou une fonction lisse (par ex. splines cubiques).{{< /card >}}
{{< card icon="ti-light-bulb" title="Approches par apprentissage" >}}Utilisent les bonnes données pour apprendre comment les marqueurs se déplacent, puis prédisent la trajectoire des marqueurs manquants.{{< /card >}}
{{< /cards >}}

Les approches par apprentissage cherchent à construire un algorithme de comblement adapté en apprenant le mouvement des marqueurs à partir de grandes quantités d'exemples. Avec l'essor de l'apprentissage automatique, de plus en plus d'approches de ce type seront probablement proposées. Leurs utilisateurs doivent toujours se renseigner sur l'éventail des données et des comportements utilisés pour entraîner ces modèles, car ils ont peu de chances d'être efficaces sur des mouvements très différents de ceux de l'entraînement.

### Fonctionnement de MoGapFill

MoGapFill est une approche par apprentissage. Elle utilise les bonnes frames d'une séquence (celles où tous les marqueurs sont visibles) pour identifier comment les marqueurs ont tendance à bouger ensemble. Cette connaissance est capturée en cherchant un espace de faible dimension qui décrit plus efficacement le mouvement des groupes de marqueurs. Les marqueurs sont ensuite suivis dans cet espace, et la connaissance du mouvement des marqueurs liés sert à estimer la trajectoire suivie par les marqueurs manquants.

{{< youtube YZBeNKQumxI >}}

Prenons par exemple quatre marqueurs placés sur une jambe. Ils ont de fortes chances de bouger ensemble pendant une marche normale, puisqu'ils sont liés par un membre relativement rigide. Apprendre comment ils bougent ensemble permet de prédire où un quatrième marqueur manquant s'est déplacé, à partir des trois autres marqueurs du membre.

### Quand l'utiliser ?

Il n'existe en général pas de méthode de comblement parfaite pour toutes les expérimentations ou tous les processus d'acquisition, mais les repères suivants peuvent aider.

L'interpolation simple convient le mieux aux très petits trous (< 1 s). Les méthodes plus complexes comme MoGapFill conviennent mieux aux trous plus longs.

{{< fig src="markersFilling.png" alt="Comblement des trous des marqueurs" caption="Comblement des trous des trajectoires de marqueurs." >}}

Si vous connaissez déjà bien le mouvement ou le participant enregistré (c'est-à-dire que vous utilisez un modèle squelettique standard, avec un placement soigné des marqueurs, et que la personne réalise un mouvement bien étudié), un fitting de modèle cinématique sur les marqueurs ou une approche de suivi fondée sur un modèle est préférable.

MoGapFill est particulièrement utile quand les marqueurs ne sont pas placés avec soin, ou quand aucun modèle standard n'existe. Par exemple, dans une étude de la locomotion animale, où peu de modèles squelettiques sont disponibles, on peut placer des marqueurs de façon assez libre sur les membres et utiliser MoGapFill pour apprendre le mouvement de l'animal et combler les trous. En général, MoGapFill fonctionne le mieux quand le mouvement étudié est répétitif, ou quand il y a assez de bonnes données (où l'on voit les marqueurs bouger ensemble) pour apprendre leur mouvement.

Il est aussi important que les mouvements pour lesquels on dispose de bonnes données ressemblent à ceux qu'il faut combler. Par exemple, MoGapFill a peu de chances d'être efficace si les seules bonnes données montrent une personne qui s'approche d'une chaise, alors que les trous concernent une tâche où les participants s'assoient et se lèvent.

Malheureusement, aucune méthode d'interpolation ou de comblement ne garantit que le mouvement interpolé est exact à 100 %. Les erreurs dépendent en général fortement de la nature de la séquence. Quelle que soit la technique utilisée, il reste indispensable que l'utilisateur inspecte visuellement les trajectoires corrigées pour juger si la technique convient à son cas.

### Références

- Aristidou, A., Lasenby, J., 2013. Real-time marker prediction and CoR estimation in optical motion capture. The Visual Computer 29 (1), 7–26.
- Burke, M., Lasenby, J., 2016. Estimating missing marker positions using low dimensional Kalman smoothing. Journal of Biomechanics 49 (9), 1854–1858. DOI : [10.1016/j.jbiomech.2016.04.016](https://doi.org/10.1016/j.jbiomech.2016.04.016)
