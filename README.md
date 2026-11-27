<div align="center">

<img src="https://res.cloudinary.com/hcaqjcqf/image/upload/v1784441778/zgskue8vqbh15i7pnnev.png" alt="FracSTAT Logo" width="280" />

### Unified Fracture Network Analyzer
**Open-source desktop platform for Static, Dynamic, and Probabilistic Uncertainty Analysis of fault and fracture networks.**

<p>
  <a href="https://github.com/sachi5908/FracSTAT/releases/latest">
    <img src="https://img.shields.io/github/v/release/sachi5908/FracSTAT?style=flat-square&color=0ea5e9&label=Release" alt="Latest Release" />
  </a>
  <a href="https://github.com/sachi5908/FracSTAT/releases">
    <img src="https://img.shields.io/github/downloads/sachi5908/FracSTAT/total?style=flat-square&color=10b981&label=Downloads" alt="Total Downloads" />
  </a>
  <a href="https://github.com/sachi5908/FracSTAT/stargazers">
    <img src="https://img.shields.io/github/stars/sachi5908/FracSTAT?style=flat-square&color=f59e0b&label=Stars" alt="GitHub Stars" />
  </a>
  <a href="https://github.com/sachi5908/FracSTAT/network/members">
    <img src="https://img.shields.io/github/forks/sachi5908/FracSTAT?style=flat-square&color=6366f1&label=Forks" alt="GitHub Forks" />
  </a>
  <a href="License">
    <img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat-square" alt="MIT License" />
  </a>
  <a href="https://www.python.org/">
    <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python 3.10+" />
  </a>
  <a href="https://github.com/sachi5908/FracSTAT/releases/download/v1.0.0/FracSTAT-Setup-1.0-x64.exe">
    <img src="https://img.shields.io/badge/Windows_x64-.exe_Installer-0078D6?style=flat-square&logo=windows&logoColor=white" alt="Windows x64 Installer" />
  </a>
</p>

<p>
  <a href="https://github.com/sachi5908/FracSTAT/releases/download/v1.0.0/FracSTAT-Setup-1.0-x64.exe">
    <img src="https://img.shields.io/badge/Download_Now-FracSTAT_v1.0.0_(.exe)-059669?style=for-the-badge&logo=windows&logoColor=white" alt="Download FracSTAT v1.0.0 Windows Installer" />
  </a>
  <a href="https://sachi5908.github.io/FracSTAT_Documentation/">
    <img src="https://img.shields.io/badge/Website_%26_Docs-FracSTAT_Portal-0284c7?style=for-the-badge&logo=readthedocs&logoColor=white" alt="FracSTAT Documentation" />
  </a>
</p>

<p>
  <a href="#download--installation">Download (.exe)</a> •
  <a href="https://sachi5908.github.io/FracSTAT_Documentation/introduction.html">Documentation</a> •
  <a href="https://sachi5908.github.io/FracSTAT_Documentation/manual.html">PDF Manual</a> •
  <a href="https://sachi5908.github.io/FracSTAT_Documentation/tutorial.html">Video Tutorials</a> •
  <a href="https://github.com/sachi5908/FracSTAT/issues">Report Issue</a>
</p>

<br />

<img src="https://res.cloudinary.com/hcaqjcqf/image/upload/v1788062968/c1b5968ghsqw9yjeuzea.png" alt="FracSTAT Desktop Interface" width="880" />

</div>

---

