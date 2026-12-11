---
title: "QTM"
#date: 2021-12-28T11:02:05+06:00
icon: "ti-credit-card" # themify icon pack : https://themify.me/themify-icons
description: ""
# type dont remove or customize
weight: 2
---

From pyCGM2 5.0, the whole Qualisys workflow runs inside QTM: gait events and gap filling from the **pyCGM2 menu**, then modelling, processing and the Word report from the **CGM2 Full workflow** analysis of the pyCGM2 QTM project.

{{< notice "info" >}}
This page assumes that the pyCGM2 QTM project is open in QTM, that the pyCGM2 menu is installed and that its Python interpreter is chosen. If not, see [Qualisys QTM installation]({{< relref "/Installation/qualisys qtm" >}}).
{{< /notice >}}

{{< cards >}}
{{< card num="1" title="The pyCGM2 menu" link="#the-pycgm2-menu" badge="Each gait trial" more="Go" >}}Gap filling and gait events on the opened measurement.{{< /card >}}
{{< card num="2" title="CGM2 Full workflow" link="#the-cgm2-full-workflow-analysis" badge="Whole session" more="Go" >}}Generate Session, CGM2 Modelling, CGM2 Processing.{{< /card >}}
{{< card num="3" title="Word report" link="#word-report" badge="Output" more="Go" >}}`gaitReport.docx` and your own templates.{{< /card >}}
{{< /cards >}}


### The QTM-pyCGM2 flowchart

<div style="text-align:center;margin:1.5rem 0;">

