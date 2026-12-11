---
title: "CGM 2.5"
#date: 2018-12-29T11:02:05+06:00
weight: 7
draft: false
---

{{< notice "info" >}}
**En bref** – S'appuie sur le [CGM2.4]({{< relref "/CGM/CGM2.4" >}}). Le thorax est suivi avec trois marqueurs (Armand et al. 2014) ; la tête et les bras sont suivis avec une faible pondération.
{{< /notice >}}

### Proposition

Le CGM 2.5 utilise trois marqueurs proposés par [Armand et al. 2014](https://doi.org/10.1016/j.gaitpost.2013.06.016) (sternum, T2, T10) pour suivre le thorax, relié au bassin par une rotule à l'articulation lombo-sacrée. Des tests seront menés pour quantifier l'effet de ce choix sur le suivi des membres inférieurs et du tronc.

L'approche d'[Eames et al. 1999](https://doi.org/10.1016/S0167-9457%2899%2900022-6) est utilisée pour suivre la tête et les bras et donner une idée générale de leur orientation. Ces marqueurs ont un poids faible dans la fonction de coût du suivi, pour que le suivi de ces segments influe le moins possible sur celui d'autres segments plus importants.

### Contexte

Beaucoup de services d'analyse de la marche incluent une forme d'analyse du mouvement du haut du corps dans leur analyse standard, mais le choix du modèle est bien moins homogène que pour le membre inférieur. Aucun modèle du haut du corps pour l'analyse clinique de la marche n'a été rigoureusement validé. Poser avec précision des marqueurs supplémentaires sur le tronc, la tête et les bras allonge l'analyse, et l'usage clinique des données ne le justifie souvent pas.

{{< fig src="CGM25Thorax.png" caption="Le modèle du thorax du CGM2.5." >}}

Comme l'a noté [Perry](https://books.google.co.uk/books?id=DICTQAAACAAJ&source=gbs_book_other_versions), la tête, les bras et le tronc (HAT) peuvent être vus comme un <em>segment passager</em>, et comprendre comment il est porté par les membres inférieurs, ou <em>unité locomotrice</em>, est essentiel pour comprendre la mécanique de la marche. Le niveau de détail nécessaire n'est pas évident. La majeure partie de la masse du haut du corps étant dans le tronc, on peut supposer qu'il est essentiel de bien connaître sa position. L'orientation de la tête et des bras est moins importante, et une vue d'ensemble peut suffire.

### Jeu de marqueurs

{{< fig src="CGM25_markerset.png" alt="CGM2.5 marker set" caption="Jeu de marqueurs du CGM2.5." >}}

{{< cgm-markers kad="true" >}}

### Paramètres anthropométriques

{{< cgm-anthropometrics >}}
