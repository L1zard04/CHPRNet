# CHPRNet

Supplement to *CHPRNet: A Coarse-Conditioned Harmonic Prior Refinement Network for Low-SNR Lightweight Speech Enhancement*.

## Low-SNR PPGM ablation

We evaluated CHPRNet Full and a separately trained model with PPGM disabled on the same 1,600 frozen mixtures. The clean utterances came from the VCTK validation split. The four DEMAND conditions were DWASHING, NFIELD, OOFFICE, and TBUS. Each input SNR includes 400 mixtures. The ablation retains coarse conditioning and the complex residual path. The Full checkpoint uses LowRank-Q ranks (0, 36, 32). This additional experiment uses the validation split, while the controlled low-SNR set described in the manuscript uses the test split.

**Table 1. Low-SNR comparison of CHPRNet Full and w/o PPGM.** Both models were evaluated on the same mixtures. Arrows indicate the preferred direction.

| Input SNR | Model | PESQ ↑ | STOI ↑ | SI-SDR (dB) ↑ | HCE ↓ |
| --- | --- | ---: | ---: | ---: | ---: |
| -9 dB | CHPRNet Full | 2.1710 | 0.8083 | 13.5835 | **2.1116** |
| -9 dB | w/o PPGM | 2.1370 | 0.7978 | 13.5624 | 2.4308 |
| -6 dB | CHPRNet Full | 2.4212 | 0.8305 | 15.1189 | **1.8495** |
| -6 dB | w/o PPGM | 2.3977 | 0.8217 | 15.2292 | 2.0981 |
| -3 dB | CHPRNet Full | 2.6773 | 0.8487 | 16.4364 | **1.6205** |
| -3 dB | w/o PPGM | 2.6427 | 0.8409 | 16.6493 | 1.8228 |
| 0 dB | CHPRNet Full | 2.9150 | 0.8648 | 17.4858 | **1.4172** |
| 0 dB | w/o PPGM | 2.8750 | 0.8573 | 17.7627 | 1.5833 |
| All four levels | CHPRNet Full | 2.5462 | 0.8381 | 15.6561 | **1.7497** |
| All four levels | w/o PPGM | 2.5131 | 0.8294 | 15.8009 | 1.9837 |

**PPGM lowered HCE at all four input SNRs.** The mean HCE was **1.7497 with PPGM** and **1.9837 without PPGM**, an **11.8% reduction**.

[Download absolute scores as CSV](low_snr_ppgm_ablation.csv)

## Qualitative PPGM visualization

![Six labeled panels for the input spectrogram, routed attention, and harmonic prior](p232_005_ppgm_pyin_labeled.svg)

**Figure 1. Routed PPGM weights and harmonic prior with a clean-speech pYIN reference.** The example uses VCTK-DEMAND test utterance `p232_005`.

| Panels | Left: PPGM diagnostics | Right: with the pYIN reference |
| --- | --- | --- |
| (a), (b) | Input spectrogram | Input spectrogram with reference harmonics |
| (c), (d) | Routed softmax weights over candidate F0 values | Routed softmax weights with the pYIN F0 contour in white |
| (e), (f) | Harmonic prior formed from the weighted templates | Harmonic prior with reference harmonics |

**Several high-weight ridges follow the clean-speech pYIN contour in voiced regions.** The harmonic overlays in panels (b) and (f) are integer multiples of the pYIN estimate. [Original figure](p232_005_ppgm_pyin.png).
