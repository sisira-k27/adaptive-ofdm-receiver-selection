# Adaptive OFDM Receiver Selection

MATLAB study of LS and LMMSE channel estimation in OFDM, building towards a receiver that picks its estimator based on channel conditions.

**Status:** channel estimation experiments complete. Adaptive selection is not yet implemented.

## Key result

![NMSE under covariance mismatch](results/exp07_covariance_mismatch_nmse.png)

In a 3-tap Rayleigh channel (64 subcarriers, 16 pilots, 2000 symbols per SNR point), approximate values read from the plot:

| Estimator | NMSE at 0 dB | NMSE at 30 dB |
|---|---|---|
| LS + linear interpolation | 0.8 | 0.0018 |
| LMMSE, matched covariance | 0.15 | 0.0002 |
| LMMSE, mismatched covariance | 0.19 | 0.0002 |

The mismatch tested here (reversed power-delay profile) costs LMMSE little, mostly at low SNR, and it still beats LS at every tested point.

## Experiments

| No. | Topic | Looks at |
|---|---|---|
| [01](matlab/exp01_ideal_loopback.m) | Ideal OFDM loopback | Validates the signal chain |
| [02](matlab/exp02_awgn_ber.m) | QPSK BER over AWGN | Simulated vs theoretical BER |
| [03](matlab/exp03_cyclic_prefix.m) | Multipath, with and without cyclic prefix | Effect of the cyclic prefix on EVM |
| [04](matlab/exp04_ls_noiseless.m) | Noiseless pilot-based LS | True vs estimated channel |
| [05](matlab/exp05_ls_interpolation.m) | LS with AWGN | Linear vs PCHIP interpolation |
| [06](matlab/exp06_ls_vs_lmmse.m) | LS vs LMMSE, Rayleigh multipath | NMSE against SNR |
| [07](matlab/exp07_covariance_mismatch.m) | Covariance mismatch | Matched vs mismatched LMMSE |

## How to run

1. Open MATLAB (developed on R2025b).
2. Change into the `matlab/` folder.
3. Run a script, for example `exp07_covariance_mismatch`.

Each script is self-contained. Experiments 02 to 07 save their figure to `results/`.

## System model

$$Y[k] = H[k]X[k] + W[k]$$

LS estimate at the pilot subcarriers:

$$\hat{H}_{LS}[k] = \frac{Y_p[k]}{X_p[k]}$$

LMMSE estimate over all subcarriers, from the pilot LS estimates (unit pilots):

$$\hat{\mathbf{h}} = \mathbf{R}_{hp}\left(\mathbf{R}_{pp} + \sigma^2\mathbf{I}\right)^{-1}\hat{\mathbf{h}}_{LS}$$

Here $\mathbf{R}_{hp}$ is the cross-covariance between the full-band and pilot channel responses, $\mathbf{R}_{pp}$ is the pilot channel covariance and $\sigma^2$ is the noise variance.

Accuracy is measured as normalized mean-square error:

$$\mathrm{NMSE} = \frac{\mathbb{E}\lVert\hat{\mathbf{h}}-\mathbf{h}\rVert^2}{\mathbb{E}\lVert\mathbf{h}\rVert^2}$$

## Repository structure

```text
├── README.md
├── matlab/
│   ├── exp01_ideal_loopback.m
│   ├── exp02_awgn_ber.m
│   ├── exp03_cyclic_prefix.m
│   ├── exp04_ls_noiseless.m
│   ├── exp05_ls_interpolation.m
│   ├── exp06_ls_vs_lmmse.m
│   └── exp07_covariance_mismatch.m
└── results/
```

## Next steps

- Test harsher mismatch, such as a longer delay spread than the estimator assumes.
- Implement rule-based LS/LMMSE selection and compare it with both fixed baselines on NMSE, BER and complexity.
- Repeat with multiple random seeds and channel profiles.

## Author

Sisira Korimilli, Electronics and Communication Engineering, Chaitanya Bharathi Institute of Technology (CBIT), Hyderabad
