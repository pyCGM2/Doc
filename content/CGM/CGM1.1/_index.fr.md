---
title: "CGM 1.1"
#date: 2018-12-29T11:02:05+06:00
weight: 2
draft: false
---

{{< notice "info" >}}
**En bref** – S'appuie sur le [CGM1.0]({{< relref "/CGM/CGM1.0" >}}). Corrige l'incohérence de l'offset du pied, la séquence de Cardan du bassin et la logique de la malléole médiale, et permet de calibrer le fémur avec un marqueur d'épicondyle médial.
{{< /notice >}}

En créant le CGM 1.0, nous avons identifié quatre aspects du PiG qui pouvaient être corrigés immédiatement. **Le CGM 1.1 est donc une version du CGM dans laquelle ces problèmes ont été corrigés** :

* Il y a une incohérence entre la façon dont l'offset de rotation du pied est appliqué pendant la calibration statique, puis appliqué ensuite lors du fitting sur les données dynamiques ; elle a été corrigée.
* La séquence de Cardan correcte est appliquée pour les angles du bassin.
* Dans certaines combinaisons de conditions, le marqueur de la malléole médiale n'était pas utilisé correctement pendant la calibration statique ; la logique qui décide de son utilisation a été corrigée.
* Le marqueur de la malléole médiale (s'il est posé) sert couramment depuis plus de dix ans à la calibration statique du tibia, et on ne voit pas pourquoi une option similaire n'existait pas pour utiliser un marqueur de l'épicondyle médial lors de la calibration du fémur. C'est désormais possible : si le marqueur de l'épicondyle médial (LKNM, RKNM) est trouvé, il sert à définir le plan frontal du genou, comme le KAD s'il est présent.

Pour le reste, le modèle est un clone exact de la version actuelle du PiG.

### Jeu de marqueurs

{{< fig src="CGM11_markerset.png" alt="CGM1.1 marker set" caption="Jeu de marqueurs du CGM1.1." >}}

{{< cgm-markers kad="true" >}}

### Paramètres anthropométriques

{{< cgm-anthropometrics >}}
