---
title: "CGM 2.3"
#date: 2018-12-29T11:02:05+06:00
weight: 5
draft: false
---

{{< notice "info" >}}
**En bref** – S'appuie sur le [CGM2.2]({{< relref "/CGM/CGM2.2" >}}). Les baguettes de cuisse et de jambe sont remplacées par des marqueurs cutanés de suivi ; les marqueurs épicondyliens ne servent plus qu'à la calibration.
{{< /notice >}}

### Proposition

Le CGM 2.3 supprime les marqueurs sur baguette et les remplace par un petit nombre de marqueurs de suivi placés sur la cuisse et la jambe :

- Fémur
  - **Cuisse antérieure proximale**, à environ 1/3 de la distance hanche-genou, sur la face antérieure de la cuisse.
  - **Cuisse antérieure distale**, à environ 2/3 de la distance hanche-genou, sur la face antérieure de la cuisse.
  - **Cuisse latérale**, à peu près à mi-distance entre hanche et genou, sur la face latérale de la cuisse.

  À noter : la peau autour du genou est particulièrement sensible aux artefacts des tissus mous. Les marqueurs de l'**épicondyle médial** et de l'**épicondyle latéral** servent à la calibration, mais ne sont pas utilisés pour le fitting du modèle sur les essais dynamiques, dans ce modèle comme dans les suivants.

- Jambe
  - **Crête tibiale antérieure proximale**, juste sous la tubérosité tibiale (zone où il peut y avoir des artefacts des tissus mous).
  - **Crête tibiale antérieure moyenne**, à peu près à mi-distance entre genou et cheville, sur la crête antérieure.
  - **Épicondyle latéral**, placé comme pour le modèle conventionnel.
  - **Malléole médiale**, placée comme lorsqu'elle sert à indiquer l'axe articulaire de la cheville pendant la calibration statique.

### Contexte

Les marqueurs sur baguette étaient utilisés à l'origine dans le CGM parce que les systèmes de l'époque comptaient parfois seulement trois caméras. Placer les marqueurs sur des baguettes garantissait qu'ils restent visibles même quand la rotation d'un segment aurait masqué un marqueur cutané à l'une des caméras. Avec les systèmes modernes, composés de nombreuses caméras haute résolution, ce n'est plus une limite, et les marqueurs cutanés sont en général détectés aussi facilement que ceux sur baguette. Les baguettes peuvent osciller si elles ne sont pas solidement scotchées, et le faire soigneusement allonge un processus déjà long.

Le CGM original proposait une baguette pour le sacrum, mais on place aujourd'hui presque partout un marqueur cutané directement sur chaque EIPS. Les baguettes de cuisse et de jambe ont cependant deux autres rôles :

* en éloignant le marqueur latéralement, elles rendent les sorties du modèle beaucoup moins sensibles aux erreurs de placement et aux artefacts des tissus mous, à la fois des marqueurs de cuisse/jambe et des marqueurs latéraux du genou et de la cheville. C'est un problème particulier si les marqueurs sont placés assez distalement (voir la figure ci-dessous).

{{< fig src="Cockroft2016.png" alt="Cockroft et al. 2016" >}}

Les baguettes aident à visualiser exactement où un marqueur est placé et, avec des baguettes à embase rotulée, permettent d'ajuster finement la position du centre du marqueur par rapport au plan frontal du fémur. C'est particulièrement important si la position de ces marqueurs sert à déterminer directement l'alignement du plan frontal du fémur et de la jambe (c'est-à-dire si l'on n'utilise ni KAD ni calibration fonctionnelle).

Il serait donc très utile de n'utiliser que des marqueurs cutanés, mais remplacer simplement chaque baguette par un marqueur cutané placé à peu près au même endroit n'a pas de sens. [Peters et al. 2009](https://doi.org/10.1016/j.gaitpost.2008.06.007) ont proposé des marqueurs sur les malléoles médiale et latérale et sur la crête tibiale antérieure, qui semblent présenter très peu d'artefacts des tissus mous et conviennent comme marqueurs tibiaux. [Cockroft et al. 2016](https://doi.org/10.1080/10255842.2016.1157865) suggèrent qu'un marqueur de cuisse plus proximal rend les sorties du modèle moins sensibles aux artefacts des tissus mous, et un raisonnement similaire à celui de l'article suggère qu'un marqueur placé sur la ligne médiane de la face antérieure de la cuisse est aussi un bon emplacement.

### Jeu de marqueurs

La figure ci-dessous montre le marker set du CGM2.3 sur un seul membre, par souci de lisibilité (adapté de [Peters et al. 2009](https://doi.org/10.1016/j.gaitpost.2008.06.007)).

{{< fig src="CGM23_markerset.png" alt="CGM2.3 marker set" caption="Jeu de marqueurs du CGM2.3." >}}

{{< cgm-markers kad="true" >}}

### Paramètres anthropométriques

{{< cgm-anthropometrics >}}
