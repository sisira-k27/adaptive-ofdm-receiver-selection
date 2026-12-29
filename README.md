# Adaptive OFDM Receiver Selection

### MATLAB-Based Investigation of Channel Estimation and Receiver Adaptation

<p align="center">
  <img src="https://img.shields.io/badge/MATLAB-R2025b-orange?logo=mathworks" />
  <img src="https://img.shields.io/badge/Domain-Wireless%20Communications-blue" />
  <img src="https://img.shields.io/badge/Focus-OFDM%20Channel%20Estimation-purple" />
  <img src="https://img.shields.io/badge/Status-In%20Progress-yellow" />
</p>

## Overview

Orthogonal Frequency-Division Multiplexing (OFDM) is widely used in modern wireless communication systems due to its ability to handle frequency-selective channels efficiently.

However, reliable OFDM reception depends on accurate channel estimation. Conventional estimation techniques such as Least Squares (LS) and Linear Minimum Mean Square Error (LMMSE) offer different trade-offs in terms of computational complexity, estimation accuracy, and dependence on channel statistics.

This project investigates OFDM channel estimation using MATLAB, with a focus on comparing LS and LMMSE estimators under different channel conditions and examining the effects of channel covariance mismatch.

The long-term objective is to develop an adaptive receiver-selection framework capable of choosing an appropriate channel-estimation method based on observable channel conditions.

## Project Objectives

- Develop and validate an OFDM transmitter–receiver simulation framework.
- Investigate the impact of noise and multipath propagation on OFDM performance.
- Implement pilot-based LS channel estimation and interpolation.
- Evaluate LMMSE channel estimation using channel covariance information.
- Analyse estimator performance under matched and mismatched covariance assumptions.
- Explore an adaptive strategy for selecting between LS and LMMSE estimation.

## System Model

The simulated OFDM communication system follows the conventional frequency-domain channel model:

\[
Y[k] = H[k]X[k] + W[k]
\]

where:

- \(X[k]\) represents the transmitted OFDM symbol.
- \(H[k]\) represents the channel frequency response.
- \(W[k]\) represents additive noise.
- \(Y[k]\) represents the received symbol.

The receiver estimates the channel response using known pilot symbols and uses the resulting estimate for channel equalization and signal recovery.

## Channel Estimation Techniques

### 1. Least Squares (LS)

The LS estimator obtains the channel estimate by dividing the received pilot by its known transmitted value:

\[
\hat{H}_{LS}[k] = \frac{Y_p[k]}{X_p[k]}
\]

LS estimation is computationally simple and does not require prior channel covariance information. Its accuracy is affected by observation noise and the interpolation method used to reconstruct the full-band channel response.

### 2. Linear Minimum Mean Square Error (LMMSE)

LMMSE estimation exploits statistical information about the channel and noise to improve channel reconstruction.

\[
\hat{\mathbf h}_{LMMSE}
=
\mathbf R_h \mathbf X_p^H
(\mathbf X_p\mathbf R_h\mathbf X_p^H+\mathbf R_w)^{-1}
\mathbf y_p
\]

Its performance depends on the accuracy of the assumed channel and noise statistics.

### 3. Covariance Mismatch

The project also investigates how LMMSE performance changes when the covariance matrix used by the estimator does not accurately represent the actual simulated channel.

This provides motivation for investigating robust and adaptive receiver-selection strategies.

## Experimental Work

Seven simulation experiments have been conducted progressively to establish the OFDM signal chain and evaluate channel-estimation performance.

| Experiment | Description |
|---|---|
| 01 | Ideal OFDM transmitter–receiver loopback |
| 02 | BER performance versus SNR under AWGN |
| 03 | Cyclic-prefix behaviour in a multipath channel |
| 04 | Comparison of the true channel response and LS estimation |
| 05 | Pilot-based LS estimation and interpolation analysis |
| 06 | Comparison of LS and LMMSE channel estimation |
| 07 | LMMSE performance under matched and mismatched covariance assumptions |

## Results and Analysis

### Experiment 2: BER versus SNR

Investigated the relationship between signal-to-noise ratio and bit-error rate in an OFDM communication system.

### Experiment 3: Cyclic Prefix

