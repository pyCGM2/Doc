---
title: "Rehab-DB & Companions"
description: "Base de données clinique et interfaces de traitement construites sur pyCGM2"
weight: 1
---

Cette page présente les outils qui intègrent pyCGM2 à la routine clinique quotidienne du pôle MPR du CHU de Nantes.

{{< notice "note" >}}
  Ces outils sont développés en interne et ne sont pas diffusés publiquement. Ils peuvent être présentés sur demande à fabien.leboeuf@chu-nantes.fr.
{{< /notice >}}

## Rehab-DB

Rehab-DB est une application web, hébergée sur le réseau du CHU, qui rassemble en un seul endroit toutes les évaluations instrumentées d'un patient. À partir de l'identifiant patient, les cliniciens accèdent :

 * aux informations du patient et à ses historiques : EMG, toxine botulique, chirurgie ;
 * à tous les modules d'évaluation du pôle : analyse quantifiée de la marche (AQM), Lokomat, tests fonctionnels, bilans, GRAIL, GAITRite et tests sur plateformes de force.

{{< fig src="rehabdb-main.png" alt="Rehab-DB - page d'accueil patient" caption="Rehab-DB - page d'accueil patient" >}}

Le module **GaitLab** est dédié à l'analyse de la marche. Il liste les sessions et leurs conditions (contexte, bloc nerveux, tâche, chaussage, orthèse, aide technique…), donne accès aux rapports médicaux, et affiche les principaux indicateurs cliniques — GPS, vitesse, cadence, longueur et largeur de pas — par rapport aux bandes normatives, avec l'évolution depuis la session précédente.

{{< fig src="rehabdb-gaitlab.png" alt="Rehab-DB - module GaitLab" caption="Rehab-DB - module GaitLab" >}}


## Companions

Les Companions sont des applications de bureau qui viennent se superposer à pyCGM2 pour le rendre plus simple à utiliser. Elles pilotent pyCGM2 depuis une interface graphique, remplacent les lignes de commande par un flux de travail pensé pour les cliniciens et les ingénieurs du laboratoire, et renvoient leurs résultats vers Rehab-DB.

{{< cards cols="2" >}}
{{< card icon="ti-pulse" title="pyCGM2 Companion" link="#pycgm2-companion--analyse-de-la-marche" badge="Analyse de la marche" more="Voir" >}}Traiter une session d'analyse de la marche : EMG, pipeline CGM dans Nexus, lien avec Rehab-DB.{{< /card >}}
{{< card icon="ti-stats-up" title="Force Plate Companion" link="#force-plate-companion--tests-fonctionnels" badge="Tests fonctionnels" more="Voir" >}}Traiter les sauts, squats et tests debout réalisés sur plateformes de force.{{< /card >}}
{{< /cards >}}

### pyCGM2 Companion — analyse de la marche

Le pyCGM2 Companion est le point d'entrée pour traiter une session d'analyse de la marche. Son interface réunit :

 * un **explorateur de fichiers** pour choisir le dossier de session ;
 * une vue **Eclipse** qui lit les fichiers de base de données Vicon Nexus (`.enf`) du patient, de la session et des passages, et indique quels passages ont un c3d ;
 * un **panneau de contrôle** organisé en onglets :
   * **EMG** — affectation des voies aux muscles, côté, activité normale de référence et paramètres de filtrage (passe-bande, enveloppe), enregistrés dans un fichier `emg.settings` prêt pour pyCGM2 ;
   * **Nexus** — toutes les étapes du pipeline CGM : calibration et fitting (version du CGM, pied plat, diamètre des marqueurs, …), calibration du genou, événements, comblement des trous et graphiques ;
   * **DB** — lien avec Rehab-DB.

Captures du pyCGM2 Companion :

{{< tabs >}}
{{% tab "EMG" %}}
{{< fig src="Companion-Main.png" alt="pyCGM2 Companion - configuration EMG" caption="Onglet EMG : affectation des voies aux muscles et filtrage." >}}
{{% /tab %}}
{{% tab "Nexus" %}}
{{< fig src="companion-nexus.png" alt="pyCGM2 Companion - panneau Nexus" caption="Onglet Nexus : les étapes du pipeline CGM." >}}
{{% /tab %}}
{{% tab "Eclipse" %}}
{{< fig src="companion-eclipse.png" alt="pyCGM2 Companion - vue Eclipse" caption="Vue Eclipse : patient, session et passages de la base Nexus." >}}
{{% /tab %}}
{{< /tabs >}}

### Force Plate Companion — tests fonctionnels

Le Force Plate Companion traite les tests fonctionnels réalisés sur plateformes de force :

<p><span class="badge badge-light border mr-1 mb-1" style="font-size:.8em;font-weight:500">station debout</span> <span class="badge badge-light border mr-1 mb-1" style="font-size:.8em;font-weight:500">squat</span> <span class="badge badge-light border mr-1 mb-1" style="font-size:.8em;font-weight:500">counter movement jump</span> <span class="badge badge-light border mr-1 mb-1" style="font-size:.8em;font-weight:500">squat jump</span> <span class="badge badge-light border mr-1 mb-1" style="font-size:.8em;font-weight:500">saut d'Abalakov</span> <span class="badge badge-light border mr-1 mb-1" style="font-size:.8em;font-weight:500">saut unipodal</span> <span class="badge badge-light border mr-1 mb-1" style="font-size:.8em;font-weight:500">drop jump</span> <span class="badge badge-light border mr-1 mb-1" style="font-size:.8em;font-weight:500">land and hold jump</span> <span class="badge badge-light border mr-1 mb-1" style="font-size:.8em;font-weight:500">hop jump</span> <span class="badge badge-light border mr-1 mb-1" style="font-size:.8em;font-weight:500">hop and return jump</span></p>

À partir de l'essai actif dans Nexus, il :

 * détecte automatiquement les événements du test (pesée, début du mouvement, décollage, réception, fin), que l'opérateur peut ajuster ;
 * estime la masse du sujet ;
 * calcule les métriques du test et affiche le rapport graphique pyCGM2 ;
 * enregistre l'essai dans Nexus et dans la base de données, session par session.

{{< fig src="companion-ForcePlate.png" alt="Force Plate Companion" caption="Force Plate Companion" >}}
