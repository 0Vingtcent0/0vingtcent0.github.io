---
layout: page
permalink: /research/
title: Research
nav: true
nav_order: 3
---

<style>
  /* Local academic-page layout; no global theme override. */
  .academic-entry {
    display: flex;
    align-items: baseline;
    justify-content: space-between;
    flex-wrap: wrap;
    gap: .15rem 1.25rem;
    margin: 1.05rem 0 .25rem;
  }
  .academic-entry > :first-child { flex: 1 1 16rem; min-width: 0; }
  .academic-entry h2, .academic-entry h3 {
    font-size: 1.12rem;
    font-weight: 600;
    line-height: 1.45;
    margin: 0;
  }
  .academic-entry time, .academic-date {
    flex: 0 0 auto;
    font-size: .88rem;
    font-variant-numeric: tabular-nums;
    opacity: .8;
    white-space: nowrap;
  }
  .academic-meta { font-size: .92rem; margin: .15rem 0 .55rem; opacity: .85; }
  .academic-entry .academic-place { font-weight: 400; }
  .academic-section {
    font-size: 1.4rem;
    font-weight: 500;
    margin: 2rem 0 .8rem;
    padding-bottom: .35rem;
    border-bottom: 1px solid var(--global-divider-color, rgba(128,128,128,.25));
  }
  .research-entry { margin-top: 1.5rem; }
  .research-entry h2 { font-size: 1.3rem; }
  .academic-compact { margin: .75rem 0; }
  .research-figure { margin: .9rem 0 1.15rem; }
  .research-figure img {
    display: block;
    width: 100%;
    height: auto;
    border-radius: 4px;
    background: #fff;
  }
  .research-figure figcaption {
    margin-top: .35rem;
    font-size: .85rem;
    opacity: .8;
    text-align: center;
  }
  .research-entry { border-top: 1px solid var(--global-divider-color, rgba(128,128,128,.25)); padding-top: 1rem; }
  @media (max-width: 575px) {
    .academic-entry { display: block; }
    .academic-entry .academic-date { display: block; margin-top: .15rem; white-space: normal; }
  }
</style>

My research focuses on label-efficient deep learning for biomedical image analysis, with a particular emphasis on cell and nuclear segmentation under limited and imperfect supervision.

I investigate how unlabeled data, imperfect segmentation candidates, and learned visual representations can be exploited to construct reliable supervision and reduce the need for dense manual annotations. My current research spans semi-supervised learning, reliable sparse label generation, and sparse-to-dense segmentation, with broader interests in biomedical foundation models and multimodal representation learning.

<div class="academic-entry research-entry">
  <h2>RePNU-EM — Sparse-to-Dense Cell Segmentation</h2>
  <span class="academic-date">Ongoing research</span>
</div>

Reliable sparse labels can provide highly informative supervision, but their limited spatial coverage makes dense segmentation challenging.

Building on reliable positive–negative–unlabeled (P/N/U) supervision, I am developing a representation-initialized expectation–maximization (EM) framework that exploits learned feature representations to infer dense segmentation masks from sparse labels.

The current research focuses on semantic segmentation, with ongoing extensions toward instance segmentation and cell tracking.

<div class="academic-entry research-entry">
  <h2>CaRe-PNU — Reliable Sparse P/N/U Supervision</h2>
  <span class="academic-date">2025–2026</span>
</div>
<p class="academic-meta">Under review at IEEE ISBI 2027</p>

Imperfect segmentation candidates can contain valuable information even when their full masks are unreliable. Rather than treating every predicted pixel as a training label, CaRe-PNU identifies reliable foreground and background regions while leaving ambiguous pixels unlabeled.

The proposed candidate-agnostic framework combines contrast-aware positive certification and multi-cue negative certification to construct reliable sparse positive–negative–unlabeled (P/N/U) supervision for fluorescence nuclear segmentation.

The study investigates both the reliability of the generated labels and their effectiveness in training downstream segmentation models without dense manual annotations.

<figure class="research-figure">
  <a href="{{ '/assets/img/research/care-pnu-framework.png' | relative_url }}"
     target="_blank" rel="noopener noreferrer">
    <img src="{{ '/assets/img/research/care-pnu-framework.png' | relative_url }}"
         alt="CaRe-PNU framework"
         width="3200" height="701" loading="lazy">
  </a>
  <figcaption>
    CaRe-PNU overview: from candidate masks to reliable sparse
    P/N/U labels and downstream segmentation. Click to enlarge.
  </figcaption>
</figure>

<div class="academic-entry research-entry">
  <h2>MUST — Semi-Supervised Cell Instance Segmentation</h2>
  <span class="academic-date">2023–2025</span>
</div>
<p class="academic-meta">Published in IEEE Journal of Biomedical and Health Informatics (JBHI), 2026</p>

MUST is a semi-supervised Transformer framework that leverages labeled and unlabeled microscopy images for cell instance segmentation. It combines adaptive supervised warm-up, soft EMA-teacher consistency, and uncertainty-aware reliability weighting to improve learning under limited annotation availability.

<figure class="research-figure">
  <a href="{{ '/assets/img/research/must-graphical-abstract.png' | relative_url }}" target="_blank" rel="noopener noreferrer">
    <img src="{{ '/assets/img/research/must-graphical-abstract.png' | relative_url }}" alt="MUST graphical abstract: microscopy inputs, external pretraining, semi-supervised adaptation, and representative segmentation results" width="2400" height="1073" loading="lazy">
  </a>
  <figcaption>MUST graphical abstract. Click to enlarge.</figcaption>
</figure>

With external supervised pretraining and only 10% of the labeled target-domain data, MUST achieved an overall F1 score of 0.8878 on the Multimodality Cell Segmentation Challenge (CellSeg) tuning set. Across five matched random seeds, MUST improved the overall F1 score over the standard Mean Teacher baseline by 4.04 percentage points.

[Paper](https://doi.org/10.1109/JBHI.2026.3738295) · [Code](https://github.com/0Vingtcent0/MUST) · [Full framework]({{ '/assets/img/research/must-framework.png' | relative_url }})
