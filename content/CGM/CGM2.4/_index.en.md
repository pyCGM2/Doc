---
title: "CGM 2.4"
#date: 2018-12-29T11:02:05+06:00
weight: 6
draft: false
---

{{< notice "info" >}}
**In short** – Builds on [CGM2.3]({{< relref "/CGM/CGM2.3" >}}). Adds a two-segment foot: a hindfoot adapted from the CGM foot and a forefoot inspired by the Oxford Foot Model.
{{< /notice >}}

### Proposal

A two segment foot model is introduced with the rear segment being a modification of the CGM foot segment and the forefoot being a modification of that of the Oxford Foot Model.

{{< fig src="CGM24foot.png" caption="The CGM2.4 two-segment foot." >}}

* Given the difficulty of tracking small segments within the foot only two segments will be defined.
* For backward compatibility the rear-foot segment will be an adaptation of the CGM1 foot segment created by recommending a proximal placement of the forefoot marker (at the level of the cuneiform bones). The heel marker will be used to give an indication of rotation about the long axis of this segment.
* A forefoot segment linked to the rear-foot segment by a ball and socket joint will be added. This will be defined principally by markers on the first and fifth metatarsal heads.
* The long axis of this segment will run from the mid-foot joint towards the second toe using a calibration marker placed on the 2nd metatarsal-phalangeal joint.

### Background

Because of limitations in data capture technology the original CGM only ever considered the foot as a line segment giving information on the orientation of its long axis but not on any rotation around that axis. During the development of PiG, the heel marker (if left on during dynamic trials) started to be used to calculate rotation about the long axis but this has never been properly validated. There is also currently some variability in where the toe marker is placed. Most labs place it quite distally at about the level of the metatarsophalangeal joint to give an impression of the overall alignment of the foot but others place it more proximally, at the level of the cuneiform bones to give more of an impression of hindfoot alignment ([Baker 2013](https://www.mackeith.co.uk/book/measuring-walking/)).

Over the years a wide variety of alternative foot models have been developed ([Deschamps et al. 2011](https://doi.org/10.1016/j.gaitpost.2010.12.018)) of which the Oxford Foot Model ([Carson et al. 2001](https://doi.org/10.1016/S0021-9290%2801%2900101-4); [Stebbins et al. 2006](https://doi.org/10.1016/j.gaitpost.2005.03.002)) and <em>Istituti Ortopedici Rizzoli</em> (IOR, [Leardini et al. 1999](https://doi.org/10.1016/S0268-0033%2899%2900008-X)) are probably the most widely used. Neither, however, can be incorporated easily within the CGM or follows its design philosophy.

A particular issue of foot models is that because the segments are small the markers are close together and this makes the resulting segment definitions highly sensitive to small marker misplacement errors. This is particularly problematic as both the between subject variability in the alignment of foot segments and the range of movement between the segments are both small and thus precise measurements will be needed to detect abnormality. As a consequence foot models are most often used clinically to give a broad indication of the nature of quite gross deformations.

### Marker set

{{< fig src="CGM24_markerset.png" alt="CGM2.4 marker set" caption="CGM2.4 marker set." >}}

{{< cgm-markers kad="true" >}}

### Anthropometric parameters

{{< cgm-anthropometrics >}}
