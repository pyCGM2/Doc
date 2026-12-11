---
title: "Change the default EMG configuration"
#date: 2021-12-28T11:02:05+06:00
icon: "ti-credit-card" # themify icon pack : https://themify.me/themify-icons
description: ""
# type dont remove or customize
weight: 4
---

{{< notice "info" >}}
**In short:** put an `emg.settings` file in your data folder and edit it: pyCGM2 uses it instead of the default file. `pyCGM2 SETTINGS RemoteEmg` does the copy for you.
{{< /notice >}}

The EMG configuration is stored in the file `emg.settings`. The default file is in the folder `pyCGM2/Settings` of your pyCGM2 installation. It predefines 16 EMG channels:

<details>
<summary>Show the default configuration</summary>

| EMG channel | Muscle | Side |
|:-:|:-:|:-:|
| EMG1 | rectus femoris | Left |
| EMG2 | rectus femoris | Right |
| EMG3 | vastus lateralis | Left |
| EMG4 | vastus lateralis | Right |
| EMG5 | semitendinosus | Left |
| EMG6 | semitendinosus | Right |
| EMG7 | tibialis anterior | Left |
| EMG8 | tibialis anterior | Right |
| EMG9 | soleus | Left |
| EMG10 | soleus | Right |
| EMG11 to EMG16 | not set | |

</details>

### For one session

1. Copy `emg.settings` into the data folder of the session. With Nexus open and a trial of the session loaded, the command below does it, then opens the file (without Nexus, a dialog asks for the folder):
   ```bash
   pyCGM2 SETTINGS RemoteEmg
   ```
2. Edit the file. For instance, if EMG1 and EMG2 are placed on the gluteus medius rather than the rectus femoris:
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

The meaning of each item and the list of `NormalActivity` labels are given on the [EMG page of the API section]({{< relref "/API/Gait Applications/GaitEmg" >}}).

### For all sessions

Edit the `emg.settings` file of the default folder (to display this folder, type `python -c "import pyCGM2; print(pyCGM2.PYCGM2_SETTINGS_FOLDER)"`).

{{< notice "warning" >}}
This changes the EMG configuration of **every** session that has no `emg.settings` file of its own. Reinstalling or updating pyCGM2 may restore the default file.
{{< /notice >}}
