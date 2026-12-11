---
title: "CGM"
#date: 2021-12-28T11:02:05+06:00
icon: "ti-credit-card" # themify icon pack : https://themify.me/themify-icons
description: ""
# type dont remove or customize
weight: 1
---

{{< notice "info" >}}
Avant de lancer une commande, activez votre environnement pyCGM2 (`conda activate pycgm310`) et chargez l'essai dans Nexus.
{{< /notice >}}


Utiliser un CGM dans Nexus se fait **en deux étapes** : d'abord **calibrer** le modèle sur l'essai statique, puis **appliquer** le modèle (*fitting*) à chaque essai de marche.

{{< notice "info" >}}
Pour les utilisateurs du Plug-in Gait de Vicon, *Calibration* et *Fitting* correspondent à *Process static Plug-in Gait model* et *Process dynamic Plug-in Gait model*.
{{< /notice >}}

Voir les [pages CGM]({{< ref "CGM" >}}) pour le détail de chaque modèle.

Les CGM1.0 à CGM2.5 partagent les mêmes commandes. Le CGM2.6 ajoute une calibration fonctionnelle du genou entre les deux étapes.


## CGM1.0 à CGM2.5

<div style="text-align:center;margin:1.5rem 0;">

{{< mermaid align="left" theme="neutral" >}}
flowchart LR
  subgraph Calibration
    id11[Charger un essai statique dans Nexus]
    id12[pyCGM2 NEXUS CGMx.x Calibration]
  end

  subgraph Fitting
    id21[Charger un essai de marche dans Nexus]
    id22[pyCGM2 NEXUS CGMx.x Fitting]
  end

  id11-->id12
  id21-->id22
  Calibration--->Fitting
{{< /mermaid >}}

</div>


### Calibration

{{< notice "warning" >}}
La calibration n'accepte pas de trous : recadrez l'essai statique ou comblez ses trous avant.
{{< /notice >}}

```bash
pyCGM2 NEXUS CGM1.0 Calibration
pyCGM2 NEXUS CGM1.1 Calibration
pyCGM2 NEXUS CGM2.1 Calibration
pyCGM2 NEXUS CGM2.2 Calibration
pyCGM2 NEXUS CGM2.3 Calibration
pyCGM2 NEXUS CGM2.4 Calibration
pyCGM2 NEXUS CGM2.5 Calibration
```

<div class="notices warning">
  <p><strong>Par défaut, la calibration :</strong></p>
  <ul>
  <li>aligne l'axe longitudinal du pied avec le sol (option <i>flat foot</i>, familière aux utilisateurs du Plug-in Gait : le marqueur du talon est placé à la hauteur du marqueur de l'orteil),</li>
  <li>aligne l'axe médio-latéral de la tête avec le sol (option <i>head flat</i>),</li>
  <li>utilise des marqueurs de 14 mm de diamètre.</li>
  </ul>
</div>

Les principales options :

- `-l 0` / `-r 0` : désactive l'option flat foot à gauche / à droite,
- `-md 16` : marqueurs de 16 mm,
- `--forceLHJC x y z` / `--forceRHJC x y z` (CGM2.1+) : impose la position du centre articulaire de la hanche dans le repère du bassin,
- `-msm` (CGM2.2, CGM2.3) : active le calcul musculo-squelettique,
- `--noIk` (CGM2.2+) : désactive la cinématique inverse,
- `--offline SUJET STATIQUE.c3d` : traite un fichier c3d sans Nexus.

```bash
pyCGM2 NEXUS CGM2.3 Calibration -l 0 -md 16 -msm
```


### Fitting

```bash
pyCGM2 NEXUS CGM1.0 Fitting
pyCGM2 NEXUS CGM1.1 Fitting
pyCGM2 NEXUS CGM2.1 Fitting
pyCGM2 NEXUS CGM2.2 Fitting
pyCGM2 NEXUS CGM2.3 Fitting
pyCGM2 NEXUS CGM2.4 Fitting
pyCGM2 NEXUS CGM2.5 Fitting
```