Examined the role of the cyclic prefix in mitigating multipath-induced interference and preserving OFDM subcarrier orthogonality.

### Experiment 5: LS Estimation and Interpolation

Evaluated pilot-based LS channel estimation and investigated the difference between pilot estimation error and full-band interpolation error.

![Experiment 5 - LS Channel Estimation NMSE](exp05_ls_nmse_vs_snr.png)

### Experiment 6: LS versus LMMSE

Compared the channel-estimation accuracy of LS and LMMSE using normalized mean-square error (NMSE).

### Experiment 7: Covariance Mismatch

Investigated the sensitivity of LMMSE estimation to inaccurate channel covariance assumptions.

The recorded simulation results showed that matched LMMSE achieved lower NMSE than LS under the tested conditions. Mismatched LMMSE exhibited increased estimation error at low SNR, while its performance approached matched LMMSE at higher SNR.

![Experiment 7 - Covariance Mismatch](exp07_covariance_mismatch_nmse.png)

## Performance Metrics

The project uses the following metrics to evaluate the communication system and channel estimators:

**Bit Error Rate (BER)**

\[
BER = \frac{N_{\text{error}}}{N_{\text{total}}}
\]

**Normalized Mean Square Error (NMSE)**

\[
NMSE =
\frac{\mathbb E[\|\hat{\mathbf h}-\mathbf h\|^2]}
{\mathbb E[\|\mathbf h\|^2]}
\]

BER evaluates data-recovery performance, whereas NMSE measures the accuracy of channel reconstruction.

## Proposed Adaptive Receiver Selection

The next stage of the project is to investigate an adaptive mechanism that selects between LS and LMMSE estimation based on information available at the receiver.

Potential selection indicators include:

- Estimated signal-to-noise ratio.
- Pilot reconstruction residuals.
- Channel variation across subcarriers or OFDM symbols.
- Disagreement between LS and LMMSE channel estimates.

The proposed framework will be evaluated against fixed LS and LMMSE baselines using BER, NMSE, and computational complexity.

**Note:** The adaptive selection algorithm is a proposed extension and has not yet been implemented or experimentally validated.

## Tools and Technologies

- **MATLAB R2025b**
- Communications Toolbox
- Signal Processing Toolbox
- OFDM modulation and demodulation
- QPSK modulation
- FFT and IFFT processing
- Pilot-based channel estimation
- LS and LMMSE estimation
- NMSE and BER analysis

## Repository Structure

```text
adaptive-ofdm-receiver-selection/
│
├── matlab/
│   ├── Experiment 1 scripts
│   ├── Experiment 2 scripts
│   ├── Experiment 3 scripts
│   ├── Experiment 4 scripts
│   ├── Experiment 5 scripts
│   ├── Experiment 6 scripts
│   └── Experiment 7 scripts
│
├── exp02_ber_vs_snr.png
├── exp03_equalized_constellations.png
├── exp03_no_cp_vs_with_cp.png
├── exp04_true_vs_ls_channel.png
├── exp05_interpolation_floor_diagnostic.png
├── exp05_linear_vs_pchip_nmse.png
├── exp05_ls_nmse_vs_snr.png
├── exp06_ls_vs_lmmse_nmse.png
├── exp07_covariance_mismatch_nmse.png
│
└── README.md
```

## Future Work

- Implement the adaptive LS/LMMSE estimator-selection algorithm.
- Investigate selection rules using receiver-observable metrics.
- Evaluate performance across different channel profiles and SNR conditions.
- Conduct multi-seed Monte Carlo simulations.
- Compare BER, NMSE, and computational complexity against fixed-estimator baselines.
- Investigate robustness to channel covariance estimation errors.
- Validate the proposed approach against relevant existing research.

## References

The theoretical foundation and related research are drawn from literature on OFDM communication, pilot-based channel estimation, MMSE estimation, and learning-based wireless receivers.

See the research paper and its bibliography for the detailed references.

---

**Author:** Sisira Korimilli  
**Department:** Electronics and Communication Engineering  
**Institution:** Chaitanya Bharathi Institute of Technology (CBIT), Hyderabad

l project. No claim of research novelty or publication readiness is made until a literature review and experimental evaluation support it.
