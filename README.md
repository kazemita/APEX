# APEX: presence-aware extraction of the aperiodic (1/f^β) EEG waveform

[![tests](https://github.com/kazemita/APEX/actions/workflows/tests.yml/badge.svg)](https://github.com/kazemita/APEX/actions/workflows/tests.yml)

Code, stored results and MATLAB port for the manuscript

> H. Sotoudeh, J. Kazemitabar, and S. M. Sakhaei, "Recovering the aperiodic EEG waveform:
> A presence-aware Wiener estimator that unifies Wiener and matched filtering,"
> under review

APEX recovers the aperiodic background of a single EEG channel **as a time series**, not
only as a spectrum. It works in the STFT domain. Each time-frequency bin gets a Wiener gain, but
only where a prewhitened matched-filter detector says a rhythm is present. The background
parameters (offset, β, optional knee), the rhythm presence probabilities and the rhythm
powers are all estimated jointly by EM. It needs no training data and runs in about 0.1 s per
minute of single-channel EEG.

## Install

```bash
git clone https://github.com/kazemita/APEX.git
cd APEX
pip install -e .                    # core: numpy + scipy
pip install -e ".[experiments]"     # + fooof, mne, matplotlib (baselines, real data, figures)
# exact versions used for the paper:
pip install -r requirements.txt
```

## Quick start (Python)

```python
from apexlib import APEX

m = APEX(fs=250, win_sec=1.0, fit_range=(2, 40), pool=(0, 1), mode="fixed")  # or mode="auto"
a_hat = m.fit_transform(x)          # MMSE estimate of the aperiodic waveform
a_pm  = m.result_["a_pm"]           # power-matched variant (spectrally faithful)
o_hat = x - a_hat                   # oscillatory remainder
beta  = m.result_["beta"]           # aperiodic exponent
gamma = m.result_["gamma"]          # posterior rhythm-presence map (frames x bins)
```

These are the settings used in the paper: 1-s Hann window, hop 1/4, fit range 2–40 Hz, and
evidence pooled over ±1 frequency bin. Use `mode="auto"` when a spectral knee is plausible.

**Measurement noise.** With `noise="auto"` (or `"white"`), the background model gets a white
sensor/amplifier-noise floor, and `fit_transform` returns the *neural* background (the
presence-aware gain followed by a time-invariant Wiener gain that removes the floor):

```python
m = APEX(fs=250, noise="auto")      # BIC decides whether a noise floor is present
n_hat = m.fit_transform(x)          # neural aperiodic waveform
m.result_["noise_selected"]         # "white" or "none"
m.result_["sigma2"]                 # noise PSD (two-sided)
m.result_["a_total"]                # background including the noise floor
```

`noise="auto"` is never worse when there is no floor (it was not selected on any noise-free
simulated record) but takes 3–4 times longer. It models *white* noise only: sustained
band-limited muscle (EMG) activity is not separable from the background in a single channel
and should be removed or avoided (e.g., by lowering the upper edge of `fit_range`).

**Preprocessing.** A high-pass filter or detrending, a reference, and removal of flat,
saturated or disconnected channels. Blinks, movement transients and line noise do not need
to be removed: APEX treats them like rhythms and keeps them out of the background.
A 0.5-s window works better for short (about 3-cycle) beta bursts, and a 2-s window for
sustained rhythms.

## Quick start (MATLAB / GNU Octave)

```matlab
run matlab/apex_setup.m
sim = apex_simulate('fs', 250, 'T', 60, 'beta', 2);
[a_hat, res] = apex_fit(sim.x, sim.fs);     % res.beta, res.a_pm, res.gamma, ...
```

The MATLAB port is checked against the Python code by `matlab/tests/run_all_tests.m`.
It does not yet include the `noise` option. See
[`matlab/README.md`](matlab/README.md) for details and toolbox requirements.

## Repository layout

| Path | Content |
|---|---|
| `apexlib/` | Python package: `stft.py` (tight-frame STFT), `model.py` (APEX estimator), `baselines.py` (FOOOF→Wiener, FOOOF peak/full replacement, band-stop, IRASA→Wiener, oracle Wiener, oracle TF mask), `sim.py` (synthetic EEG), `metrics.py` (whitened SDR, DFA, slope), `realdata.py` (EEGMMIDB loader) |
| `experiments/` | one script per experiment (`exp_*.py`), figure (`fig_*.py`) and table (`make_*.py`) |
| `results/` | stored outputs of every experiment (JSON), so all figures and tables can be rebuilt without rerunning the experiments |
| `scripts/download_eegmmidb.sh` | downloads the 218 EEG files used in the paper from PhysioNet |
| `matlab/` | MATLAB / Octave port, with parity tests against the Python outputs |
| `tests/` | fast Python tests (`pytest`) |

Generated figures go to `figures/` and LaTeX tables to `tables/`. Neither folder is tracked.

## Reproducing the paper

**Figures and tables from the stored results (about 1 minute).**

```bash
bash reproduce.sh tables-figures
```

This rebuilds every figure and table in the manuscript and supplement from `results/`.
Fig. 6 and the graphical abstract also plot spectra of subjects 1–40, so they are made only
when those EEG files are present (`bash scripts/download_eegmmidb.sh 1 40`).

**Everything from scratch (roughly 1–2 hours on two CPU cores).**

```bash
bash reproduce.sh all
```

This downloads the data, reruns all simulations and real-data analyses, and overwrites
`results/`. All random seeds are fixed. The table below maps each script to the paper.

| Script | Paper |
|---|---|
| `exp_theory.py` | Proposition 1, Fig. 1 |
| `exp_grid.py` | duty cycle × in-burst SNR grid, Fig. 4 |
| `exp_scenarios.py` | scenarios × exponents, Table I, Fig. 5, supplement |
| `exp_robust.py`, `exp_knee.py`, `exp_blink.py`, `exp_s5win.py` | robustness, Table II, Fig. 5, supplement |
| `exp_real.py`, `exp_inject_win.py` | real EEG (eyes open vs closed, burst injection), Fig. 6 |
| `exp_noise.py` | measurement noise and artifacts (white noise, EMG-like noise, line noise; real EEG with `noise="auto"`), Table III |
| `fig_example.py` | Fig. 3 (one simulated record) |
| `bench.py` | runtime |

## Data

The real-data experiments use runs 1 (eyes open) and 2 (eyes closed) of all 109 subjects of
the [EEG Motor Movement/Imagery Dataset](https://physionet.org/content/eegmmidb/1.0.0/) on
PhysioNet. It is distributed under the Open Data Commons Attribution License v1.0 and is not
included in this repository.

```bash
bash scripts/download_eegmmidb.sh          # all subjects, ~260 MB, into data/eegmmidb
bash scripts/download_eegmmidb.sh 1 5      # subjects 1-5 only
export APEX_DATA=/path/to/eegmmidb         # optional: use another folder
```

If you use the data, please cite Schalk et al., "BCI2000: A general-purpose brain-computer
interface (BCI) system," *IEEE Trans. Biomed. Eng.*, 51(6):1034–1043, 2004, and the
dataset itself (doi:10.13026/C28G6P).

## Tests

```bash
pytest -q                                                    # Python, about 10 s
octave --eval "run('matlab/tests/run_all_tests.m')"          # MATLAB/Octave parity
```

## Citation

Please cite the paper if you use this code. GitHub's "Cite this repository" button reads
[`CITATION.cff`](CITATION.cff).

## License

Code: MIT (see [`LICENSE`](LICENSE)). The FOOOF port in `matlab/baselines/apex_specparam.m`
reimplements the algorithm of the Apache-2.0-licensed
[fooof](https://github.com/fooof-tools/fooof) package.
