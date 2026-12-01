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
**[MedGeomBench-Core: Source-referenced regression testing of quantitative and spatial fidelity in medical image conversion](https://arxiv.org/abs/2611.39139v1)**  
_Yuntao Wang · 2026-11-28_  
Background: Medical image conversion can preserve arrays while changing their physical positions. We developed a source-referenced regression workflow with explicit quantitative and spatial…

**[PAUSCT: A Discrete-Adjoint Framework for Iterative Full-Wave Image Reconstruction in Ultrasound and Photoacoustic Computed Tomography](https://arxiv.org/abs/2611.39080v1)**  
_Gangwon Jeong, Mark A. Anastasio · 2026-11-28_  
Optimization-based image reconstruction in ultrasound computed tomography (USCT) and photoacoustic computed tomography (PACT) requires accurate signal predictions and parameter gradients. We present…

**[PET-GeoM: Exact determination of two-photon geometric efficiency for arbitrary source positions in cylindrical PET scanners](https://arxiv.org/abs/2611.37729v1)**  
_Wojciech Zdeb, Mateusz Bała, Beatrix C. Hiesmayr et al. · 2026-11-27_  
The sensitivity of a positron emission tomography (PET) scanner depends on the source position, yet closed-form results for the two-photon geometric efficiency exist only on the scanner axis, and the…

**[Tissue-Aware Digital Twins for Fluence and Skin Tone Modeling in Photoacoustic Imaging](https://arxiv.org/abs/2611.37650v1)**  
_Moritz Schillinger, Maja Schlereth, Felix Wachter et al. · 2026-11-27_  
Quantitative photoacoustic imaging (PAI) remains challenging because light fluence decays with depth and varies with wavelength, introducing strong biases in measured signal intensities. These…

**[Biophysical Scaling Laws of Radiation Cell Death: Chromosome-Arm Targets, Genome-Size Amplification, Apparent Biphasic Recovery, and Multiscale Hierarchy](https://arxiv.org/abs/2611.37060v1)**  
_Yuichiro Manabe, Yukitoshi Hirota, Yoko Akiyama et al. · 2026-11-27_  
Shibata et al. (J. Theor. Biol. 637, 112620, 2026) added first-order sub-lethal damage recovery to the multi-target cell-killing model, reproducing the Elkind and Sutton (1960) V79 split-dose data…

**[Nanoparticle radiosensitization: a mass-energy-transfer extension of the compound Poisson killing model to high-Z nanoparticle-mediated local-dose and radiolysis enhancement](https://arxiv.org/abs/2611.36492v1)**  
_Xinglan Qin, Zixu Zhao, Xiaolong Sha et al. · 2026-11-26_  
To quantify the biological effectiveness of high-Z nanoparticle radiosensitization, the compound Poisson killing(CPK)model, originally for nanoparticle surface mediated biochemical enhancement, is…

_Updated: 2026-12-01 · source: arXiv physics.med-ph_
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
