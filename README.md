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
**[TorchTomo: Differentiable Scan Geometry for CT Self-Calibration and Motion Recovery](https://arxiv.org/abs/2612.22915v1)**  
_Mehmet Ozan Unal, Hasan Taşkın, Metin Ertas et al. · 2026-12-14_  
Computed tomography (CT) reconstruction assumes a known scan geometry, but a center-of-rotation offset or patient motion violates this assumption and produces double or blurred edges. Prior work…

**[Thermal Origin of Tumor Treating Fields-Associated Proliferation Inhibition in an In Vitro U87MG Model](https://arxiv.org/abs/2612.22299v1)**  
_Burak Altun, Aracelys García-Moreno, Leslie Vallet et al. · 2026-12-14_  
Objective: This study aimed to determine whether the reduction in U87MG proliferation observed during Tumor Treating Fields (TTFields) delivery under uniform field exposure conditions is caused by…

**[Panoptes: An open source multi-camera 3D digital image correlation framework for in vivo geometry and deformation measurement](https://arxiv.org/abs/2612.21800v1)**  
_Roland Surlis, Kevin Moerman · 2026-12-14_  
Three-dimensional digital image correlation (DIC) is established in experimental biomechanics, but application to whole limb segments is limited by the field of view of a single stereo camera pair…

**[Decoding of visual image categories with time-domain fNIRS](https://arxiv.org/abs/2612.20661v1)**  
_Gao Wang, Yingying Huang, Oliver D. Neill et al. · 2026-12-13_  
Decoding what a person sees from their brain activity is well established with functional magnetic resonance imaging, but is confined to dedicated imaging facilities. Practical brain-computer…

**[Generalized Hierarchical Block Encoding for Matrix Product State Compression of Arbitrary-Dimensional Data](https://arxiv.org/abs/2612.19710v1)**  
_Max G. Richter, Myron Theocharakis, Alan Piovesana et al. · 2026-12-12_  
Scientific imaging and simulation produce arrays that are large, multi-dimensional and costly to store, and the redundancy worth exploiting runs across all of their axes at once. Quantum-inspired…

**[Quantitative time-of-flight cascade gamma-ray imaging of 225Ac on a 148-cm long-axial-field-of-view PET: a Monte Carlo feasibility study with 3D rotational-hyperboloid reconstruction](https://arxiv.org/abs/2612.19686v1)**  
_Xiangxi Meng, Xin Zhao, Zhengkun Dong et al. · 2026-12-12_  
Targeted alpha-particle therapy with 225Ac (T1/2 = 9.92 d) delivers potent efficacy, yet direct post-therapy dosimetry remains constrained by low administered activities (4-20 MBq) and the absence of…

_Updated: 2026-12-15 · source: arXiv physics.med-ph_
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
