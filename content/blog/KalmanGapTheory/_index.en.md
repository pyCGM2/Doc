---
title: "Kalman gap filling theory"
date: 2018-10-01
icon: "ti-credit-card" # themify icon pack : https://themify.me/themify-icons
description: "Estimating missing marker positions using low dimensional Kalman smoothing"
Authors: Mickael Burke
# type dont remove or customize
weight: 1
---

<p class="text-muted small"><i class="ti-user"></i> Mickael Burke &nbsp;·&nbsp; <i class="ti-calendar"></i> October 2018</p>

{{< notice "info" >}}
**In short:** MoGapFill learns how markers move together from the frames where all markers are visible, then uses this knowledge to fill long gaps. Use simple interpolation for short gaps (< 1 s), and always check the filled trajectories.
{{< /notice >}}

A wide range of motion capture gap filling algorithms have been developed and it can be challenging to decide which one is best for your study. This post provides a brief overview of [MoGapFill](https://www.sciencedirect.com/science/article/pii/S0021929016304766?via%3Dihub) (Burke and Lasenby 2016), and aims to provide users of this tool with some ideas around when it is best to apply it.

Missing markers are a common occurrence in studies relying on motion capture. Markers can fall off users, potentially ruining an entire experiment, or simply go missing for brief periods of time if the motions of participants obscure markers from cameras. When this happens, there are a number of options available to fix your capture sequence. These can be broadly divided into three categories:

{{< cards >}}
{{< card icon="ti-layers" title="Model-based methods" >}}Use the knowledge of the marker placement and of the expected dynamics of the limbs to predict where missing markers may have moved (e.g. Aristidou and Lasenby, 2013).{{< /card >}}
{{< card icon="ti-pencil-alt" title="Simple interpolation" >}}Fill gaps by fitting a smooth polynomial or function across them (e.g. cubic splines).{{< /card >}}
{{< card icon="ti-light-bulb" title="Learning-based approaches" >}}Use good data to learn how markers are likely to move, then predict where missing markers may have travelled.{{< /card >}}
{{< /cards >}}

Learning-based approaches attempt to identify appropriate gap filling algorithms by learning about the motion of markers from large quantities of example data. With the rise of machine learning, it is likely that more and more learning-based approaches to motion capture gap filling will be proposed. Users of these approaches should always try to make themselves aware of the range of data and behaviours used to train these models, as they are unlikely to be effective if used on motions that differ significantly from those used for training.

### How MoGapFill works

MoGapFill is a learning-based approach, which uses good frames (those motion capture frames where all markers are visible) in a capture sequence to identify how markers tend to move together. This knowledge is captured by trying to find a low dimensional space that is able to describe the motion of groups of markers more efficiently. Markers are then tracked in this space, and knowledge of how related markers move is used to make assumptions about the trajectories missing markers may have followed.

{{< youtube YZBeNKQumxI >}}

For example, consider four markers placed on a leg. It is likely that these markers would tend to move together in a standard gait sequence, since they are linked by a relatively rigid limb. Learning how these markers move together allows us to predict where a missing fourth marker may have moved, using the three remaining markers on the limb.

### When to use it?

In general, there is no perfect gap filling method suited for every experiment or capture process, but the following guidelines can help.

Simple interpolation schemes are best for very small or short gaps (< 1 s). More complex schemes like MoGapFill are best for longer gaps.

{{< fig src="markersFilling.png" alt="Gap filling of markers" caption="Gap filling of marker trajectories." >}}

If you already know a lot about the motion/participant you are recording (ie. are using a standard skeleton model, with carefully selected marker placements, and the person tracked is performing a well-studied motion) a kinematic model fit to the markers or model-based tracking approach is best.

MoGapFill is particularly useful for situations where markers are not placed carefully, or where no standard models are available. For example, in a study of animal gait, where limited skeletal models are available, a number of markers could be placed relatively haphazardly on limbs, and MoGapFill used to learn about the animal motion and use this knowledge to fill gaps. In general, MoGapFill works best when the motion studied is repetitive, or where there is sufficient opportunity (good data where the motion of markers moving together is visible) to learn about how markers move.

It is also important that the motions for which good data are available resemble the motions for which gap filling is required. For example, MoGapFill is unlikely to be effective if the only good data available is of a person approaching a chair, but gaps need to be filled in a task recording participants sitting down and standing.

Unfortunately, for all interpolation and gap filling approaches, there are never any guarantees that the interpolated motion is 100 % accurate. Errors are usually highly dependent on the nature of the test sequence. Regardless of the gap filling technique used, it is still crucial that end-users visually inspect corrected trajectories to evaluate the appropriateness of these techniques for their use-cases.

### References

- Aristidou, A., Lasenby, J., 2013. Real-time marker prediction and CoR estimation in optical motion capture. The Visual Computer 29 (1), 7–26.
- Burke, M., Lasenby, J., 2016. Estimating missing marker positions using low dimensional Kalman smoothing. Journal of Biomechanics 49 (9), 1854–1858. DOI: [10.1016/j.jbiomech.2016.04.016](https://doi.org/10.1016/j.jbiomech.2016.04.016)
