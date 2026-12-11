---
title: "Détecter les événements de marche"
#date: 2018-12-28T11:02:05+06:00
icon: "ti-credit-card" # themify icon pack : https://themify.me/themify-icons
description:
# type dont remove or customize
type :
weight: 3
---

{{< notice "info" >}}
**En bref :** chargez votre essai de marche comme instance `btk.Acquisition`, lancez l'un des détecteurs du module `eventDetector`, puis enregistrez l'essai.
{{< /notice >}}

Le module `pyCGM2.Lib.eventDetector` propose trois détecteurs. Chacun prend une instance `btk.Acquisition`, y écrit les contacts et les décollements du pied, puis renvoie l'acquisition et l'état de la détection.

| Fonction | Méthode | Marqueurs requis |
|---|---|---|
| `zeni` | cinématique ([Zeni et al. 2008](https://doi.org/10.1016/j.gaitpost.2007.07.007)) | LPSI, RPSI, LHEE, LTOE, RHEE, RTOE |
| `oconnor` | cinématique ([O'Connor et al. 2007](https://doi.org/10.1016/j.gaitpost.2006.05.016)) | LHEE, LTOE, RHEE, RTOE |
| `intellEvent` | apprentissage profond ([Dumphart et al. 2023](https://doi.org/10.1371/journal.pone.0288555)) | LHEE, LTOE, RHEE, RTOE |

Choisissez l'onglet du détecteur à utiliser :

{{< tabs >}}
{{% tab "Zeni" %}}

```python
from pyCGM2.Lib import eventDetector
from pyCGM2.Tools import btkTools

DATA_PATH = "C:\\myPATH\\"
trialName = "03367_05136_20200604-GBNNN-VDEF-01.c3d"

acqGait = btkTools.smartReader(DATA_PATH + trialName)
acqGait, state = eventDetector.zeni(acqGait)
btkTools.smartWriter(acqGait, DATA_PATH + trialName[:-4] + "-event.c3d")
```

`footStrikeOffset` et `footOffOffset` décalent tous les événements détectés d'un nombre d'images, par ex. `eventDetector.zeni(acqGait, footStrikeOffset=5)`.

{{% /tab %}}
{{% tab "O'Connor" %}}

```python
from pyCGM2.Lib import eventDetector
from pyCGM2.Tools import btkTools

DATA_PATH = "C:\\myPATH\\"
trialName = "03367_05136_20200604-GBNNN-VDEF-01.c3d"

acqGait = btkTools.smartReader(DATA_PATH + trialName)
acqGait, state = eventDetector.oconnor(acqGait)
btkTools.smartWriter(acqGait, DATA_PATH + trialName[:-4] + "-event.c3d")
```

{{% /tab %}}
{{% tab "IntellEvent" %}}

```python
from pyCGM2.Lib import eventDetector
from pyCGM2.Tools import btkTools

DATA_PATH = "C:\\myPATH\\"
trialName = "03367_05136_20200604-GBNNN-VDEF-01.c3d"

acqGait = btkTools.smartReader(DATA_PATH + trialName)
acqGait, state = eventDetector.intellEvent(acqGait)
btkTools.smartWriter(acqGait, DATA_PATH + trialName[:-4] + "-event.c3d")
```

IntellEvent utilise les modèles pré-entraînés fournis avec pyCGM2.

{{% /tab %}}
{{< /tabs >}}

{{< notice "tip" >}}
Vérifiez les événements détectés avant de traiter l'essai : ouvrez le nouveau fichier c3d (`-event.c3d`) dans votre logiciel de capture du mouvement.
{{< /notice >}}

{{< notice "note" >}}
Les contributions de nouveaux détecteurs sont les bienvenues.
{{< /notice >}}

### Étape suivante

[Traiter vos données de marche]({{< relref "/API/Gait Applications/gaitProcessing" >}}) →
