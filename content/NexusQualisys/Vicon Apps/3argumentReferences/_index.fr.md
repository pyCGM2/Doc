---
title: "Référence des arguments"
#date: 2021-12-28T11:02:05+06:00
icon: "ti-credit-card" # themify icon pack : https://themify.me/themify-icons
description: ""
# type dont remove or customize
weight: 3
---

{{< notice "info" >}}
<strong>Cette page est un résumé.</strong> Elle reprend les principaux éléments de la <a href="https://pycgm2.github.io/pyCGM2/Apps/nexus.html#nexus-section">page de la sous-commande NEXUS de la documentation de l'API pyCGM2</a>, qui détaille chaque commande et chaque argument et qui est générée à partir du code. En cas de différence entre cette page et la documentation de l'API, c'est la <a href="https://pycgm2.github.io/pyCGM2/Apps/nexus.html#nexus-section">documentation de l'API</a> qui fait référence.
{{< /notice >}}

Cette page liste les arguments des commandes `pyCGM2 NEXUS` de pyCGM2 5.0rc2. Les mêmes arguments se tapent dans le champ *Script arguments* d'une [opération du pipeline]({{< relref "/NexusQualisys/Vicon Apps/1pipelines" >}}), sans `pyCGM2`.

Ajoutez `-h` à n'importe quelle commande pour afficher ses arguments (par ex. `pyCGM2 NEXUS CGM2.3 Fitting -h`).

Les arguments sans valeur (options booléennes) sont notés *option*. Quand aucune valeur par défaut n'est indiquée, la valeur vient du fichier de réglages du modèle (voir la [FAQ]({{< relref "/faq/2.technical/3.cgmDefaultSettings" >}})).


{{< cards >}}
{{< card icon="ti-layers" title="CGM" link="#cgm" more="Aller" >}}Calibration, Fitting, CGM2.6.{{< /card >}}
{{< card icon="ti-flag-alt" title="Événements" link="#événements" more="Aller" >}}Zeni, Oconnor, Intellevent.{{< /card >}}
{{< card icon="ti-paint-bucket" title="Comblement des trous" link="#comblement-des-trous" more="Aller" >}}Kalman, Gloersen, Rigid.{{< /card >}}
{{< card icon="ti-bar-chart" title="Graphiques" link="#graphiques" more="Aller" >}}Temporels, normalisés, comparaison, STP, MAP, EMG.{{< /card >}}
{{< card icon="ti-more-alt" title="Autres commandes" link="#autres-commandes" more="Aller" >}}System DeviceDetails.{{< /card >}}
{{< /cards >}}

## CGM

### Calibration

`pyCGM2 NEXUS CGMx.x Calibration`, avec `CGMx.x` = `CGM1.0`, `CGM1.1`, `CGM2.1`, `CGM2.2`, `CGM2.3`, `CGM2.4` ou `CGM2.5`.

| CGM | Option longue | Courte | Valeur | Description |
|---|---|---|---|---|
| tous | `--leftFlatFoot` | `-l` | `0` ou `1` | option flat foot à gauche |
| tous | `--rightFlatFoot` | `-r` | `0` ou `1` | option flat foot à droite |
| tous | `--headFlat` | `-hf` | `0` ou `1` | option head flat |
| tous | `--markerDiameter` | `-md` | mm | diamètre des marqueurs |
| tous | `--pointSuffix` | `-ps` | texte | suffixe des sorties du modèle |
| tous | `--check` | | option | utilise le nom du modèle (par ex. `cgm1`) comme suffixe des sorties |
| tous | `--resetMP` | | option | réinitialise les paramètres anthropométriques optionnels |
| tous | `--forceMP` | | option | force l'utilisation des offsets anthropométriques pour calculer les centres articulaires du genou et de la cheville |
| tous | `--anomalyException` | `-ae` | option | s'arrête avec une erreur si une anomalie est détectée |
| tous | `--offline` | | `SUJET STATIQUE.c3d` | traite un fichier c3d sans Nexus |
| CGM2.1+ | `--forceLHJC` | | `x y z` | position du centre articulaire de la hanche gauche dans le repère du bassin |
| CGM2.1+ | `--forceRHJC` | | `x y z` | position du centre articulaire de la hanche droite dans le repère du bassin |
| CGM2.2, CGM2.3 | `--musculoSkeletalModel` | `-msm` | option | active le calcul musculo-squelettique |
| CGM2.2+ | `--noIk` | | option | désactive la cinématique inverse |

