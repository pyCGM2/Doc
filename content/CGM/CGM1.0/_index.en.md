---
title: "CGM1.0"
#date: 2021-12-28T11:02:05+06:00
icon: "ti-credit-card" # themify icon pack : https://themify.me/themify-icons
description: ""
# type dont remove or customize
weight: 1
---

{{< notice "info" >}}
**In short** – A Python clone of Vicon's Plug-in Gait (PiG). It produces the same outputs, under the same variable names, so that users can check the equivalence for themselves.
{{< /notice >}}

The starting point for this project has been to create a clone of the current CGM in Python. Given the sponsorship by Vicon the clone is of the current version of PiG and the first implementation is for this to run within the Vicon suite of software ([Nexus](https://www.vicon.com/products/software/nexus) and [Polygon](https://www.vicon.com/products/software/polygon)).

There are three principal reasons for developing and releasing this model:

- as a learning exercise
- to familiarise users with running Python operations within Nexus as a foundation for working with future models.
- to allow users to see for themselves that the models give identical outputs to existing alternatives (most obviously PiG)

It should be possible to calibrate the model using static trial data and to track dynamic walking (or other) data in an exactly analogous way to how PiG runs in the Nexus pipeline at the moment (i.e. the code will detect which variant of the model should be used depending on the subject measurements that have been entered and the trajectories that are detected in the .c3d files).

The models will write outputs to the .c3d file using the same variable names as PiG. When run the models will automatically generate gait graphs of the output (overplotted on existing data if it was present).

### Marker set

{{< fig src="CGM1_markerset.png" alt="CGM1.0 marker set" caption="CGM1.0 marker set." >}}

{{< cgm-markers >}}

### Anthropometric parameters

{{< cgm-anthropometrics >}}
