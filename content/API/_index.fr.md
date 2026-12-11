---
title: "Utiliser l'API"
icon: "ti-credit-card"
description: "Documentation de l'API"
type : "docs"
weight: 6
---

Les pages suivantes montrent comment un analyste peut utiliser l'API de pyCGM2 à partir de **scénarios concrets**. Chacun est un court script : copiez-le dans votre IDE Python préféré, changez le chemin des données et les noms de fichiers, puis lancez-le.

{{< notice "info" >}}
Lancez les scripts dans votre environnement pyCGM2 (`conda activate pycgm310`, voir [Installation]({{< relref "/Installation" >}})).
{{< /notice >}}

## Un traitement type

{{< cards cols="2" >}}
{{< card num="1" icon="ti-layers" title="Appliquer un CGM" link="/API/Gait Applications/Gaitmodelling" badge="Essais statique et de marche" >}}Calibrer le CGM2.1 sur un essai statique, puis l'appliquer à un essai de marche pour obtenir cinématique et cinétique.{{< /card >}}
{{< card num="2" icon="ti-flag-alt" title="Détecter les événements de marche" link="/API/Gait Applications/gaitEvent" badge="Essai de marche" >}}Détecter les contacts et décollements du pied avec Zeni, O'Connor ou IntellEvent.{{< /card >}}
{{< card num="3" icon="ti-bar-chart" title="Traiter vos données de marche" link="/API/Gait Applications/gaitProcessing" badge="Essais modélisés avec événements" >}}Construire une instance `analysis`, tracer les cycles et exporter un tableur.{{< /card >}}
{{< card num="4" icon="ti-pulse" title="Travailler avec l'EMG" link="/API/Gait Applications/GaitEmg" badge="Essais avec EMG" >}}Configurer les voies EMG, puis tracer l'EMG brut et normalisé.{{< /card >}}
{{< /cards >}}

{{< notice "tip" >}}
Pour approfondir l'API, consultez la [documentation de l'API pyCGM2](https://pycgm2.github.io/pyCGM2/), générée à partir du code.
{{< /notice >}}

{{< notice "note" >}}
En cas de problème, ouvrez une issue sur [GitHub](https://github.com/pyCGM2/pyCGM2/issues).
{{< /notice >}}