**Exemples**

```bash
pyCGM2 NEXUS CGM1.0 Calibration -l 0 -r 1 -md 16 --check
```
=> désactive l'option flat foot à gauche, la garde à droite, utilise des marqueurs de 16 mm et ajoute le suffixe *cgm1* aux sorties du modèle.

```bash
pyCGM2 NEXUS CGM2.1 Calibration --forceLHJC 30 50 60
```
=> place le centre articulaire de la hanche gauche en (30, 50, 60) dans le repère du bassin.


### Fitting

`pyCGM2 NEXUS CGMx.x Fitting`, avec `CGMx.x` = `CGM1.0` à `CGM2.5`.

| CGM | Option longue | Courte | Valeur | Description |
|---|---|---|---|---|
| tous | `--markerDiameter` | `-md` | mm | diamètre des marqueurs |
| tous | `--pointSuffix` | `-ps` | texte | suffixe des sorties du modèle |
| tous | `--check` | | option | utilise le nom du modèle comme suffixe des sorties |
| tous | `--anomalyException` | `-ae` | option | s'arrête avec une erreur si une anomalie est détectée |
| tous | `--frameInit` | `-fi` | frame | première frame à traiter |
| tous | `--frameEnd` | `-fe` | frame | dernière frame à traiter |
| tous | `--offline` | | `SUJET MARCHE.c3d MFPA` | traite un fichier c3d sans Nexus (MFPA : affectation des plateformes de force, par ex. `LRX`) |
| tous | `--c3d` | `-c3d` | fichier | lit ce fichier c3d au lieu de l'API Nexus (enregistrez l'essai avant) |
| tous | `--proj` | | `Distal`, `Proximal`, `Global`, `JCS` (CGM1.1+) | segment dans lequel les moments articulaires sont projetés |
| CGM2.2, CGM2.3 | `--musculoSkeletalModel` | `-msm` | option | active le calcul musculo-squelettique |
| CGM2.2+ | `--accuracy` | `-a` | nombre | précision de la cinématique inverse |
| CGM2.2+ | `--noIk` | | option | désactive la cinématique inverse |

**Exemple**

```bash
pyCGM2 NEXUS CGM1.0 Fitting -md 16 --proj Proximal -ps test
```
=> utilise des marqueurs de 16 mm, projette les moments articulaires dans le segment proximal et ajoute le suffixe *test* aux sorties du modèle.


### CGM2.6

`pyCGM2 NEXUS CGM2.6 SARA` et `pyCGM2 NEXUS CGM2.6 2DOF` ont les mêmes arguments.

| Option longue | Courte | Valeur | Description |
|---|---|---|---|
| `--side` | `-s` | `Left` ou `Right` | côté du genou à calibrer |
| `--frameInit` | `-fi` | frame | première frame à traiter |
| `--frameEnd` | `-fe` | frame | dernière frame à traiter |

```bash
pyCGM2 NEXUS CGM2.6 SARA -s Right -fi 300 -fe 600
```
=> calibre le genou droit de la frame 300 à la frame 600.


## Événements

### Zeni

| Option longue | Courte | Valeur | Description |
|---|---|---|---|
| `--footStrikeOffset` | `-fso` | frames | décalage ajouté à chaque contact du pied, des deux côtés |
| `--footOffOffset` | `-foo` | frames | décalage ajouté à chaque décollement du pied, des deux côtés |

