---
title: "QTM"
#date: 2021-12-28T11:02:05+06:00
icon: "ti-credit-card" # themify icon pack : https://themify.me/themify-icons
description: ""
# type dont remove or customize
weight: 2
---

Depuis pyCGM2 5.0, tout le workflow Qualisys se déroule dans QTM : événements de marche et comblement des trous depuis le **menu pyCGM2**, puis modélisation, traitement et rapport Word avec l'analyse **CGM2 Full workflow** du projet QTM pyCGM2.

{{< notice "info" >}}
Cette page suppose que le projet QTM pyCGM2 est ouvert dans QTM, que le menu pyCGM2 est installé et que son interpréteur Python est choisi. Sinon, voir [installation Qualisys QTM]({{< relref "/Installation/qualisys qtm" >}}).
{{< /notice >}}

{{< cards >}}
{{< card num="1" title="Le menu pyCGM2" link="#le-menu-pycgm2" badge="Chaque essai de marche" more="Aller" >}}Comblement des trous et événements de marche sur la mesure ouverte.{{< /card >}}
{{< card num="2" title="CGM2 Full workflow" link="#lanalyse-cgm2-full-workflow" badge="Toute la session" more="Aller" >}}Generate Session, CGM2 Modelling, CGM2 Processing.{{< /card >}}
{{< card num="3" title="Rapport Word" link="#rapport-word" badge="Résultat" more="Aller" >}}`gaitReport.docx` et vos propres modèles.{{< /card >}}
{{< /cards >}}


### Le workflow QTM-pyCGM2

<div style="text-align:center;margin:1.5rem 0;">

