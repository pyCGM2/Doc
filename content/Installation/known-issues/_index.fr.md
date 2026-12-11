---
title: "Problèmes connus"
#date: 2021-12-28T11:02:05+06:00
icon: "ti-credit-card" # themify icon pack : https://themify.me/themify-icons
description: ""
# type dont remove or customize
weight: 5
---

Un problème pendant l'installation ? Trouvez votre symptôme ci-dessous et cliquez dessus pour voir la solution.

{{< notice "warning" >}}
Si vous rencontrez un autre problème, signalez-le sur la [page des issues GitHub](https://github.com/pyCGM2/pyCGM2/issues).
{{< /notice >}}

### Erreurs SSL

{{< collapse "Erreur SSL avec la commande conda" >}}
La commande `conda` peut renvoyer une **erreur SSL**. Vous pouvez désactiver la vérification SSL de `conda` :

* ouvrez le **miniconda prompt**,
* tapez `conda config --set ssl_verify False`.

Si votre réseau bloque anaconda.org lui-même (inspection SSL par un proxy sécurisé), installez pyCGM2 depuis un autre réseau.
{{< /collapse >}}

{{< collapse "Avertissement SSL avec la commande pip install" >}}
Derrière un proxy sécurisé, la commande `pip install -e . --no-deps` peut renvoyer un avertissement SSL.

Pour désactiver la vérification SSL lors de l'installation d'un package avec pip, ajoutez l'argument suivant à votre commande : `--trusted-host pypi.org --trusted-host files.pythonhosted.org`.

Par exemple :

* tapez `pip install -e . --no-deps --trusted-host pypi.org --trusted-host files.pythonhosted.org`
{{< /collapse >}}

### Vicon Nexus

{{< collapse "ModuleNotFoundError : viconnexusapi ou viconnexusutils" >}}
Cette erreur signifie que les deux packages fournis par Vicon ne sont pas installés dans votre environnement python : `pyCGM2-setup_NexusPackages` n'a pas été lancé, ou a échoué (voir [Vicon Nexus]({{< relref "/Installation/vicon nexus" >}})).

**Solution 1 : relancer la commande**

* ouvrez votre **miniconda prompt** en mode administrateur,
* activez votre environnement (par ex. `conda activate pycgm310`),
* tapez `pyCGM2-setup_NexusPackages`.

**Solution 2 : installer les packages à la main** (des droits administrateur peuvent être nécessaires : ouvrez la console miniconda en mode administrateur)

Ces packages se trouvent dans le dossier `C:\Program Files\Vicon\Nexus2.x\SDK\Win64\Python` (remplacez `Nexus2.x` par votre version de Nexus).

* ouvrez votre **miniconda prompt**,
* activez votre environnement (par ex. `conda activate pycgm310`),
* allez dans le dossier `C:\Program Files\Vicon\Nexus2.x\SDK\Win64\Python`,
* tapez `install_vicon_nexus_api.bat` puis `install_vicon_nexus_utils.bat`.

Les packages sont alors installés dans votre dossier site-packages (`\Miniconda3\envs\(nomEnvironnement)\Lib\site-packages`).
{{< /collapse >}}
