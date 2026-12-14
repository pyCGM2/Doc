---
title: "Manipuler les fichiers OpenSim avec pandas"
date: 2026-12-14
icon: "ti-credit-card" # themify icon pack : https://themify.me/themify-icons
description: "Lire, modifier et réécrire les fichiers mot et sto d'OpenSim sous forme de dataframes pandas"
Authors: Fabien Leboeuf
# type dont remove or customize
weight: 3
---

<p class="text-muted small"><i class="ti-user"></i> Fabien Leboeuf &nbsp;·&nbsp; <i class="ti-calendar"></i> décembre 2026</p>

{{< notice "info" >}}
**En bref :** la classe `OpensimDataFrame` de pyCGM2 charge un fichier `.mot` ou `.sto` dans un dataframe pandas, et le réécrit au format OpenSim avec son en-tête d'origine. Vérifiez l'axe des temps et l'en-tête dès que vous changez la taille du tableau.
{{< /notice >}}

OpenSim échange presque toutes ses données temporelles par des fichiers *storage* : cinématique inverse, forces de réaction au sol, dynamique inverse, longueurs musculaires, etc. Les extensions `.mot` et `.sto` partagent la même structure : un en-tête terminé par `endheader`, une ligne de labels, puis un tableau dont la première colonne est `time`.

```text
Coordinates
version=1
nRows=344
nColumns=32
inDegrees=yes
...
endheader
time    pelvis_tilt    pelvis_list    pelvis_rotation    ...
```

C'est donc un dataframe qui ne dit pas son nom. Le module `pyCGM2.Model.Opensim.opensimIO` fait la conversion dans les deux sens :

<div style="text-align:center;margin:1.5rem 0;">

{{< mermaid >}}
graph LR
  A[Fichier .mot / .sto] -- OpensimDataFrame --> B[pandas.DataFrame]
  B -- pandas, numpy, scipy --> B
  B -- save --> C[Fichier .mot / .sto]
{{< /mermaid >}}

</div>

Les exemples utilisent les fichiers que pyCGM2 écrit dans le dossier `musculoskeletal_modelling` de la session quand le calcul musculo-squelettique du CGM2.3 est activé (argument `-msm`). Leurs noms sont raccourcis ici. La classe lit de la même façon les fichiers produits directement par OpenSim.

### Lire un fichier

```python
from pyCGM2.Model.Opensim import opensimIO

DATA_PATH = "C:/data/session/musculoskeletal_modelling/"

mot = opensimIO.OpensimDataFrame(DATA_PATH, "gait1.mot")
df = mot.getDataFrame()

print(df[["time", "hip_flexion_r", "knee_flexion_r", "ankle_flexion_r"]].head(3))
```

```text
   time  hip_flexion_r  knee_flexion_r  ankle_flexion_r
0  0.00    18.42709874    -40.89001488       6.38506071
1  0.01    19.49419945    -37.65149465       7.24109959
2  0.02    20.90487495    -34.19897397       9.19274614
```

Le chemin et le nom du fichier sont simplement concaténés : `DATA_PATH` doit **se terminer par un séparateur**.

| Membre | Rôle |
|---|---|
| `getDataFrame()` | renvoie le dataframe : `time` en première colonne, puis une colonne par label |
| `dataFrameToDict()` | renvoie un dictionnaire `{label: array numpy}`, sans `time` |
| `save(outDir=None, filename=None)` | écrit le dataframe au format OpenSim. Sans argument, **le fichier d'origine est écrasé** |
| `m_header` | l'en-tête d'origine, sous forme de texte |

### Contrôler la qualité d'une cinématique inverse

Une fois dans pandas, une question courante tient en une ligne. Par exemple, quelle est la pire erreur de marqueur de la cinématique inverse, et à quel instant ?

```python
errors = opensimIO.OpensimDataFrame(DATA_PATH, "gait1_ik_marker_errors.sto").getDataFrame()

# m -> mm
print((errors[["marker_error_RMS", "marker_error_max"]].max() * 1000).round(1))

worst = errors["marker_error_max"].idxmax()
print(errors.loc[worst, "time"])
```

Sur cet essai, l'erreur RMS reste inférieure à 1,3 mm, et la pire erreur est de 3,1 mm, à 0,02 s.

### Modifier et réécrire un fichier mot

`getDataFrame()` renvoie le dataframe lui-même, pas une copie : toute modification faite sur place est prise en compte par `save()`. Ici, on filtre toutes les coordonnées avec un Butterworth passe-bas à 6 Hz, sans déphasage :

```python
from scipy.signal import butter, filtfilt

fs = 1 / (df["time"].iloc[1] - df["time"].iloc[0])
b, a = butter(2, 6 / (fs / 2))

coordinates = df.columns.drop("time")
df[coordinates] = filtfilt(b, a, df[coordinates].to_numpy(), axis=0)

mot.save(filename="gait1_filtered.mot")
```

Le fichier `gait1_filtered.mot` se charge ensuite dans OpenSim comme n'importe quel fichier de mouvement.

{{< notice "tip" >}}
pyCGM2 utilise ce mécanisme en interne : avant de calculer les longueurs musculaires, le CGM2.3 remplace dans le fichier mot les trois angles de cheville d'OpenSim par ceux du CGM, puis appelle `save()`.
{{< /notice >}}

