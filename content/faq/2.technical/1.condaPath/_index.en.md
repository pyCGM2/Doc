---
title: "How to find my conda path"
description: "Where Miniconda and your environments are installed"
draft: false
weight: 1
---

{{< notice "info" >}}
**In short:** type `conda info` in the Anaconda Prompt.
{{< /notice >}}

1. Open the **Anaconda Prompt**.
2. Type:
   ```bash
   conda info
   ```
3. Read the lines:
   - **base environment**: the conda path (`CONDA_PATH`), e.g. `C:\Users\<you>\miniconda3`,
   - **envs directories**: the folder holding your environments, e.g. `C:\Users\<you>\miniconda3\envs`.

{{< notice "tip" >}}
`conda env list` lists your environments and their folders. The active one is marked with `*`.
{{< /notice >}}
