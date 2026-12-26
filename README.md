# DESI-Growing-SOM

**Growing Self-Organizing Maps of DESI DR1 Galaxy Spectra: Training-Set Size and the Physical Structure of the Map**

**English** | [日本語 (Japanese)](README.ja.md)

> **Paper (Quick Access):** [**Open Manuscript PDF (`paper/manuscript.pdf`)**](paper/manuscript.pdf) · [LaTeX Source (`paper/manuscript.tex`)](paper/manuscript.tex) · [Figures & Tables (`paper/README.md`)](paper/README.md) · [Reproduction Guide (`REPRODUCING.md`)](REPRODUCING.md)

![Three Growing SOM fits compared by node-level stellar mass, star formation rate, and specific star formation rate](paper/figures/property_maps_preview.png)

---

## Data Used

- **DESI DR1 Bright Galaxy Survey (BGS) optical spectra**: 307,276 nearby galaxies at $0.03 \le z < 0.15$ (balanced equally between BGS Bright and Faint, `ZWARN=0`), rebinned onto 4,096 logarithmically spaced rest-frame bins spanning $3650$–$7300\,\mathrm{\AA}$ ($\ge 95\%$ valid bins, normalized by median flux in $5400$–$5600\,\mathrm{\AA}$).
- **Sky-disjoint HEALPix partition**: 246,822 training, 29,830 validation, and 30,624 held-out test galaxies across non-overlapping sky pixels (1,308 test HEALPix blocks for paired block-bootstrap confidence intervals).
- **Physical & spectral diagnostics**: Matched to DESI Iron **FastSpecFit v4.0** (307,274 valid stellar masses, 307,276 SFRs, 9,402 zero-SFR systems retained) plus directly measured $D_{\mathrm{n}}(4000)$ (305,657 galaxies), $\mathrm{H}\alpha+[\mathrm{N\,II}]$ EW (294,143 galaxies), and $[\mathrm{O\,III}]\,5007$ EW.

## Methodology

- **Mask-aware Growing Self-Organizing Map (GSOM)**: Expands an initial $2\times 2$ lattice on regions of high accumulated masked spectral RMS distance $d(i,k)$, using validity masks directly without catalog labels during training.
- **Controlled training-size comparison**: Compares (1) an online pilot trained on 1,200 galaxies (123 nodes), (2) a mini-batch control on the same 1,200 galaxies (105 nodes), and (3) a full mini-batch model trained on all 246,822 training galaxies (selected 59-node lattice spanning $14\times 8$ sites; peak memory $\approx 1.08\,$GiB).
- **Independent physical readout & axis alignment**: Node medians are calibrated strictly on the validation set and evaluated on the held-out test set with 2,000 paired HEALPix block-bootstrap resamples. Lattices are aligned purely by shared validation target IDs without physical labels.

## Key Findings

- **Lower spectral & topographic error with a more compact map**: On the common 30,624-galaxy test set, the 59-node full-training GSOM reduces mean spectral RMS distance from **0.544 to 0.531** ($-2.35\%$ vs. online pilot; $-3.72\%$ vs. 1,200 mini-batch control) and cuts four-neighbor topographic error from **43.84% to 37.02%** ($-6.82$ percentage points; $-13.54$ pp vs. mini-batch control).
- **Improved physical readout**: Validation-calibrated test stellar-mass MAE improves from **0.369 to 0.338 dex** ($\Delta = -0.031\,[-0.033,-0.028]$ dex), transformed SFR MAE drops from **0.606 to 0.558**, and transformed sSFR MAE drops from **0.488 to 0.456**.
- **Dominant physical gradient**: Across the aligned $x$-axis, galaxies transition smoothly from massive, strong-break systems ($M_\star \approx 10^{10.21}\,M_\odot$, $D_{\mathrm{n}}(4000)=1.76$, $\mathrm{H}\alpha$ EW $= 2.1\,\mathrm{\AA}$) to lower-mass star-forming galaxies ($M_\star \approx 10^{8.90}\,M_\odot$, $D_{\mathrm{n}}(4000)=1.15$, $\mathrm{H}\alpha$ EW $= 55.7\,\mathrm{\AA}$), with test partial rank correlations of $+0.88$ ($\mathrm{H}\alpha$ EW), $+0.68$ (sSFR), $-0.58$ ($M_\star$), and $-0.57$ ($D_{\mathrm{n}}(4000)$).
- **Transverse structure**: The $x$-axis aligns strongly between full and pilot fits (Spearman $\rho = 0.96$), whereas the transverse $y$-axis ($\rho = 0.29$) shows weaker mixed associations with mass ($+0.32$), dust optical depth ($+0.24$), sSFR ($-0.34$), and $\mathrm{H}\alpha$ EW ($+0.39$).

## Repository Structure & Reproduction

| Path | Contents |
| --- | --- |
| [`paper/`](paper/) | Manuscript PDF (`manuscript.pdf`), LaTeX source (`manuscript.tex`), vector figures, and aggregate result tables |
| [`scripts/gsom/`](scripts/gsom/) | GSOM training, FastSpecFit matching, physical readout evaluation, and figure generation |
| [`scripts/desi_spectral_diagnostics.py`](scripts/desi_spectral_diagnostics.py) | Narrow $D_{\mathrm{n}}(4000)$ and emission-line EW measurements |

All figures and the manuscript PDF can be rebuilt directly from the bundled aggregate tables. Retraining uses public DESI DR1 spectra and the fixed HEALPix split from [GalaxySpectra-VAE](https://github.com/iwasakida/GalaxySpectra-VAE). See [`REPRODUCING.md`](REPRODUCING.md) for full step-by-step instructions.
