---
title: "Travailler avec Vicon Nexus et BTK"
date: 2026-12-10
icon: "ti-credit-card" # themify icon pack : https://themify.me/themify-icons
description: "Récupérer un essai Nexus dans une acquisition BTK, ajouter un nouveau point et le renvoyer dans Nexus"
Authors: Fabien Leboeuf
# type dont remove or customize
weight: 2
---

<p class="text-muted small"><i class="ti-user"></i> Fabien Leboeuf &nbsp;·&nbsp; <i class="ti-calendar"></i> décembre 2026</p>

{{< notice "info" >}}
**En bref :** récupérez l'essai Nexus dans une acquisition BTK, traitez-la avec BTK et pyCGM2, puis renvoyez les résultats dans Nexus. L'exemple ajoute un marqueur `MIDASIS`.
{{< /notice >}}

Toute opération pyCGM2 lancée depuis Vicon Nexus suit les trois mêmes étapes :

{{< cards >}}
{{< card num="1" title="Pull" link="#pull--construire-lacquisition-btk" more="Détails" >}}Lire l'essai chargé dans Nexus via l'API Python de Nexus et construire en mémoire une acquisition [BTK](http://biomechanical-toolkit.github.io).{{< /card >}}
{{< card num="2" title="Traitement" link="#traitement--ajouter-un-nouveau-point" more="Détails" >}}Travailler sur l'acquisition BTK avec BTK et pyCGM2. Nexus n'intervient pas.{{< /card >}}
{{< card num="3" title="Push" link="#push--envoyer-le-point-dans-nexus" more="Détails" >}}Renvoyer les résultats dans Nexus via son API, pour qu'ils apparaissent dans l'espace de travail de Nexus.{{< /card >}}
{{< /cards >}}

Aucun fichier c3d n'est écrit ni lu entre les deux : Nexus et BTK échangent les données en mémoire. Ce billet montre comment reprendre ce schéma dans vos propres scripts, avec un exemple simple : créer un nouveau point et l'afficher dans Nexus.

<div style="text-align:center;margin:1.5rem 0;">

{{< mermaid >}}
graph LR
  A[Essai dans Vicon Nexus] -- Pull --> B[btk.btkAcquisition]
  B -- Traitement --> B
  B -- Push --> A
{{< /mermaid >}}

</div>

### Pull : construire l'acquisition BTK

Le filtre `NexusConstructAcquisitionFilter` (module `pyCGM2.Nexus.nexusFilters`) construit une `btk.btkAcquisition` à partir de l'essai chargé dans Nexus. Sa méthode `build()` ajoute, dans cet ordre :

- les **événements** (contacts et décollements du pied, événements généraux, `Start`/`End`),
- les **trajectoires des marqueurs** du sujet,
- les **plateformes de force** (forces et moments locaux, avec les métadonnées `FORCE_PLATFORM`),
- les **voies analogiques** (par exemple l'EMG),
- les **sorties de modèle** déjà calculées par Nexus (angles, forces, moments, puissances et marqueurs modélisés).

```python
from pyCGM2.Nexus import nexusFilters

nacf = nexusFilters.NexusConstructAcquisitionFilter(NEXUS, DATA_PATH, filename, subject)
acq = nacf.build()
```

Quelques points à connaître :

- Seule la **région d'intérêt** (ROI) de l'essai est importée. La première frame de l'acquisition (`acq.GetFirstFrame()`) est la première frame de la ROI, pas forcément la frame 1.
- L'argument `analogChannels` choisit les voies analogiques : `None` (par défaut) les importe toutes, `[]` n'en importe aucune, et une liste comme `["EMG1", "EMG2"]` n'importe que celles-ci. Les plateformes de force ne sont pas concernées. Si vous n'avez besoin que des trajectoires, `analogChannels=[]` accélère le pull.
- Une frame où un marqueur manque dans Nexus est stockée avec un **résidu de -1** et des coordonnées à 0. Cela compte dès que vous calculez un nouveau point (voir plus bas).
- `nacf.exportC3d()` écrit l'acquisition dans un fichier c3d, ce qui est pratique pour mettre au point un script en dehors de Nexus.

### Traitement : ajouter un nouveau point

Une fois l'acquisition construite, vous travaillez avec BTK comme avec une acquisition lue depuis un fichier c3d. La fonction `btkTools.smartAppendPoint` ajoute un point, ou le remplace si le label existe déjà.

Dans cet exemple, on calcule le milieu des deux épines iliaques antéro-supérieures, `LASI` et `RASI`, et on l'ajoute comme nouveau marqueur nommé `MIDASIS` :

```python
from pyCGM2.Tools import btkTools

lasi = acq.GetPoint("LASI")
rasi = acq.GetPoint("RASI")

values = (lasi.GetValues() + rasi.GetValues()) / 2.0

# ne garder que les frames où les deux marqueurs existent
valid = (lasi.GetResiduals()[:, 0] >= 0) & (rasi.GetResiduals()[:, 0] >= 0)
values[~valid, :] = 0.0

btkTools.smartAppendPoint(acq, "MIDASIS", values, PointType="Marker")
```

Les frames mises à (0, 0, 0) sont marquées comme manquantes par `smartAppendPoint` (résidu de -1).

{{< notice "warning" >}}
Ne sautez pas le contrôle des résidus. Un marqueur manquant a pour coordonnées (0, 0, 0) dans l'acquisition : sans ce contrôle, le milieu est calculé avec un vecteur nul pendant le trou et se retrouve à mi-chemin de l'origine du laboratoire.
{{< /notice >}}

`PointType` accepte aussi `"Angle"`, `"Force"`, `"Moment"`, `"Power"` et `"Scalar"`, ce qui permet d'ajouter d'autres types de sorties de la même façon.

### Push : envoyer le point dans Nexus

Le module `pyCGM2.Nexus.nexusTools` renvoie un point de l'acquisition BTK dans Nexus. La fonction à utiliser dépend de ce que le point représente dans Nexus :

| Fonction | À utiliser pour |
|---|---|
| `appendModelledMarkerFromAcq` | un nouveau marqueur calculé par un modèle. Il est créé comme **marqueur modélisé** s'il n'existe pas. |
| `setTrajectoryFromAcq` | mettre à jour la trajectoire d'un marqueur **déjà défini dans le squelette de labellisation du sujet** (VSK), par exemple après un remplissage de trous. Une erreur est levée si le label n'est pas dans le VSK. |
| `appendAngleFromAcq`, `appendForceFromAcq`, `appendMomentFromAcq`, `appendPowerFromAcq` | les angles, forces, moments et puissances, affichés comme sorties de modèle |

`MIDASIS` ne fait pas partie du VSK, on l'envoie donc comme marqueur modélisé :

```python
from pyCGM2.Nexus import nexusTools

nexusTools.appendModelledMarkerFromAcq(NEXUS, subject, "MIDASIS", acq)
```

Ces fonctions placent les valeurs aux bonnes frames de l'essai Nexus à partir de la première frame de l'acquisition : un essai traité sur sa seule ROI est donc géré correctement. Les frames dont les valeurs valent (0, 0, 0) sont envoyées comme manquantes.

### Le script complet

```python
"""Add the midpoint of LASI and RASI to the trial loaded in Vicon Nexus."""
import pyCGM2; LOGGER = pyCGM2.LOGGER
from pyCGM2.Nexus import nexusFilters
from pyCGM2.Nexus import nexusTools
from pyCGM2.Tools import btkTools

from viconnexusapi import ViconNexus


def main():
    NEXUS = ViconNexus.ViconNexus()
    if not NEXUS.Client.IsConnected():
        raise Exception("Vicon Nexus is not running")

    DATA_PATH, filename = nexusTools.getTrialName(NEXUS)
    subject = nexusTools.getActiveSubject(NEXUS)

    # ---- pull ----
    nacf = nexusFilters.NexusConstructAcquisitionFilter(
        NEXUS, DATA_PATH, filename, subject, analogChannels=[])
    acq = nacf.build()

    # ---- process ----
    lasi = acq.GetPoint("LASI")
    rasi = acq.GetPoint("RASI")
    values = (lasi.GetValues() + rasi.GetValues()) / 2.0

    valid = (lasi.GetResiduals()[:, 0] >= 0) & (rasi.GetResiduals()[:, 0] >= 0)
    values[~valid, :] = 0.0

    btkTools.smartAppendPoint(acq, "MIDASIS", values, PointType="Marker")

    # ---- push ----
    nexusTools.appendModelledMarkerFromAcq(NEXUS, subject, "MIDASIS", acq)
    LOGGER.logger.info("MIDASIS sent to Nexus")


if __name__ == "__main__":
    main()
```

### Le lancer depuis Nexus

Enregistrez le script, par exemple sous `midAsis.py`, puis ajoutez une opération *Run Python Operation* à un pipeline Nexus :

- **Python script file** : le chemin de `midAsis.py`,
- **Script arguments** : aucun,
- **Environment activation** : le même fichier batch que les opérations pyCGM2, pour que le script tourne dans votre environnement pyCGM2 (voir [Inside a pyCGM2 operation]({{< relref "/NexusQualisys/Vicon Apps/1pipelines" >}})).

Lancez l'opération sur un essai labellisé : `MIDASIS` apparaît dans les *Modeled Markers* du sujet. Enregistrez l'essai pour le conserver.

{{< notice "tip" >}}
pyCGM2 fournit un modèle de ce type de script, `pyCGM2/Apps/BtkInterface/btkTemplate.py`. Il montre d'autres exemples de traitement : placer un point sur un axe avec `modelDecorator.midPoint`, et reconstruire un marqueur à partir d'un cluster rigide de marqueurs de tracking.
{{< /notice >}}