```bash
pyCGM2 NEXUS Events Zeni -fso 5
```

### Oconnor et Intellevent

Aucun argument.

```bash
pyCGM2 NEXUS Events Oconnor
pyCGM2 NEXUS Events Intellevent
```


## Comblement des trous

### Kalman et Gloersen

| Option longue | Valeur | Description |
|---|---|---|
| `--markers` | noms de marqueurs | marqueurs à combler (par défaut : tous les marqueurs) |

```bash
pyCGM2 NEXUS Gaps Kalman
pyCGM2 NEXUS Gaps Gloersen --markers LASI RASI LKNE
```
=> comble les trous de tous les marqueurs avec la méthode de Kalman, puis seulement ceux de LASI, RASI et LKNE avec la méthode de Gloersen.

### Rigid

| Option longue | Valeur | Description |
|---|---|---|
| `--target` | nom de marqueur | **obligatoire** : marqueur à reconstruire |
| `--trackingMarkers` | noms de marqueurs | **obligatoire** : marqueurs du même segment |
| `--static` | fichier | fichier c3d statique (par défaut : le fichier c3d ` Cal ` du dossier de la session) |
| `--begin` | frame | première frame |
| `--last` | frame | dernière frame |

```bash
pyCGM2 NEXUS Gaps Rigid --target LKNE --trackingMarkers LTHI LTHAP LTHAD --static "static Cal 01.c3d"
```


## Graphiques

Une commande de graphique s'écrit `pyCGM2 NEXUS Plots <grandeur> <représentation>` :

- **grandeur** : `Kinematics` (cinématique), `Kinetics` (cinétique), `Reaction` (forces de réaction du sol) ou `EMG`,
- **représentation** :
  - `Temporal` : la grandeur sur tout l'essai chargé dans Nexus, frame par frame (sans événement de marche),
  - `Normalized` : la grandeur découpée en cycles de marche et normalisée de 0 à 100 % du cycle (essai chargé dans Nexus ou essais marqués dans Eclipse),
  - `Comparison` : les cycles normalisés de deux essais marqués dans Eclipse, superposés.

| Grandeur | Temporal | Normalized | Comparison |
|---|:---:|:---:|:---:|
| `Kinematics` | ✓ | ✓ | ✓ |
| `Kinetics` | ✓ | ✓ | ✓ |
| `Reaction` | ✓ | ✓ | ✓ |
| `EMG` | ✓ | ✓ | ✓ |

Deux autres graphiques synthétisent les cycles de marche : `STP` (paramètres spatio-temporels) et `Kinematics MAP` (Movement Analysis Profile).

{{< notice "warning" >}}
`Normalized`, `Comparison`, `STP` et `MAP` nécessitent des événements de marche.
{{< /notice >}}


### Graphiques temporels

```bash
pyCGM2 NEXUS Plots Kinematics Temporal
pyCGM2 NEXUS Plots Kinetics Temporal
pyCGM2 NEXUS Plots Reaction Temporal -ps test
```

Tracent la grandeur sur tout l'essai chargé dans Nexus. La dernière ligne trace les forces de réaction du sol des sorties du modèle suffixées *test*.

| Option longue | Courte | Valeur | Description |
|---|---|---|---|
| `--pointSuffix` | `-ps` | texte | trace les sorties du modèle portant ce suffixe |


### Graphiques normalisés

```bash
pyCGM2 NEXUS Plots Kinematics Normalized
pyCGM2 NEXUS Plots Kinetics Normalized
pyCGM2 NEXUS Plots Kinematics Normalized -c -ps test -nd Schwartz2008 -ndm VerySlow
```

Tracent les cycles de marche normalisés de 0 à 100 %, avec la moyenne et l'écart-type des cycles, et des données normatives en arrière-plan. La dernière ligne trace tous les cycles des sorties du modèle suffixées *test*, avec la modalité *VerySlow* des données Schwartz2008.

