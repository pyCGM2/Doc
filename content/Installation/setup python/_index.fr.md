---
title: "Installer python"
#date: 2021-12-28T11:02:05+06:00
icon: "ti-credit-card" # themify icon pack : https://themify.me/themify-icons
description: ""
# type dont remove or customize
weight: 1
---

{{< install-steps current="1" >}}

{{< notice "info" >}}
pyCGM2 5.0 nécessite **python 3.10 ou python 3.11** et fonctionne sous **Microsoft Windows**.
{{< /notice >}}

Nous recommandons d'abord d'installer la distribution python **Miniconda**. Un environnement conda est **obligatoire** : pyCGM2 dépend de btk et d'OpenSim, qui sont distribués via conda. Vous créerez cet environnement à la [page suivante]({{< relref "/Installation/pycgm2_installation" >}}).

## Installation de Miniconda

1. Allez sur la [page de téléchargement](https://docs.conda.io/en/latest/miniconda.html) de Miniconda.
2. Téléchargez l'un des derniers installateurs Python 3 pour Windows 64 bits.

   {{< fig src="miniconda-installation.jpg" alt="Page de téléchargement de Miniconda" caption="La page de téléchargement de Miniconda." >}}

3. Lancez le fichier téléchargé et suivez l'installation avec les options par défaut.

Une fois l'installation terminée, le dossier **Anaconda-64 bits** apparaît dans le menu Démarrer. Il contient l'**Anaconda Prompt (miniconda)**, la console qui sert à lancer les commandes et scripts python.

{{< fig src="anacondaConsole.png" alt="Anaconda Prompt dans le menu Démarrer" caption="L'Anaconda Prompt (miniconda) dans le menu Démarrer." >}}

## Pour se former à Python

- [learning python for biomechanics](https://kineticstoolkit.uqam.ca/doc/python_intro.html), écrit par Félix Chénier (UQAM, Montréal).

## Étape suivante

➡️ [Installer pyCGM2]({{< relref "/Installation/pycgm2_installation" >}}).
