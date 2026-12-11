---
title: "Trouver mon chemin conda"
description: "Où sont installés Miniconda et vos environnements"
draft: false
weight: 1
---

{{< notice "info" >}}
**En bref :** tapez `conda info` dans l'Anaconda Prompt.
{{< /notice >}}

1. Ouvrez l'**Anaconda Prompt**.
2. Tapez :
   ```bash
   conda info
   ```
3. Lisez les lignes :
   - **base environment** : le chemin conda (`CONDA_PATH`), par ex. `C:\Users\<vous>\miniconda3`,
   - **envs directories** : le dossier qui contient vos environnements, par ex. `C:\Users\<vous>\miniconda3\envs`.

{{< notice "tip" >}}
`conda env list` liste vos environnements et leurs dossiers. L'environnement actif est marqué d'un `*`.
{{< /notice >}}
