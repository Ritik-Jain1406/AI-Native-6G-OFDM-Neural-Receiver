# AI-Native 6G OFDM Neural Receiver

A simulation-based study of a deep-learning OFDM receiver built with **PyTorch** and **NVIDIA Sionna**. The project evaluates a 2D ResNet-based neural receiver against a conventional LS channel-estimation + LMMSE equalization + APP demapping receiver.

> **Scope note:** “6G” describes the research direction and intended relevance. The experiments are conducted in a simulated wireless environment; this repository does not demonstrate a physical 6G device, over-the-air testbed, or hardware deployment.

## Project highlights

- 2D ResNet neural receiver with **227,586 trainable parameters**.
- Simulated **3GPP CDL-C** wireless channel at a **3.5 GHz** carrier frequency.
- OFDM configuration: 14 OFDM symbols, FFT size 76, 30 kHz subcarrier spacing, cyclic prefix length 6.
- QPSK modulation and rate-1/2 LDPC coding.
- BER evaluation over **10 SNR points** from -2 dB to 8 dB.
- Experiment 5 uses SNR-aware training for 1,800 steps and evaluates four training runs (original, seeds 7, 21, and 100).

## Repository structure

```text
.
├── notebooks/
│   └── 6G_OFDM_Neural_Receiver.ipynb
├── results/
│   ├── experiment5_reproducibility.csv
│   └── experiment5_reproducibility.png
├── checkpoints/
│   ├── experiment5_complete_package.pt
│   ├── experiment5_seed_original_backup.pt
│   ├── experiment5_seed7.pt
│   ├── experiment5_seed21.pt
│   └── experiment5_seed100.pt
├── requirements.txt
└── README.md
```

## Experimental reproducibility result

The four-run Experiment 5 summary reports the following mean BER:

| SNR | Mean BER | Standard deviation |
|---:|---:|---:|
| -2 dB | 0.226844 | 0.000302 |
| 0 dB | 0.046121 | 0.000225 |
| 1 dB | 0.020830 | 0.000085 |
| 2 dB | 0.011402 | 0.000066 |
| 3 dB | 0.007433 | 0.000048 |
| 4 dB | 0.005847 | 0.000024 |
| 5 dB | 0.004007 | 0.000042 |
| 6 dB | 0.002920 | 0.000038 |
| 7 dB | 0.002028 | 0.000039 |
| 8 dB | 0.001621 | 0.000060 |

The standard deviation is calculated across the four Experiment 5 training runs. These figures describe the neural receiver's reproducibility; they should not be interpreted as proof that it outperforms the classical receiver at every SNR.

## How to open and run

1. Open the notebook in **Google Colab**.
2. Select a GPU runtime (the original experiments were run using a Colab T4 GPU).
3. Run the notebook cells in order.
4. The first cell checks for NVIDIA Sionna and installs it in Colab if it is missing.

The notebook contains executed outputs from the submitted run. Re-running all experiments can take substantial time and may produce slightly different results due to random initialization and simulation sampling.

## Dependencies

The notebook uses Python, PyTorch, NVIDIA Sionna, NumPy, Matplotlib, and Pandas. See `requirements.txt`. For the closest match to the original run, use a Colab GPU runtime and install a compatible Sionna/PyTorch combination.

## Files and checkpoints

The `checkpoints/` directory contains the supplied Experiment 5 package and individual run checkpoints. The reproducibility table and plot are in `results/`.

## Limitations

- Simulation-only evaluation; no RF hardware or over-the-air validation.
- Results depend on the simulated channel model and chosen OFDM configuration.
- The notebook is an experimental research workflow, not a packaged production receiver.
