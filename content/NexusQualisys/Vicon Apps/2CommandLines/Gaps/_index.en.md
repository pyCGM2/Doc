---
title: "Gaps filling"
#date: 2021-12-28T11:02:05+06:00
icon: "ti-credit-card" # themify icon pack : https://themify.me/themify-icons
description: ""
# type dont remove or customize
weight: 3
---


{{< notice "info" >}}
Before running any commands, be sure your virtual python environment is activated . 
</br>
type `activate pycgm39`
{{< /notice >}}


## Burke and Lasenby 2016 -  Kalman gap filling method


Load the gait trial, then run the command

  ```bash
  pyCGM2.exe NEXUS Gaps Kalman
  ```

Add ` -h ` to know their input arguments or or refer to the [documentation API](https://pycgm2.github.io/pyCGM2/Apps/nexus.html#Kalman) 



## Gloersen gap filling method


Load the gait trial, then run the command

  ```bash
  pyCGM2.exe NEXUS Gaps Gloersen
  ```

Add ` -h ` to know their input arguments or or refer to the [documentation API](https://pycgm2.github.io/pyCGM2/Apps/nexus.html#Gloersen) 


