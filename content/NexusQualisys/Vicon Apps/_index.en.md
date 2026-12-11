---
title: "Nexus"
#date: 2021-12-28T11:02:05+06:00
icon: "ti-credit-card" # themify icon pack : https://themify.me/themify-icons
description: ""
# type dont remove or customize
weight: 2
---

{{< notice "warning" >}}
This page covers <b>pyCGM2 5.0rc2</b>, installed in your own conda environment. For the pyCGM2 version embedded in Nexus, refer to the Nexus documentation.
{{< /notice >}}

pyCGM2 talks to Vicon Nexus through the Vicon Python API (`viconnexusapi`): every operation works on the trial **loaded in Nexus** and the **active subject**, then writes its outputs (model outputs, events, filled trajectories) back into Nexus.

If you have followed the [installation instructions]({{< relref "/Installation/vicon nexus" >}}), you have:

- the two Vicon packages installed in your pyCGM2 environment (`pyCGM2-setup_NexusPackages`),
- a pre-configured pipeline, `pyCGM2-<environment>-CGM23.Pipeline`, imported into Nexus (`pyCGM2-generate_pyCGM2_Nexus`).

{{< fig src="nexus_CGM23_pipeline.JPG" alt="pyCGM2 CGM2.3 pipeline in Nexus" caption="The pre-configured pyCGM2 CGM2.3 pipeline in Nexus." >}}

There are two ways to run pyCGM2 with Nexus:

{{< cards >}}
{{< card num="1" title="From the Nexus pipeline" link="/NexusQualisys/Vicon Apps/1pipelines" badge="No typing" >}}Tick the operations and run the pipeline.{{< /card >}}
{{< card num="2" title="From the command line" link="/NexusQualisys/Vicon Apps/2CommandLines" badge="Anaconda Prompt" >}}Type `pyCGM2 NEXUS ...` with Nexus open and your trial loaded.{{< /card >}}
{{< card icon="ti-list" title="Argument reference" link="/NexusQualisys/Vicon Apps/3argumentReferences" badge="Reference" >}}The arguments of every command.{{< /card >}}
{{< /cards >}}

Both call the same code: a pipeline operation is a `pyCGM2 NEXUS ...` command whose arguments are written in the *Script arguments* field. The [argument reference]({{< relref "3argumentReferences" >}}) lists the arguments of every command.
