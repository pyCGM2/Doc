---
title: "Events"
#date: 2021-12-28T11:02:05+06:00
icon: "ti-credit-card" # themify icon pack : https://themify.me/themify-icons
description: ""
# type dont remove or customize
weight: 2
---


{{< notice "info" >}}
Before running any commands, be sure your virtual python environment is activated. 
{{< /notice >}}

## Gait event methods

### Zeni et al 2008 


{{< notice "note" >}}
  Zeni's algorithm is kinematic-based methdo. It requires pelvic markers ( LPSI-RPSI) and foot markers (LHEE, LTOE and  RHEE, RTOE repectively) for detecting foot contacts </br>
{{< /notice >}}


Load the gait Trial, then run the command

  ```bash
  pyCGM2.exe NEXUS Events Zeni
  ```

Add ` -h ` to know their input arguments or or refer to the [documentation API](https://pycgm2.github.io/pyCGM2/Apps/nexus.html#Zeni) 


### Oconnor et al 2007  


{{< notice "note" >}}
  Oconnor's algorithm is kinematic-based method. It requires foot markers (LHEE, LTOE and  RHEE, RTOE repectively) for detecting foot contacts </br>

{{< /notice >}}


Load the gait Trial, then run the command

  ```bash
  pyCGM2.exe NEXUS Events Oconnor
  ```


### Intellevent -Dumphart et al 2023 - 


{{< notice "note" >}}
  Intellevent algorithm is Deep learning based algorithm. It requires foot markers (LHEE, LTOE and  RHEE, RTOE repectively) for detecting foot contacts </br>

{{< /notice >}}


Load the gait Trial, then run the command

  ```bash
  pyCGM2.exe NEXUS Events Intellevent
  ```