### Normaliser des longueurs musculaires

Les longueurs musculo-tendineuses s'interprètent mieux rapportées à une posture de référence. pyCGM2 écrit aussi celles de la posture debout (dossier `pose_standstill`). Comme les deux dataframes ont les mêmes labels, pandas aligne les muscles tout seul :

```python
gait = opensimIO.OpensimDataFrame(DATA_PATH, "gait1_MuscleAnalysis_Length.sto").getDataFrame()
reference = opensimIO.OpensimDataFrame(DATA_PATH, "standstill_MuscleAnalysis_Length.sto").getDataFrame()

muscles = ["semimem_r", "rect_fem_r", "psoas_r", "med_gas_r"]
normalized = gait[muscles] / reference[muscles].mean()
normalized.insert(0, "time", gait["time"])

normalized.plot(x="time", ylabel="Length / standing length")
```

{{< fig src="muscleLengths.png" alt="Longueurs musculo-tendineuses normalisées de quatre muscles pendant la marche" caption="Longueurs musculo-tendineuses du membre droit pendant la marche, rapportées à la posture debout (pointillés)." >}}

### Synchroniser cinématique et forces

Le fichier des forces de réaction au sol est échantillonné à la fréquence analogique (1000 Hz ici), la cinématique à celle des caméras (100 Hz). `merge_asof` associe à chaque frame l'échantillon de force le plus proche :

```python
import pandas as pd

kinematics = opensimIO.OpensimDataFrame(DATA_PATH, "gait1.mot").getDataFrame()
grf = opensimIO.OpensimDataFrame(DATA_PATH, "gait1_grf.mot").getDataFrame()

merged = pd.merge_asof(kinematics, grf, on="time", direction="nearest", tolerance=0.0005)
```

Dans les fichiers `_grf.mot` de pyCGM2, les colonnes `ground_force_*` et `ground_torque_*` correspondent au **pied droit**, et les mêmes noms préfixés par `1_` au **pied gauche**. La composante verticale est `vy`, car l'axe Y d'OpenSim est vertical.

### Les pièges à connaître

#### Le temps repart de zéro

`OpensimDataFrame` ne conserve pas la colonne `time` du fichier : il la reconstruit à partir de 0, avec le pas mesuré entre les deux premières lignes. C'est sans effet sur les fichiers de pyCGM2, qui commencent à 0. Mais un fichier qui commence à 1,5 s est lu, **puis réécrit**, avec un temps qui commence à 0 : il n'est plus synchronisé avec le fichier de forces du même essai. Pour rétablir le décalage :

```python
import opensim

mot = opensimIO.OpensimDataFrame(DATA_PATH, "trial.mot")
mot.getDataFrame()["time"] += opensim.Storage(DATA_PATH + "trial.mot").getFirstTime()
```

{{< notice "warning" >}}
Cette correction suppose un pas de temps constant. N'utilisez pas `OpensimDataFrame` pour un fichier à **pas variable**, comme certains résultats de simulation dynamique (*forward dynamics*, CMC) : ses instants seraient faux. Rééchantillonnez-le d'abord à pas constant.
{{< /notice >}}

#### L'en-tête n'est pas mis à jour

`save()` recopie l'en-tête d'origine, y compris `nRows` et `nColumns`. Modifier des valeurs ne pose aucun problème, mais changer la taille du tableau en pose un :

| Modification | Relecture par `opensim.Storage` sans mise à jour de l'en-tête |
|---|---|
| ajouter une colonne | les données sont décalées et le fichier est inutilisable |
| ajouter des lignes | les lignes au-delà de `nRows` sont ignorées, sans message |
| retirer des lignes | la lecture est correcte, mais `nRows` est faux |

Mettez donc l'en-tête à jour avant d'écrire :

```python
import re

def updateHeader(storage):
    nRows, nColumns = storage.getDataFrame().shape
    storage.m_header = re.sub(r"nRows=\d+", f"nRows={nRows}", storage.m_header)
    storage.m_header = re.sub(r"nColumns=\d+", f"nColumns={nColumns}", storage.m_header)
```

Par exemple, pour n'exporter que la fenêtre de 1 à 2 s. Filtrer des lignes crée un nouveau dataframe, qu'il faut réaffecter à `m_dataframe` :

```python
mot = opensimIO.OpensimDataFrame(DATA_PATH, "gait1.mot")
mot.m_dataframe = mot.m_dataframe[mot.m_dataframe["time"].between(1.0, 2.0)]

updateHeader(mot)
mot.save(filename="gait1_crop.mot")
```

#### Pas de valeurs manquantes

Un `NaN` est écrit tel quel dans le fichier, et OpenSim arrête sa lecture à cet endroit. Interpolez (`df.interpolate()`) ou retirez les lignes concernées avant `save()`, et vérifiez avec `df.isna().any().any()`.

### Pour aller plus loin

Le même module contient deux autres classes : `TrcDataFrame`, l'équivalent pour les trajectoires de marqueurs (`.trc`), et `ImuStorageFile`, qui écrit les quaternions de centrales inertielles au format attendu par OpenSense.
