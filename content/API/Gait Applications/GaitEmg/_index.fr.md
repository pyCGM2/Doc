---
title: "Travailler avec l'EMG"
#date: 2018-12-28T11:02:05+06:00
icon: "ti-credit-card" # themify icon pack : https://themify.me/themify-icons
description:
# type dont remove or customize
type :
weight: 4
---

{{< notice "info" >}}
**En bref :** décrivez vos voies EMG dans `emg.settings`, traitez-les avec `emg.processEMG`, puis tracez soit les signaux temporels, soit les enveloppes normalisées sur le cycle.
{{< /notice >}}

## 1. Configurer les voies EMG

pyCGM2 lit la configuration EMG de votre recueil dans le fichier `emg.settings`. Par défaut, il utilise le fichier du dossier `pyCGM2/Settings`. En voici un extrait :

```yaml
CHANNELS:
    Voltage.EMG1 :
        Muscle : RECFEM
        Context : Left
        NormalActivity : RECFEM

    Voltage.EMG2 :
        Muscle : RECFEM
        Context : Right
        NormalActivity : RECFEM
    ...
    Voltage.EMG16 :
        Muscle :
        Context :
        NormalActivity :
```

16 voies sont prédéfinies, nommées `Voltage.EMG1` à `Voltage.EMG16`. Ces noms doivent correspondre aux labels analogiques de vos fichiers c3d. Chaque voie a trois éléments :

| Élément | Contenu |
|---|---|
| `Muscle` | label du muscle, texte libre |
| `Context` | côté du muscle, `Left` ou `Right` |
| `NormalActivity` | muscle dont l'activité normale est tracée en arrière-plan, à choisir dans la liste ci-dessous |

{{< collapse "Liste des labels NormalActivity" >}}
ADDBRE, ADDLON, ADDMAG, BICFEM, CALF, EXTDIGLON, EXTHALLON, FLEDIGLON, FLEHALLON, GASTRO, GLUMAX, GLUMED, GLUMIN, GRACIL, HAMSTR, HIPABD, HIPADD, HIPEXT, HIPFLE, ILIACU, ILIOPS, LATHAM, LATQUA, MEDHAM, MEDQUA, PERBRE, PERLON, POPLIT, RECFEM, SARTOR, SEMIME, SEMITE, SOLEUS, TENFACLAT, TIBANT, TIBPOS, VASINT, VASLAT, VASMEDLON, VASMEDOBL
{{< /collapse >}}

{{< notice "tip" >}}
Modifiez le fichier `emg.settings` de `pyCGM2/Settings` pour définir votre routine EMG habituelle. Si un recueil ne la suit pas, copiez `emg.settings` dans le dossier des données et modifiez la copie : pyCGM2 utilise en priorité le fichier du dossier des données.
{{< /notice >}}

## 2. Tracer l'EMG redressé

Ce script trace les signaux EMG temporels d'un essai.

```python
from pyCGM2.Lib import plot
from pyCGM2.Lib import emg

# données
DATA_PATH = "C:\\myPATH\\"
trialNames = ["03367_05136_20200604-GBNNN-VDEF-01.c3d"]

# chargement du gestionnaire EMG (lit emg.settings)
emgManager = emg.loadEmg(DATA_PATH)

# traitement des voies EMG
emg.processEMG(DATA_PATH, trialNames, emgManager.getChannels(),
    highPassFrequencies=[20,200],
    envelopFrequency=6.0)

# graphique
plot.plotTemporalEMG(DATA_PATH, trialNames[0],
        rectify = True)
```

## 3. Tracer les enveloppes EMG normalisées

Au lieu des signaux temporels, ce script trace les enveloppes EMG normalisées sur le cycle de marche. Il nécessite des événements de marche et une instance `analysis` (voir [Traiter vos données de marche]({{< relref "/API/Gait Applications/gaitProcessing" >}})).

```python
from pyCGM2.Lib import plot
from pyCGM2.Lib import emg
from pyCGM2.Lib import analysis

# données
DATA_PATH = "C:\\myPATH\\"
trialNames = ["03367_05136_20200604-GBNNN-VDEF-01.c3d", "03367_05136_20200604-GBNNN-VDEF-02.c3d"]

# gestionnaire EMG
emgManager = emg.loadEmg(DATA_PATH)

# traitement des voies EMG
emg.processEMG(DATA_PATH, trialNames, emgManager.getChannels(),
    highPassFrequencies=[20,200],
    envelopFrequency=6.0)

# construction de l'instance analysis
analysisInstance = analysis.makeAnalysis(DATA_PATH,
                    trialNames,
                    emgChannels = emgManager.getChannels())

# panneaux descriptif et de consistance
plot.plotDescriptiveEnvelopEMGpanel(DATA_PATH,analysisInstance)
plot.plotConsistencyEnvelopEMGpanel(DATA_PATH,analysisInstance)
```

{{< notice "note" >}}
`highPassFrequencies` fixe les bornes du filtre passe-bande et `envelopFrequency` la fréquence de coupure du filtre passe-bas de l'enveloppe.
{{< /notice >}}

### Retour à

[Utiliser l'API]({{< relref "/API" >}}) ←
