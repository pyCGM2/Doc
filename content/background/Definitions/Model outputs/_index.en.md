---
title: "Model outputs"
date: 2018-12-29T11:02:05+06:00
description: ""
weight: 4
---

{{< notice "info" >}}
**In short** – The CGM outputs 3D joint angles (distal segment relative to proximal), pelvic angles and foot progression in the global frame, and – with force plates – joint moments and powers. The figures below show what each Cardan angle represents.
{{< /notice >}}

### Kinematic outputs

The primary kinematic outputs are the three dimensional joint angles representing the orientation of the distal segment with respect to the proximal segment. The CGM also outputs the three dimensional segment angles (in relation to the global axis system) for the pelvis and the transverse plane component for the foot (foot progression). All three dimensional angles are represented using Cardan angles which can generally be more easily visualised as globographic angles (Baker,[2011](https://doi.org/10.1016/j.jbiomech.2011.04.031)).

As originally described the pelvic segment angles were described using the same Cardan sequence as the joint angles. Baker ([2001](https://doi.org/10.1016/S0966-6362%2800%2900083-7)), however,  has pointed out that this results pelvic angles that differ from the conventional clinical understanding of the angles and that reversing the Cardan sequence would rectify this (confirmed by Foti et al., 2001). This is the approach described in the sequence below but it should be noted that most implementations of the CGM still adopt the original approach.

#### Pelvis

{{< fig src="PelvisJoint.png" width="200" >}}

(with respect to global coordinate system represented in the figure by the horizontal disk centred on the mid-point of the hip joints).

| Colour | Definition |
|:-:|---|
| <span style="white-space:nowrap"><span style="color:#e03131;font-size:1.3em">&#9679;</span> red angle</span> | Internal/external rotation is the angle by which the mediolateral axis of the pelvis is rotated within the horizontal plane |
| <span style="white-space:nowrap"><span style="color:#2f9e44;font-size:1.3em">&#9679;</span> green angle</span> | Obliquity is the angle by which the mediolateral axis of the pelvis is raised out of the horizontal plane |
| <span style="white-space:nowrap"><span style="color:#1971c2;font-size:1.3em">&#9679;</span> blue angle</span> | Anterior/posterior pelvic tilt is the rotation about the mediolateral axis of the pelvis |

#### Hip

{{< fig src="HipJoint.png" width="200" >}}

(with respect to pelvis coordinate system as represented in the figure by the disk in the sagittal plane of the pelvis and centred on the hip joint centre)

| Colour | Definition |
|:-:|---|
| <span style="white-space:nowrap"><span style="color:#e03131;font-size:1.3em">&#9679;</span> red angle</span> | Flexion/extension is the angle by which the long axis of the femur is rotated within the sagittal plane |
| <span style="white-space:nowrap"><span style="color:#2f9e44;font-size:1.3em">&#9679;</span> green angle</span> | Ab/adduction is the angle by which the long axis of the femur is rotated out of the sagittal plane |
| <span style="white-space:nowrap"><span style="color:#1971c2;font-size:1.3em">&#9679;</span> blue angle</span> | Internal/external rotation is that about the long axis of the femur |

#### Knee

{{< fig src="KneeJoint.png" width="200" >}}

(with respect to femur coordinate system as represented in the figure by the disk in the sagittal plane of the femur and centred on the knee joint centre)

| Colour | Definition |
|:-:|---|
| <span style="white-space:nowrap"><span style="color:#e03131;font-size:1.3em">&#9679;</span> red angle</span> | Flexion/extension is the angle by which the long axis of the Tibia is rotated within the sagittal plane |
| <span style="white-space:nowrap"><span style="color:#2f9e44;font-size:1.3em">&#9679;</span> green angle</span> | Ab/adduction is the angle by which the long axis of the tibia is rotated out of the sagittal plane |
| <span style="white-space:nowrap"><span style="color:#1971c2;font-size:1.3em">&#9679;</span> blue angle</span> | Internal/external rotation is that about the long axis of the tibia |

*Valgus and external rotation have been greatly exaggerated to clarify the figure.*

#### Ankle

{{< fig src="AnkleJoint.png" width="200" >}}

(with respect to tibia coordinate system as represented in the figure by the disk in the sagittal plane of the tibia and centred on the ankle joint centre)

| Colour | Definition |
|:-:|---|
| <span style="white-space:nowrap"><span style="color:#e03131;font-size:1.3em">&#9679;</span> red angle</span> | Flexion/extension is the angle by which the long axis of the foot is rotated within the sagittal plane |
| <span style="white-space:nowrap"><span style="color:#2f9e44;font-size:1.3em">&#9679;</span> green angle</span> | Internal/external rotation is the angle by which the long axis of the foot is rotated out of the sagittal plane |
| – | Rotation about the long axis of the foot was not defined in the original CGM |

Foot progression is defined similarly to ankle rotation except that the angle is calculated relative to the global coordinate system rather than the tibia.

### Kinetic outputs

If force plate data is available then inverse dynamics can be used to calculate the moments at each joint (the net joint forces can also be calculated but have no clear clinical interpretation).

One of the differences between the Newington and Helen Hayes variants was that Newington took body segment inertial parameters from the work of [Dempster et al. 1955](https://doi.org/10.1111/j.1749-6632.1955.tb32112.x),
whereas Helen Hayes used data from [Hinrichs et al. (1985)](https://doi.org/10.1016/0021-9290%2885%2990016-8)
which was based on the measurements of [Clauser et al. (1969)](http://www.dtic.mil/dtic/tr/fulltext/u2/710622.pdf).

Joint moments are generally insensitive to the choice of such parameters
([Rao et al. 2006](https://doi.org/10.1016/j.jbiomech.2005.04.014),
[Pearsall et al. 1999](https://doi.org/10.1016/S0966-6362%2899%2900011-9) )
and only minor differences would thus be anticipated in the outputs. VCM use data from Dempster et al.

Joint moments are presented as the components along orthogonal coordinate systems. Precisely which coordinate system was not specified in the original papers but the VCM defaulted to that of the distal segment (whilst giving the user an option to specify the proximal segment or the global coordinate system as alternatives).

Joint power is also calculated as the  dot product of the joint moment and joint angular velocity vectors (note that this is the true angular velocity vector and not the time derivative of the Cardan angles). Power is a scalar quantity and there is thus no biomechanical justification for presenting "components" of power.