{{< mermaid align="left" theme="neutral" >}}
flowchart LR

  subgraph menu[menu pyCGM2 - pour chaque essai de marche]
    direction TB
    open[ouvrir la mesure]
    gaps[*Gap filling* - optionnel]
    events[*Gait events* > Zeni / O'Connor / IntellEvent]
    check[vérifier les événements dans la barre de temps]
    save[enregistrer la mesure]
    open-->gaps-->events-->check-->save
  end

  subgraph workflow[analyse QTM *CGM2 Full workflow*]
    direction TB
    generate[Generate Session]
    modelling[CGM2 Modelling]
    processing[CGM2 Processing]
    generate-->modelling-->processing
  end

  report[gaitReport.docx dans le dossier de la session]

  menu--->workflow--->report
{{< /mermaid >}}

</div>


### Le menu pyCGM2

Le menu **pyCGM2** de la barre de menus de QTM agit sur la mesure ouverte. Chaque commande exporte la mesure en fichier c3d à côté du fichier `.qtm`, lance pyCGM2 avec l'interpréteur Python de votre environnement pyCGM2, puis réécrit le résultat (trajectoires ou événements) dans la mesure ouverte. Les messages s'affichent dans le terminal de QTM pendant l'exécution de pyCGM2 ; QTM est occupé jusqu'à la fin de la commande.

{{< notice "note" >}}
La mesure doit avoir été enregistrée une fois avant d'utiliser le menu : le fichier c3d est écrit à côté du fichier `.qtm`.
{{< /notice >}}

| Menu | Élément | Rôle |
|---|---|---|
| Gap filling | Kalman (all markers) | comble les trous de tous les marqueurs avec un filtre de Kalman |
| | Gloersen (all markers) | comble les trous de tous les marqueurs avec la méthode de Gloersen |
| | Rigid body (one marker)... | reconstruit un marqueur à partir de 3 marqueurs du même segment, en calibrant le segment sur un c3d statique |
| Gait events | Zeni (kinematic) | détecte les contacts et décollements du pied avec la méthode de Zeni |
| | O'Connor (kinematic) | détecte les contacts et décollements du pied avec la méthode d'O'Connor |
| | IntellEvent (deep learning) | détecte les contacts et décollements du pied avec les modèles IntellEvent |
| pyCGM2 | Session overview (c3d files) | affiche un tableau de l'état de traitement des fichiers c3d du dossier de la mesure |
| pyCGM2 | Python interpreter... | choisit le `python.exe` de l'environnement conda pyCGM2 |
| pyCGM2 | Open log | ouvre `pyCGM2-QTM-menu.log`, le journal du menu, dans le dossier de la mesure |


#### Comblement des trous (optionnel)

*Gap filling > Kalman (all markers)* et *Gap filling > Gloersen (all markers)* n'écrivent que les frames sans échantillon dans QTM : les échantillons existants sont conservés.

*Gap filling > Rigid body (one marker)...* demande :

1. le marqueur à reconstruire,
2. trois marqueurs du même segment, séparés par des espaces,
3. le fichier c3d statique utilisé pour calibrer le segment.

Vérifiez les trajectoires comblées, puis enregistrez la mesure.


#### Événements de marche

Pour chaque essai de marche :

1. ouvrez la mesure,
2. choisissez *Gait events > Zeni (kinematic)*, *Gait events > O'Connor (kinematic)* ou *Gait events > IntellEvent (deep learning)*. Si la mesure contient déjà des événements, le menu demande s'il faut les remplacer,
3. vérifiez les événements dans la barre de temps de QTM (*Left/Right Foot Strike*, *Left/Right Foot Off*) et corrigez-les à la main si besoin,
4. **enregistrez la mesure** : le workflow CGM2 lit les événements enregistrés dans le fichier `.qtm`.

{{< notice "tip" >}}
Si une commande signale des anomalies, une fenêtre d'avertissement donne le chemin du journal. *Open log* l'ouvre.
{{< /notice >}}


### L'analyse CGM2 Full workflow

Une fois les événements de tous les essais de marche enregistrés, sélectionnez la session et lancez l'analyse **CGM2 Full workflow**. Elle enchaîne trois analyses, qui peuvent aussi être lancées une par une :

1. **Generate Session** : exporte les réglages de la session et les fichiers c3d des mesures dans le dossier de la session.
2. **CGM2 Modelling** (`pyCGM2 QTM CGM Modelling`) : calibration sur l'essai statique (plus la calibration fonctionnelle du genou pour le CGM2.6), puis fitting des essais de marche. Le modèle est celui du champ *CGM2 Model* de la session (par défaut : CGM2.3-skinClusters).
3. **CGM2 Processing** (`pyCGM2 QTM CGM Processing`) : analyse des cycles de marche et rapport Word (`gaitReport.docx` dans le dossier de la session).

Les étapes CGM2 Modelling et CGM2 Processing s'exécutent dans une fenêtre de commande. Si une étape échoue ou détecte une anomalie, sa fenêtre de commande reste ouverte : lisez le message, puis le journal.


### Rapport Word

Deux champs de la session pilotent le rapport.

**Create Word report** (par défaut : oui) : indique si CGM2 Processing produit le rapport Word. Avec *No*, CGM2 Processing convertit seulement les événements de marche, par ex. quand le rapport est produit avec le générateur de rapports de QTM.

**Report template** (par défaut : `gaitreport_EN.docxtpl`) : le modèle Word du rapport. C'est soit un chemin complet, soit un nom de fichier recherché dans :

1. le dossier `Templates` du projet QTM,
2. puis `pyCGM2/Settings/templates`, qui contient :
   - `gaitreport_EN.docxtpl` : en anglais, sans en-tête,
   - `gaitreport_Nantes.docxtpl` : en français, avec l'en-tête du laboratoire de Nantes.

Pour utiliser votre propre modèle :

- copiez l'un des modèles dans le dossier `Templates` du projet sous un nouveau nom,
- modifiez-le dans Word : en-tête, logo, styles, texte fixe,
- conservez les balises `{{ ... }}` et `{% ... %}` : pyCGM2 les remplit avec le patient, les conditions et les figures,
- indiquez son nom dans le champ *Report template* de la session (ou comme valeur par défaut dans `Settings.paf`).

{{< notice "warning" >}}
Un modèle introuvable est une erreur : le rapport est alors produit avec `gaitreport_EN.docxtpl`. Le journal du traitement indique le modèle utilisé.
{{< /notice >}}


### Ligne de commande

Les analyses CGM2 Modelling et CGM2 Processing appellent la commande `pyCGM2 QTM`. Vous pouvez aussi la lancer vous-même depuis l'Anaconda Prompt, par ex. pour relancer le traitement d'un dossier de session déjà généré par QTM :

```bash
conda activate pycgm310
pyCGM2 QTM CGM Modelling --session-path "C:\Data\Patient01\Session01"
pyCGM2 QTM CGM Processing --session-path "C:\Data\Patient01\Session01" --normative Schwartz2008:Slow --no-open
```

| Commande | Argument | Défaut | Description |
|---|---|---|---|
| `pyCGM2 QTM CGM Modelling` | `--sessionFile` | `session.xml` | fichier de session exporté par QTM |
| | `--session-path` | dossier courant (comme lancé par QTM) | dossier de la session |
| | `--debug` | | journal en mode debug |
| `pyCGM2 QTM CGM Processing` | `--sessionFile` | `session.xml` | fichier de session exporté par QTM |
| | `--session-path` | dossier courant (comme lancé par QTM) | dossier de la session |
| | `--normative` | celui de la session | données normatives sous la forme `fichier:modalité`, par ex. `Schwartz2008:Free` |
| | `--template` | champ *Report template* de la session | modèle Word du rapport : chemin complet, ou nom de fichier du dossier `Templates` du projet QTM ou de pyCGM2 |
| | `--no-open` | | n'ouvre pas le rapport dans Word |
| | `--debug` | | journal en mode debug |

La commande renvoie un code de sortie 1 quand une étape échoue ou détecte une anomalie : c'est ce qui garde ouverte la fenêtre de commande de QTM.

{{< notice "info" >}}
`pyCGM2 QTM GaitEvents` est une ancienne commande qui détecte les événements de marche à partir du fichier de session. Utilisez plutôt les éléments *Gait events* du menu pyCGM2.
{{< /notice >}}

Voir la [documentation de l'API](https://pycgm2.github.io/pyCGM2/Apps/qtm.html) pour la référence générée à partir du code.


### Journaux

Les journaux sont écrits dans le dossier de la session :

- `pyCGM2-QTM-CGM2-Modelling.log` : CGM2 Modelling,
- `pyCGM2-QTM-CGM2-Processing.log` : CGM2 Processing,
- `pyCGM2-QTM-menu.log` : commandes du menu pyCGM2 (ouvert avec *pyCGM2 > Open log*).

Les messages de pyCGM2 s'affichent aussi dans la fenêtre Messages de QTM.
