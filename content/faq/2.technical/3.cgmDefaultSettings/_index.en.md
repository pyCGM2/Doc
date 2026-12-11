---
title: "Change the default CGM settings"
#date: 2021-12-28T11:02:05+06:00
icon: "ti-credit-card" # themify icon pack : https://themify.me/themify-icons
description: ""
# type dont remove or customize
weight: 3
---

{{< notice "info" >}}
**In short:** copy the settings file of the model into your data folder and edit the copy: pyCGM2 uses it instead of the default file. Edit the default file only to change the settings of all sessions.
{{< /notice >}}

Each model has a settings file, read by the calibration and fitting commands:

| Model | Settings file |
|---|---|
| CGM1.0 | `CGM1-pyCGM2.settings` |
| CGM1.1 | `CGM1_1-pyCGM2.settings` |
| CGM2.1 to CGM2.5 | `CGM2_1-pyCGM2.settings` ... `CGM2_5-pyCGM2.settings` |

The default files are in the folder `pyCGM2/Settings` of your pyCGM2 installation. To display this folder, type:

```bash
python -c "import pyCGM2; print(pyCGM2.PYCGM2_SETTINGS_FOLDER)"
```

When a command runs, pyCGM2 first looks for the settings file in the **data folder** of the trial, then in the default folder.

### For one session

1. Copy the settings file of your model, e.g. `CGM2_3-pyCGM2.settings`, from the default folder into the data folder of the session.
2. Edit the copy with a text editor. For instance, to disable the flat foot options of the calibration:
   ```yaml
   Calibration:
       HJC:
           Left: Hara #[string](choice: Hara only)
           Right: Hara
       Left flat foot: 0 #[integer](choice: 0 or 1)
       Right flat foot: 0
       Head flat : 0
   ```
3. Run the commands as usual, e.g. `pyCGM2 NEXUS CGM2.3 Calibration`: they read the file of the data folder.

{{< notice "tip" >}}
For a single run, the command-line arguments are simpler, e.g. `pyCGM2 NEXUS CGM2.3 Calibration -l 0 -r 0` (see the [argument reference]({{< relref "/NexusQualisys/Vicon Apps/3argumentReferences" >}})).
{{< /notice >}}

### For all sessions

Edit the file of the default folder.

{{< notice "warning" >}}
This changes the settings of **every** session that has no settings file of its own. Reinstalling or updating pyCGM2 may restore the default file.
{{< /notice >}}
