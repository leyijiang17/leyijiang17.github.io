---
title: "GHOST: Gene-regulation and Homeostasis in Optimal Single-cell Transport" 
date: 2026-12-29
tags: ["Optimal transport", "Single-cell transcriptomics", "Gene regulatory networks", "Hodge decomposition"]
author: ["Heather A. Harrington","Asgar Jamneshan","Leyi Jiang","Martin Keller-Ressel","Kelly Maggs","Maximilian Wiesmann"]
description: "" 
summary: "This paper introduces GHOST, which infers cell-population dynamics in homeostasis from single-snapshot data by combining optimal transport with gene regulatory constraints." 
status: "Preprint"
journal: ""
cover:
    image: "paper4.png"
    alt: "Optimal transport on the pair of pants"
    relative: true

---

---

##### Download

+ [You can find the paper here.](https://arxiv.org/abs/2612.46729)

---

##### Abstract

We infer evolutionary dynamics for cell populations in homeostasis from single time-snapshot data modeled as transport plans of Markov processes. Additional biological input is provided by a gene regulatory network. Consistency with its regulatory relations constrains the dynamics of the inferred transport plan. Combined with the principle of least effort this is encoded in a discrete optimal transport problem with equal marginals. No assumption on a pre-specified SDE model is being made: the underlying process is Markovian with transitions determined by the transport plan. On a simulated Waddington landscape, we use a Hodge decomposition to distinguish cyclic motion from branching towards two terminal cell fates. In human dermal fibroblasts, GHOST recovers the known direction of cell-cycle progression in the first two principal components, using only the signs of RNA splicing and decay as regulatory input.

---

##### GHOST recovers the direction of the cell cycle of dermal fibroblasts

![](paper4cellcycle.png)

---

##### Related material

+ [GHOST](https://github.com/leyijiang17/ghost) is the Python package for GHOST.
+ [ghost-paper](https://github.com/leyijiang17/ghost-paper) contains the examples from the paper.
