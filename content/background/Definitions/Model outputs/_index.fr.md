---
title: "Sorties du modèle"
date: 2018-12-29T11:02:05+06:00
description: ""
weight: 4
---

{{< notice "info" >}}
**En bref** – Le CGM fournit les angles articulaires 3D (segment distal par rapport au segment proximal), les angles du bassin et la progression du pied dans le repère global, et – avec des plateformes de force – les moments et puissances articulaires. Les figures ci-dessous montrent ce que représente chaque angle de Cardan.
{{< /notice >}}

### Sorties cinématiques

Les principales sorties cinématiques sont les angles articulaires tridimensionnels, qui représentent l'orientation du segment distal par rapport au segment proximal. Le CGM fournit aussi les angles segmentaires tridimensionnels (par rapport au repère global) du bassin, et la composante transversale du pied (angle de progression du pied). Tous les angles tridimensionnels sont exprimés en angles de Cardan, qu'on visualise en général plus facilement comme des angles globographiques (Baker, [2011](https://doi.org/10.1016/j.jbiomech.2011.04.031)).

Dans la description originale, les angles du bassin utilisaient la même séquence de Cardan que les angles articulaires. Baker ([2001](https://doi.org/10.1016/S0966-6362%2800%2900083-7)) a cependant montré que cela donne des angles du bassin différents de leur interprétation clinique habituelle, et qu'inverser la séquence de Cardan corrige ce problème (confirmé par Foti et al., 2001). C'est l'approche décrite ci-dessous, mais la plupart des implémentations du CGM utilisent encore l'approche originale.

#### Bassin

{{< fig src="PelvisJoint.png" width="200" >}}

(par rapport au repère global, représenté sur la figure par le disque horizontal centré sur le milieu des centres articulaires des hanches)

| Couleur | Définition |
|:-:|---|
| <span style="white-space:nowrap"><span style="color:#e03131;font-size:1.3em">&#9679;</span> angle rouge</span> | La rotation interne/externe est l'angle dont l'axe médio-latéral du bassin tourne dans le plan horizontal |
| <span style="white-space:nowrap"><span style="color:#2f9e44;font-size:1.3em">&#9679;</span> angle vert</span> | L'obliquité est l'angle dont l'axe médio-latéral du bassin s'élève hors du plan horizontal |
| <span style="white-space:nowrap"><span style="color:#1971c2;font-size:1.3em">&#9679;</span> angle bleu</span> | L'antéversion/rétroversion du bassin est la rotation autour de l'axe médio-latéral du bassin |

#### Hanche

{{< fig src="HipJoint.png" width="200" >}}

(par rapport au repère du bassin, représenté sur la figure par le disque dans le plan sagittal du bassin, centré sur le centre articulaire de la hanche)

| Couleur | Définition |
|:-:|---|
| <span style="white-space:nowrap"><span style="color:#e03131;font-size:1.3em">&#9679;</span> angle rouge</span> | La flexion/extension est l'angle dont l'axe longitudinal du fémur tourne dans le plan sagittal |
| <span style="white-space:nowrap"><span style="color:#2f9e44;font-size:1.3em">&#9679;</span> angle vert</span> | L'abduction/adduction est l'angle dont l'axe longitudinal du fémur sort du plan sagittal |
| <span style="white-space:nowrap"><span style="color:#1971c2;font-size:1.3em">&#9679;</span> angle bleu</span> | La rotation interne/externe est la rotation autour de l'axe longitudinal du fémur |

#### Genou

{{< fig src="KneeJoint.png" width="200" >}}

(par rapport au repère du fémur, représenté sur la figure par le disque dans le plan sagittal du fémur, centré sur le centre articulaire du genou)

| Couleur | Définition |
|:-:|---|
| <span style="white-space:nowrap"><span style="color:#e03131;font-size:1.3em">&#9679;</span> angle rouge</span> | La flexion/extension est l'angle dont l'axe longitudinal du tibia tourne dans le plan sagittal |
| <span style="white-space:nowrap"><span style="color:#2f9e44;font-size:1.3em">&#9679;</span> angle vert</span> | L'abduction/adduction est l'angle dont l'axe longitudinal du tibia sort du plan sagittal |
| <span style="white-space:nowrap"><span style="color:#1971c2;font-size:1.3em">&#9679;</span> angle bleu</span> | La rotation interne/externe est la rotation autour de l'axe longitudinal du tibia |

*Le valgus et la rotation externe sont très exagérés pour rendre la figure plus lisible.*

#### Cheville

{{< fig src="AnkleJoint.png" width="200" >}}

(par rapport au repère du tibia, représenté sur la figure par le disque dans le plan sagittal du tibia, centré sur le centre articulaire de la cheville)

| Couleur | Définition |
|:-:|---|
| <span style="white-space:nowrap"><span style="color:#e03131;font-size:1.3em">&#9679;</span> angle rouge</span> | La flexion/extension est l'angle dont l'axe longitudinal du pied tourne dans le plan sagittal |
| <span style="white-space:nowrap"><span style="color:#2f9e44;font-size:1.3em">&#9679;</span> angle vert</span> | La rotation interne/externe est l'angle dont l'axe longitudinal du pied sort du plan sagittal |
| – | La rotation autour de l'axe longitudinal du pied n'était pas définie dans le CGM original. |

L'angle de progression du pied est défini comme la rotation de la cheville, sauf qu'il est calculé par rapport au repère global plutôt qu'au tibia.

### Sorties cinétiques

Si des données de plateformes de force sont disponibles, la dynamique inverse permet de calculer les moments à chaque articulation (les forces articulaires nettes peuvent aussi être calculées, mais n'ont pas d'interprétation clinique claire).

L'une des différences entre les variantes de Newington et d'Helen Hayes est que Newington utilisait les paramètres inertiels segmentaires de [Dempster et al. 1955](https://doi.org/10.1111/j.1749-6632.1955.tb32112.x),
alors qu'Helen Hayes utilisait les données d'[Hinrichs et al. (1985)](https://doi.org/10.1016/0021-9290%2885%2990016-8),
fondées sur les mesures de [Clauser et al. (1969)](http://www.dtic.mil/dtic/tr/fulltext/u2/710622.pdf).

Les moments articulaires sont en général peu sensibles au choix de ces paramètres
([Rao et al. 2006](https://doi.org/10.1016/j.jbiomech.2005.04.014),
[Pearsall et al. 1999](https://doi.org/10.1016/S0966-6362%2899%2900011-9))
et on n'attend donc que de faibles différences dans les sorties. VCM utilise les données de Dempster et al.

Les moments articulaires sont présentés comme des composantes dans des repères orthogonaux. Les articles originaux ne précisaient pas lequel, mais VCM utilisait par défaut celui du segment distal (tout en proposant le segment proximal ou le repère global comme alternatives).

La puissance articulaire est calculée comme le produit scalaire du moment articulaire et du vecteur vitesse angulaire de l'articulation (il s'agit bien du vrai vecteur vitesse angulaire, et non de la dérivée des angles de Cardan). La puissance est une grandeur scalaire : rien en biomécanique ne justifie de présenter des « composantes » de la puissance.
