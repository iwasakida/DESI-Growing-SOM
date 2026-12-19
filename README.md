# DESI Growing SOM

Growing self-organizing maps of nearby galaxy spectra from the DESI DR1 Bright Galaxy Survey. We train on 246,822 rest-frame spectra at 4,096 wavelength bins and project all 307,276 galaxies onto the selected 59-node map. The study compares this map with two 1,200-galaxy fits and examines the distribution of stellar mass, star formation rate and spectral diagnostics.

**[Read the manuscript (PDF)](paper/manuscript.pdf)** · **[Reproduce the analysis](REPRODUCING.md)** · **[Browse the figures and tables](paper/README.md)**

![Three Growing SOM fits compared by node-level stellar mass, star formation rate and specific star formation rate](paper/figures/property_maps_preview.png)

The full-training map reduces four-neighbor topographic error from 43.84% for the original online pilot to 37.02% on the same 30,624 test galaxies. Stellar-mass readout MAE falls from 0.369 to 0.338 dex. In all three fits, the main gradient runs from more massive galaxies with stronger 4000 Å breaks to galaxies with higher specific star formation rates and stronger emission lines.

## Repository contents

| Path | Contents |
| --- | --- |
| [`paper/`](paper/) | Research draft, LaTeX source, vector figures and aggregate results |
| [`scripts/gsom/`](scripts/gsom/) | Model training, catalog matching, physical evaluation and figure generation |
| [`scripts/desi_spectral_diagnostics.py`](scripts/desi_spectral_diagnostics.py) | Measurements of the 4000 Å break and emission-line equivalent widths |

The figures and PDF can be rebuilt from the included tables. Retraining uses public DESI spectra and the fixed sky partition from the preprocessing workflow in [GalaxySpectra-VAE](https://github.com/iwasakida/GalaxySpectra-VAE/tree/84b883b3641e44c7c513c293874f806b5cfe387f). The GSOM scripts consume the prepared fluxes and validity masks. See the [data preparation and run instructions](REPRODUCING.md).

日本語の案内　[論文PDF](paper/manuscript.pdf) · [図表](paper/README.md) · [データ準備・再現手順](REPRODUCING.md)
