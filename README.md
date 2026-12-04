# CHPRNet

Supplement to *CHPRNet: A Coarse-Conditioned Harmonic Prior Refinement Network for Low-SNR Lightweight Speech Enhancement*.

## Low-SNR PPGM ablation

We evaluated CHPRNet Full and a separately trained model with PPGM disabled on the same 1,600 frozen mixtures. The clean utterances came from the VCTK validation split. The four DEMAND conditions were DWASHING, NFIELD, OOFFICE, and TBUS. Each input SNR includes 400 mixtures. The ablation retains coarse conditioning and the complex residual path. The Full checkpoint uses LowRank-Q ranks (0, 0, 32). This additional experiment uses the validation split, while the controlled low-SNR set described in the manuscript uses the test split.

The table reports paired differences, computed as Full minus w/o PPGM. Lower harmonic contrast error (HCE) is better.

| Input SNR | PESQ | STOI | SI-SDR (dB) | HCE |
| --- | ---: | ---: | ---: | ---: |
| -9 dB | +0.0340 | +0.0106 | +0.0211 | -0.3192 |
| -6 dB | +0.0235 | +0.0089 | -0.1103 | -0.2485 |
| -3 dB | +0.0347 | +0.0078 | -0.2129 | -0.2024 |
| 0 dB | +0.0401 | +0.0075 | -0.2770 | -0.1660 |
| All four levels | +0.0331 | +0.0087 | -0.1448 | -0.2340 |

PPGM lowered mean HCE from 1.984 to 1.750 (11.8%). The 95% paired bootstrap interval for the mean HCE difference was [-0.272, -0.199]. For SI-SDR, the corresponding interval was [-0.309, 0.003] dB. We resampled clean utterance IDs 10,000 times, keeping mixtures derived from the same ID together.

- [Absolute scores by SNR](low_snr_ppgm_ablation.csv)
- [Paired differences and 95% confidence intervals](low_snr_paired_deltas.csv)

## Qualitative PPGM visualization

The figure shows VCTK-DEMAND test utterance `p232_005`. From top to bottom, the rows show the input spectrogram, the routed softmax weights over candidate F0 values, and the resulting harmonic prior. The left column shows each panel on its own. The right column overlays the clean-speech pYIN estimate in white on the attention panel and integer multiples of that estimate on the spectrogram and harmonic-prior panels.

Several high-weight ridges follow the reference contour in voiced regions. The white curve is a pitch estimate from the clean reference for this example. The plotted softmax weights are template-matching weights used by the enhancement model.

![Input spectrogram, routed attention, and harmonic prior for p232_005, with pYIN overlays at right](p232_005_ppgm_pyin.png)
