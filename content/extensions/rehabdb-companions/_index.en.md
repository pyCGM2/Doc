---
title: "Rehab-DB & Companions"
description: "Clinical database and processing interfaces built on pyCGM2"
weight: 1
---

This page presents the tools that bring pyCGM2 into the daily clinical routine of the PM&R department of the University Hospital of Nantes.

{{< notice "note" >}}
  These tools are developed in-house and are not publicly distributed. They can be presented upon request at fabien.leboeuf@chu-nantes.fr.
{{< /notice >}}

## Rehab-DB

Rehab-DB is a web application, hosted on the hospital network, that gathers all the instrumented assessments of a patient in a single place. From the patient identifier, clinicians access:

 * the patient information and clinical history: EMG, botulinum toxin injections, surgery;
 * every assessment module of the department: clinical gait analysis (AQM), Lokomat, functional tests, clinical examinations, GRAIL, GAITRite and force plate tests.

{{< fig src="rehabdb-main.png" alt="Rehab-DB - patient home page" caption="Rehab-DB - patient home page" >}}

The **GaitLab** module is dedicated to clinical gait analysis. It lists the sessions and their conditions (context, nerve block, task, shoes, orthosis, external aid…), links the medical reports, and displays key clinical indicators — GPS, walking speed, cadence, step length and step width — against normative bands, with the change from the previous session.

{{< fig src="rehabdb-gaitlab.png" alt="Rehab-DB - GaitLab module" caption="Rehab-DB - GaitLab module" >}}


## Companions

The Companions are desktop applications which add a layer on top of pyCGM2 to make it more user-friendly. They drive pyCGM2 from a graphical interface, hide the command lines behind a workflow designed for clinicians and lab engineers, and feed their outputs back to Rehab-DB.

{{< cards cols="2" >}}
{{< card icon="ti-pulse" title="pyCGM2 Companion" link="#pycgm2-companion--gait-analysis" badge="Gait analysis" more="See" >}}Process a gait analysis session: EMG, CGM pipeline in Nexus, link with Rehab-DB.{{< /card >}}
{{< card icon="ti-stats-up" title="Force Plate Companion" link="#force-plate-companion--functional-tests" badge="Functional tests" more="See" >}}Process jumps, squats and standing tests performed on force plates.{{< /card >}}
{{< /cards >}}

### pyCGM2 Companion — gait analysis

The pyCGM2 Companion is the entry point for processing a gait analysis session. Its interface combines:

 * a **file explorer** to select the session folder;
 * an **Eclipse** view which reads the Vicon Nexus database files (`.enf`) of the patient, the session and the trials, and shows which trials have a c3d;
 * a **control panel** organized in tabs:
   * **EMG** — channel-to-muscle mapping, side, reference normal activity and filtering parameters (band-pass, envelope), saved as an `emg.settings` file ready for pyCGM2;
   * **Nexus** — every step of the CGM pipeline: calibration and fitting (CGM version, flat foot, marker diameter, …), knee calibration, events, gap filling and plots;
   * **DB** — link with Rehab-DB.

Screenshots of the pyCGM2 Companion:

{{< tabs >}}
{{% tab "EMG" %}}
{{< fig src="Companion-Main.png" alt="pyCGM2 Companion - EMG configuration" caption="EMG tab: channel-to-muscle mapping and filtering." >}}
{{% /tab %}}
{{% tab "Nexus" %}}
{{< fig src="companion-nexus.png" alt="pyCGM2 Companion - Nexus panel" caption="Nexus tab: the steps of the CGM pipeline." >}}
{{% /tab %}}
{{% tab "Eclipse" %}}
{{< fig src="companion-eclipse.png" alt="pyCGM2 Companion - Eclipse view" caption="Eclipse view: patient, session and trials of the Nexus database." >}}
{{% /tab %}}
{{< /tabs >}}

### Force Plate Companion — functional tests

The Force Plate Companion processes the functional tests performed on force plates:

<p><span class="badge badge-light border mr-1 mb-1" style="font-size:.8em;font-weight:500">standing</span> <span class="badge badge-light border mr-1 mb-1" style="font-size:.8em;font-weight:500">squat</span> <span class="badge badge-light border mr-1 mb-1" style="font-size:.8em;font-weight:500">counter movement jump</span> <span class="badge badge-light border mr-1 mb-1" style="font-size:.8em;font-weight:500">squat jump</span> <span class="badge badge-light border mr-1 mb-1" style="font-size:.8em;font-weight:500">Abalakov jump</span> <span class="badge badge-light border mr-1 mb-1" style="font-size:.8em;font-weight:500">single leg jump</span> <span class="badge badge-light border mr-1 mb-1" style="font-size:.8em;font-weight:500">drop jump</span> <span class="badge badge-light border mr-1 mb-1" style="font-size:.8em;font-weight:500">land and hold jump</span> <span class="badge badge-light border mr-1 mb-1" style="font-size:.8em;font-weight:500">hop jump</span> <span class="badge badge-light border mr-1 mb-1" style="font-size:.8em;font-weight:500">hop and return jump</span></p>

From the active Nexus trial, it:

 * automatically detects the events of the test (weighing, movement onset, take-off, landing, end), which the operator can adjust;
 * estimates the body mass of the subject;
 * computes the test metrics and displays the pyCGM2 graphical report;
 * saves the trial in Nexus and in the database, session by session.

{{< fig src="companion-ForcePlate.png" alt="Force Plate Companion" caption="Force Plate Companion" >}}
