---
title: "CGM 1.1"
#date: 2018-12-29T11:02:05+06:00
weight: 2
draft: false
---

{{< notice "info" >}}
**In short** – Builds on [CGM1.0]({{< relref "/CGM/CGM1.0" >}}). Fixes the foot offset inconsistency, the pelvic Cardan sequence and the medial malleolus logic, and lets a medial epicondyle marker calibrate the femur.
{{< /notice >}}

Whilst creating CGM 1.0 we identified four aspects of PiG that we felt could be addressed immediately. **CGM 1.1 is thus a version of the CGM in which these issues have been addressed**.

* There is an inconsistency between the way that the foot rotation offset is applied during static calibration and then applied later when fitting to dynamic data which has been corrected.
* The correct Cardan sequence for pelvic angles has been applied.
* Under a specific combination of conditions the  medial malleolar marker was not being used appropriately during static calibration and the logic for when it is used has been corrected
* Given that using a medial malleolar marker (if placed) has been used routinely for static calibration of the tibia for over a decade it is not at all clear why a similar option to use a medial epicondyle marker for calibration of the femur has not been introduced. This is now possible, if the medial epicondyle marker (LKNM, RKNM) is found then this will be used to define the coronal plane of the knee in the same way as the KAD is used if it is present.

Other than this the model is an exact clone of the current version of PiG.

### Marker set

{{< fig src="CGM11_markerset.png" alt="CGM1.1 marker set" caption="CGM1.1 marker set." >}}

{{< cgm-markers kad="true" >}}

### Anthropometric parameters

{{< cgm-anthropometrics >}}
