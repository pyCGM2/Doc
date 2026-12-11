---
title: "Modifier la configuration EMG par défaut"
#date: 2021-12-28T11:02:05+06:00
icon: "ti-credit-card" # themify icon pack : https://themify.me/themify-icons
description: ""
# type dont remove or customize
weight: 4
---

{{< notice "info" >}}
**En bref :** placez un fichier `emg.settings` dans votre dossier de données et modifiez-le : pyCGM2 l'utilise à la place du fichier par défaut. `pyCGM2 SETTINGS RemoteEmg` fait la copie pour vous.
{{< /notice >}}

La configuration EMG est enregistrée dans le fichier `emg.settings`. Le fichier par défaut est dans le dossier `pyCGM2/Settings` de votre installation de pyCGM2. Il prédéfinit 16 voies EMG :

<details>
<summary>Afficher la configuration par défaut</summary>

| Voie EMG | Muscle | Côté |
|:-:|:-:|:-:|
| EMG1 | droit fémoral | Gauche |
| EMG2 | droit fémoral | Droit |
| EMG3 | vaste latéral | Gauche |
| EMG4 | vaste latéral | Droit |
| EMG5 | semi-tendineux | Gauche |
| EMG6 | semi-tendineux | Droit |
| EMG7 | tibial antérieur | Gauche |
| EMG8 | tibial antérieur | Droit |
| EMG9 | soléaire | Gauche |
| EMG10 | soléaire | Droit |
| EMG11 à EMG16 | non défini | |

</details>

### Pour une session

1. Copiez `emg.settings` dans le dossier de données de la session. Avec Nexus ouvert et un essai de la session chargé, la commande ci-dessous le fait, puis ouvre le fichier (sans Nexus, une boîte de dialogue demande le dossier) :
   ```bash
   pyCGM2 SETTINGS RemoteEmg
   ```
2. Modifiez le fichier. Par exemple, si EMG1 et EMG2 sont placés sur le moyen fessier plutôt que sur le droit fémoral :
   ```yaml
   CHANNELS:
       Voltage.EMG1 :
           Muscle : GLUMED
           Context : Left
           NormalActivity : GLUMED

       Voltage.EMG2 :
           Muscle : GLUMED
           Context : Right
           NormalActivity : GLUMED
   ```

La signification de chaque élément et la liste des labels `NormalActivity` sont données sur la [page EMG de la section API]({{< relref "/API/Gait Applications/GaitEmg" >}}).

### Pour toutes les sessions

Modifiez le fichier `emg.settings` du dossier par défaut (pour afficher ce dossier, tapez `python -c "import pyCGM2; print(pyCGM2.PYCGM2_SETTINGS_FOLDER)"`).

{{< notice "warning" >}}
Cela change la configuration EMG de **toutes** les sessions qui n'ont pas leur propre fichier `emg.settings`. Réinstaller ou mettre à jour pyCGM2 peut rétablir le fichier par défaut.
{{< /notice >}}
