# ASTROSPEC — Astronomical Spectroscopy Observatory

**ASTROSPEC** is a lightweight, browser-based educational prototype for exploring astronomical spectroscopy across optical, infrared, radio, and X-ray regimes.

中文：天文光谱观测与分析平台。

## Features

- Multi-band explorer: optical, near-infrared, radio, and X-ray.
- Interactive synthetic spectra for stellar continua, H II regions, and galaxies.
- Adjustable effective temperature, redshift, and line strength.
- Reference table of representative astronomical spectral features.
- Redshift relation and low-redshift velocity approximation (`v ≈ cz`).
- Local CSV import for simple two-column spectrum visualization.
- Responsive layout for desktop and mobile browsers.

## Run locally

No build step is required. Open `index.html` in a modern browser.

## Publish with GitHub Pages

1. Create a GitHub repository, for example `astrospec-observatory`.
2. Upload `index.html` and `README.md` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Select branch `main` and folder `/(root)`, then save.
6. After deployment, GitHub Pages will show the public site URL.

## Data and scientific limitations

The curves shown by default are **synthetic demonstration data**, not measured telescope observations and not suitable for scientific inference. The CSV importer only reads two numeric columns and plots them locally in the browser.

This prototype does not yet implement FITS parsing, wavelength calibration, flux calibration, instrument-response correction, sky/background subtraction, uncertainty propagation, line-profile fitting, or a validated scientific line database. Treat the reference values as educational pointers and verify them against authoritative databases before research use.

## Suggested next milestones

1. Add FITS support and metadata inspection.
2. Implement wavelength and flux calibration workflows.
3. Add continuum normalization and emission/absorption line fitting.
4. Include uncertainty arrays and reproducible export.
5. Add citations and provenance for every spectral-line reference.

## License

MIT License. You may reuse and modify the code with attribution.
