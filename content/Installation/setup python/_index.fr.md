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

### 1. Télécharger l'installateur

1. Allez sur [anaconda.com/download](https://www.anaconda.com/download).
2. Dans le bloc **Build With Python**, sélectionnez **Miniconda**, puis cliquez sur **Get Started With Miniconda**. Aucune inscription n'est nécessaire.

   {{< fig src="miniconda-download-page.jpg" alt="Page de téléchargement d'anaconda.com avec Miniconda sélectionné" caption="Sélectionnez Miniconda, puis cliquez sur Get Started With Miniconda." >}}

3. Sur la page **Choose Your Download**, gardez l'onglet **Windows** et, sous **Miniconda**, cliquez sur **Windows 64-bit (x86_64) graphical installer**. Ne choisissez l'installateur *arm64* que si votre PC a un processeur Arm (ex. Snapdragon X).

   {{< fig src="miniconda-choose-installer.jpg" alt="Page Choose Your Download, colonne Miniconda" caption="Téléchargez l'installateur graphique Windows 64-bit (x86_64) dans la colonne Miniconda." >}}

### 2. Lancer l'installateur

1. Double-cliquez sur le fichier `.exe` téléchargé (dossier *Téléchargements*).
2. Acceptez la licence (**I Agree**).
3. Choisissez **Just Me (Recommended)** : aucun droit administrateur n'est nécessaire.
4. Gardez le dossier de destination proposé (évitez les chemins avec espaces ou caractères spéciaux).
5. Dans les options avancées, gardez les valeurs par défaut : **Create shortcuts** coché, **Add Miniconda3 to my PATH** *décoché*.
6. Cliquez sur **Install**, puis **Next** et **Finish**.

{{< notice "note" >}}
Miniconda installe un python récent dans son environnement `base`. Ce n'est pas un problème : pyCGM2 s'installe dans un environnement dédié en python 3.10 ou 3.11, créé à la page suivante.
{{< /notice >}}

### 3. Vérifier l'installation

Ouvrez le menu Démarrer et tapez **Anaconda Prompt** : la console **Anaconda Prompt (miniconda3)** est celle qui servira à lancer les commandes pyCGM2.

{{< fig src="anacondaConsole.png" alt="Anaconda Prompt dans le menu Démarrer" caption="L'Anaconda Prompt (miniconda) dans le menu Démarrer." >}}

L'invite commence par `(base)`, ce qui indique que conda est actif. Vous pouvez le vérifier avec :

```
conda --version
```

## Pour se former à Python

- [learning python for biomechanics](https://kineticstoolkit.uqam.ca/doc/python_intro.html), écrit par Félix Chénier (UQAM, Montréal).

## Étape suivante

➡️ [Installer pyCGM2]({{< relref "/Installation/pycgm2_installation" >}}).