| Option longue | Courte | Valeur | Défaut | Description |
|---|---|---|---|---|
| `--normativeData` | `-nd` | `Schwartz2008` ou `Pinzone2014` | `Schwartz2008` | données normatives |
| `--normativeDataModality` | `-ndm` | Schwartz2008 : `VerySlow`, `Slow`, `Free`, `Fast`, `VeryFast` - Pinzone2014 : `CentreOne`, `CentreTwo` | `Free` | modalité des données normatives |
| `--pointSuffix` | `-ps` | texte | | trace les sorties du modèle portant ce suffixe |
| `--consistency` | `-c` | option | | trace tous les cycles au lieu de la moyenne et de l'écart-type |


### Graphiques de comparaison

```bash
pyCGM2 NEXUS Plots Kinematics Comparison
pyCGM2 NEXUS Plots Kinetics Comparison -c
```

Superposent les cycles normalisés des **deux essais marqués dans Eclipse**, pour comparer deux conditions (par ex. pieds nus et avec orthèses). La seconde ligne trace tous les cycles des deux essais.

Les arguments sont les mêmes que pour les graphiques normalisés (`-nd`, `-ndm`, `-ps`, `-c`).


### Paramètres spatio-temporels et MAP

```bash
pyCGM2 NEXUS Plots STP
pyCGM2 NEXUS Plots Kinematics MAP -nd Schwartz2008 -ndm Free
```

`STP` trace les paramètres spatio-temporels (vitesse, cadence, longueur de pas...). `Kinematics MAP` trace le Movement Analysis Profile par rapport aux données normatives.

| Option longue | Courte | Valeur | Commandes | Description |
|---|---|---|---|---|
| `--pointSuffix` | `-ps` | texte | STP, MAP | trace les sorties du modèle portant ce suffixe |
| `--normativeData` | `-nd` | `Schwartz2008` ou `Pinzone2014` | MAP | données normatives (par défaut : `Schwartz2008`) |
| `--normativeDataModality` | `-ndm` | voir plus haut | MAP | modalité des données normatives (par défaut : `Free`) |


### EMG

```bash
pyCGM2 NEXUS Plots EMG Temporal -r -bpf 20 200
pyCGM2 NEXUS Plots EMG Normalized -c -bpf 20 200 -elf 6
pyCGM2 NEXUS Plots EMG Comparison
```

Les trois mêmes représentations s'appliquent à l'EMG : signal brut ou redressé sur tout l'essai (`Temporal`), enveloppes sur le cycle de marche (`Normalized`), enveloppes de deux essais (`Comparison`). La première ligne trace le signal non redressé avec un filtre passe-bande 20-200 Hz ; la deuxième trace tous les cycles avec un filtre passe-bande 20-200 Hz et une enveloppe à 6 Hz. Les voies EMG doivent être définies avant (voir [EMG]({{< relref "/NexusQualisys/Vicon Apps/2CommandLines/EMG" >}})).

| Option longue | Courte | Valeur | Commandes | Description |
|---|---|---|---|---|
| `--BandpassFrequencies` | `-bpf` | `basse haute` (Hz) | toutes | filtre passe-bande |
| `--EnvelopLowpassFrequency` | `-elf` | Hz | toutes | fréquence de coupure de l'enveloppe |
| `--raw` | `-r` | option | Temporal | signal non redressé |
| `--ignoreNormalActivity` | `-ina` | option | Temporal | ne trace pas l'activité normale |
| `--consistency` | `-c` | option | Normalized, Comparison | trace tous les cycles |
| `--ignoreGaitEvent` | `-ige` | option | Normalized, Comparison | ignore les événements de marche |


## Autres commandes

| Commande | Arguments | Description |
|---|---|---|
| `pyCGM2 NEXUS System DeviceDetails` | aucun | affiche les appareils de l'essai Nexus |
