---
title: "Vicon and QTM Commands"
#date: 2018-12-28T11:02:05+06:00
icon: "ti-credit-card" # themify icon pack : https://themify.me/themify-icons
description: "call pyCGM2 apps from your mocap software  "
# type dont remove or customize
type : "docs"
weight: 4
---


<p class="text-danger">
  <strong>Note:</strong> This section documents <strong>pyCGM2 5.0 release candidate (5.0rc2)</strong>. It does not cover the pyCGM2 version embedded in Vicon Nexus or distributed by Qualisys: for those, refer to the official Vicon and Qualisys documentation.
</p>


## The `pyCGM2` command

A single command, `pyCGM2`, gives access to all the applications of the package. It is installed with pyCGM2 (see [Installation]({{< relref "/Installation" >}})) and runs from the Anaconda Prompt, once your pyCGM2 environment is activated:

```bash
conda activate pycgm310
pyCGM2 -h
```

{{< notice "info" >}}
`pyCGM2` and `pyCGM2.exe` are the same command. For developers, it points to the function `main` of `pyCGM2/Apps/Commands/rullThemAllCommands.py`.
{{< /notice >}}

The `pyCGM2` command has four sub-commands:

| Sub-command | Description |
|---|---|
| `SETTINGS` | edit the pyCGM2 settings (e.g. `pyCGM2 SETTINGS RemoteEmg`, see [EMG]({{< relref "Vicon Apps/2CommandLines/EMG" >}})) |
| `NEXUS` | call the Vicon Nexus commands (see [Nexus]({{< relref "Vicon Apps" >}})) |
| `QTM` | call the Qualisys Track Manager (QTM) commands (see [QTM]({{< relref "Qtm Apps" >}})) |
| `FLOW` | run the flow pipeline (edit, import, prepare, populate, report) |

Add `-h` to any sub-command to list its commands and arguments, e.g. `pyCGM2 NEXUS -h`, `pyCGM2 NEXUS CGM2.3 Fitting -h` or `pyCGM2 QTM CGM Processing -h`.

Two other commands set up the Vicon Nexus integration, `pyCGM2-setup_NexusPackages` and `pyCGM2-generate_pyCGM2_Nexus` (see [Vicon Nexus installation]({{< relref "/Installation/vicon nexus" >}})).

{{< notice "tip" >}}
The full reference of every command and argument is generated from the code in the [pyCGM2 API documentation](https://pycgm2.github.io/pyCGM2/Apps/apps.html).
{{< /notice >}}


## Which page for which software?

- **Vicon Nexus**: the [pre-configured pipeline]({{< relref "Vicon Apps/1pipelines" >}}) runs pyCGM2 from Nexus without typing anything. The same operations are available from the [command line]({{< relref "Vicon Apps/2CommandLines" >}}).
- **Qualisys QTM**: the whole workflow runs inside QTM, from the pyCGM2 menu and the *CGM2 Full workflow* analysis of the pyCGM2 QTM project (see [QTM]({{< relref "Qtm Apps" >}})).
