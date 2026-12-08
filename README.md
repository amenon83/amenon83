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
**[A new actor for ultrafast optical Monte Carlo simulations in GATE10](https://arxiv.org/abs/2612.07884v1)**  
_Stephan Naunheim, Brandon Pardi, Elizabeth Melton et al. · 2026-12-04_  
Monte Carlo simulations of scintillation detectors either track every optical photon, which restricts them to single detectors and modest statistics, or omit optical photon transport and lose the…

**[Addressing Radiation Protection in the Commercial Space Era](https://arxiv.org/abs/2612.07653v1)**  
_Nicholas N. Stoffle, Roger A. Gard, Ted Duchesne et al. · 2026-12-04_  
Protection of astronaut crew members from the effects of space radiation is not a novel issue; however, the changing landscape of commercial space regulation presents an increased need for commercial…

**[Digital confocal imaging of in vivo human retina using oblique illumination](https://arxiv.org/abs/2612.07592v1)**  
_N. P. Klooster, F. Zeisberger, S. A. Thakur et al. · 2026-12-04_  
High-resolution 3D retinal imaging is typically achieved with confocal optical coherence tomography (OCT) using hardware adaptive optics (AO) to correct ocular aberrations. However, due to a physical…

**[Beam angle optimization for intensity-modulated radiation therapy using iterative quantum annealing with a surrogate model](https://arxiv.org/abs/2612.07258v1)**  
_Xinru Liu, Manabu Machida · 2026-12-04_  
(Objective) In intensity-modulated radiation therapy (IMRT), the selection of beam angles strongly affects the dose to organs at risk (OARs), and limiting the number of beams shortens the treatment…

**[Suppression of hepatic blood signal for high-resolution multifrequency MR elastography of the liver](https://arxiv.org/abs/2612.05822v1)**  
_Yanglei Wu, Hossein S. Aghamiry, Jakob Schattenfroh et al. · 2026-12-03_  
Purpose: To improve the anatomical fidelity of multifrequency liver magnetic resonance elastography (MRE) by suppressing blood signal and reducing artifacts at vessel-parenchyma interfaces. Methods…

**[In Vivo High-Resolution MR Elastography and Multiparametric MRI Reveal Mechano-Structural Coordination Across Human Brain Regions](https://arxiv.org/abs/2612.05806v1)**  
_Yanglei Wu, Yishi Wang, Jakob Schattenfroh et al. · 2026-12-03_  
MRI-derived measures of tissue volume, water diffusivity, myelin-associated macromolecular properties, and viscoelasticity provide complementary information about brain tissue. The limited spatial…

_Updated: 2026-12-08 · source: arXiv physics.med-ph_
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
