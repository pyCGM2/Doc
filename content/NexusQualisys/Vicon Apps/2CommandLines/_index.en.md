---
title: "Commmand-lines"
#date: 2021-12-28T11:02:05+06:00
icon: "ti-credit-card" # themify icon pack : https://themify.me/themify-icons
description: ""
# type dont remove or customize
weight: 2
---


The command line provides a flexible and efficient way to run pyCGM2 operations, especially for batch processing, automation, or advanced workflows.

Just  **Open your Anaconda Prompt** and activate your pyCGM2 environment


### getting start

Check out this video, you will see how to calibrate a static trial, then fit a gait trial with the CGM1.0, and eventually plot the time-normalized kinematics.  

{{< youtube tOKeB5vLhe4 >}}

</br>

The subsequent steps presented on this video are:

1. **Open the Anaconda Prompt** and activate your pyCGM2 environment, named pycgm39 in the video:
   ```bash
   activate pycgm39
   ```


2. open Nexus, load you static file and apply the CGM1.0 calibration
```bash
pyCGM2.exe NEXUS CGM1.0 Calibration
```

3. load your gait trial, fit the CGM1.0 and plot time-normlaized kinematics
```bash
pyCGM2.exe NEXUS CGM1.0 Fitting
pyCGM2.exe NEXUS Plots Kinematics Normalized
```

## Commands


To explore all the commands available in pyCGM2 for Nexus interaction, simply enter the following in your command prompt:

```bash
pycgm2.exe NEXUS -h
```
![nexusAvailableCommands](nexusCommands.jpg)

This command lists the various operations you can perform with pyCGM2. Below is an overview of each command category:

 - **CGM #i:** Apply different Conventional Gait Models (CGM) for gait analysis. 
 - **Events:** Methods for automatically detecting gait events, such as foot strikes and offs
 - **gaps:** Techniques to fill missing data in your trial
 - **Plots:** Commands for easy data visualization, facilitating the interpretation of captured movements.
 - **System:**  Explore your Nexus hardware environment, providing insights into available configurations and devices for motion capture.