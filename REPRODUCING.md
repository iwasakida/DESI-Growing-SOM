# Reproduce the DESI Growing SOM analysis

## Rebuild the figures and manuscript

Install [uv](https://docs.astral.sh/uv/) and [Tectonic](https://tectonic-typesetting.github.io/). From the root of this repository:

```sh
uv run --script scripts/gsom/plot_paper.py
(cd paper && tectonic manuscript.tex)
```

The bundled aggregate tables are sufficient for this step. The resulting PDFs are `paper/manuscript.pdf` and the three figures under `paper/figures/`.

## Prepare the spectral inputs

If you already prepared these spectra with GalaxySpectra-VAE, reuse the paths in the next section. For a fresh run, clone the [pinned preprocessing revision](https://github.com/iwasakida/GalaxySpectra-VAE/tree/84b883b3641e44c7c513c293874f806b5cfe387f) beside this repository. Starting in the root of DESI-Growing-SOM:

```sh
git clone https://github.com/iwasakida/GalaxySpectra-VAE.git ../GalaxySpectra-VAE
git -C ../GalaxySpectra-VAE checkout --detach 84b883b3641e44c7c513c293874f806b5cfe387f

(
  cd ../GalaxySpectra-VAE
  uv run --python 3.14 scripts/build_desi_allsky_catalog.py \
    --output-dir outputs/desi-dr1-allsky
  uv run --script scripts/prepare_desi_bgs_balanced.py \
    --catalog outputs/desi-dr1-allsky/catalog \
    --output outputs/desi-dr1-bgs-balanced
  uv run --script scripts/prepare_desi_vae_splits.py \
    --data outputs/desi-dr1-bgs-balanced \
    --output outputs/desi-dr1-bgs-manifold
)
```

The two directories needed below are:

- `desi-dr1-bgs-balanced/`, containing `objects.parquet`, `wavelength_angstrom.npy`, and the `spectra/*.npz` shards.
- `desi-dr1-bgs-manifold/`, containing `splits.parquet` and `wavelength_angstrom.npy` with 246,822 training, 29,830 validation and 30,624 test galaxies. The upstream split script also materializes a VAE cache. The GSOM workflow uses only the split manifest and wavelength grid from this directory.

The GSOM workflow uses neither VAE weights nor a VAE runtime for training, diagnostics or evaluation. Data acquisition requires network access and enough disk space for the DESI spectra, the upstream cache and the GSOM cache.

## Train and evaluate the maps

Run from this repository with [uv](https://docs.astral.sh/uv/) and Python 3.12 or later. Set `prepared` to the directory containing the two prepared datasets. The first command trains the original online pilot. The second trains both mini-batch fits, including the complete training partition.

```sh
prepared=../GalaxySpectra-VAE/outputs
data="$prepared/desi-dr1-bgs-balanced"
splits="$prepared/desi-dr1-bgs-manifold"
run=outputs/gsom-reproduction
mkdir -p "$run"

uv run --script scripts/gsom/train_pilot.py \
  --data "$data" --split-dir "$splits" --output "$run/pilot"
uv run --script scripts/gsom/train_full.py \
  --data "$data" --split-dir "$splits" --pilot "$run/pilot/model.npz" --output "$run/full"

uv run --script scripts/gsom/catalog.py \
  --splits "$splits/splits.parquet" --output "$run/fastspec.parquet"
uv run --script scripts/desi_spectral_diagnostics.py \
  --data "$data" --output "$run/diagnostics.parquet"
uv run --script scripts/gsom/compare.py \
  --data "$data" --split-dir "$splits" --pilot-model "$run/pilot/model.npz" \
  --catalog "$run/fastspec.parquet" --diagnostics "$run/diagnostics.parquet" --output "$run/full"
uv run --script scripts/gsom/plot_paper.py --tables "$run/full" --output "$run/figures"
```

The full fit caches normalized flux and masks on disk, about 4.9 GiB for these splits. The catalog script fetches only the relevant extensions of the twelve public [FastSpecFit Iron v4.0 main-bright catalogs](https://fastspecfit.readthedocs.io/en/latest/iron.html), about 5.4 GB in total. Completed sky partitions are cached. Use a new run directory when changing spectral inputs or codebooks. Floating-point roundoff can vary across BLAS implementations.

## Outputs

- `full/training_summary.json` and `full/validation_candidates.csv` report the common spectral evaluation and map selection.
- `full/physical_readout_intervals.csv` reports paired 95% percentile intervals over test HEALPix blocks, conditional on the fitted maps and validation medians.
- `full/orientation.json` records the display transformation from native node coordinates.
- `full/<model>/all_galaxies.parquet` contains the per-galaxy coordinates and available physical labels for that map.
- `full/<model>_node_properties.csv` contains per-node counts and summaries.

The repository contains the paper's aggregate results. Spectrum shards, catalog downloads, per-galaxy assignments, training caches, and checkpoints are generated locally.
