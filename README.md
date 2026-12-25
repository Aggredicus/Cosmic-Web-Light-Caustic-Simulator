# Cosmic Web Light Caustic Simulator

**[Launch the live simulator](https://aggredicus.github.io/Cosmic-Web-Light-Caustic-Simulator/)**

An interactive laboratory comparing optical caustics and cosmic-web geometry through smooth deformation, convergence and folding.

## Run locally

Download `index.html` and open it in a modern browser. The recovered simulator is a standalone HTML application.

## Features

- Side-by-side optical and cosmological density visualizations driven by a shared random Fourier field.
- Adjustable sampling and resolution, animation and full-resolution rendering.
- Individual and paired PNG exports and settings import/export.

## Scientific scope

The optical panel approximates deflection using a potential gradient; the cosmic panel uses a displacement inspired by the Zel'dovich approximation. A vanishing mapping Jacobian marks a caustic condition. This is a pedagogical 2D model, not a validated ray tracer or N-body cosmology solver. Similar geometry does not imply identical physics.

## Research

[Radial Evolution of Effective Fractal Dimension in Observer-Centered Cosmic Filament Networks](research/observer_centered_cosmic_filament_fractal_publication_draft.md) outlines a proposed shell-based analysis using DESI, SDSS and 2MASS. It does not report completed observational measurements. Historical chat citation markers may require bibliographic recovery.

## Roadmap

Planned: validated 3D and 4D geometry, fold/cusp classification, interactive slicing and projections, quantitative filament analysis and reproducible tests. These are not current features.

## Deployment

GitHub Pages is intended to serve the repository root on `main`. Deployment and browser tests have not yet been independently verified.
