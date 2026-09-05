# FracSTAT

**FracSTAT (Fracture Statistical Analysis Tool)** is an open-source desktop application for quantitative fault and fracture network analysis. It integrates geometric characterization, stress-based evaluation, and probabilistic uncertainty analysis in a project-based workflow.

## Overview

| | |
|---|---|
| **Version** | 1.0.0 |
| **Language** | Python 3.10+ |
| **Interface** | PySide6 (Qt) |
| **Platform** | Windows 10/11 (64-bit) |
| **License** | MIT |

## Analysis Workspaces

### Static Analyzer

The Static Analyzer provides quantitative geometric and statistical analysis through:

- Fracture maps with attribute-based visualization
- Histograms, cumulative distribution functions, and cross-plots
- Length-distribution fitting using power-law, exponential, log-normal, Weibull, and truncated power-law models
- Maximum-likelihood estimation, likelihood-ratio tests, AIC/AICc/BIC, and bootstrap confidence intervals
- Rose diagrams and lower-hemisphere equal-area stereonets
- Fracture-network topology analysis using I-Y-X node classification
- Fracture intensity (P21) and density (P20) mapping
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
- Latin Hypercube Sampling
- Geomechanical and statistical uncertainty propagation
- Normal, truncated normal, Gaussian, log-normal, gamma, beta, and uniform distributions
- Sensitivity analysis using SRC and PRCC
- Spatial probability mapping
- Convergence and validation diagnostics
- Reproducibility metadata and export

## Applications

FracSTAT is designed for:

- Structural geology
- Engineering geology
- Petroleum exploration and engineering
- Hydrogeology
- Rock mechanics
- Reservoir and geothermal characterization
- Teaching and research in quantitative fracture analysis

## Documentation

- [Documentation](https://sachi5908.github.io/FracSTAT_Documentation/introduction.html)
- [User Manual (PDF)](https://sachi5908.github.io/FracSTAT_Documentation/manual.html)
- [Video Tutorials](https://sachi5908.github.io/FracSTAT_Documentation/tutorial.html)
- [GitHub Repository](https://github.com/sachi5908/FracSTAT)

## System requirements

|                      | Minimum                                   | Recommended                                                       |
| -------------------- | ----------------------------------------- | ----------------------------------------------------------------- |
| Operating system     | Windows 10 64-bit                         | Windows 11 64-bit                                                 |
| CPU                  | x86-64, 2 cores, 2.0 GHz                  | x86-64, 6+ cores, 3.0 GHz+                                        |
| Installed RAM        | 8 GB                                      | 16 GB or higher (16 GB for ≥ 10,000-sample uncertainty ensembles) |
| Free disk space      | 500 MB (packaged build)                   | 500 MB or more                                                    |
| Screen size          | 16.1"                                     | 16.1" or larger                                                   |
| Display resolution   | 1920 × 1080                               | 1920 × 1080 or higher                                             |
| Colour depth         | 32-bit (24-bit colour)                    | 32-bit                                                            |
| Graphics hardware    | None required — all rendering is CPU-side | Any GPU; FracSTAT does not use it for computation                 |
| Python (source only) | 3.10                                      | 3.10.0 (verified build)                                           |

## Installation

### Standalone Build

Download the latest release, run the installer, and launch FracSTAT from the Start menu or desktop shortcut. Python is not required for the standalone build.

### From Source

```bash
git clone https://github.com/sachi5908/FracSTAT.git
cd FracSTAT
python -m pip install -r requirements.txt
python main.py
```

### Dependencies

The main runtime dependencies include:

`numpy`, `scipy`, `pandas`, `matplotlib`, `PySide6`, `Pillow`, `opencv-python-headless`, `powerlaw`, `PyKrige`, `svgpathtools`, `CairoSVG`, `openpyxl`, `xlrd`, `reportlab`, and `python-docx`.

## Usage

1. Create or open a project and specify the project name, location, and save directory.
2. Load an SVG trace map or CSV/Excel dataset, or digitize traces using **Crack Tracer**.
3. Calibrate the scale when required and configure profile and orientation settings.
4. Perform the required analyses in the Static, Dynamic, or Uncertainty Analyzer.
5. Review results and export the required figures, tables, or complete project bundle.

## Project structure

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

## Research and Reproducibility

FracSTAT is designed to support transparent and reproducible quantitative fracture analysis. When publishing results, report the FracSTAT version, Python version, and whether the analysis was performed using the source or standalone build.

Uncertainty exports include sampling method, sample counts, seed, and library-version metadata.

## Contributing

Contributions, suggestions, and bug reports are welcome through the GitHub repository.

Before submitting changes:

- Test the affected workflow with representative data.
- Verify that existing functionality remains unaffected.
- Update documentation and in-app help when behavior changes.
- Follow the project's existing coding conventions.

## License

FracSTAT is released under the **MIT License**. See [`License`](License) for the full license text.

Copyright (c) 2026 Sachida Nanda Mahanta.

## Citation

> Mahanta, S. N., Kumar, P. C., Srivastava, E., Kumar, J., Rizzo, G. F., Gasparo Morticelli, M., Sulli, A., & Sain, K. (2026). *FracSTAT: an integrated open-source platform for fracture statistics, stress-based and uncertainty analysis* (Version 1.0.0) [Computer software]. https://github.com/sachi5908/FracSTAT

For publications, also cite the methodological references relevant to the analyses used.

## Contact

- fracstat@gmail.com
- sachida5908@gmail.com
- chinmoy@wihg.res.in

---

**FracSTAT — Fracture Statistics, Stress, and Uncertainty Analysis Platform**