{{< mermaid align="left" theme="neutral" >}}
flowchart LR

  subgraph menu[pyCGM2 menu - for each gait trial]
    direction TB
    open[open the measurement]
    gaps[*Gap filling* - optional]
    events[*Gait events* > Zeni / O'Connor / IntellEvent]
    check[check the events in the time bar]
    save[save the measurement]
    open-->gaps-->events-->check-->save
  end

  subgraph workflow[QTM analysis *CGM2 Full workflow*]
    direction TB
    generate[Generate Session]
    modelling[CGM2 Modelling]
    processing[CGM2 Processing]
    generate-->modelling-->processing
  end

  report[gaitReport.docx in the session folder]

  menu--->workflow--->report
{{< /mermaid >}}

</div>


### The pyCGM2 menu

The **pyCGM2** menu of the QTM menu bar works on the opened measurement. Each command exports the measurement to a c3d file next to the `.qtm` file, runs pyCGM2 with the Python interpreter of your pyCGM2 environment, then writes the result (trajectories or events) back into the opened measurement. Messages are shown in the QTM terminal while pyCGM2 runs; QTM is busy until the command ends.

{{< notice "note" >}}
The measurement must be saved once before using the menu: the c3d file is written next to the `.qtm` file.
{{< /notice >}}

| Menu | Item | What it does |
|---|---|---|
| Gap filling | Kalman (all markers) | fills the gaps of all markers with a Kalman filter |
| | Gloersen (all markers) | fills the gaps of all markers with the Gloersen method |
| | Rigid body (one marker)... | reconstructs one marker from 3 markers of the same segment, using a static c3d to calibrate the segment |
| Gait events | Zeni (kinematic) | detects foot strikes and foot offs with the Zeni method |
| | O'Connor (kinematic) | detects foot strikes and foot offs with the O'Connor method |
| | IntellEvent (deep learning) | detects foot strikes and foot offs with the IntellEvent models |
| pyCGM2 | Session overview (c3d files) | shows a table of the processing state of the c3d files of the measurement folder |
| pyCGM2 | Python interpreter... | chooses the `python.exe` of the pyCGM2 conda environment |
| pyCGM2 | Open log | opens `pyCGM2-QTM-menu.log`, the log of the menu, in the measurement folder |


#### Gap filling (optional)

*Gap filling > Kalman (all markers)* and *Gap filling > Gloersen (all markers)* only write the frames that have no sample in QTM: the existing samples are kept.

*Gap filling > Rigid body (one marker)...* asks for:

1. the marker to reconstruct,
2. three markers of the same segment, separated by spaces,
3. the static c3d file used to calibrate the segment.

Check the filled trajectories, then save the measurement.


#### Gait events

For each gait trial:

1. open the measurement,
2. select *Gait events > Zeni (kinematic)*, *Gait events > O'Connor (kinematic)* or *Gait events > IntellEvent (deep learning)*. If the measurement already has events, the menu asks whether to replace them,
3. check the events in the time bar of QTM (*Left/Right Foot Strike*, *Left/Right Foot Off*) and correct them by hand if needed,
4. **save the measurement**: the CGM2 workflow reads the events saved in the `.qtm` file.

{{< notice "tip" >}}
If a command reports anomalies, a warning box gives the path of the log. *Open log* opens it.
{{< /notice >}}


### The CGM2 Full workflow analysis

Once the events of all gait trials are saved, select the session and run the **CGM2 Full workflow** analysis. It chains three analyses, which can also be run one by one:

1. **Generate Session**: exports the session settings and the c3d files of the measurements into the session folder.
2. **CGM2 Modelling** (`pyCGM2 QTM CGM Modelling`): calibration on the static trial (plus the functional knee calibration for CGM2.6), then fitting of the gait trials. The model is the one set in the *CGM2 Model* field of the session (default: CGM2.3-skinClusters).
3. **CGM2 Processing** (`pyCGM2 QTM CGM Processing`): gait cycle analysis and Word report (`gaitReport.docx` in the session folder).

The CGM2 Modelling and CGM2 Processing steps run in a command window. If a step fails or detects an anomaly, its command window stays open: read the message, then the log.


### Word report

Two fields of the session control the report.

**Create Word report** (default: yes): decides whether CGM2 Processing makes the Word report. With *No*, CGM2 Processing only converts the gait events, e.g. when the report is made with the report generator of QTM.

**Report template** (default: `gaitreport_EN.docxtpl`): the Word template of the report. It is either a full path, or a file name looked for in:

1. the `Templates` folder of the QTM project,
2. then `pyCGM2/Settings/templates`, which holds:
   - `gaitreport_EN.docxtpl`: English, no header,
   - `gaitreport_Nantes.docxtpl`: French, header of the Nantes lab.

To use your own template:

- copy one of the templates into the `Templates` folder of the project under a new name,
- edit it in Word: header, logo, styles, fixed text,
- keep the `{{ ... }}` and `{% ... %}` tags: pyCGM2 fills them with the patient, the conditions and the figures,
- set its name in the *Report template* field of the session (or as its default in `Settings.paf`).

{{< notice "warning" >}}
A template that is not found is an error: the report is then made with `gaitreport_EN.docxtpl`. The log of the processing gives the template used.
{{< /notice >}}


### Command line

The CGM2 Modelling and CGM2 Processing analyses call the `pyCGM2 QTM` command. You can also run it yourself from the Anaconda Prompt, e.g. to re-run the processing of a session folder already generated by QTM:

```bash
conda activate pycgm310
pyCGM2 QTM CGM Modelling --session-path "C:\Data\Patient01\Session01"
pyCGM2 QTM CGM Processing --session-path "C:\Data\Patient01\Session01" --normative Schwartz2008:Slow --no-open
```

| Command | Argument | Default | Description |
|---|---|---|---|
| `pyCGM2 QTM CGM Modelling` | `--sessionFile` | `session.xml` | session file exported by QTM |
| | `--session-path` | current folder (as run by QTM) | session folder |
| | `--debug` | | logger in debug mode |
| `pyCGM2 QTM CGM Processing` | `--sessionFile` | `session.xml` | session file exported by QTM |
| | `--session-path` | current folder (as run by QTM) | session folder |
| | `--normative` | from the session | normative dataset as `file:modality`, e.g. `Schwartz2008:Free` |
| | `--template` | *Report template* field of the session | Word template of the report: full path, or file name in the `Templates` folder of the QTM project or of pyCGM2 |
| | `--no-open` | | do not open the report in Word |
| | `--debug` | | logger in debug mode |

The command returns an exit code of 1 when a step fails or detects an anomaly: this is what keeps the command window of QTM open.

{{< notice "info" >}}
`pyCGM2 QTM GaitEvents` is an older command detecting gait events from the session file. Use the *Gait events* items of the pyCGM2 menu instead.
{{< /notice >}}

See the [API documentation](https://pycgm2.github.io/pyCGM2/Apps/qtm.html) for the reference generated from the code.


### Logs

The logs are written in the session folder:

- `pyCGM2-QTM-CGM2-Modelling.log`: CGM2 Modelling,
- `pyCGM2-QTM-CGM2-Processing.log`: CGM2 Processing,
- `pyCGM2-QTM-menu.log`: commands of the pyCGM2 menu (opened with *pyCGM2 > Open log*).

pyCGM2 messages are also shown in the QTM Messages window.