<div class="notices warning">
  <p><strong>Par défaut :</strong></p>
  <ul>
  <li>comme le Plug-in Gait, le CGM1.0 projette les moments articulaires dans le segment distal,</li>
  <li>les CGM1.1 à CGM2.5 projettent les moments articulaires dans le repère articulaire (JCS).</li>
  </ul>
</div>

Les principales options :

- `--proj Distal|Proximal|Global` (et `JCS` pour CGM1.1+) : segment dans lequel les moments articulaires sont projetés,
- `-fi` / `-fe` : première et dernière frames à traiter,
- `-c3d FICHIER` : lit le fichier c3d enregistré au lieu de l'API Nexus (enregistrez l'essai avant),
- `-a` : précision de la cinématique inverse (CGM2.2+),
- `-msm` (CGM2.2, CGM2.3) : active le calcul musculo-squelettique.

```bash
pyCGM2 NEXUS CGM2.3 Fitting -msm --proj Proximal
```

{{< notice "tip" >}}
Utilisez le même diamètre de marqueur (`-md`) et le même suffixe (`-ps`) pour la calibration et le fitting. Les réglages par défaut peuvent aussi être modifiés dans les fichiers de réglages, voir la [FAQ]({{< relref "/faq/2.technical/3.cgmDefaultSettings" >}}).
{{< /notice >}}

Tous les arguments : [référence des arguments]({{< relref "/NexusQualisys/Vicon Apps/3argumentReferences#cgm" >}}) ou [documentation de l'API](https://pycgm2.github.io/pyCGM2/Apps/nexus.html#pyCGM2-NEXUS-CGM1.0).


## CGM2.6

Le CGM2.6 affine l'axe articulaire du genou d'un modèle CGM2.3 (ou suivant) grâce à une **calibration fonctionnelle du genou**.

{{< notice "warning" >}}
Nous recommandons d'enregistrer séparément un essai de calibration fonctionnelle pour le genou gauche et pour le genou droit.
{{< /notice >}}

<div style="text-align:center;margin:1.5rem 0;">

{{< mermaid align="left" theme="neutral" >}}
flowchart LR
  subgraph Calibration
    id11[Charger un essai statique dans Nexus]
    id12[pyCGM2 NEXUS CGM2.3 Calibration]
  end

  subgraph KneeCalibration
    id21[Charger l'essai fonctionnel du genou gauche]
    id22[pyCGM2 NEXUS CGM2.6 SARA -s Left]
    id23[Charger l'essai fonctionnel du genou droit]
    id24[pyCGM2 NEXUS CGM2.6 SARA -s Right]
  end

  subgraph Fitting
    id31[Charger un essai de marche dans Nexus]
    id32[pyCGM2 NEXUS CGM2.3 Fitting]
  end

  id11-->id12
  Calibration--->KneeCalibration
  id21-->id22
  id22-->id23
  id23-->id24
  KneeCalibration--->Fitting
  id31-->id32
{{< /mermaid >}}

</div>

```bash
pyCGM2 NEXUS CGM2.6 SARA -s Left
pyCGM2 NEXUS CGM2.6 2DOF -s Right -fi 300 -fe 600
```

*SARA* et *2DOF* renvoient aux méthodes d'[Ehrig et al. 2007](https://doi.org/10.1016/j.jbiomech.2006.10.026) et de [Baker et al. 1999](https://doi.org/10.1016/S0167-9457%2899%2900027-5). Les deux acceptent `-s` (côté : `Left` ou `Right`), `-fi` et `-fe` (première et dernière frames).

Tous les arguments : [référence des arguments]({{< relref "/NexusQualisys/Vicon Apps/3argumentReferences#cgm26" >}}) ou [documentation de l'API](https://pycgm2.github.io/pyCGM2/Apps/nexus.html#pyCGM2-NEXUS-CGM2.6).
