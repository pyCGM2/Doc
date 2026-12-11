---
title: "CGM1.0"
#date: 2021-12-28T11:02:05+06:00
icon: "ti-credit-card" # themify icon pack : https://themify.me/themify-icons
description: ""
# type dont remove or customize
weight: 1
---

{{< notice "info" >}}
**En bref** – Un clone en Python du Plug-in Gait (PiG) de Vicon. Il produit les mêmes sorties, sous les mêmes noms de variables, pour que chacun puisse vérifier l'équivalence par lui-même.
{{< /notice >}}

Le point de départ de ce projet a été de créer un clone du CGM actuel en Python. Vicon étant partenaire, le clone reproduit la version actuelle du PiG, et la première implémentation est conçue pour fonctionner dans la suite logicielle Vicon ([Nexus](https://www.vicon.com/products/software/nexus) et [Polygon](https://www.vicon.com/products/software/polygon)).

Il y a trois raisons principales de développer et de diffuser ce modèle :

- comme exercice d'apprentissage ;
- pour familiariser les utilisateurs avec l'exécution d'opérations Python dans Nexus, en préparation des futurs modèles ;
- pour permettre aux utilisateurs de vérifier par eux-mêmes que les modèles donnent des sorties identiques aux alternatives existantes (le PiG en premier lieu).

Il doit être possible de calibrer le modèle à partir des données d'un essai statique, puis de suivre des données de marche (ou autres) exactement comme le PiG le fait actuellement dans le pipeline Nexus (le code détecte quelle variante du modèle utiliser selon les mesures du sujet saisies et les trajectoires détectées dans les fichiers .c3d).

Les modèles écrivent leurs sorties dans le fichier .c3d avec les mêmes noms de variables que le PiG. À l'exécution, ils génèrent automatiquement les graphiques de marche des sorties (superposés aux données existantes s'il y en a).

### Jeu de marqueurs

{{< fig src="CGM1_markerset.png" alt="CGM1.0 marker set" caption="Jeu de marqueurs du CGM1.0." >}}

{{< cgm-markers >}}

### Paramètres anthropométriques

{{< cgm-anthropometrics >}}
