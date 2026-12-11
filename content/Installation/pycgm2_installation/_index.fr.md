---
title: "Installer pyCGM2"
#date: 2021-12-28T11:02:05+06:00
icon: "ti-credit-card" # themify icon pack : https://themify.me/themify-icons
description: ""
# type dont remove or customize
weight: 2
---

{{< install-steps current="2" >}}

{{< notice "info" >}}
pyCGM2 5.0 fonctionne avec **python 3.10 et python 3.11**.  
Le développement et les tests se font sous Python 3.10.
{{< /notice >}}

pyCGM2 s'installe de deux façons, selon votre besoin :

- **Mode utilisateur :**  
  recommandé si vous voulez simplement utiliser pyCGM2, sans modifier son code source. pyCGM2 est installé comme un package conda.

- **Mode développeur :**  
  à choisir si vous voulez contribuer à pyCGM2 ou modifier son code source. Vous téléchargez le code source et installez pyCGM2 en mode « éditable » : vos modifications sont prises en compte immédiatement.

Choisissez l'onglet adapté à votre usage et suivez ses étapes.

{{< tabs >}}
{{% tab "Mode utilisateur" %}}

1. **Ouvrez l'Anaconda Prompt (Miniconda)**  
   Il se trouve dans le menu Démarrer, ou en cherchant « Anaconda Prompt ».

2. **Créez un environnement virtuel Python 3.10**  
   La commande suivante crée un environnement nommé `pycgm310` :
   ```bash
   conda create --name pycgm310 python=3.10
   ```
   pyCGM2 fonctionnera ainsi dans un environnement isolé, avec la bonne version de Python.

3. **Activez le nouvel environnement**  
   ```bash
   conda activate pycgm310
   ```

4. **Installez pyCGM2 depuis le canal conda de pyCGM2**  
   ```bash
   conda install -c pyCGM2/label/rc -c opensim-org -c conda-forge pycgm2
   ```
   Le canal `pyCGM2/label/rc` contient les release candidates de pyCGM2. Les canaux `opensim-org` et `conda-forge` fournissent OpenSim, btk et les bibliothèques scientifiques dont pyCGM2 dépend.

pyCGM2 est alors disponible dans votre environnement.  
Le package installé se trouve dans :  
`CHEMIN_VERS_MINICONDA\envs\pycgm310\Lib\site-packages`

💡 **Astuce :** un environnement virtuel permet de garder vos projets Python organisés et d'éviter les conflits entre versions.

{{% /tab %}}
{{% tab "Mode développeur" %}}

1. **Téléchargez le code source de pyCGM2**  
   Deux possibilités :
   - téléchargez la [release v5.0rc2](https://github.com/pyCGM2/pyCGM2/releases) et décompressez-la,  
     **ou**
   - clonez la [branche master](https://github.com/pyCGM2/pyCGM2) depuis GitHub avec votre outil de gestion de version (GitHub Desktop, Sourcetree, etc.).

2. **Ouvrez l'Anaconda Prompt (Miniconda)**  
   Il se trouve dans le menu Démarrer, ou en cherchant « Anaconda Prompt ».

3. **Placez-vous dans le dossier pyCGM2**  
   Avec la commande `cd`, allez dans le dossier où vous avez téléchargé ou cloné pyCGM2 :
   ```bash
   cd chemin/vers/mon/dossier/pycgm2
   ```

4. **Créez l'environnement Python pré-configuré**  
   ```bash
   conda env create -f environment.yml
   ```
   Cette commande crée un environnement virtuel Python 3.10 nommé `pycgm310`, avec toutes les dépendances de pyCGM2.  
   Pour utiliser un autre nom :
   ```bash
   conda env create -f environment.yml -n nouveauNom
   ```

   {{< notice "info" >}}
   Cette commande peut prendre quelques minutes, le temps de vérifier la compatibilité de l'environnement fourni.
   {{< /notice >}}

5. **Activez l'environnement**  
   ```bash
   conda activate pycgm310
   ```

6. **Installez pyCGM2 en mode éditable**  
   ```bash
   pip install -e . --no-deps
   ```
   L'option `-e` (mode « éditable ») rend vos modifications du code source disponibles immédiatement dans l'environnement, sans réinstallation.

{{< notice "warning" >}}
N'oubliez pas `--no-deps`. Les dépendances de pyCGM2 viennent uniquement de conda (`environment.yml`) : btk et OpenSim sont compilés avec **numpy 1.25** (et **opensim 4.5.2**), et pip installerait une autre version de numpy qui les casserait.
{{< /notice >}}

{{< notice "warning" >}}
Si vous déplacez ou renommez le dossier de pyCGM2 après l'installation, Python ne le trouvera plus.
{{< /notice >}}

{{% /tab %}}
{{< /tabs >}}

### Configuration optionnelle

Certains chemins optionnels (moveck, dossier du laboratoire pour le flow, données de test) sont lus dans un fichier `pyCGM2/.env`. Il n'est utile que si vous utilisez ces fonctionnalités : un chemin moveck absent ne donne qu'un avertissement.

### Étape suivante

- **Utilisateurs de Vicon Nexus :** [connecter pyCGM2 à Nexus]({{< relref "/Installation/vicon nexus" >}}).
- **Utilisateurs de Qualisys QTM :** [configurer le projet QTM pyCGM2]({{< relref "/Installation/qualisys qtm" >}}).
