---
layout: page
title: "vidHMR: Video Models for Human Mesh Recovery"
description: LoRA-adapted video diffusion features for feedforward 3D human reconstruction · CMU
img: assets/img/projects/vidhmr.png
importance: 1.5
category: Projects
results:
  - title: "3DPW · Courtyard dancing"
    id: 113EFOY_Eg2I-JiEunk0Vf2bBJJmNOnxP
  - title: "3DPW · Courtyard basketball"
    id: 16TmyyPgp52DiRPXpwt2G-pduUJX5Bt2u
  - title: "Hi4D · Dance, pair 28"
    id: 1mEKKnXufRg_l-ATv-UfRWpVxBZKVWHSk
  - title: "Hi4D · Dance, pair 00"
    id: 1Go_ILQK6xnOn9rMXXZjpZup_rNJnFpyY
  - title: "Harmony4D · Grappling"
    id: 1CAv4wG15ZSXmYmuvjj49Qt5QxNYaCoYj
  - title: "Harmony4D · Mixed martial arts"
    id: 1uv2F6E3k4nIfeYacK6M2lHhkQIxC012t
failure_cases:
  - title: "3DPW · Running for the bus"
    id: 1-IChU78s16o2JM7ur4pM3oq0AhJJ1aet
  - title: "3DPW · Warm welcome"
    id: 1eHiNWhc02MXuWeTGYGe98XYpaHAg032k
  - title: "Harmony4D · Hugging"
    id: 1Lgi0q_CINvvCbcScalNPJ7CebnBbPuqa
  - title: "Harmony4D · Mixed martial arts"
    id: 18_5Y5mM1Qj4DK2fZfmR_svV6BOQqW4jz
---

**Carnegie Mellon University** · Sambhav Rohatgi, Nikita Malik, and Shruti Jain

[Result Videos](#result-videos) · [Full Results Folder](https://drive.google.com/drive/folders/1zgSLNIZbUzg6QyC0F58OWqauiWvUd5fb)

{% include figure.html path="assets/img/projects/vidhmr.png" title="vidHMR architecture: a LoRA-adapted Wan 2.2 video encoder and mask-conditioned person decoder recover SMPL meshes across a video window" class="img-fluid rounded z-depth-1" %}

### From video generation to 3D perception

**vidHMR repurposes a pretrained video diffusion model for human mesh recovery.** We adapt the Wan 2.2 diffusion transformer with LoRA to turn its learned motion and occlusion priors into features for reconstructing people in 3D. Given a video and a mask identifying a person in one frame, the model predicts their body pose, shape, and position throughout the clip in a feedforward pass, without iterative denoising.

### How it works

- **Shared video encoding:** A frozen VAE encodes an 81-frame window, followed by a single pass through the first 16 Wan 2.2 transformer blocks with trainable LoRA adapters. These video features are computed once and reused across people.
- **Person-conditioned reconstruction:** A lightweight decoder combines the prompt mask, camera-ray information, and video features through cross-attention and temporal self-attention. It predicts SMPL meshes for each frame, with geometric refinement of the person's camera-space position.
- **Synthetic-to-real training:** We first train on BEDLAM, then fine-tune on 3DPW and Harmony4D with synthetic-data replay. Adapting the backbone and following this training curriculum were key to generalization beyond the training videos.

### Quantitative results

With approximately **0.75 million training images**, compared with approximately **7 million** for SAM 3D Body, vidHMR matches its **49.1 mm MPJPE on 3DPW validation**—using roughly **9× fewer training images** for human mesh recovery, on top of the pretrained video backbone.

| Evaluation split | vidHMR MPJPE / PA-MPJPE ↓ | SAM 3D Body MPJPE / PA-MPJPE ↓ |
| :--- | :--- | :--- |
| 3DPW validation | **49.1 / 36.0 mm** | **49.1 / 32.6 mm** |
| 3DPW test | 63.5 / 42.0 mm | 54.3 / 36.4 mm |

Both methods are evaluated on the same frames and 12 shared body joints. MPJPE measures joint-position error; PA-MPJPE measures it after rigid alignment with scale. The checkpoint was selected on validation, so the held-out test results are shown separately. This comparison uses ground-truth camera intrinsics, a person mask for vidHMR, and a bounding-box prompt for SAM 3D Body.

### Result videos

Examples span everyday motion, dancing, sports, and close human interaction. Play the videos below or open them directly in Drive.

<div class="row">
  {% for video in page.results %}
  <div class="col-md-6 mb-4">
    <h4 class="h6">{{ video.title }}</h4>
    <div class="embed-responsive embed-responsive-16by9">
      <iframe class="embed-responsive-item" src="https://drive.google.com/file/d/{{ video.id }}/preview" title="{{ video.title }} — vidHMR result" loading="lazy" allow="autoplay; fullscreen" allowfullscreen></iframe>
    </div>
    <a class="small" href="https://drive.google.com/file/d/{{ video.id }}/view" target="_blank" rel="noopener noreferrer">Open video in Drive ↗</a>
  </div>
  {% endfor %}
</div>

<details class="mb-4">
  <summary class="mb-3">Failure cases and limitations</summary>
  <p>These examples show where reconstruction remains challenging. The current system processes independent 81-frame windows and assumes a person mask and known camera intrinsics; cross-window consistency and automatically generated masks remain future work.</p>
  <div class="row">
    {% for video in page.failure_cases %}
    <div class="col-md-6 mb-4">
      <h4 class="h6">{{ video.title }}</h4>
      <div class="embed-responsive embed-responsive-16by9">
        <iframe class="embed-responsive-item" src="https://drive.google.com/file/d/{{ video.id }}/preview" title="{{ video.title }} — vidHMR failure case" loading="lazy" allow="autoplay; fullscreen" allowfullscreen></iframe>
      </div>
      <a class="small" href="https://drive.google.com/file/d/{{ video.id }}/view" target="_blank" rel="noopener noreferrer">Open video in Drive ↗</a>
    </div>
    {% endfor %}
  </div>
</details>
