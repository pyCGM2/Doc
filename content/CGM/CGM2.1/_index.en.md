---
title: "CGM 2.1"
#date: 2018-12-29T11:02:05+06:00
weight: 3
draft: false
---

{{< notice "info" >}}
**In short** – Builds on [CGM1.1]({{< relref "/CGM/CGM1.1" >}}). The hip joint centre is estimated from leg length with the regression of Hara et al. (2016).
{{< /notice >}}

### Proposal

**CGM 2.1** is a version of the CGM which uses the regression equations of [Hara et al. 2016](https://doi.org/10.1038/srep37707) to estimate the position of the hip joint centre based on a measurement of leg length taken from the measured position of markers during the static calibration trial.

A validation study from [Leboeuf et al. 2019](https://doi.org/10.1016/j.jbiomech.2019.02.010) quantifies the differences that this makes to kinematic and kinetic outputs in comparison to both the CGM 1 and the position of the hip joint centre as determined by ultrasound by reanalysis of the data originally used in the studies of [Sangeux et al. 2011](https://doi.org/10.1016/j.gaitpost.2011.05.019) and [Peters et al. 2012](https://doi.org/10.1016/j.gaitpost.2012.03.011).

### Background

[Leardini et al. 1999](https://doi.org/10.1016/S0021-9290%2898%2900148-1) were the first to suggest that the original equations for estimating hip joint centre position as suggested by [Davis et al. 1991](https://doi.org/10.1016/0167-9457%2891%2990046-Z) put the hip in the wrong position. This was confirmed by [Hicks and Richards 2005](https://doi.org/10.1016/j.gaitpost.2004.08.004).
Both papers presented data suggesting that functional calibration was a better method for estimating the position of the hip joint centre.

In 2007, however, [Harrington et al.](https://doi.org/10.1016/j.jbiomech.2006.02.003) produced an alternative set of predictive equations based on a large number of MRI scans. Subsequent work has shown that these perform almost as well as functional calibration in healthy adults ([Sangeux et al. 2011](https://doi.org/10.1016/j.gaitpost.2011.05.019); [Sangeux et al. 2014](https://doi.org/10.1016/j.gaitpost.2014.01.024)) and better in children with cerebral palsy ([Peters et al. 2012](https://doi.org/10.1016/j.gaitpost.2012.03.011)). It would now appear that the original problem was with the specific equations used rather than the use of predictive equations itself.

{{< fig src="Sangeux2014.png" caption="Accuracy of hip joint centre location: predictive equations (green) and four methods of functional calibration ([Sangeux et al. 2014](https://doi.org/10.1016/j.gaitpost.2014.01.024))" >}}

Harrington's equations are based on measurements of pelvic width (the distance between the two ASIS landmarks) and pelvic depth (the distance between the mid-point of the ASISs and that of the PSISs) both of which can be difficult to measure, particularly in larger people. A recent study ([Hara et al. 2016](https://doi.org/10.1038/srep37707)) has shown that the location of the hip can be predicted with similar accuracy from a measurement of leg length alone. This has considerable advantages. Most obviously, leg length is a comparatively easy measurement to make and is less sensitive to errors in estimating the position of the pelvic landmarks. The approach also, however, allows an estimate of pelvic dimensions independently of marker placement and thus provides valuable information for kinematic fitting. This should also allow scaling of the pelvic segment which is consistent with the bony geometry used in more advanced musculoskeletal models.

The inaccuracy of the original CGM hip position equations has been a cause of considerable concern for some time. Although a paper by [Stagni et al. 2000](https://doi.org/10.1016/S0021-9290%2800%2900093-2) predicted that the errors are sufficient to markedly affect hip kinetics in particular, preliminary studies of the CGM suggest that neither the kinetics nor the kinematics is particularly sensitive to the use of different methods for calculating the hip joint centre. A more rigorous sensitivity analysis is required but if this is confirmed then it is probable that outputs from a version of CGM using Hara's equations can be assumed to be compatible with the earlier version for most clinical purposes (and the validation should allow an appreciation of any detailed differences that might be expected).

### Marker set

{{< fig src="CGM21and22_markerset.png" alt="CGM2.1 marker set" caption="CGM2.1 marker set." >}}

{{< cgm-markers kad="true" >}}

### Anthropometric parameters

{{< cgm-anthropometrics >}}
