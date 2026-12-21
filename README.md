<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&text=A+GitHub+Portfolio&fontSize=50&fontAlignY=85&fontColor=22DAB0FF&height=100&section=header" width="100%"/>
</p>

[![Typing SVG](https://readme-typing-svg.herokuapp.com?vCenter=true&center=true&color=22DAB0FF&width=1000&lines=Ph.D.+student+in+Medical+Physics+%40+Georgia+Tech;Accelerating+proton+therapy+with+GPU+%2B+ML;Monte+Carlo%2C+diffusion+models%2C+microdosimetry;A+showcase+of+my+PhD+research+%E2%80%94+take+a+look!)](https://git.io/typing-svg)

---

## 👋 About Me

I'm **Arnav Menon**, a Ph.D. student in the **Nuclear & Radiological Engineering and Medical Physics (NREMP)** program at **Georgia Tech**. I work at the intersection of **computational radiation transport** and **machine learning**, with the goal of making high-fidelity proton therapy simulation fast enough to use inside the clinical loop.

- 🔬 **Research focus** — GPU-accelerated Monte Carlo dose calculation and ML surrogate models (diffusion models, PINNs) for proton therapy.
- 🎯 **Why it matters** — proton therapy spares healthy tissue, but planning it well demands enormous simulation. I build methods that keep the physics accurate while cutting the compute from hours to seconds.
- 🧪 **Toolkit** — `TOPAS` / `Geant4` Monte Carlo, `CUDA`, `PyTorch`, inverse optimization, and microdosimetry.
- 🌱 **Currently** — connecting microdosimetric lineal-energy spectra to variable proton RBE, and accelerating ridge-filter design.
- 📫 **Reach me** — open an issue, or connect — always happy to talk medical physics, Monte Carlo, and ML for science.

---

## 🔬 Research & Project Showcase

<table border="0">
  <tr>
    <td width="33.3%" valign="top">
      <a href="https://github.com/amenon83/SIEMAC_card">
        <img src="./assets/siemac_card.png" width="100%" alt="Accelerated SIEMAC — ridge-filter SOBP optimization"/>
      </a>
      <p align="center">
        <a href="https://github.com/amenon83/SIEMAC_card"><b>⚡ Accelerated SIEMAC</b></a><br/>
        <sub>Inverse-optimized <b>sparse ridge filter</b> that shapes a pristine proton peak into a flat spread-out Bragg peak — GPU/ML-accelerated.</sub><br/><br/>
        <code>TOPAS</code> <code>CUDA</code> <code>PyTorch</code> <code>Optimization</code>
      </p>
    </td>
    <td width="33.3%" valign="top">
      <a href="https://github.com/amenon83/lineal-energy">
        <img src="./assets/lineal_card.png" width="100%" alt="Microdosimetric lineal-energy spectra for proton RBE"/>
      </a>
      <p align="center">
        <a href="https://github.com/amenon83/lineal-energy"><b>📈 Lineal Energy &amp; Proton RBE</b></a>
        <img src="https://img.shields.io/badge/-proposal-orange?style=flat-square" alt="proposal" valign="middle"/><br/>
        <sub>Microdosimetric <b>lineal-energy spectra</b> as a mechanistic input to variable proton RBE — a research proposal with a fast ML surrogate.</sub><br/><br/>
        <code>Microdosimetry</code> <code>TOPAS</code> <code>MKM</code> <code>ML</code>
      </p>
    </td>
    <td width="33.3%" valign="top">
      <a href="https://github.com/amenon83/compton-scattering">
        <img src="./assets/compton_card.png" width="100%" alt="Compton effect — scattered photon energy vs angle"/>
      </a>
      <p align="center">
        <a href="https://github.com/amenon83/compton-scattering"><b>🌀 Compton Scattering</b></a><br/>
        <sub>A small, runnable teaching sim of the <b>Compton effect</b>: kinematics, the Klein–Nishina cross section, and a Monte Carlo you can read line by line.</sub><br/><br/>
        <code>Python</code> <code>NumPy</code> <code>Monte&nbsp;Carlo</code> <code>Physics</code>
      </p>
    </td>
  </tr>
</table>

---

## 📡 Medical Physics Feed

<sub>The latest <b>physics.med-ph</b> preprints from <a href="https://arxiv.org/list/physics.med-ph/recent">arXiv</a>, auto-refreshed weekly by a GitHub Action. A snapshot of where the field is moving.</sub>

<!-- ARXIV-FEED:START -->
**[Microstructured anthropomorphic skull phantoms for transcranial ultrasound](https://arxiv.org/abs/2612.31258v1)**  
_Saskia Menzer, Amelie Wüllner, Leonie Lentz et al. · 2026-12-18_  
Ultrasound is strongly distorted and attenuated by human skull bone, which is a persistent challenge for transcranial ultrasound applications, specifically photoacoustic imaging (PAI) and focused…

**[Information Limits on Regression-Without-Truth Evaluation of Quantitative Imaging Methods](https://arxiv.org/abs/2612.31198v1)**  
_Yan Liu, Abhinav K. Jha · 2026-12-18_  
Purpose: Objective evaluation of quantitative imaging (QI) methods requires ground truth, which is typically unavailable clinically. Regression-without-truth (RWT)-based no-gold-standard evaluation…

**[Streak2Inverse: Measurement-Consistent Zero-Shot Denoising for Dark-Field Computed Tomography](https://arxiv.org/abs/2612.31054v1)**  
_Ahmed Kallala, Daniel Frey, Theresa Hiu et al. · 2026-12-18_  
With the development of the first human-scale dark-field computed tomography (DFCT) prototype, clinical translation of functional pulmonary imaging based on small-angle X-ray scattering has become…

**[Covariance of photon-counting CT under paralyzable pulse pileup: Count-count and count-integral correlations and their implications for spectral imaging](https://arxiv.org/abs/2612.30908v1)**  
_Yukang Song, Hao Zhou, Yifan Deng et al. · 2026-12-18_  
Purpose. Pulse pileup alters the means and covariances of detector signals in photon-counting computed tomography (CT). We develop a unified analytical covariance model for counting-only and…

**[Towards fast and accurate dose calculation for Very High-Energy Electron therapy: a comparison of analytical, Monte Carlo, and AI approaches](https://arxiv.org/abs/2612.30687v1)**  
_Elena Fogazzi, Samir Shivaji Schulz, Louis Ermeneux et al. · 2026-12-18_  
Background: Very high-energy electron (VHEE) beams are promising for FLASH radiotherapy (RT), combining deep penetration with potential normal-tissue sparing at ultra-high dose rates (UHDR). Clinical…

**[pvDiT: A Plasma-Guided Vertex-Level Diffusion Transformer for Longitudinal Tau PET Synthesis](https://arxiv.org/abs/2612.30026v1)**  
_Teng Zhang, Boxiao Yu, Wei Shao et al. · 2026-12-18_  
Longitudinal tau positron emission tomography (PET) enables the assessment of regional changes in tau burden in Alzheimer's disease. However, repeated PET scans are costly and expose participants to…

_Updated: 2026-12-21 · source: arXiv physics.med-ph_
<!-- ARXIV-FEED:END -->

---

## 🐍 My Contribution Trail
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/amenon83/amenon83/output/github-contribution-grid-snake-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/amenon83/amenon83/output/github-contribution-grid-snake.svg">
    <img alt="Arnav's GitHub Contribution Snake" src="https://raw.githubusercontent.com/amenon83/amenon83/output/github-contribution-grid-snake.svg" width="100%" style="max-width: 900px;" />
  </picture>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=footer&reversal=true" width="100%"/>
</p>
