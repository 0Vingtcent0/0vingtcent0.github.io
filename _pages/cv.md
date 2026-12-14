---
layout: page
permalink: /cv/
title: Curriculum Vitae
nav_title: CV
nav: true
nav_order: 4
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
  @media (max-width: 575px) {
    .academic-entry { display: block; }
    .academic-entry .academic-date { display: block; margin-top: .15rem; white-space: normal; }
  }

  .cv-download {
    margin: 1.2rem 0 1.5rem;
  }

  .cv-download-btn {
    display: inline-flex;
    align-items: center;
    gap: .5rem;
    padding: .5rem 1rem;
    border: 1px solid var(--global-theme-color);
    border-radius: 5px;
    color: var(--global-theme-color);
    background-color: transparent;
    font-size: .9rem;
    font-weight: 500;
    text-decoration: none !important;
    transition: background-color .2s ease, color .2s ease;
  }

  .cv-download-btn:hover {
    background-color: var(--global-theme-color);
    color: var(--global-bg-color);
  }

</style>

**Yuwen Zeng** — PhD Candidate in Computer Vision  
Biomedical Image Analysis & Machine Learning  
Image & Vision Team, PRISME Laboratory, INSA Centre Val de Loire, France

[Email](mailto:yuwen.zeng@insa-cvl.fr) · [Google Scholar](https://scholar.google.com/citations?user=gIuwJbgAAAAJ) · [ORCID](https://orcid.org/0009-0005-7902-9651) · [GitHub](https://github.com/0Vingtcent0)

<div class="cv-download">
  <a href="{{ '/assets/pdf/Yuwen_Zeng_CV.pdf' | relative_url }}"
     class="cv-download-btn"
     download="Yuwen_Zeng_CV.pdf">
    <i class="fa-solid fa-file-pdf" aria-hidden="true"></i> Download CV (PDF)
  </a>
</div>

<h2 class="academic-section">Research Interests</h2>

Label-efficient learning, semi-supervised learning, weakly supervised learning, positive–negative–unlabeled learning, self-supervised learning, representation learning, foundation models, and cell instance segmentation.

<h2 class="academic-section">Education</h2>

<div class="academic-entry">
  <h3>PhD Candidate — Computer Vision &amp; Biomedical Image Analysis</h3>
  <span class="academic-date">2023–Present</span>
</div>
<p class="academic-meta">INSA Centre Val de Loire, France</p>

PRISME Laboratory, Image & Vision Team  
Expected PhD defense: February–March 2027.

<div class="academic-entry">
  <h3>Master&#x27;s Degree in Complex Systems Engineering — Systems Optimization and Security (OSS)</h3>
  <span class="academic-date">2022–2023</span>
</div>
<p class="academic-meta">University of Technology of Troyes (UTT), France</p>

<div class="academic-entry">
  <h3>Master&#x27;s Degree in Distribution and Purchasing (DISA)</h3>
  <span class="academic-date">2017–2019</span>
</div>
<p class="academic-meta">Aix-Marseille University (AMU), France</p>

<div class="academic-entry">
  <h3>Bachelor&#x27;s Degree in Logistics Management</h3>
  <span class="academic-date">2012–2016</span>
</div>
<p class="academic-meta">Beijing University of Chemical Technology (BUCT), China</p>

<h2 class="academic-section">Publications &amp; Manuscripts</h2>

**Y. Zeng**, A. Hafiane, and H. Laurent. “MUST: Mean-Teacher Inspired and Uncertainty-Aware Semi-Supervised Transformer for Cell Instance Segmentation.” *IEEE Journal of Biomedical and Health Informatics*, 2026. [DOI](https://doi.org/10.1109/JBHI.2026.3738295).

**Y. Zeng**, A. Hafiane, and H. Laurent. “CaRe-PNU: Contrast-Aware Reliable Positive–Negative–Unlabeled Supervision for Fluorescence Nuclear Segmentation.” *Manuscript under review at IEEE International Symposium on Biomedical Imaging (ISBI 2027).*

<h2 class="academic-section">Research Experience</h2>

<div class="academic-entry">
  <h3>RePNU-EM — Sparse-to-Dense Cell Segmentation</h3>
  <span class="academic-date">Ongoing research</span>
</div>

- Developing a representation-initialized expectation–maximization (EM) framework to recover dense segmentation masks from reliable sparse P/N/U supervision.
- Exploring extensions to instance segmentation and cell tracking.

<div class="academic-entry">
  <h3>CaRe-PNU — Reliable Sparse P/N/U Label Generation</h3>
  <span class="academic-date">2025–2026</span>
</div>

- Developed a candidate-agnostic framework for identifying reliable foreground and background labels from imperfect segmentation candidates.
- Investigated reliable sparse supervision for fluorescence nuclear segmentation and its use in downstream segmentation models.

<div class="academic-entry">
  <h3>MUST — Semi-Supervised Cell Instance Segmentation</h3>
  <span class="academic-date">2023–2025</span>
</div>

- Developed a semi-supervised Transformer framework with adaptive supervised warm-up, soft EMA-teacher consistency, and uncertainty-aware reliability weighting.
- Achieved an Overall F1 of 0.8878 on the NeurIPS22-CellSeg tuning set with 10% labeled target-domain data after external supervised pretraining. Improved over standard Mean Teacher by 4.04 percentage points across five matched random seeds.

<div class="academic-entry">
  <h3>Semantic Segmentation under Imperfect Supervision — Master&#x27;s Research Internship</h3>
  <span class="academic-date">2023</span>
</div>
<p class="academic-meta">University of Technology of Troyes (UTT), France</p>

- Investigated how noisy, incomplete, and degraded annotations affect semantic segmentation on PASCAL VOC 2012, exploring robust training strategies.

<h2 class="academic-section">Teaching Experience</h2>

<div class="academic-entry">
  <h3>Part-time Teaching Instructor</h3>
  <span class="academic-date">2024–Present</span>
</div>
<p class="academic-meta">INSA Centre Val de Loire, France</p>

- **Signal Processing** (40 hours; Year 2, undergraduate level): MATLAB-based practical sessions on noise analysis, autocorrelation, Butterworth filtering, and speech recognition.
- **Computer Vision** (23 hours; Year 5, master's level): OpenCV and DepthAI practical sessions on object detection and tracking.

<h2 class="academic-section">Academic Service</h2>

<div class="academic-entry">
  <h3>Ad hoc Reviewer</h3>
  <span class="academic-date">2026</span>
</div>
<p class="academic-meta">IEEE Journal of Biomedical and Health Informatics (JBHI)</p>


<h2 class="academic-section">Technical Skills</h2>

- **Computing & HPC:** GPU-accelerated model training (NVIDIA H100/V100), SLURM, Linux
- **Programming & research tools:** Python, MATLAB, LaTeX, C++
- **Frameworks & libraries:** PyTorch, OpenCV, MONAI

<h2 class="academic-section">Additional Information</h2>

**Additional credential:** MITx MicroMasters in Statistics and Data Science  
**Languages:** Chinese (native), French (DELF B2), English (fluent)

<h2 class="academic-section">Earlier Professional Experience</h2>

<div class="academic-entry academic-compact">
  <h3>Supply Chain Consultant <span class="academic-place">— INSPECTRON, Brussels, Belgium</span></h3>
  <span class="academic-date">2021–2022</span>
</div>

<div class="academic-entry academic-compact">
  <h3>Logistics Consultant <span class="academic-place">— CLEARANGO, Liège, Belgium</span></h3>
  <span class="academic-date">2020–2021</span>
</div>

<div class="academic-entry academic-compact">
  <h3>Operations Team Leader <span class="academic-place">— SINOTRANS AIR FRANCE, Puteaux, France</span></h3>
  <span class="academic-date">2019–2020</span>
</div>

