---
layout: page
title: Cross-View Re-Identification and Multimodal Casualty Assessment
description: Scene graphs, thermal/near-IR identity association, and VLM adaptation for UAV perception · AIRLab, CMU
img: assets/img/projects/darpa_triage.png
importance: 1
category: Projects
---

**Advisors:** Prof. John Galeotti and Prof. Sebastian Scherer, AIRLab, Carnegie Mellon University

[Project Website](https://mscvprojects.ri.cmu.edu/2026teamf21/)

[Poster](https://drive.google.com/file/d/1B4ta0mYtSjabW7_4Pv8o20r-UGhR_sjz/view)

---

{% include figure.html path="assets/img/projects/darpa_triage.png" title="DARPA Triage Pipeline" class="img-fluid rounded z-depth-1" %}

At AIRLab, I developed a pipeline for tracking and re-identifying casualties across thermal UAV views without GPS for the DARPA Triage Challenge. Qwen3-VL and SAM 3 generate tracklets, which I project onto shared ground maps reconstructed with COLMAP. I then combine DBSCAN spatial clustering with AnyThermal appearance matching to link visually similar casualties across views. On the annotated benchmark, the pipeline achieved **64.33% B³ F1** for identity grouping and **60.77% bounding-box F1**. Extending this work to match aerial thermal and ground-based near-infrared video is an ongoing research goal.

A complementary part of the project addresses limited paired RGB–thermal data through conditional image generation and VLM fine-tuning with **LoRA and GRPO**. Together, these efforts connect identity association with multimodal visual understanding.
