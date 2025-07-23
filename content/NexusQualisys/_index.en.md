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
  <strong>Note:</strong> This documentation pertains exclusively to the <strong>release candidate of pyCGM2 version 4.4-rc1</strong>. This specific release has not undergone internal testing by the developers at Vicon and Qualisys.
</p>

<div class="alert alert-info" role="alert">
  <strong>Important:</strong> This resource focuses solely on the command-line usage of pyCGM2, excluding interactions through graphical user interfaces. For applications involving Nexus or QTM integration, please consult the respective official documentation.
</div>

## Getting Started

Interaction with Nexus and QTM has been significantly improved since **pyCGM2 Version 4.3.0**.

A single, unified command, `pyCGM2.exe`, now manages all package operations and workflows.

{{< notice "info" >}}
For developers, this executable points to the Python script `pycgm2path/Apps/Commands/rullThemAllCommands.py`.
{{< /notice >}}

{{< notice "tip" >}}
Type `pyCGM2.exe -h` or `pyCGM2.exe --help` to explore the available commands and options.
{{< /notice >}}

![qtmeventShortcuts](pycm2exe_mainCommands.png)

The `pyCGM2.exe` tool is organized into three main subcommands:

- **SETTINGS**: Manage configuration and environment settings.
- **NEXUS**: Interact with Vicon Nexus for data processing and automation.
- **QTM**: Work with Qualisys Track Manager (QTM) for motion capture workflows.

You can explore each subcommand in detail using:
- `pyCGM2.exe NEXUS -h`
- `pyCGM2.exe QTM -h`

{{< notice "info" >}}
For Nexus users: If you have set up the pre-configured Nexus pipeline, you may not need to use `pyCGM2.exe` directly for standard workflows.
{{< /notice >}}

Check out the next pages to find out how to work