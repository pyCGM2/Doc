---
title: "Modifier les réglages CGM par défaut"
#date: 2021-12-28T11:02:05+06:00
icon: "ti-credit-card" # themify icon pack : https://themify.me/themify-icons
description: ""
# type dont remove or customize
weight: 3
---

{{< notice "info" >}}
**En bref :** copiez le fichier de réglages du modèle dans votre dossier de données et modifiez la copie : pyCGM2 l'utilise à la place du fichier par défaut. Ne modifiez le fichier par défaut que pour changer les réglages de toutes les sessions.
{{< /notice >}}

Chaque modèle a un fichier de réglages, lu par les commandes de calibration et de fitting :

| Modèle | Fichier de réglages |
|---|---|
| CGM1.0 | `CGM1-pyCGM2.settings` |
| CGM1.1 | `CGM1_1-pyCGM2.settings` |
| CGM2.1 à CGM2.5 | `CGM2_1-pyCGM2.settings` ... `CGM2_5-pyCGM2.settings` |

Les fichiers par défaut sont dans le dossier `pyCGM2/Settings` de votre installation de pyCGM2. Pour afficher ce dossier, tapez :

```bash
python -c "import pyCGM2; print(pyCGM2.PYCGM2_SETTINGS_FOLDER)"
```

Quand une commande s'exécute, pyCGM2 cherche d'abord le fichier de réglages dans le **dossier de données** de l'essai, puis dans le dossier par défaut.

### Pour une session

1. Copiez le fichier de réglages de votre modèle, par ex. `CGM2_3-pyCGM2.settings`, du dossier par défaut vers le dossier de données de la session.
2. Modifiez la copie avec un éditeur de texte. Par exemple, pour désactiver les options pied plat de la calibration :
   ```yaml
   Calibration:
       HJC:
           Left: Hara #[string](choice: Hara only)
           Right: Hara
       Left flat foot: 0 #[integer](choice: 0 or 1)
       Right flat foot: 0
       Head flat : 0
   ```
3. Lancez les commandes comme d'habitude, par ex. `pyCGM2 NEXUS CGM2.3 Calibration` : elles lisent le fichier du dossier de données.

{{< notice "tip" >}}
Pour un seul traitement, les arguments de la ligne de commande sont plus simples, par ex. `pyCGM2 NEXUS CGM2.3 Calibration -l 0 -r 0` (voir la [référence des arguments]({{< relref "/NexusQualisys/Vicon Apps/3argumentReferences" >}})).
{{< /notice >}}

### Pour toutes les sessions

Modifiez le fichier du dossier par défaut.

{{< notice "warning" >}}
Cela change les réglages de **toutes** les sessions qui n'ont pas leur propre fichier de réglages. Réinstaller ou mettre à jour pyCGM2 peut rétablir le fichier par défaut.
{{< /notice >}}
