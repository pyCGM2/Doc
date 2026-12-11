---
title: "Nexus"
#date: 2021-12-28T11:02:05+06:00
icon: "ti-credit-card" # themify icon pack : https://themify.me/themify-icons
description: ""
# type dont remove or customize
weight: 2
---

{{< notice "warning" >}}
Cette page décrit <b>pyCGM2 5.0rc2</b>, installé dans votre propre environnement conda. Pour la version de pyCGM2 intégrée à Nexus, référez-vous à la documentation de Nexus.
{{< /notice >}}

pyCGM2 communique avec Vicon Nexus via l'API Python de Vicon (`viconnexusapi`) : chaque opération travaille sur l'essai **chargé dans Nexus** et sur le **sujet actif**, puis renvoie ses résultats (sorties du modèle, événements, trajectoires comblées) dans Nexus.

Si vous avez suivi les [instructions d'installation]({{< relref "/Installation/vicon nexus" >}}), vous disposez :

- des deux packages Vicon installés dans votre environnement pyCGM2 (`pyCGM2-setup_NexusPackages`),
- d'un pipeline pré-configuré, `pyCGM2-<environnement>-CGM23.Pipeline`, importé dans Nexus (`pyCGM2-generate_pyCGM2_Nexus`).

{{< fig src="nexus_CGM23_pipeline.JPG" alt="Pipeline CGM2.3 de pyCGM2 dans Nexus" caption="Le pipeline CGM2.3 pré-configuré de pyCGM2 dans Nexus." >}}

Il y a deux façons d'utiliser pyCGM2 avec Nexus :

{{< cards >}}
{{< card num="1" title="Depuis le pipeline Nexus" link="/NexusQualisys/Vicon Apps/1pipelines" badge="Sans rien taper" >}}Cochez les opérations et lancez le pipeline.{{< /card >}}
{{< card num="2" title="En ligne de commande" link="/NexusQualisys/Vicon Apps/2CommandLines" badge="Anaconda Prompt" >}}Tapez `pyCGM2 NEXUS ...` avec Nexus ouvert et votre essai chargé.{{< /card >}}
{{< card icon="ti-list" title="Référence des arguments" link="/NexusQualisys/Vicon Apps/3argumentReferences" badge="Référence" >}}Les arguments de chaque commande.{{< /card >}}
{{< /cards >}}

Les deux appellent le même code : une opération du pipeline est une commande `pyCGM2 NEXUS ...` dont les arguments sont écrits dans le champ *Script arguments*. La page [référence des arguments]({{< relref "/NexusQualisys/Vicon Apps/3argumentReferences" >}}) liste les arguments de chaque commande.
