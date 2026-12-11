---
title: "CGM 2.3"
#date: 2018-12-29T11:02:05+06:00
weight: 5
draft: false
---

{{< notice "info" >}}
**In short** – Builds on [CGM2.2]({{< relref "/CGM/CGM2.2" >}}). Thigh and shank wands are replaced by skin-mounted tracking markers; epicondyle markers are kept for calibration only.
{{< /notice >}}

### Proposal

CGM 2.3 removes the wand markers and replaces these with a small number of tracking markers placed over the thigh and shank segments. These will be:

- Femur
  - **Proximal anterior thigh**, about 1/3 of the distance from hip to knee on anterior aspect of thigh.
  - **Distal anterior thigh**, (about 2/3 of the distance from hip to knee on anterior aspect of thigh)
  - **Lateral thigh**, about mid-way from hip to knee on lateral aspect of thigh

  It should be noted that the skin around the knee is particularly susceptible to soft tissue artefact and that whilst **medial** and **lateral epicondyle** markers are used for calibration purposes they are not used for fitting the model to dynamic trials in this and subsequent models.

- Shank
  - **Proximal anterior crest of tibia**, just below the tibial tuberosity (where there may be some soft-tissue artefact).
  - **Middle anterior crest of tibia**, about mid way from knee to ankle on anterior crest.
  - **Lateral epicondyle**, as placed for conventional model.
  - **Medial malleolus**, as placed if used to indicate ankle joint axis during static calibration.

### Background

Wand markers were originally used on the CGM because systems at the time it was developed used as few as three cameras. Putting the markers on wands ensured that they could still be seen even if segment rotation would have masked a skin mounted marker from one of the cameras. With modern systems comprising multiple high resolution cameras this is no longer a limitation and skin mounted markers can generally be detected as easily as those on wands. Wands can lead to wobble on the markers if they are not securely taped in place and doing this carefully adds time to an already time consuming process.

The original CGM proposed using a wand marker for the sacrum but it is now virtually universal practice to place a skin mounted marker directly over each PSIS landmark. Thigh and shank wands, however, serve two further purposes:

* by moving the marker laterally they make the model outputs much less sensitive to artefacts from misplacement or soft tissue artefact of both the thigh/shank and lateral knee and ankle markers. This is a particular issue if the markers are placed quite distally (see Figure below).

{{< fig src="Cockroft2016.png" alt="Cockroft et al. 2016" >}}

The wands help visualise exactly where a marker is being placed and, if wands with ball joint bases are used, allow subtle adjustments of where the centre of the marker lies with respect to the coronal plane of the femur. This is particularly important if the position of these markers is used to directly determine the coronal plane alignment of the femur and shank (i.e. if a knee alignment device or some form of functional calibration is not used).

Whilst it would be extremely useful, therefore, to use skin mounted markers only, it does not make sense to simply replace each wand with a single skin mounted marker in approximately the same position. [Peters et al. 2009](https://doi.org/10.1016/j.gaitpost.2008.06.007) have suggested markers placed on the medial and lateral malleoli and on the anterior crest of the tibia that appear to show very little soft tissue artefact and are suitable placements for tibial markers. [Cockroft et al. 2016](https://doi.org/10.1080/10255842.2016.1157865) suggest that use of a more proximal thigh marker makes model outputs less prone to soft tissue artefact and reasoning similar to that presented in the paper suggests that a marker placed on the mid-line of the anterior aspect of the thigh is likely to be a good placement as well.

### Marker set

Figure below illustrates the CGM2.3 marker set for one limb only for clarity (adapted from [Peters et al. 2009](https://doi.org/10.1016/j.gaitpost.2008.06.007))

{{< fig src="CGM23_markerset.png" alt="CGM2.3 marker set" caption="CGM2.3 marker set." >}}

{{< cgm-markers kad="true" >}}

### Anthropometric parameters

{{< cgm-anthropometrics >}}
