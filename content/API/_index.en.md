---
title: "Work with the API"
icon: "ti-credit-card"
description: "Documentation API  "
type : "docs"
weight: 6
---

The next pages show how an analyst can use the pyCGM2 API through **concrete scenarios**. Each one is a short script: copy and paste it into your favourite Python IDE, change the data path and the file names, then run it.

{{< notice "info" >}}
Run the scripts in your pyCGM2 environment (`conda activate pycgm310`, see [Installation]({{< relref "/Installation" >}})).
{{< /notice >}}

## A typical workflow

{{< cards cols="2" >}}
{{< card num="1" icon="ti-layers" title="Apply a CGM" link="/API/Gait Applications/Gaitmodelling" badge="Static + gait trials" >}}Calibrate the CGM2.1 on a static trial, then fit it on a gait trial to get kinematics and kinetics.{{< /card >}}
{{< card num="2" icon="ti-flag-alt" title="Detect gait events" link="/API/Gait Applications/gaitEvent" badge="Gait trial" >}}Detect foot strikes and foot offs with Zeni, O'Connor or IntellEvent.{{< /card >}}
{{< card num="3" icon="ti-bar-chart" title="Process your gait data" link="/API/Gait Applications/gaitProcessing" badge="Modelled trials with events" >}}Build an `analysis` instance, plot the gait cycles and export a spreadsheet.{{< /card >}}
{{< card num="4" icon="ti-pulse" title="Work with EMG" link="/API/Gait Applications/GaitEmg" badge="Trials with EMG" >}}Configure the EMG channels, then plot raw and time-normalized EMG.{{< /card >}}
{{< /cards >}}

{{< notice "tip" >}}
To go deeper into the API, see the [pyCGM2 API documentation](https://pycgm2.github.io/pyCGM2/), generated from the code.
{{< /notice >}}

{{< notice "note" >}}
If you run into an issue, please open an issue on [GitHub](https://github.com/pyCGM2/pyCGM2/issues).
{{< /notice >}}
