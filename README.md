# SS-BPINN: semi-supervised Bayesian PINN for prestack seismic inversion

Code accompanying the paper

> Sukri, M.R.A., Winardhi, I.S., Hendriyana, A. *Semi-Supervised Prestack Seismic Inversion with a Bayesian
> Physics-Informed Neural Network Constrained by Well Data and a Low-Frequency Model for Uncertainty
> Quantification.* Submitted to Computers & Geosciences.

The notebook `SS_BPINN_Marmousi2.ipynb` reproduces every number, table and figure of the paper:
synthetic angle gathers from the Marmousi2 elastic model (exact Zoeppritz, Ricker wavelet, noise),
the low-frequency model, the baselines PINN, iPINN and iBPINN, the proposed SS-BPINN and its ablation
without wells, the uncertainty metrics and the noise test.

## Requirements

- Python 3.11
- PyTorch 2.5.1 (CUDA GPU recommended; CPU works but is slower)
- NumPy, SciPy, scikit-image, Matplotlib, Jupyter

```bash
pip install -r requirements.txt
```

## Data

Download the three Marmousi2 SEG-Y files (P-wave velocity, S-wave velocity, density) from the
Allied Geophysical Laboratories, University of Houston: https://www.agl.uh.edu/downloads/downloads.htm

Place them in a folder `data/` next to the notebook with these names (gzipped files also work):

```
data/vp_marmousi-ii.segy
data/vs_marmousi-ii.segy
data/density_marmousi-ii.segy
```

The velocities in these files are in km/s; the notebook converts them to m/s.

## Running

Open the notebook and run all cells in order. Settings (trace decimation, angles, SNR, low-frequency
smoothing, wells, epochs, loss weights) are in the `CFG` dictionary in the first code cell. Results are
written to `outputs/` (figures in `outputs/figures/`, metrics in `outputs/results.json`).
With a CUDA GPU the full run, including the noise test, takes roughly one to two hours.

## Licence

MIT, see `LICENSE`.
