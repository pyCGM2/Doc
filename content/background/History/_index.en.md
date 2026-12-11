---
title: "History and Nomenclature"
#date: 2018-12-29T11:02:05+06:00
weight: 1
draft: false
---

{{< notice "info" >}}
**In short** – The CGM grew out of Sutherland's work in the 1970s, was developed in the 1980s at Newington and Helen Hayes, then spread worldwide through Vicon's *Clinical Manager* and *Plug-in Gait*. Its many names (Davis, Kadaba, VCM, PiG…) all refer to essentially the same model.
{{< /notice >}}

A family of extremely similar biomechanical models designed to be used in clinical gait analysis were developed in the 1980s. The two main groups, based at Newington Children’s Hospital, Connecticut, and the Helen Hayes Hospital in New York, communicated when developing their models (but there are now different memories about the extent of that collaboration).

### Antecedents

The origins of the model can be traced back to the work of [John Hagy and David Sutherland 1972](https://pubmed.ncbi.nlm.nih.gov/5055170/) working at the Shriner’s Hospital in San Francisco. They digitised the position of joints as estimated from biplanar cine recordings and used a three dimensional analysis to compute a range of angles that they considered clinically important. The approach was developed by a master's student [Patrick Shoemaker 1978](https://drive.google.com/file/d/1zfefOmSPVA_tPJztWLUoT0Rrssz-4G_U/view?usp=sharing) to incorporate Euler angles to represent true three dimensional joint orientation proposed by [Ed Chao 1980](https://doi.org/10.1016/0021-9290%2880%2990044-5).

{{< fig src="Sutherland femoral rotation.png" width="400" caption="Sutherland and Hagy's (1972) derivation of femoral rotation." link="https://pubmed.ncbi.nlm.nih.gov/5055170/" >}}

### Newington Children's Hospital

Jim Gage, an orthopaedic surgeon, visited Sutherland (who had moved to San Diego by this time), prior to establishing a new gait analysis service at the Newington Children's Hospital (now superseded by the [Connecticut Children's Medical Centre](https://en.wikipedia.org/wiki/Connecticut_Children's_Medical_Center)). He worked with a number of engineers including Scott Tashman, Dennis Tyburski and Roy Davis who further developed the model. The most important development was to base the angle calculation on estimations of the joint centre locations (rather than directly from the position of markers). An early version of this model was ready for the first patient seen by the service in July 1981.

Inverse dynamics were also implemented following the approach of David Winter ([1978](https://doi.org/10.1002/9780470549148))
and had been incorporated by 1985. The work is reported in two papers:

-  [Davis et al., 1991](https://doi.org/10.1016/0167-9457%2891%2990046-Z)
-  [Ounpuu et al. 1991](https://doi.org/10.1097/01241398-199105000-00012)

{{< fig src="Opening of Newington lab.jpg" width="250" caption="First child in the Newington Lab, July 1981." >}}

### Helen Hayes Hospital

Developments at Helen Hayes occurred through the mid 1980s led by Murali Kadaba building on developments from Newington. The model was shared with 6 other users of the first generation of Vicon measurement systems. Three papers from Helen Hayes were the first to describe the model in the academic literature:

- [Kadaba et al. 1989](https://doi.org/10.1002/jor.1100070611)
- [Kadaba et al. 1990](https://doi.org/10.1002/jor.1100080310)
- [Ramikrishnan et al., 1991](https://doi.org/10.1016/0021-9290%2891%2990175-M)

### Vicon

In the late 1980s Oxford Metrics (manufacturers of the [Vicon](https://www.vicon.com/) systems) realised that they needed software to make their products clinically useful and in 1991 released their *Clinical Manager* software. This incorporated a version of the CGM which was written in consultation with staff at both Newington and Helen Hayes. Over the years the code has proved particularly robust which is probably a product of the development of the new model with exhaustive cross-checking against the two independent implementations of essentially the same model. This became known as the *Vicon Clinical Manager* (VCM) model. In 1998 Vicon introduced their Workstation software and cloned the VCM model as [Plugin Gait (PiG)](https://help.vicon.com/space/Nexus220/897716532/Plug-in+Gait+Reference+Guide).

<figure style="text-align:center;margin:1.75rem auto;">
  <iframe width="480" height="300" style="max-width:100%;" src="https://www.youtube.com/embed/vyz1cFKAcgg" frameborder="0" allowfullscreen title="Vicon Clinical Manager graphical user interface"></iframe>
  <figcaption style="font-size:0.85em;color:#6c757d;font-style:italic;margin-top:0.5rem;">Vicon Clinical Manager graphical user interface.</figcaption>
</figure>

When developing PiG, Vicon added an upper body model. This has **never been published (other than in proprietary literature) or validated** and will not be considered as part of the CGM.

### Subsequent use

Many of the early and influential clinical gait analysis facilities used Vicon systems and thus the conventional gait model. Five earlier papers documented its use and properties providing validation for academic work. Jim Gage became a strong international advocate for clinical gait analysis and started running educational courses with Roy Davis and Sylvia Ounpuu from 1991 onwards which were based around the model.

A series of three textbooks consolidated the content. By the early 2000s the CGM had thus become the most widely used and understood biomechanical model for clinical gait analysis and was also used widely for non clinical use.

<figure style="text-align:center;margin:1.75rem auto;">
  <div style="display:flex;justify-content:center;gap:1rem;flex-wrap:wrap;">
    <img src="Gage I.png" alt="Gage textbook, first edition" width="180" loading="lazy">
    <img src="Gage II.png" alt="Gage textbook, second edition" width="180" loading="lazy">
    <img src="Gage III.jpg" alt="Gage textbook, third edition" width="180" loading="lazy">
  </div>
  <figcaption style="font-size:0.85em;color:#6c757d;font-style:italic;margin-top:0.5rem;">The three textbooks that consolidated the CGM-based teaching.</figcaption>
</figure>

### Nomenclature

As a result of the history outlined above the model has been referred to as the _Newington_, _Davis_, _Gage_, _Helen Hayes_, _Kadaba_, _VCM_ and _PiG_ model. This has led to considerable confusion with a misconception that there were significant differences between the models. Although there are small differences the models are essentially similar. To emphasize this Richard Baker introduced the name Conventional Gait Model when delivering a tutorial session, [_All you ever wanted to know about the Conventional Gait Model but were afraid to ask_ for the _Gait and Clinical Movement Analysis Society_](https://wwrichard.net/ayewtkatcgmbwata/) in 2003. He reinforced this terminology in his book, [_Measuring Walking: a Handbook of Clinical Gait Analysis_ (2013)](https://www.mackeith.co.uk/book/measuring-walking/).

{{< fig src="CDcover.png" width="250" alt="Conventional Gait Model CD" caption="The 2003 tutorial CD – click the image to access it." link="https://wwrichard.net/ayewtkatcgmbwata/" >}}

### Competitors

Vicon's main competitor in North America was the [_Motion Analysis Corporation_](http://www.motionanalysis.com/). Its software implemented a different model based on the Cleveland Clinic Markerset. This has never been fully described in the academic literature and remained, essentially, a proprietary model. In Europe a group led by Aurelio Cappozzo ([1995](https://doi.org/10.1016/0268-0033%2895%2991394-T)) proposed the **Calibration of Anatomical System Technique (CAST)** which was widely replicated in academic studies (and implemented by Italian manufacturer [BTS](http://www.btsbioengineering.com/)) but was not adopted much for clinical purposes outside Italy. More recently there has been a resurgence of interest in this technique which is the basis of [_Visual3d_](https://www.has-motion.ca/) modelling software from [C-Motion](https://www.has-motion.ca/). The **IOR** model from Bologna is a development of the CAST system and is probably the most validated gait model other than the CGM ([Leardini et al. 2007](https://doi.org/10.1016/j.gaitpost.2006.12.018), [Manca et al. 2010](https://doi.org/10.1016/j.gaitpost.2010.05.011)).

### Current status

Despite several acknowledged weaknesses there has been little real development of the CGM model since the mid 1980s. With a greater diversity of suppliers of gait analysis hardware and software a greater variety of biomechanical models is now available and many new centres are choosing alternatives to the CGM. The current status is that the CGM is still probably the most widely used model for clinical gait analysis and is still the preferred model for most of the more established clinical services but does not have the same predominance as it used to.
