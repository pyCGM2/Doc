---
title: "Historique et nomenclature"
#date: 2018-12-29T11:02:05+06:00
weight: 1
draft: false
---

{{< notice "info" >}}
**En bref** – Le CGM est issu des travaux de Sutherland dans les années 1970, a été développé dans les années 1980 à Newington et au Helen Hayes Hospital, puis s'est diffusé dans le monde entier grâce au *Clinical Manager* et au *Plug-in Gait* de Vicon. Ses nombreux noms (Davis, Kadaba, VCM, PiG…) désignent tous un modèle essentiellement identique.
{{< /notice >}}

Une famille de modèles biomécaniques très proches, conçus pour l'analyse clinique de la marche, a été développée dans les années 1980. Les deux principales équipes, au Newington Children's Hospital (Connecticut) et au Helen Hayes Hospital (New York), ont échangé pendant le développement de leurs modèles (les souvenirs divergent aujourd'hui sur l'ampleur de cette collaboration).

### Antécédents

Les origines du modèle remontent aux travaux de [John Hagy et David Sutherland 1972](https://pubmed.ncbi.nlm.nih.gov/5055170/) au Shriner's Hospital de San Francisco. Ils numérisaient la position des articulations estimée à partir d'enregistrements cinématographiques biplans, et utilisaient une analyse tridimensionnelle pour calculer un ensemble d'angles qu'ils jugeaient cliniquement importants. L'approche a été développée par un étudiant de master, [Patrick Shoemaker 1978](https://drive.google.com/file/d/1zfefOmSPVA_tPJztWLUoT0Rrssz-4G_U/view?usp=sharing), pour intégrer les angles d'Euler proposés par [Ed Chao 1980](https://doi.org/10.1016/0021-9290%2880%2990044-5) afin de représenter la véritable orientation tridimensionnelle des articulations.

{{< fig src="Sutherland femoral rotation.png" width="400" caption="Calcul de la rotation fémorale par Sutherland et Hagy (1972)." link="https://pubmed.ncbi.nlm.nih.gov/5055170/" >}}

### Newington Children's Hospital

Jim Gage, chirurgien orthopédiste, a rendu visite à Sutherland (alors installé à San Diego) avant de créer un nouveau service d'analyse de la marche au Newington Children's Hospital (aujourd'hui remplacé par le [Connecticut Children's Medical Centre](https://en.wikipedia.org/wiki/Connecticut_Children's_Medical_Center)). Il a travaillé avec plusieurs ingénieurs, dont Scott Tashman, Dennis Tyburski et Roy Davis, qui ont fait évoluer le modèle. L'avancée la plus importante a été de fonder le calcul des angles sur l'estimation de la position des centres articulaires (plutôt que directement sur la position des marqueurs). Une première version de ce modèle était prête pour le premier patient reçu par le service, en juillet 1981.

La dynamique inverse a aussi été implémentée selon l'approche de David Winter ([1978](https://doi.org/10.1002/9780470549148)),
et était intégrée dès 1985. Ces travaux sont décrits dans deux articles :

-  [Davis et al., 1991](https://doi.org/10.1016/0167-9457%2891%2990046-Z)
-  [Ounpuu et al. 1991](https://doi.org/10.1097/01241398-199105000-00012)

{{< fig src="Opening of Newington lab.jpg" width="250" caption="Premier enfant au laboratoire de Newington, juillet 1981." >}}

### Helen Hayes Hospital

Les développements au Helen Hayes Hospital ont eu lieu au milieu des années 1980 sous la direction de Murali Kadaba, à partir des travaux de Newington. Le modèle a été partagé avec 6 autres utilisateurs de la première génération de systèmes de mesure Vicon. Trois articles du Helen Hayes Hospital ont été les premiers à décrire le modèle dans la littérature scientifique :

- [Kadaba et al. 1989](https://doi.org/10.1002/jor.1100070611)
- [Kadaba et al. 1990](https://doi.org/10.1002/jor.1100080310)
- [Ramikrishnan et al., 1991](https://doi.org/10.1016/0021-9290%2891%2990175-M)

### Vicon

À la fin des années 1980, Oxford Metrics (fabricant des systèmes [Vicon](https://www.vicon.com/)) a compris qu'il lui fallait un logiciel pour rendre ses produits utiles en clinique, et a sorti en 1991 le logiciel *Clinical Manager*. Il intégrait une version du CGM écrite en concertation avec les équipes de Newington et d'Helen Hayes. Au fil des années, ce code s'est montré particulièrement robuste, probablement parce que le nouveau modèle a été vérifié de façon exhaustive contre deux implémentations indépendantes d'un modèle essentiellement identique. Il est devenu le modèle *Vicon Clinical Manager* (VCM). En 1998, Vicon a lancé son logiciel Workstation et y a cloné le modèle VCM sous le nom de [Plugin Gait (PiG)](https://help.vicon.com/space/Nexus220/897716532/Plug-in+Gait+Reference+Guide).

<figure style="text-align:center;margin:1.75rem auto;">
  <iframe width="480" height="300" style="max-width:100%;" src="https://www.youtube.com/embed/vyz1cFKAcgg" frameborder="0" allowfullscreen title="Interface graphique de Vicon Clinical Manager"></iframe>
  <figcaption style="font-size:0.85em;color:#6c757d;font-style:italic;margin-top:0.5rem;">Interface graphique de Vicon Clinical Manager.</figcaption>
</figure>

En développant le PiG, Vicon a ajouté un modèle du haut du corps. Il n'a **jamais été publié (hors documentation propriétaire) ni validé**, et n'est pas considéré comme faisant partie du CGM.

### Diffusion

Nombre des premiers laboratoires cliniques d'analyse de la marche, parmi les plus influents, utilisaient des systèmes Vicon et donc le Conventional Gait Model. Cinq articles anciens ont documenté son utilisation et ses propriétés, fournissant une validation pour les travaux académiques. Jim Gage est devenu un ardent promoteur international de l'analyse clinique de la marche et a organisé à partir de 1991, avec Roy Davis et Sylvia Ounpuu, des formations construites autour du modèle.

Une série de trois manuels a consolidé ce contenu. Au début des années 2000, le CGM était ainsi devenu le modèle biomécanique le plus utilisé et le mieux compris en analyse clinique de la marche, et il était aussi largement utilisé hors du champ clinique.

<figure style="text-align:center;margin:1.75rem auto;">
  <div style="display:flex;justify-content:center;gap:1rem;flex-wrap:wrap;">
    <img src="Gage I.png" alt="Manuel de Gage, première édition" width="180" loading="lazy">
    <img src="Gage II.png" alt="Manuel de Gage, deuxième édition" width="180" loading="lazy">
    <img src="Gage III.jpg" alt="Manuel de Gage, troisième édition" width="180" loading="lazy">
  </div>
  <figcaption style="font-size:0.85em;color:#6c757d;font-style:italic;margin-top:0.5rem;">Les trois manuels qui ont consolidé l'enseignement fondé sur le CGM.</figcaption>
</figure>

### Nomenclature

Du fait de cette histoire, le modèle a été appelé modèle _Newington_, _Davis_, _Gage_, _Helen Hayes_, _Kadaba_, _VCM_ ou _PiG_. Cela a créé beaucoup de confusion, avec l'idée fausse que ces modèles différaient sensiblement. Malgré de petites différences, ils sont essentiellement identiques. Pour le souligner, Richard Baker a introduit le nom de Conventional Gait Model lors d'une session de formation, [_All you ever wanted to know about the Conventional Gait Model but were afraid to ask_, pour la _Gait and Clinical Movement Analysis Society_](https://wwrichard.net/ayewtkatcgmbwata/), en 2003. Il a consolidé cette terminologie dans son livre [_Measuring Walking: a Handbook of Clinical Gait Analysis_ (2013)](https://www.mackeith.co.uk/book/measuring-walking/).

{{< fig src="CDcover.png" width="250" alt="CD du Conventional Gait Model" caption="Le CD du tutoriel de 2003 – cliquez sur l'image pour y accéder." link="https://wwrichard.net/ayewtkatcgmbwata/" >}}

### Concurrents

Le principal concurrent de Vicon en Amérique du Nord était [_Motion Analysis Corporation_](http://www.motionanalysis.com/). Son logiciel implémentait un autre modèle, fondé sur le marker set de la Cleveland Clinic. Il n'a jamais été entièrement décrit dans la littérature scientifique et est resté pour l'essentiel un modèle propriétaire. En Europe, une équipe dirigée par Aurelio Cappozzo ([1995](https://doi.org/10.1016/0268-0033%2895%2991394-T)) a proposé la **Calibration of Anatomical System Technique (CAST)**, largement reprise dans les études académiques (et implémentée par le fabricant italien [BTS](http://www.btsbioengineering.com/)), mais peu adoptée en clinique hors d'Italie. Cette technique connaît récemment un regain d'intérêt : elle est à la base du logiciel de modélisation [_Visual3d_](https://www.has-motion.ca/) de [C-Motion](https://www.has-motion.ca/). Le modèle **IOR** de Bologne est un développement du système CAST, et sans doute le modèle de marche le plus validé après le CGM ([Leardini et al. 2007](https://doi.org/10.1016/j.gaitpost.2006.12.018), [Manca et al. 2010](https://doi.org/10.1016/j.gaitpost.2010.05.011)).

### Situation actuelle

Malgré plusieurs faiblesses reconnues, le CGM a peu évolué depuis le milieu des années 1980. Avec la diversification des fournisseurs de matériel et de logiciels d'analyse de la marche, une plus grande variété de modèles biomécaniques est disponible, et beaucoup de nouveaux centres choisissent une alternative au CGM. Aujourd'hui, le CGM reste sans doute le modèle le plus utilisé en analyse clinique de la marche, et le modèle préféré de la plupart des services cliniques les plus anciens, mais il n'a plus la position dominante qu'il avait.
