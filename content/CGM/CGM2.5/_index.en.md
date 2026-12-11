---
title: "CGM 2.5"
#date: 2018-12-29T11:02:05+06:00
weight: 7
draft: false
---

{{< notice "info" >}}
**In short** – Builds on [CGM2.4]({{< relref "/CGM/CGM2.4" >}}). The thorax is tracked with three markers (Armand et al. 2014); head and arms are tracked with a low weighting.
{{< /notice >}}

### Proposal

CGM 2.5 uses three markers proposed by [Armand et al. 2014](https://doi.org/10.1016/j.gaitpost.2013.06.016) (Sternum, T2, T10) to track the thorax which will be linked to the pelvis by a ball joint at the lumbar sacral joint. Testing will be performed to quantify the effect this has on how the lower limbs and trunk are tracked.

The approach of [Eames et al. 1999](https://doi.org/10.1016/S0167-9457%2899%2900022-6) will be used to track the head and arms to give a broad impression of their orientation. Markers will be given a low weighting in the tracking cost function to ensure that tracking these segments has a minimal effect on the tracking of other more important segments.

### Background

Although many gait analysis services include some sort of analysis of upper body movement as part of their standard analysis there has been much less consistency in which model is used than for the lower limb. No upper body model for clinical gait analysis has been rigorously validated. Applying extra markers accurately to the trunk, head and arms can add extra time to an analysis and is often not justified by the clinical use that is made of the data.

{{< fig src="CGM25Thorax.png" caption="The CGM2.5 thorax model." >}}

As [Perry](https://books.google.co.uk/books?id=DICTQAAACAAJ&source=gbs_book_other_versions) noted the Head, Arms and Trunk (HAT) can be thought of as a <em>passenger segment</em> and understanding how this is carried by the legs or <em>locomotor unit</em> is essential to understand the mechanics of gait. It is not at all clear how much detail is required. Given that most of the mass of the upper body is within the trunk it can be assumed that an accurate understanding of this location is essential. The orientation of the head and arms is less important and a general overview of these may be all that is required.

### Marker set

{{< fig src="CGM25_markerset.png" alt="CGM2.5 marker set" caption="CGM2.5 marker set." >}}

{{< cgm-markers kad="true" >}}

### Anthropometric parameters

{{< cgm-anthropometrics >}}
