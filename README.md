# CHPRNet

Supplement to *CHPRNet: A Coarse-Conditioned Harmonic Prior Refinement Network for Low-SNR Lightweight Speech Enhancement*.

## Low-SNR PPGM ablation

We evaluated CHPRNet Full and a separately trained model with PPGM disabled on the same 1,600 frozen mixtures. The clean utterances came from the VCTK validation split. The four DEMAND conditions were DWASHING, NFIELD, OOFFICE, and TBUS. Each input SNR includes 400 mixtures. The ablation retains coarse conditioning and the complex residual path. The Full checkpoint uses LowRank-Q ranks (0, 36, 32). This additional experiment uses the validation split, while the controlled low-SNR set described in the manuscript uses the test split.

The table reports absolute scores for both models on the same mixtures. Higher PESQ, STOI, and SI-SDR are better. Lower harmonic contrast error (HCE) is better.

| Input SNR | Model | PESQ ↑ | STOI ↑ | SI-SDR (dB) ↑ | HCE ↓ |
| --- | --- | ---: | ---: | ---: | ---: |
| -9 dB | CHPRNet Full | 2.1710 | 0.8083 | 13.5835 | 2.1116 |
| -9 dB | w/o PPGM | 2.1370 | 0.7978 | 13.5624 | 2.4308 |
| -6 dB | CHPRNet Full | 2.4212 | 0.8305 | 15.1189 | 1.8495 |
| -6 dB | w/o PPGM | 2.3977 | 0.8217 | 15.2292 | 2.0981 |
| -3 dB | CHPRNet Full | 2.6773 | 0.8487 | 16.4364 | 1.6205 |
| -3 dB | w/o PPGM | 2.6427 | 0.8409 | 16.6493 | 1.8228 |
| 0 dB | CHPRNet Full | 2.9150 | 0.8648 | 17.4858 | 1.4172 |
| 0 dB | w/o PPGM | 2.8750 | 0.8573 | 17.7627 | 1.5833 |
| All four levels | CHPRNet Full | 2.5462 | 0.8381 | 15.6561 | 1.7497 |
| All four levels | w/o PPGM | 2.5131 | 0.8294 | 15.8009 | 1.9837 |

[Download absolute scores as CSV](low_snr_ppgm_ablation.csv)

## Qualitative PPGM visualization

The figure shows VCTK-DEMAND test utterance `p232_005`. From top to bottom, the rows show the input spectrogram, the routed softmax weights over candidate F0 values, and the resulting harmonic prior. The left column shows each panel on its own. The right column overlays the clean-speech pYIN estimate in white on the attention panel and integer multiples of that estimate on the spectrogram and harmonic-prior panels.

Several high-weight ridges follow the reference contour in voiced regions. The white curve is a pitch estimate from the clean reference for this example. The plotted softmax weights are template-matching weights used by the enhancement model.

![Input spectrogram, routed attention, and harmonic prior for p232_005, with pYIN overlays at right](p232_005_ppgm_pyin.png)
