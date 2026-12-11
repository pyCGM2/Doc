---
title: "CGM 2.2"
#date: 2018-12-29T11:02:05+06:00
weight: 4
draft: false
---

{{< notice "info" >}}
**In short** – Builds on [CGM2.1]({{< relref "/CGM/CGM2.1" >}}). Segments are tracked by inverse kinematics: a rigid linked-segment model is fitted to the measured markers.
{{< /notice >}}

### Proposal

**CGM 2.2** calibrates a rigid segment model to the data captured during a static trial and then uses inverse kinematics to use this model to track marker trajectories captured during the walking trial. The cost functional will be the weighted root mean square distance between modelled and measured markers. Weighting of individual markers will be determined to give an optimal match with the outputs of CGM 2.1.

This approach is likely to be prone to the effects of soft tissue artefact at key markers (especially the lateral knee marker) which may result in a poor match with outputs from CGM2.1. It is anticipated that modifications of the markerset which will be the subject of CGM 2.3 will address this to give a better match.

### Background

As has already been commented on, the original descriptions of the CGM referred to it as “a data collection and reduction technique” ([Davis, 1981](https://doi.org/10.1016/0167-9457%2891%2990046-Z)) and *an algorithm for computing lower extremity joint motion* ([Kadaba, 1990](https://doi.org/10.1002/jor.1100080310)). There is a strong argument that, as originally described, the CGM, is not actually a biomechanical model.

{{< youtube tVvN0p81I >}}

*Linked rigid-body biomechanical model tracking measured marker positions (in yellow)*

Most contemporary biomechanical modelling uses Inverse kinematics to fit a model to a set of marker trajectories to minimise a weighted mean square difference between the modelled marker trajectories and the measured marker trajectories. The basic principles can be traced back many years (e.g. [Sommer et al. 1980](https://doi.org/10.1115/1.3138228); [Lu and O'Connor, 1999](https://doi.org/10.1016/S0021-9290%2898%2900158-4)) but it is only over the last decade that computing power has been sufficient for this to be practical for routine clinical implementation.

The technique has also been referred to as kinematic fitting and global optimisation ([Lu and O'Connor, 1999](https://doi.org/10.1016/S0021-9290%2898%2900158-4)) within the biomechanics community but the term  *[inverse kinematics](https://en.wikipedia.org/wiki/Inverse_kinematics)* should probably be preferred as it is much more widely applied (particularly in robotics).

Rigorous biomechanical modelling, based upon inverse kinematics, is essential as a basis for the application of more advanced biomechanical techniques such as muscle length modelling ([Delp et al. 1990](https://doi.org/10.1109/10.102791)), muscle force estimation ([Zajac, 1989](https://www.ncbi.nlm.nih.gov/pubmed/2676342)) or induced acceleration analysis ([Zajac et al. 2002](https://doi.org/10.1016/S0966-6362%2802%2900068-1)). Relatively complex procedures are required to import the outputs of the CGM into musculoskeletal modelling packages such as [SIM](https://doi.org/10.1016/0010-4825%2895%2998882-E) or [OpenSIM](http://opensim.stanford.edu/) largely because it is not a rigorous biomechanical model.

Another potential advantage of inverse kinematics is that it provides an approach for modelling soft-tissue artefact. In most previous inverse kinematics the modelled markers are assumed to be in a fixed position within a particular segment but the approach would work equally well if the markers were assumed to move in relation to those segments in some predefined manner. As an alternative inverse kinematics also allows soft-tissue artefact to be accounted for using advanced statistical procedures when performing the fit.

### Marker set

{{< fig src="CGM21and22_markerset.png" alt="CGM2.2 marker set" caption="CGM2.2 marker set." >}}

{{< cgm-markers kad="true" >}}

### Anthropometric parameters

{{< cgm-anthropometrics >}}
