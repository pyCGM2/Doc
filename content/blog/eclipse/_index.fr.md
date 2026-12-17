---
title: "Prendre en main Eclipse, le gestionnaire de données de Nexus"
date: 2026-12-17
icon: "ti-credit-card" # themify icon pack : https://themify.me/themify-icons
description: "Comprendre et manipuler Eclipse, le gestionnaire de données de Vicon Nexus : base, patients, sessions, essais et nœuds marqués"
Authors: Fabien Leboeuf
# type dont remove or customize
weight: 4
---

<p class="text-muted small"><i class="ti-user"></i> Fabien Leboeuf &nbsp;·&nbsp; <i class="ti-calendar"></i> décembre 2026</p>

{{< notice "info" >}}
**En bref :** Eclipse est la fenêtre *Data Management* de Vicon Nexus. Elle affiche une arborescence base → patient → session → essai qui n'est rien d'autre que des **dossiers sur le disque**, chacun décrit par un petit fichier texte `.enf`. Organisez vos données depuis Eclipse plutôt que depuis l'explorateur Windows, et marquez les essais à traiter : pyCGM2 lit ces marques. Le module `pyCGM2.Nexus.eclipse` lit, modifie et sauve les `.enf` depuis Python.
{{< /notice >}}

Quand on découvre Nexus, on passe vite sur Eclipse : on capture, on traite, et les fichiers « atterrissent quelque part ». Ce billet s'adresse à ceux qui débutent. Il explique ce qu'est Eclipse, comment il range les données, comment l'utiliser au quotidien sans perdre d'essais ni casser une session, puis [comment pyCGM2 interagit avec lui](#interagir-avec-eclipse-depuis-pycgm2).

### Ce qu'est Eclipse

Eclipse est le **gestionnaire de données** de Nexus (le nom vient de l'ancien logiciel Vicon dont il est issu). Il s'ouvre avec le bouton **Data Management** de la barre d'outils de Nexus, dans une fenêtre séparée que vous pouvez laisser ouverte à côté de la fenêtre principale.

Il sert à :

- **organiser** les données : créer une base, des patients, des sessions ;
- **choisir où sont enregistrées** les nouvelles captures ;
- **ouvrir** un essai dans Nexus ;
- **décrire** les essais, sessions et patients (type d'essai, notes, assignation des plateformes de force…) ;
- **marquer** des essais pour les traiter en lot ou les comparer.

### Une hiérarchie à quatre niveaux

Les données sont rangées dans une arborescence fixe :

<div style="text-align:center;margin:1.5rem 0;">

{{< mermaid >}}
graph TD
  A[Base de données] --> B["Classification de patients (optionnelle)"]
  B --> C[Patient]
  A --> C
  C --> D[Session]
  D --> E[Essai statique]
  D --> F[Essai de marche 1]
  D --> G[Essai de marche 2]
{{< /mermaid >}}

</div>

| Niveau | Ce qu'il représente | Exemple |
|---|---|---|
| **Base de données** | l'ensemble de vos données, souvent une par laboratoire ou par projet | `GaitLab` |
| **Classification de patients** | un regroupement facultatif (pathologie, étude…) | `Paralysie cérébrale` |
| **Patient** | une personne. Ses informations (taille, poids…) sont saisies ici. | `Patient01` |
| **Session** | une visite au laboratoire : même jour, même pose de marqueurs | `2026-12-17 Pieds nus` |
| **Essai** | une capture : un statique, un passage de marche… | `Walk03` |

La règle d'or : **une session = une pose de marqueurs**. Si vous retirez et reposez les marqueurs, ou si vous passez de pieds nus à orthèses avec un nouveau statique, créez une nouvelle session.

### Ce qu'il y a sur le disque

Eclipse ne stocke rien dans une base de données cachée : chaque nœud de l'arborescence est un **dossier Windows**, et chaque niveau possède un fichier `.enf` (*Eclipse Node File*) qui le décrit. Une session ressemble à ceci :

```text
GaitLab\
└── Patient01\
    ├── Patient01.Patient.enf
    └── Session 1\
        ├── Session 1.Session.enf
        ├── Patient01.vsk
        ├── Static.Trial.enf
        ├── Static.c3d
        ├── Static.x1d / .x2d / .xcp / .system ...
        ├── Walk03.Trial.enf
        ├── Walk03.c3d
        └── Walk03.x1d / .x2d / .xcp / .system ...
```

Un essai n'est donc pas un fichier mais un **groupe de fichiers qui partagent le même nom** : les données brutes des caméras (`.x1d`, `.x2d`), la calibration (`.xcp`), la configuration du système, le `.c3d` une fois l'essai traité et enregistré, et le `.Trial.enf` qui le fait apparaître dans Eclipse. Un c3d copié dans un dossier sans son `.Trial.enf` n'apparaît pas dans Eclipse.

Un `.enf` est un simple fichier texte, lisible avec le Bloc-notes :

```ini
[Node Information]
TYPE=TRIAL
[TRIAL_INFO]
CREATIONDATEANDTIME=2019,6,5,9,38,6
SUBJECTS=Colton
FP1=Left
FP2=Invalid
```

C'est là qu'Eclipse range tout ce que vous saisissez dans ses colonnes : notes, description, assignation des plateformes (`FP1`, `FP2`…), et les champs que vous ajoutez vous-même.

### Démarrer une séance de capture

1. **Ouvrir ou créer la base.** Dans Eclipse, ouvrez la base existante, ou créez-en une nouvelle en choisissant son dossier. Une seule base est ouverte à la fois.
2. **Créer le patient.** Sélectionnez la base (ou une classification) et créez un nouveau patient. Donnez-lui un nom anonymisé, sans accents ni caractères spéciaux.
3. **Créer la session.** Sélectionnez le patient et créez une session, nommée de façon explicite (date, condition).
4. **Rendre la session active.** Les nouvelles captures sont enregistrées dans la session active. Avant la première capture, vérifiez dans le panneau *Capture* de Nexus le dossier d'enregistrement : c'est la source d'erreur la plus fréquente (les essais du patient B se retrouvent dans la session du patient A).
5. **Capturer.** Chaque capture crée un nouvel essai dans la session, visible aussitôt dans Eclipse.

{{< notice "tip" >}}
Renseignez les informations du patient (taille, poids, longueurs de jambe…) au niveau du nœud *Patient* ou dans les *Subject Parameters* de Nexus, avant de lancer le modèle. Une erreur à ce stade fausse toute la cinématique et la cinétique.
{{< /notice >}}

### Travailler avec les essais

- **Ouvrir un essai** : double-cliquez dessus. Nexus le charge dans son espace de travail. Pensez à enregistrer l'essai en cours avant d'en ouvrir un autre.
- **Décrire un essai** : cliquez dans une cellule de la ligne de l'essai (notes, description, plateformes…) pour la modifier. La valeur est écrite dans le `.Trial.enf`.
- **Renommer un essai** : faites-le **depuis Eclipse**, qui renomme tous les fichiers du groupe ensemble. Dans l'explorateur Windows, vous renommeriez un seul fichier et casseriez l'essai.
- **Supprimer un essai raté** : supprimez-le depuis Eclipse, qui retire tous ses fichiers. Mieux encore, gardez-le et indiquez dans les notes pourquoi il n'est pas exploitable.

### Marquer des essais

À côté de chaque nœud, Eclipse propose une **case de marquage**. Marquer un essai ne le modifie pas : cela le désigne pour une opération ultérieure, par exemple traiter plusieurs essais en lot avec un pipeline, ou les comparer.

Les marques sont enregistrées dans le fichier `C:\Users\Public\Documents\Vicon\Eclipse\CurrentlyMarkedNodes.xml`. C'est ce fichier que lit pyCGM2 : les commandes de graphiques **Normalized**, **STP** et **MAP** utilisent les essais marqués s'il y en a, et les graphiques **Comparison** demandent exactement **deux** essais marqués (voir [les graphiques de marche]({{< relref "/NexusQualisys/Vicon Apps/2CommandLines/Gait Plots" >}})).

{{< notice "warning" >}}
Les marques persistent d'une session à l'autre, et même après la fermeture de Nexus. Si un graphique pyCGM2 trace un essai inattendu, c'est presque toujours une marque oubliée : **démarquez tout** après chaque utilisation.
{{< /notice >}}

### Les bonnes pratiques

- **Ne manipulez pas les dossiers dans l'explorateur pendant que Nexus est ouvert.** Déplacer, renommer ou supprimer des fichiers sous les pieds d'Eclipse désynchronise l'affichage. Fermez Nexus d'abord, ou passez par Eclipse.
- **Copiez une session en entier**, dossier complet, jamais un c3d isolé : les `.enf`, le `.vsk` et la calibration font partie des données.
- **Évitez les accents et les caractères spéciaux** dans les noms et les notes. Certains outils, pyCGM2 compris, peuvent échouer à lire un `.enf` mal encodé.
- **Sauvegardez la base** régulièrement : c'est un dossier, un simple outil de synchronisation suffit.
- **Une base par projet** si vos données doivent rester séparées (étude clinique, données de recherche anonymisées).

### Interagir avec Eclipse depuis pyCGM2

Eclipse ne fournit pas d'API : il n'y a pas de fonction Nexus pour « lire la colonne Notes ». Mais comme tout ce qu'il affiche vient des fichiers `.enf` et du fichier des marques, il suffit de lire et d'écrire ces fichiers. C'est ce que fait le module `pyCGM2.Nexus.eclipse`, sans même que Nexus soit ouvert.

<div style="text-align:center;margin:1.5rem 0;">

{{< mermaid >}}
graph LR
  A[Fichier .enf] -- "XxxEnfReader(path, enf)" --> B[objet reader]
  B -- "get / getXxxInfos" --> C[valeurs Python]
  B -- "set / remove" --> B
  B -- save --> A
  D[CurrentlyMarkedNodes.xml] -- getCurrentMarkedNodes --> E["liste [dossier, fichier]"]
{{< /mermaid >}}

</div>

Trois classes correspondent aux trois niveaux, chacune liée à une section du fichier :

| Classe | Fichier | Section lue et écrite |
|---|---|---|
| `PatientEnfReader` | `<patient>.Patient.enf` | `[SUBJECT_INFO]` |
| `SessionEnfReader` | `<session>.Session.enf` | `[SESSION_INFO]` |
| `TrialEnfReader` | `<essai>.Trial.enf` | `[TRIAL_INFO]` |

Toutes s'utilisent de la même façon : on **ouvre** le fichier, on **lit** avec `get`, on **modifie** avec `set` ou `remove`, et on **sauve** avec `save`.

#### Trouver les fichiers

`getEnfFiles(dossier, type)` cherche les `.enf` d'un dossier. Pour une session ou un patient, elle renvoie **un** nom de fichier (et lève une erreur s'il y en a deux, signe d'une base mal configurée). Pour les essais, elle renvoie la **liste** des `.Trial.enf`.

Le `.Patient.enf` est dans le dossier du patient, donc le dossier **parent** de la session :

```python
import os
from pyCGM2 import enums
from pyCGM2.Nexus import eclipse

session_path = "C:\\data\\GaitLab\\Patient01\\Session 1\\"
patient_path = os.path.abspath(os.path.join(session_path, os.pardir)) + "\\"

patientEnf = eclipse.getEnfFiles(patient_path, enums.EclipseType.Patient)
sessionEnf = eclipse.getEnfFiles(session_path, enums.EclipseType.Session)
trialEnfs  = eclipse.getEnfFiles(session_path, enums.EclipseType.Trial)
```

{{< notice "warning" >}}
Les readers construisent le chemin complet par simple concaténation `path + enfFile`. Le dossier doit donc **se terminer par un séparateur** (`\\`), sinon le fichier n'est pas trouvé.
{{< /notice >}}

#### Lire

```python
patient = eclipse.PatientEnfReader(patient_path, patientEnf)
session = eclipse.SessionEnfReader(session_path, sessionEnf)

print(patient.get("PatientID"))
print(session.get("CREATIONDATEANDTIME"))   # "2026,12,17,9,38,6"

for enf in trialEnfs:
    trial = eclipse.TrialEnfReader(session_path, enf)
    print(enf, trial.get("FP1"), trial.get("FP2"), trial.getC3d(), trial.isC3dExist())

# toute la section d'un coup, sous forme de dictionnaire
infos = trial.getTrialInfos()   # getPatientInfos() / getSessionInfos() pour les autres niveaux
```

Quelques règles à connaître :

- Les **noms de champs respectent la casse** : `get("FP1")` fonctionne, `get("fp1")` renvoie `None`.
- `get` renvoie `None` si le champ n'existe pas, ce qui permet de tester sa présence.
- Les valeurs sont converties à la lecture : `true`/`false` deviennent les booléens `True`/`False`, une valeur vide devient `None` (ainsi que le texte `None` pour un essai). Tout le reste reste une **chaîne** : convertissez vous-même les nombres, par exemple `float(session.get("Age"))`.
- Les champs que vous ajoutez comme colonnes dans Eclipse se lisent exactement comme les champs standard. Le *flow* de pyCGM2 s'appuie ainsi sur des champs personnalisés : `TrialType` (`Static`, `Motion`…), `CalibID`, `LeftFlatFoot`, `RightFlatFoot`, `PatientID`, `SessionID`, `Age`.

Pour partir d'un c3d plutôt que d'un `.enf`, `getC3d_enfTrialMetadata` renvoie directement les informations de l'essai associé :

```python
name, infos = eclipse.getC3d_enfTrialMetadata(session_path, "Walk03.c3d")
# infos vaut None (avec un avertissement) si Walk03.Trial.enf n'existe pas
```

#### Écrire

`set(champ, valeur)` modifie un champ, ou le **crée** s'il n'existe pas. `remove(champ)` le supprime et renvoie `True` s'il existait.

```python
trial = eclipse.TrialEnfReader(session_path, "Walk03.Trial.enf")

trial.set("TrialType", "Motion")
trial.set("Notes", "pieds nus, vitesse spontanee")
trial.remove("OldField")
```

{{< notice "warning" >}}
La valeur doit être une **chaîne de caractères**. Écrivez `trial.set("CalibID", "1")` et non `trial.set("CalibID", 1)`, et `"true"` plutôt que `True`.
{{< /notice >}}

Les plateformes de force ont leurs propres fonctions sur `TrialEnfReader`. `setForcePlates` prend une lettre par plateforme : `L` (gauche), `R` (droite), `X` (invalide), `A` (auto).

```python
trial.setForcePlates("LRX")   # FP1=Left, FP2=Right, FP3=Invalid
print(trial.getForcePlateAssigment())   # "LRX" (lit aussi le c3d pour compter les plateformes)
```

#### Sauver

Rien n'est écrit sur le disque tant que vous n'appelez pas `save()` :

```python
trial.save()
```

`save()` réécrit **tout le fichier** au format d'Eclipse (`clé=valeur`, sans espaces), en gardant la casse des champs. Les sections que le reader ne gère pas, comme `[Node Information]`, sont conservées.

{{< notice "warning" >}}
Fermez Nexus avant d'écrire dans des `.enf` depuis un script : si Eclipse réécrit le même fichier pendant ce temps (une cellule modifiée, un essai enregistré), l'une des deux versions écrase l'autre. Rouvrez ensuite la base pour voir les nouvelles valeurs. Et faites une copie de la session avant de lancer un script qui modifie toute une base.
{{< /notice >}}

#### Lire les essais marqués

Les marques ne sont pas dans les `.enf` mais dans `CurrentlyMarkedNodes.xml`. Deux fonctions le lisent :

```python
nodes = eclipse.getCurrentMarkedNodes()   # [["C:\\...\\Session 1\\", "Walk03.Trial.enf"], ...] ou None
names = eclipse.getCurrentMarkedEnfs()    # ["Walk03.Trial.enf", ...] ou None

if nodes is None:
    print("aucun essai marqué")
else:
    for folder, enf in nodes:
        c3d = enf.replace(".Trial.enf", ".c3d")
        trial = eclipse.TrialEnfReader(folder, enf)
        print(folder, c3d, trial.get("TrialType"))
```

Chaque nœud marqué est donné par son dossier et son **`.Trial.enf`** : remplacez l'extension pour obtenir le c3d, ou ouvrez directement l'`.enf` avec `TrialEnfReader`. Les deux fonctions renvoient `None` quand rien n'est marqué : testez toujours ce cas. C'est exactement ce que font les commandes de graphiques de pyCGM2 avant de choisir entre l'essai chargé dans Nexus et les essais marqués. La lecture du XML demande le paquet `beautifulsoup4` et `lxml`, tous deux présents dans l'environnement conda de pyCGM2 (`environment.yml`). Le module ne fait que **lire** les marques : pour marquer ou démarquer, passez par Eclipse.

#### Un exemple complet

Le script suivant prépare une session pour le *flow* de pyCGM2 : il renseigne le type de chaque essai d'après son nom, assigne les plateformes des essais de marche, puis affiche un récapitulatif.

```python
"""Fill TrialType and force plates of every trial of an Eclipse session."""
from pyCGM2 import enums
from pyCGM2.Nexus import eclipse

SESSION = "C:\\data\\GaitLab\\Patient01\\Session 1\\"

for enf in eclipse.getEnfFiles(SESSION, enums.EclipseType.Trial):
    trial = eclipse.TrialEnfReader(SESSION, enf)

    if enf.lower().startswith("static"):
        trial.set("TrialType", "Static")
    else:
        trial.set("TrialType", "Motion")
        if trial.get("FP1") is None:      # ne pas écraser une assignation existante
            trial.setForcePlates("LR")

    trial.save()
    print(f"{enf:30} {trial.get('TrialType'):8} c3d: {trial.isC3dExist()}")
```

Lancez-le Nexus fermé, puis rouvrez la base : les colonnes correspondantes sont remplies dans Eclipse.