> [!TIP]
> **Windows Installer (`.exe`) Now Available!**
> You can now install **FracSTAT v1.0.0** directly on Windows 10/11 (64-bit) without installing Python.
> - **Direct Installer Download:** [`FracSTAT-Setup-1.0-x64.exe`](https://github.com/sachi5908/FracSTAT/releases/download/v1.0.0/FracSTAT-Setup-1.0-x64.exe)
> - **Download via Project Portal:** [sachi5908.github.io/FracSTAT_Documentation](https://sachi5908.github.io/FracSTAT_Documentation/)
> - **Step-by-Step Setup Walkthrough:** [Windows Installer Guide](https://sachi5908.github.io/FracSTAT_Documentation/installation.html#windows-installer)

---

## Overview

**FracSTAT (Fracture Statistical Analysis Tool)** is an open-source desktop application for quantitative fault and fracture network analysis. It integrates geometric characterization, stress-based evaluation, and probabilistic uncertainty analysis into one reproducible, project-based workflow.

| Property | Details |
| --- | --- |
| **Version** | `v1.0.0` |
| **Standalone Build** | Windows 10 / 11 (x64) — [`FracSTAT-Setup-1.0-x64.exe`](https://github.com/sachi5908/FracSTAT/releases/download/v1.0.0/FracSTAT-Setup-1.0-x64.exe) |
| **Language** | Python 3.10+ (source install) |
| **Desktop Interface** | PySide6 (Qt for Python) & Matplotlib (`backend_qtagg`) |
| **License** | MIT License |

---

## Analysis Workspaces

<table>
  <tr>
    <td align="center" width="33%">
      <img src="https://res.cloudinary.com/hcaqjcqf/image/upload/v1787857444/ujfc28etlavxa6n0kx1t.png" alt="Static Analyzer" width="100%" /><br />
      <strong>Static Analyzer</strong><br />
      <sub>Geometry, scaling, topology &amp; intensity</sub>
    </td>
    <td align="center" width="33%">
      <img src="https://res.cloudinary.com/hcaqjcqf/image/upload/v1787857458/cr3paw0btumswczshi5k.png" alt="Dynamic Analyzer" width="100%" /><br />
      <strong>Dynamic Analyzer</strong><br />
      <sub>Stress, Mohr diagrams &amp; slip/dilation tendency</sub>
    </td>
    <td align="center" width="33%">
      <img src="https://res.cloudinary.com/hcaqjcqf/image/upload/v1787857468/ta1gkqrsozesn24pfvbl.png" alt="Uncertainty Analyzer" width="100%" /><br />
      <strong>Uncertainty Analyzer</strong><br />
      <sub>Monte Carlo, LHS &amp; global sensitivity</sub>
    </td>
  </tr>
</table>

### Static Analyzer

The Static Analyzer provides quantitative geometric and statistical analysis through:

- Fracture maps with attribute-based visualization
- Histograms, cumulative distribution functions, and cross-plots
- Length-distribution fitting using power-law, exponential, log-normal, Weibull, and truncated power-law models
- Maximum-likelihood estimation, likelihood-ratio tests, AIC/AICc/BIC, and bootstrap confidence intervals
- Rose diagrams and lower-hemisphere equal-area stereonets
- Fracture-network topology analysis using I-Y-X node classification
- Fracture intensity ($P_{21}$) and density ($P_{20}$) mapping
- Circular scanline estimation and optional spatial interpolation
- Profile cross-sections
- Consolidated results and export

### Dynamic Analyzer

The Dynamic Analyzer evaluates fracture behavior under an applied stress state:

- Slip tendency
- Dilation tendency
- Fracture susceptibility
- Critical-fracture classification
- Coulomb failure analysis using cohesion, friction, and pore pressure
- Andersonian and general 3D stress-orientation frameworks
- Rake-aware shear-stress resolution and predicted slip direction
- Interactive Mohr diagrams and stereonets
- Linked map and results-table visualization
- In-app documentation of calculation methods and equations

### Uncertainty Analyzer

The Uncertainty Analyzer provides probabilistic assessment using:

- Monte Carlo Simulation
- Latin Hypercube Sampling (LHS)
- Geomechanical and statistical uncertainty propagation
- Normal, truncated normal, Gaussian, log-normal, gamma, beta, and uniform distributions
- Sensitivity analysis using SRC and PRCC
- Spatial probability mapping
- Convergence and validation diagnostics
- Reproducibility metadata and export

---

## Applications

FracSTAT is designed for:

- Structural geology
- Engineering geology
- Petroleum exploration and engineering
- Hydrogeology
- Rock mechanics
- Reservoir and geothermal characterization
- Teaching and research in quantitative fracture analysis

---

## Download & Installation

### Option 1: Standalone Windows Installer (`.exe`) — Recommended

No Python setup or command-line steps are required.

1. Download the official Windows 64-bit installer:
   - **[Download `FracSTAT-Setup-1.0-x64.exe` (v1.0.0)](https://github.com/sachi5908/FracSTAT/releases/download/v1.0.0/FracSTAT-Setup-1.0-x64.exe)**
   - Or download via the [FracSTAT Home Page](https://sachi5908.github.io/FracSTAT_Documentation/) and browse all releases on [GitHub Releases](https://github.com/sachi5908/FracSTAT/releases).
2. Double-click `FracSTAT-Setup-1.0-x64.exe` and follow the setup wizard.
3. Launch **FracSTAT** from the Start Menu or desktop shortcut.

See the illustrated [Windows Installer Guide](https://sachi5908.github.io/FracSTAT_Documentation/installation.html#windows-installer) for screenshots of each setup step.

### Option 2: Run from Source (Windows / macOS / Linux)

```bash
git clone https://github.com/sachi5908/FracSTAT.git
cd FracSTAT
python -m pip install -r requirements.txt
python main.py
```

#### Core Dependencies

`numpy`, `scipy`, `pandas`, `matplotlib`, `PySide6`, `Pillow`, `opencv-python-headless`, `powerlaw`, `PyKrige`, `svgpathtools`, `Shapely`, `openpyxl`, `xlrd`, `reportlab`, and `python-docx`.

---

## System Requirements

| Requirement | Minimum | Recommended |
| --- | --- | --- |
| **Operating system** | Windows 10 64-bit | Windows 11 64-bit |
| **CPU** | x86-64, 2 cores, 2.0 GHz | x86-64, 6+ cores, 3.0 GHz+ |
| **Installed RAM** | 8 GB | 16 GB or higher (16 GB for ≥ 10,000-sample uncertainty ensembles) |
| **Free disk space** | 500 MB (packaged build) | 500 MB or more |
| **Screen size** | 16.1" | 16.1" or larger |
| **Display resolution** | 1920 × 1080 | 1920 × 1080 or higher |
| **Colour depth** | 32-bit (24-bit colour) | 32-bit |
| **Graphics hardware** | None required — all rendering is CPU-side | Any GPU; FracSTAT does not use it for computation |
| **Python (source only)** | 3.10 or newer | 3.10 or newer |

---

## Documentation & Resources

| Resource | Link |
| --- | --- |
| **Project Website & Download Portal** | [sachi5908.github.io/FracSTAT_Documentation](https://sachi5908.github.io/FracSTAT_Documentation/) |
| **Online Documentation (User Manual v1.0)** | [Introduction & Reference Docs](https://sachi5908.github.io/FracSTAT_Documentation/introduction.html) |
| **Windows & Source Installation Guide** | [Installation Guide](https://sachi5908.github.io/FracSTAT_Documentation/installation.html) |
| **Downloadable PDF User Manual** | [PDF User Manual](https://sachi5908.github.io/FracSTAT_Documentation/manual.html) |
| **Video Tutorials** | [Tutorial Gallery](https://sachi5908.github.io/FracSTAT_Documentation/tutorial.html) |
| **GitHub Releases (`.exe` Installer)** | [v1.0.0 Release](https://github.com/sachi5908/FracSTAT/releases/tag/v1.0.0) |

---

## Quick Usage Workflow

1. Create or open a project and specify the project name, location, and save directory.
2. Load an SVG trace map or CSV/Excel dataset, or digitize traces using **Crack Tracer**.
3. Calibrate the scale when required and configure profile and orientation settings.
4. Perform the required analyses in the **Static**, **Dynamic**, or **Uncertainty** Analyzer.
5. Review results and export publication-ready figures, tables, or a complete project bundle.

---

## Project Structure

```text
FracSTAT/
├── main.py                   # Entry point: bootstraps the package, then launches the GUI
├── launcher.py               # Launcher / home screen; the single Qt root window
├── __version__.py            # Single source of the version string
├── core/                     # Geometry, stress models, loaders, project I/O, Crack Tracer
├── static_analyzer/          # Static workspace and its nine tabs
├── dynamic_analyzer/         # Dynamic workspace and its six tabs
├── uncertainty_analyzer/     # Uncertainty workspace, sampling tabs and analysis modules
├── pages/                    # Projects, Documentation, Settings and About pages
├── ui_common/                # Shared widgets, help content, plot helpers, qtk (Qt/Tk layer)
├── application resources/    # Bundled images and Roboto fonts
├── requirements.txt          # Python dependencies
├── License                   # MIT License
└── README.md                 # This file
```

The directory layout may change between FracSTAT releases.

---

## Research & Reproducibility

FracSTAT is designed to support transparent and reproducible quantitative fracture analysis. When publishing results, report the FracSTAT version, Python version, and whether the analysis was performed using the source or standalone build.

Uncertainty exports include sampling method, sample counts, seed, and library-version metadata.

---

## In Collaboration With

<div align="center">
<table>
  <tr>
    <td align="center" width="16%">
      <img src="https://res.cloudinary.com/hcaqjcqf/image/upload/v1784441757/fxhdqjaubg97isbsuwk3.png" alt="DHSGSU" height="56" /><br />
      <sub>DHSGSU</sub>
    </td>
    <td align="center" width="16%">
      <img src="https://res.cloudinary.com/hcaqjcqf/image/upload/v1784441830/oybkjuodbw0j3qxlncvk.png" alt="WIHG" height="56" /><br />
      <sub>WIHG</sub>
    </td>
    <td align="center" width="16%">
      <img src="https://res.cloudinary.com/hcaqjcqf/image/upload/v1784441792/azplopuhufcz6cnsbk9r.png" alt="University of Palermo" height="56" /><br />
      <sub>Univ. of Palermo</sub>
    </td>
    <td align="center" width="16%">
      <img src="https://res.cloudinary.com/hcaqjcqf/image/upload/v1784441754/zp6rugyvdhvlhetsmryq.png" alt="University of Bari" height="56" /><br />
      <sub>Univ. of Bari</sub>
    </td>
    <td align="center" width="16%">
      <img src="https://res.cloudinary.com/hcaqjcqf/image/upload/v1784441775/kq5brkrqjp46ykpws1k0.png" alt="INGV" height="56" /><br />
      <sub>INGV</sub>
    </td>
    <td align="center" width="16%">
      <img src="https://res.cloudinary.com/hcaqjcqf/image/upload/v1784441788/z2ylzwbxiaqttyrphk7p.png" alt="CSIR-NGRI" height="56" /><br />
      <sub>CSIR-NGRI</sub>
    </td>
  </tr>
</table>
</div>

---

## Contributing

Contributions, suggestions, and bug reports are welcome through the [GitHub repository](https://github.com/sachi5908/FracSTAT).

Before submitting changes:

- Test the affected workflow with representative data.
- Verify that existing functionality remains unaffected.
- Update documentation and in-app help when behavior changes.
- Follow the project's existing coding conventions.

---

## License

FracSTAT is released under the **MIT License**. See [`License`](License) for the full license text.

Copyright (c) 2026 Sachida Nanda Mahanta.

---

## Citation

> Mahanta, S. N., Kumar, P. C., Srivastava, E., Kumar, J., Rizzo, G. F., Gasparo Morticelli, M., Sulli, A., & Sain, K. (2026). *FracSTAT: an integrated open-source platform for fracture statistics, stress-based and uncertainty analysis* (Version 1.0.0) [Computer software]. https://github.com/sachi5908/FracSTAT

### Methodological Foundations & Prior Open-Source Tools

FracSTAT builds upon established structural-geology, rock-mechanics, and uncertainty-quantification formulations as well as conventions pioneered by earlier open-source community tools. Users publishing results generated with FracSTAT should also cite the primary methodological references relevant to their workflow:

- **Length Scaling, MLE & Model Selection:** Bonnet et al. (2001, *Rev. Geophys.*); Clauset, Shalizi & Newman (2009, *SIAM Rev.*); Alstott, Bullmore & Plenz (2014, *PLoS ONE*); Vuong (1989, *Econometrica*); Rizzo, Healy & De Siena (2017, *J. Struct. Geol.*).
- **Network Topology, Scanlines & Spatial Intensity:** Dershowitz & Herda (1992); Mauldon, Dunne & Rohrbaugh (2001, *J. Struct. Geol.*); Manzocchi (2002, *Terra Nova*); Sanderson & Nixon (2015, *J. Struct. Geol.*).
- **Orientation Statistics & Scientific Colour Scales:** Fisher (1953, *Proc. R. Soc. Lond. A*); Nemec (1988, *Sediment. Geol.*); Mardia & Jupp (2000); Crameri, Shephard & Heron (2020, *Nat. Commun.*).
- **3D Stress Resolution, Kinematics & Fault Stability:** Terzaghi (1943); Anderson (1951); Wallace (1951, *J. Geol.*); Bott (1959, *Geol. Mag.*); Aki & Richards (1980); Barton, Zoback & Moos (1995, *Geology*); Morris, Ferrill & Henderson (1996, *Geology*); Ferrill et al. (1999, *GSA Today*); Mildren, Hillis & Kaldi (2002, *APPEA J.*); Streit & Hillis (2004, *Energy*); Jaeger, Cook & Zimmerman (2007); Zoback (2007); Allmendinger, Cardozo & Fisher (2012).
- **Stochastic Sampling, Convergence & Global Sensitivity:** McKay, Beckman & Conover (1979, *Technometrics*); Iman & Helton (1988, *Risk Anal.*); Blower & Dowlatabadi (1994, *Int. Stat. Rev.*); Helton & Davis (2003, *Reliab. Eng. Syst. Saf.*); Marino et al. (2008, *J. Theor. Biol.*); Saltelli et al. (2008).
- **Related Open-Source Structural & Geomechanical Software:**
  - **DigiFract:** Hardebol & Bertotti (2013, *Comput. Geosci.*, 54, 326–336)
  - **FraNEP:** Zeeb, Gomez-Rivas, Bons, Virgo & Blum (2013, *Comput. Geosci.*, 60, 11–22)
  - **FracPaQ:** Healy et al. (2017, *J. Struct. Geol.*, 95, 1–16) & Rizzo, Healy & De Siena (2017, *J. Struct. Geol.*, 95, 17–31)
  - **FracTend:** Stephens, Walker, Healy, Bubeck & England (2017, *Earth Planet. Sci. Lett.*, 478, 159–174; 2018, *Solid Earth*, 9, 847–858)
  - **NetworkGT:** Nyberg, Nixon & Sanderson (2018, *Geosphere*, 14, 1618–1634)
  - **`pfs` (Probabilistic Fault Stability):** Healy & Hicks (2022, *Solid Earth*, 13, 15–39)
  - **SlipT:** Das, Babu & Mallik (2026, *J. Struct. Geol.*, 212, 105805)

---

## Contact

- `fracstat@gmail.com`
- `sachida5908@gmail.com`
- `chinmoy@wihg.res.in`

---

<div align="center">
  <strong>FracSTAT — Fracture Statistics, Stress, and Uncertainty Analysis Platform</strong>
</div>
