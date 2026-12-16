---
identifier: arxiv:2612.20486v1
title: "RepMAP: Representation-Space MAP Training for ASR-Oriented Speech Enhancement"
authors:
  - Jiadong Zhao
  - Leyan Yang
  - Xiaobin Rong
  - Jiancheng Tao
  - Jing Lu
published: "2026-12-13T06:53:31+00:00"
url: https://arxiv.org/abs/2612.20486v1
source: arxiv
doi: null
arxiv_id: 2612.20486v1
categories:
  - eess.AS
---

# RepMAP: Representation-Space MAP Training for ASR-Oriented Speech Enhancement

Jiadong Zhao    Leyan Yang    Xiaobin Rong    Jiancheng Tao    Jing Lu
^(†)^(†)thanks: This work was supported by the National Natural Science
Foundation of China with Grant No. 12674570. (Corresponding author: Jing
Lu.) ^(†)^(†)thanks: The authors are with the Key Laboratory of Modern
Acoustics, Nanjing University, Nanjing 210093, China, and also with
NJU-Horizon Intelligent Audio Lab, Horizon Robotics, Beijing 100094,
China (e-mail: jiadong.zhao@smail.nju.edu.cn;
leyan.yang@smail.nju.edu.cn; xiaobin.rong@smail.nju.edu.cn;
jctao@nju.edu.cn; lujing@nju.edu.cn).

###### Abstract

Speech enhancement can introduce processing artifacts that degrade
automatic speech recognition (ASR), motivating training objectives
aligned with recognition performance. Existing representation matching
losses rely on clean-reference supervision without explicitly modeling a
prior over the enhanced representations. We propose RepMAP, a maximum a
posteriori training objective defined in the representation space of a
frozen encoder. Under Gaussian assumptions, RepMAP combines a
clean-reference likelihood with a conditional prior centered on the
representation of a partially noisy reference. Experimental results show
that RepMAP reduces word error rates compared with clean-reference
representation matching and other signal-domain objectives. Further
analysis reveals reduced processing artifacts alongside increased
residual noise. The recognition gains persist across enhancement
architectures and noise conditions and are particularly pronounced on
ASR backends not used during training.

###### Index Terms: 

Speech enhancement, automatic speech recognition, loss function, maximum
a posteriori estimation, representation matching

## I Introduction

Speech enhancement (SE) aims to recover clean speech from recordings
corrupted by background noise \[1\]. Advances in deep neural networks
have substantially improved speech quality and intelligibility \[2, 3,
4, 5\], making SE a widely used front end for automatic speech
recognition (ASR) in adverse acoustic conditions \[6, 7, 8\]. However,
conventional SE objectives mainly emphasize noise suppression and signal
reconstruction, which are not necessarily aligned with downstream ASR
performance \[9, 10\]. Nonlinear enhancement may introduce processing
artifacts or distort speech cues important for recognition, so
improvements in conventional enhancement metrics do not necessarily
translate into lower word error rate (WER).

To address this mismatch, prior work has developed several strategies.
Joint optimization uses recognition objectives to guide
enhancement \[11, 12\], while mimic loss transfers phonetic information
by matching the outputs of a frozen acoustic model on enhanced and clean
speech \[13, 14, 15\]. Both approaches rely on recognition losses or
acoustic-model outputs for supervision, potentially coupling enhancement
to the ASR models used during training. Another line of work designs
signal-domain objectives to penalize processing artifacts and
distortions detrimental to ASR \[10, 16\]. Although these objectives
explicitly address ASR-related distortions, they optimize signal-domain
criteria rather than directly matching representations associated with
downstream recognition. More recently, self-supervised learning (SSL)
models have enabled representation-level supervision by minimizing the
mean squared error (MSE) between enhanced and clean speech
representations, showing its potential to improve downstream ASR
performance \[17, 18\].

Under an isotropic Gaussian error model, representation MSE corresponds
to maximum-likelihood (ML) estimation. It encourages the enhanced
representation to match the clean-reference representation, but does not
explicitly account for prior information about the target
representation. Maximum a posteriori (MAP) estimation combines the
likelihood with a prior distribution, allowing prior information to
constrain the estimate beyond clean-reference matching and potentially
limit enhancement-induced distortions. MAP-based strategies have been
explored for SE \[19, 20, 21\]. However, these methods regularize
waveform or spectral estimates, leaving prior modeling in the
representation space unaddressed.

In this letter, we propose a representation-space MAP (RepMAP) training
objective, which extends representation-level supervision by
incorporating a conditional prior into an ASR-oriented representation
space. The objective combines a Gaussian likelihood for clean-speech
representations with a conditional prior constructed from a partially
noisy reference. Experiments show that RepMAP achieves lower WER than
the evaluated signal-domain objectives and conventional representation
MSE, while noise-artifact analysis reveals reduced processing artifacts.
The gains are particularly pronounced on unseen ASR backends and persist
across SE architectures and noise conditions.

![](arxiv-2612-20486v1--df0e0f6ebaba.figures/figure-1.webp)

Fig. 1: Overview of the proposed RepMAP framework.

## II Method

### II-A Problem Formulation and Representation Likelihood

Consider a noisy speech signal

```math
\mathbf{y}=\mathbf{s}+\mathbf{n}, \tag{1}
```

where $`\mathbf{s}`$ and $`\mathbf{n}`$ denote clean speech and additive
noise, respectively. An SE model $`f_{\theta}`$ estimates the clean
speech as

```math
\hat{\mathbf{s}}=f_{\theta}(\mathbf{y}), \tag{2}
```

where $`\theta`$ represents the trainable parameters.

To define the estimation problem in the representation space, we employ
a frozen representation encoder $`\phi(\cdot)`$ and define the enhanced
and clean speech representations as

```math
\mathbf{H}=\phi(\hat{\mathbf{s}}),\quad\mathbf{H}_{s}=\phi(\mathbf{s}), \tag{3}
```

where $`\mathbf{H},\mathbf{H}_{s}\in\mathbb{R}^{T\times D}`$ denote the
representations with $`T`$ frames and $`D`$ feature dimensions. The
encoder parameters are fixed, and only the SE model is optimized during
training.

Under an isotropic Gaussian model with variance $`\sigma_{l}^{2}`$ for
the representation error, maximizing the clean-reference likelihood is
equivalent, up to a positive scaling factor and an additive constant, to
minimizing

```math
\mathcal{L}_{\mathrm{RepMSE}}=\|\mathbf{H}-\mathbf{H}_{s}\|_{F}^{2}. \tag{4}
```

Thus, conventional representation MSE can be interpreted as maximum
likelihood (ML) estimation in the representation space. However, this
likelihood-only objective does not incorporate additional prior
information that may further constrain the estimated representation.

### II-B Conditional Prior and MAP Training Objective

Maximum a posteriori (MAP) estimation extends ML estimation by
incorporating prior information about the estimated variable. In SE,
this prior provides a reference-dependent preference over candidate
enhanced speech, complementing the clean-reference likelihood.

Seeking a prior that favors speech with attenuated noise without the
artifacts induced by SE, we construct a partially noisy reference:

```math
\mathbf{z}=\mathbf{s}+\rho\mathbf{n},\qquad 0<\rho<1, \tag{5}
```

where $`\rho`$ controls the retained noise amplitude \[21\]. Its
representation is given by

```math
\mathbf{H}_{z}=\phi(\mathbf{z}). \tag{6}
```

We model the clean-reference likelihood as depending only on the
estimated representation, while $`\mathbf{H}_{z}`$ influences the
estimate through the conditional prior. This factorization is expressed
as

```math
p(\mathbf{H}_{s}|\mathbf{H},\mathbf{H}_{z})=p(\mathbf{H}_{s}|\mathbf{H}). \tag{7}
```

Bayes’ rule gives the posterior distribution

```math
\displaystyle p(\mathbf{H}|\mathbf{H}_{s},\mathbf{H}_{z}) \displaystyle\propto p(\mathbf{H}_{s}|\mathbf{H})p(\mathbf{H}|\mathbf{H}_{z}). \tag{8}
```

The posterior combines the likelihood of matching the clean reference
with the prior preference for the partially noisy reference. Assuming a
conditional Gaussian prior centered at $`\mathbf{H}_{z}`$ with variance
$`\sigma_{p}^{2}`$, MAP estimation is equivalent to minimizing

```math
\mathcal{L}_{\mathrm{RepMAP}}=\|\mathbf{H}-\mathbf{H}_{s}\|_{F}^{2}+\alpha\|\mathbf{H}-\mathbf{H}_{z}\|_{F}^{2}, \tag{9}
```

where $`\alpha={\sigma_{l}^{2}}/{\sigma_{p}^{2}}`$ controls the relative
contribution of the prior term. A larger $`\alpha`$ corresponds to a
smaller prior variance and a stronger preference toward the conditional
reference representation. Unlike signal-domain MAP objectives, both
terms are defined in the ASR-oriented representation space. The overall
training framework is illustrated in Fig. 1.

To further interpret the optimization objective, completing the square
yields

```math
\displaystyle\mathcal{L}_{\mathrm{RepMAP}}={} \displaystyle(1+\alpha)\left\|\mathbf{H}-\frac{\mathbf{H}_{s}+\alpha\mathbf{H}_{z}}{1+\alpha}\right\|_{F}^{2} \tag{10}
```

```math
\displaystyle+\frac{\alpha}{1+\alpha}\|\mathbf{H}_{s}-\mathbf{H}_{z}\|_{F}^{2}.
```

Since the second term in Eq. (10) is independent of the SE model
parameters, it does not affect the optimization. The decomposition shows
that the conditional prior shifts the clean-reference target toward
$`\mathbf{H}_{z}`$, with its contribution weighted by
$`\alpha/(1+\alpha)`$. The conditional prior relaxes the strict
clean-reference matching constraint, potentially reducing
enhancement-induced artifacts.

## III Experimental Setup

### III-A Datasets

The SE models are trained on approximately 2,000 h of data from the 3rd
Deep Noise Suppression Challenge (DNS3) \[22\], with training mixtures
generated at SNRs uniformly sampled from $`-5`$ to $`15`$ dB. No
additional reverberation is introduced. We selected 1,000 clean 10-s
utterances from the LibriSpeech test-clean split for the test set,
enabling WER evaluation \[23\]. Each clean utterance is mixed with noise
from either DNS3 or WHAM! \[24\] under two SNR ranges, $`[-5,15]`$ dB
and $`[-15,5]`$ dB. For the DNS3 test set, noise samples excluded from
training are used, whereas the WHAM! test set serves as the mismatch
test set. Every utterance is sampled at 16 kHz.

### III-B SE Models and Training Configurations

Two SE architectures with complementary characteristics are adopted for
evaluation. We use a causal TF-GridNet variant, which serves as a strong
discriminative backbone \[4\], and a modified CoFi-Lite variant, which
is suitable for edge deployment \[25\]. Both are configured for causal
processing to support real-time streaming. The STFT pipeline uses a
square-root Hann window of 512 samples, a hop size of 256 samples, and
an FFT size of 512. The source code will be made publicly available upon
acceptance.

Both architectures are trained in two stages. The first stage uses the
hybrid loss combining time-domain and frequency-domain objectives
(TFhybrid) for 200 epochs to obtain an initialization checkpoint. In the
second stage, each model variant is fine-tuned for 100 epochs using its
assigned training objective. All second-stage variants of the same
architecture start from the same first-stage checkpoint and use the same
training budget.

Both stages use Adam with linear warm-up followed by cosine
learning-rate decay \[26\]. The learning rate decays from $`10^{-3}`$ to
$`10^{-6}`$ in the first stage, with warm-up over the first 10% of
training steps. In the second stage, the learning rate ranges from
$`10^{-4}`$ to $`10^{-6}`$, with a 5% warm-up period.

### III-C Compared Training Objectives

The TFhybrid objective combines waveform-level SI-SNR loss with
magnitude and complex spectral losses \[5, 25\]:

```math
\mathcal{L}_{\mathrm{TFhybrid}}=\lambda_{\mathrm{SI}}\mathcal{L}_{\mathrm{SISNR}}+(1-\beta)\mathcal{L}_{\mathrm{mag}}+\beta\left(\mathcal{L}_{\mathrm{R}}+\mathcal{L}_{\mathrm{I}}\right) \tag{11}
```

where $`\lambda_{\mathrm{SI}}=0.01`$ and $`\beta=0.3`$. The first-stage
checkpoint is evaluated as the baseline (TFhybrid-PT).

For second-stage comparison, TFhybrid-FT continues training with the
TFhybrid objective. TFhybrid-MAP combines the original objective with
its MAP-based counterpart at a 1:1 ratio, following \[21\]. We also
evaluate AB-SDR \[10\] and Dynamic Distortion Control (DDC) \[16\] as
signal-domain objectives designed for ASR-oriented speech enhancement.

For representation-based supervision, PT-RepMSE uses pretrained
HuBERT-Large \[27, 28\], whereas RepMSE uses its ASR-fine-tuned
counterpart \[29\]. Both minimize the MSE between enhanced and clean
speech representations extracted from the 24th Transformer layer (L24),
following prior work \[17, 18\]. We also evaluate Prior-RepMSE, which
minimizes the representation MSE between enhanced speech and a partially
noisy reference $`\mathbf{z}=\mathbf{s}+\rho\mathbf{n}`$. We denote the
SNR increase of $`\mathbf{z}`$ relative to the original mixture by
$`\Delta`$, giving $`\rho=10^{-\Delta/20}`$. RepMAP combines RepMSE as
the clean-reference likelihood with Prior-RepMSE as the
conditional-prior term in the MAP objective, with the relative weight
controlled by $`\alpha`$. Unless otherwise specified, we use
$`\Delta=5`$ dB ($`\rho=10^{-5/20}`$) and $`\alpha=0.5`$. Prior
sensitivity is evaluated by varying $`\Delta\in\{0,2.5,5,10\}`$ dB at
fixed $`\alpha=0.5`$, and $`\alpha\in\{0.25,0.5,0.75,1.0\}`$ at fixed
$`\Delta=5`$ dB.

### III-D ASR Backends and Evaluation Metric

We evaluate recognition performance using three ASR backends. HuBERT-CTC
uses the ASR-fine-tuned HuBERT-Large checkpoint whose encoder also
serves as the representation teacher. The other backends are
Parakeet-CTC 0.6B \[30, 31\] and Whisper large-v3 \[32, 33\], which
serve as unseen ASR backends for evaluating cross-backend
generalization. Recognition performance is measured by

```math
\mathrm{WER}=\frac{S+D+I}{N}, \tag{12}
```

where $`S`$, $`D`$, and $`I`$ denote the numbers of substitutions,
deletions, and insertions, respectively, and $`N`$ is the number of
words in the reference transcript. Lower WER indicates better
recognition performance.

|            |                         |             |             |              |             |                  |             |             |             |              |             |                  |             |
| ---------- | ----------------------- | ----------- | ----------- | ------------ | ----------- | ---------------- | ----------- | ----------- | ----------- | ------------ | ----------- | ---------------- | ----------- |
|            |                         | DNS3 noise  |             |              |             |                  |             | WHAM! noise |             |              |             |                  |             |
| SE Model   | Objective               | HuBERT-CTC  |             | Parakeet-CTC |             | Whisper large-v3 |             | HuBERT-CTC  |             | Parakeet-CTC |             | Whisper large-v3 |             |
|            |                         | $`[-5,15]`$ | $`[-15,5]`$ | $`[-5,15]`$  | $`[-15,5]`$ | $`[-5,15]`$      | $`[-15,5]`$ | $`[-5,15]`$ | $`[-15,5]`$ | $`[-5,15]`$  | $`[-15,5]`$ | $`[-5,15]`$      | $`[-15,5]`$ |
| –          | Clean                   | 1.82        |             | 1.78         |             | 3.14             |             | 1.82        |             | 1.78         |             | 3.14             |             |
| –          | Noisy                   | 12.30       | 38.74       | 6.76         | 29.42       | 4.97             | 20.20       | 17.74       | 59.89       | 12.85        | 51.55       | 7.24             | 39.38       |
| TF-GridNet | TFhybrid-PT             | 4.86        | 18.78       | 4.79         | 17.91       | 5.11             | 18.92       | 12.43       | 52.96       | 10.49        | 46.47       | 10.86            | 47.24       |
|            | RepMSE                  | 3.35        | 13.84       | 3.44         | 13.46       | 4.43             | 14.56       | 7.15        | 40.02       | 6.29         | 37.71       | 6.55             | 36.92       |
|            | RepMAP ($`\alpha=0.5`$) | 3.28        | 13.80       | 3.19         | 13.36       | 3.69             | 13.67       | 6.97        | 39.40       | 5.99         | 37.10       | 5.90             | 36.40       |
| CoFi-Lite  | TFhybrid-PT             | 6.08        | 22.89       | 5.61         | 21.15       | 6.11             | 22.15       | 15.92       | 59.04       | 13.02        | 49.59       | 12.10            | 50.35       |
|            | RepMSE                  | 4.15        | 16.45       | 3.98         | 16.01       | 4.97             | 18.78       | 9.55        | 45.35       | 8.53         | 42.94       | 7.97             | 41.04       |
|            | RepMAP ($`\alpha=0.5`$) | 4.14        | 16.65       | 3.90         | 15.79       | 4.66             | 16.67       | 9.05        | 44.07       | 7.98         | 41.93       | 6.85             | 39.21       |

TABLE I: WER (%) across SE architectures, ASR backends, and noise
conditions.

|                         |            |         |            |         |
| ----------------------- | ---------- | ------- | ---------- | ------- |
| Objective               | DNS3       |         | WHAM!      |         |
|                         | HuBERT-CTC | Whisper | HuBERT-CTC | Whisper |
| TFhybrid-PT             | 4.86       | 5.11    | 12.43      | 10.86   |
| TFhybrid-FT             | 4.73       | 5.09    | 10.11      | 8.74    |
| TFhybrid-MAP            | 4.15       | 4.89    | 8.92       | 6.59    |
| AB-SDR                  | 4.20       | 4.68    | 9.14       | 6.82    |
| DDC                     | 4.54       | 5.47    | 9.80       | 8.42    |
| PT-RepMSE               | 4.06       | 4.57    | 8.92       | 8.37    |
| RepMSE                  | 3.35       | 4.43    | 7.15       | 6.55    |
| Prior-RepMSE            | 6.29       | 3.71    | 9.10       | 5.97    |
| RepMAP ($`\alpha=0.5`$) | 3.28       | 3.69    | 6.97       | 5.90    |

TABLE II: Comparison of Training Objectives and Prior Components (WER %;
SNR range $`[-5,15]`$ dB).

| (a) Prior-weight sensitivity ($`\Delta=5`$ dB) |            |            |            |            |
| ---------------------------------------------- | ---------- | ---------- | ---------- | ---------- |
| $`\alpha`$                                     | DNS3       | WHAM!      | WHAM!      |            |
|                                                | HuBERT-CTC |            | Parakeet   | Whisper    |
| 0.25                                           | 3.31/13.44 | 7.09/40.12 | 6.12/37.27 | 6.53/36.67 |
| 0.5                                            | 3.28/13.80 | 6.97/39.40 | 5.99/37.10 | 5.90/36.40 |
| 0.75                                           | 3.57/14.89 | 7.04/40.03 | 5.95/37.59 | 5.66/35.55 |
| 1.0                                            | 4.46/20.57 | 7.50/42.41 | 5.88/38.32 | 5.47/35.75 |
| (b) Reference SNR sensitivity ($`\alpha=0.5`$) |            |            |            |            |
| Reference                                      | DNS3       |            | WHAM!      |            |
|                                                | HuBERT-CTC | Whisper    | HuBERT-CTC | Whisper    |
| $`\Delta=0`$ dB                                | 3.34/13.64 | 3.54/13.90 | 7.17/39.86 | 6.15/37.43 |
| $`\Delta=2.5`$ dB                              | 3.35/13.64 | 3.57/13.85 | 7.00/39.72 | 6.40/36.06 |
| $`\Delta=5`$ dB                                | 3.28/13.80 | 3.69/13.67 | 6.97/39.40 | 5.90/36.40 |
| $`\Delta=10`$ dB                               | 3.31/13.49 | 3.71/13.68 | 6.84/40.02 | 6.27/36.17 |

TABLE III: Sensitivity to prior weight and reference SNR (WER %; paired
values correspond to test SNRs $`[-5,15]/[-15,5]`$ dB).

## IV Experimental Results

### IV-A ASR Performance and Objective Analysis

Table I compares RepMAP with TFhybrid-PT and RepMSE across two SE
architectures, three ASR backends, two noise sources, and two SNR
ranges. With $`\alpha=0.5`$, RepMAP generally reduces WER across the
evaluated conditions. The gains are more pronounced with unseen ASR
backends. For example, with TF-GridNet under DNS3 noise at SNRs of
$`[-5,15]`$ dB, RepMAP reduces Whisper WER from 4.43% to 3.69% (16.7%
relative reduction), compared with a reduction from 3.35% to 3.28% for
HuBERT-CTC. Similar gains are observed with CoFi-Lite, where Whisper WER
under DNS3 noise at SNRs of $`[-15,5]`$ dB decreases from 18.78% to
16.67%. The absolute WER reductions are often larger under WHAM! noise,
indicating benefits under noise-source mismatch.

Table II compares different training objectives on TF-GridNet, with
RepMAP achieving the lowest WER across all four test conditions. Since
Whisper large-v3 is not used to construct the training objective, its
results demonstrate that the gains extend beyond the HuBERT teacher.
RepMAP outperforms TFhybrid-MAP, suggesting that the benefits of MAP
training depend on the space in which the prior is imposed. Comparing
PT-RepMSE with RepMSE shows that ASR fine-tuning yields more effective
representations for supervision. Prior-RepMSE substantially degrades
HuBERT-CTC WER, indicating that the prior term cannot replace
clean-reference representation matching.

### IV-B Prior Sensitivity Analysis

Table III(a) shows that a moderate prior weight provides the most
consistent WER for the training-matched HuBERT-CTC backend. Under
simultaneous noise and backend mismatch, larger weights often improve
WER, although the trend depends on the backend and SNR. Thus,
$`\alpha=0.5`$ provides a balanced default, while larger values benefit
selected mismatched conditions.

Table III(b) shows that the choice of reference SNR has a less
pronounced effect within the partially attenuated range. Under DNS3
noise, WER varies only slightly and non-monotonically across the tested
$`\Delta`$ values. Under WHAM! noise, however, the unattenuated
reference ($`\Delta=0`$ dB) consistently yields higher WER than the
+5-dB reference. This indicates that attenuating the reference noise is
beneficial under noise-source mismatch, although the precise attenuation
level is less critical within the tested range.

We further explore adaptive reference selection based on input SNR and
CTC-loss feedback, including validation-level updates and sample-wise
selection. None of these strategies yields consistent improvements over
the fixed 5-dB setting. The adaptive strategies also provide no further
gains when the training SNR range is shifted to $`[-15,5]`$ dB. Taken
together, these findings suggest that a partially noisy reference
provides an effective representation-space anchor, without requiring
finely tuned or adaptive noise attenuation in the evaluated settings.

![](arxiv-2612-20486v1--df0e0f6ebaba.figures/figure-2.webp)

(a) DNS3

![](arxiv-2612-20486v1--df0e0f6ebaba.figures/figure-3.webp)

(b) WHAM!

Fig. 2: Residual-noise versus artifact changes for TF-GridNet on DNS3
and WHAM! test sets at SNRs sampled from $`[-5,15]`$ dB.

### IV-C Noise–Artifact Analysis

To analyze the enhancement changes induced by RepMAP, we decompose the
TF-GridNet outputs trained with RepMAP and RepMSE into target speech,
residual noise, and artifacts using orthogonal projections \[10\]:

```math
\displaystyle\hat{\mathbf{s}}^{(m)}={} \displaystyle\underbrace{P_{s}\hat{\mathbf{s}}^{(m)}}_{\mathbf{s}_{\mathrm{target}}}+\underbrace{(P_{s,n}-P_{s})\hat{\mathbf{s}}^{(m)}}_{\mathbf{e}_{\mathrm{noise}}}+\underbrace{(I-P_{s,n})\hat{\mathbf{s}}^{(m)}}_{\mathbf{e}_{\mathrm{artifact}}}, \tag{13}
```

where $`m\in\{\mathrm{RepMAP},\mathrm{RepMSE}\}`$ denotes the training
objective, and $`P_{s}`$ and $`P_{s,n}`$ project onto the clean speech
subspace and the joint clean speech and noise subspace, respectively.
For each test utterance, the normalized component energies and their
differences between the two strategies are defined as

```math
\displaystyle E_{k}^{(m)} \displaystyle=10\log_{10}\frac{\|\mathbf{e}_{k}^{(m)}\|_{2}^{2}}{\|\mathbf{s}\|_{2}^{2}}, \tag{14}
```

```math
\displaystyle\Delta E_{k} \displaystyle=E_{k}^{(\mathrm{RepMAP})}-E_{k}^{(\mathrm{RepMSE})},
```

where $`k\in\{\mathrm{noise},\mathrm{artifact}\}`$.

Fig. 2 shows that increased residual noise energy
($`\Delta E_{\mathrm{noise}}>0`$) accompanies reduced artifact energy
($`\Delta E_{\mathrm{artifact}}<0`$) in 94.0% of DNS3 and 98.7% of WHAM!
test utterances. These results illustrate that RepMAP generally shifts
the composition of enhancement errors toward lower artifact energy,
which provides a signal-domain interpretation of the WER improvements
across ASR backends. This trade-off is consistent with the partially
noisy prior, which tempers clean-reference matching and helps reduce
artifacts introduced during noise suppression.

## V Conclusion

We propose RepMAP, an objective that combines clean-reference
representation matching with a conditional prior derived from a
partially noisy reference. Experiments demonstrate WER improvements over
representation MSE across enhancement architectures and noise
conditions, and noise-artifact analysis provides complementary evidence
of reduced processing artifacts. The recognition gains extend to unseen
ASR backends, without modifying the recognizers or introducing
additional inference computation.

## References

- \[1\] P. C. Loizou (2013) Speech enhancement theory and practice
  (second edition). CRC Press. Cited by: §I.
- \[2\] X. Le, H. Chen, K. Chen, and J. Lu (2021) DPCRN: Dual-path
  convolution recurrent network for single channel speech enhancement.
  In 22nd Annual Conference of the International Speech Communication
  Association, INTERSPEECH 2021, Cited by: §I.
- \[3\] H. Schroter, A. Maier, A.N. Escalante-B, and T.
  Rosenkranz (2022) DeepFilterNet2: towards real-time speech enhancement
  on embedded devices for full-band audio. In 2022 International
  Workshop on Acoustic Signal Enhancement (IWAENC), Cited by: §I.
- \[4\] Z. Wang, S. Cornell, S. Choi, Y. Lee, B. Kim, and S.
  Watanabe (2023) TF-GridNet: integrating full- and sub-band modeling
  for speech separation. IEEE/ACM Transactions on Audio, Speech, and
  Language Processing 31 (), pp. 3221–3236. External Links:
  [Document](https://dx.doi.org/10.1109/TASLP.2023.3304482) Cited by:
  §I, §III-B.
- \[5\] X. Rong, T. Sun, X. Zhang, Y. Hu, C. Zhu, and J. Lu (2024)
  GTCRN: a speech enhancement model requiring ultralow computational
  resources. In ICASSP 2024 - 2024 IEEE International Conference on
  Acoustics, Speech and Signal Processing (ICASSP), Vol. , pp. 971–975.
  External Links:
  [Document](https://dx.doi.org/10.1109/ICASSP48485.2024.10448310) Cited
  by: §I, §III-C.
- \[6\] F. Chao, S. F. Jiang, B. Yan, J. Hung, and B. Chen (2021) TENET:
  a time-reversal enhancement network for noise-robust ASR. In 2021 IEEE
  Automatic Speech Recognition and Understanding Workshop (ASRU), Vol. ,
  pp. 55–61. External Links:
  [Document](https://dx.doi.org/10.1109/ASRU51503.2021.9687924) Cited
  by: §I.
- \[7\] W. Zhang, K. Saijo, Z. Wang, S. Watanabe, and Y. Qian (2023)
  Toward universal speech enhancement for diverse input conditions. In
  2023 IEEE Automatic Speech Recognition and Understanding Workshop
  (ASRU), Vol. , pp. 1–6. External Links:
  [Document](https://dx.doi.org/10.1109/ASRU57964.2023.10389733) Cited
  by: §I.
- \[8\] C. Lee, Y. Tsao, H. Wang, and C. Chen (2023) D4AM: a general
  denoising framework for downstream acoustic models. In 11th
  International Conference on Learning Representations, ICLR 2023, Cited
  by: §I.
- \[9\] P. Wang, K. Tan, and D. L. Wang (2020) Bridging the gap between
  monaural speech enhancement and recognition with
  distortion-independent acoustic modeling. IEEE/ACM Transactions on
  Audio, Speech, and Language Processing 28 (), pp. 39–48. External
  Links: [Document](https://dx.doi.org/10.1109/TASLP.2019.2946789) Cited
  by: §I.
- \[10\] T. Ochiai, K. Iwamoto, M. Delcroix, R. Ikeshita, H. Sato, S.
  Araki, and S. Katagiri (2024) Rethinking processing distortions:
  disentangling the impact of speech enhancement errors on speech
  recognition performance. IEEE/ACM Transactions on Audio, Speech, and
  Language Processing 32 (), pp. 3589–3602. External Links:
  [Document](https://dx.doi.org/10.1109/TASLP.2024.3426924) Cited by:
  §I, §I, §III-C, §IV-C.
- \[11\] T. Gao, J. Du, L. Dai, and C. Lee (2015) Joint training of
  front-end and back-end deep neural networks for robust speech
  recognition. In 2015 IEEE International Conference on Acoustics,
  Speech and Signal Processing (ICASSP), Vol. , pp. 4375–4379. External
  Links: [Document](https://dx.doi.org/10.1109/ICASSP.2015.7178797)
  Cited by: §I.
- \[12\] X. Chang, T. Maekaku, Y. Fujita, and S. Watanabe (2022)
  End-to-end integration of speech recognition, speech enhancement, and
  self-supervised learning representation. In 23rd Annual Conference of
  the International Speech Communication Association, INTERSPEECH 2022,
  Cited by: §I.
- \[13\] D. Bagchi, P. Plantinga, A. Stiff, and E. Fosler-Lussier (2018)
  Spectral feature mapping with mimic loss for robust speech
  recognition. In 2018 IEEE International Conference on Acoustics,
  Speech and Signal Processing (ICASSP), Vol. , pp. 5609–5613. External
  Links: [Document](https://dx.doi.org/10.1109/ICASSP.2018.8462622)
  Cited by: §I.
- \[14\] P. Plantinga, D. Bagchi, and E. Fosler-Lussier (2020) Phonetic
  feedback for speech enhancement with and without parallel speech data.
  In ICASSP 2020 - 2020 IEEE International Conference on Acoustics,
  Speech and Signal Processing (ICASSP), Vol. , pp. 6679–6683. External
  Links: [Document](https://dx.doi.org/10.1109/ICASSP40776.2020.9054001)
  Cited by: §I.
- \[15\] Y. Lu, C. Chang, C. Yu, C. Liu, J. Hung, S. Watanabe, and Y.
  Tsao (2023) Improving speech enhancement performance by leveraging
  contextual broad phonetic class information. IEEE/ACM Transactions on
  Audio, Speech, and Language Processing 31 (), pp. 2738–2750. External
  Links: [Document](https://dx.doi.org/10.1109/TASLP.2023.3288418) Cited
  by: §I.
- \[16\] S. Kim and H. Park (2026) Beyond noise suppression: dynamic
  distortion control loss for speech enhancement and robust automatic
  speech recognition. IEEE Signal Processing Letters 33 (), pp. 853–857.
  External Links:
  [Document](https://dx.doi.org/10.1109/LSP.2026.3660578) Cited by: §I,
  §III-C.
- \[17\] H. Sato, R. Masumura, T. Ochiai, M. Delcroix, T. Moriya, T.
  Ashihara, K. Shinayama, S. Mizuno, M. Ihori, T. Tanaka, and N.
  Hojo (2023) Downstream task agnostic speech enhancement with
  self-supervised representation loss. In 24th International Speech
  Communication Association, Interspeech 2023, Cited by: §I, §III-C.
- \[18\] A. Meghanani and T. Hain (2026) Position-invariant fine-tuning
  of speech enhancement models with self-supervised speech
  representations. In ICASSP 2026 - 2026 IEEE International Conference
  on Acoustics, Speech and Signal Processing (ICASSP), Vol. ,
  pp. 18177–18181. External Links:
  [Document](https://dx.doi.org/10.1109/ICASSP55912.2026.11462377) Cited
  by: §I, §III-C.
- \[19\] Y. Tsao and Y. Lai (2016) Generalized maximum a posteriori
  spectral amplitude estimation for speech enhancement. Speech
  Communication, pp. 112–126. Cited by: §I.
- \[20\] H. Fang, T. Peer, S. Wermter, and T. Gerkmann (2022)
  Integrating statistical uncertainty into neural network-based speech
  enhancement. In ICASSP 2022 - 2022 IEEE International Conference on
  Acoustics, Speech and Signal Processing (ICASSP), Vol. , pp. 386–390.
  External Links:
  [Document](https://dx.doi.org/10.1109/ICASSP43922.2022.9747642) Cited
  by: §I.
- \[21\] Y. Li, R. Chao, B. Su, and Y. Tsao (2025) Speech enhancement
  with map-based training for robust ASR. In ICASSP 2025 - 2025 IEEE
  International Conference on Acoustics, Speech and Signal Processing
  (ICASSP), Vol. , pp. 1–5. External Links:
  [Document](https://dx.doi.org/10.1109/ICASSP49660.2025.10887859) Cited
  by: §I, §II-B, §III-C.
- \[22\] C. K. A. Reddy, H. Dubey, K. Koishida, A. Nair, V. Gopal, R.
  Cutler, S. Braun, H. Gamper, R. Aichner, and S. Srinivasan (2021)
  INTERSPEECH 2021 Deep Noise Suppression Challenge. In 22nd Annual
  Conference of the International Speech Communication Association,
  INTERSPEECH 2021, Cited by: §III-A.
- \[23\] V. Panayotov, G. Chen, D. Povey, and S. Khudanpur (2015)
  Librispeech: an ASR corpus based on public domain audio books. In 2015
  IEEE International Conference on Acoustics, Speech and Signal
  Processing (ICASSP), Vol. , pp. 5206–5210. External Links:
  [Document](https://dx.doi.org/10.1109/ICASSP.2015.7178964) Cited by:
  §III-A.
- \[24\] G. Wichern, J. Antognini, M. Flynn, L. R. Zhu, E. McQuinn, D.
  Crow, E. Manilow, and J. Le Roux (2019) WHAM!: extending speech
  separation to noisy environments. In 20th Annual Conference of the
  International Speech Communication Association: Crossroads of Speech
  and Language, INTERSPEECH 2019, Cited by: §III-A.
- \[25\] L. Yang, D. Wang, X. Rong, J. Zhao, and J. Lu (2026) CoFi-Lite:
  pushing the limits of ultra-lightweight speech enhancement. IEEE
  Signal Processing Letters 33 (), pp. 2954–2958. External Links:
  [Document](https://dx.doi.org/10.1109/LSP.2026.3712291) Cited by:
  §III-B, §III-C.
- \[26\] D. P. Kingma and J. L. Ba (2015) Adam: a method for stochastic
  optimization. In 3rd International Conference on Learning
  Representations, ICLR 2015, Cited by: §III-B.
- \[27\] Facebook AI Research HuBERT-Large pretrained on libri-light
  (60k hours). Note: Accessed: Oct. 22, 2026 External Links:
  [Link](https://huggingface.co/facebook/hubert-large-ll60k) Cited by:
  §III-C.
- \[28\] W. Hsu, B. Bolte, Y. H. Tsai, K. Lakhotia, R. Salakhutdinov,
  and A. Mohamed (2021) HuBERT: self-supervised speech representation
  learning by masked prediction of hidden units. IEEE/ACM Transactions
  on Audio, Speech, and Language Processing 29, pp. 3451–3460. External
  Links: [Document](https://dx.doi.org/10.1109/TASLP.2021.3122291) Cited
  by: §III-C.
- \[29\] Facebook AI Research HuBERT-Large fine-tuned on librispeech
  (960 h). External Links:
  [Link](https://huggingface.co/facebook/hubert-large-ls960-ft) Cited
  by: §III-C.
- \[30\] D. Rekesh, N. R. Koluguri, S. Kriman, S. Majumdar, V.
  Noroozi, H. Huang, O. Hrinchuk, K. Puvvada, A. Kumar, J. Balam, and B.
  Ginsburg (2023) Fast conformer with linearly scalable attention for
  efficient speech recognition. In 2023 IEEE Automatic Speech
  Recognition and Understanding Workshop (ASRU), External Links:
  [Document](https://dx.doi.org/10.1109/ASRU57964.2023.10389701) Cited
  by: §III-D.
- \[31\] NVIDIA and Suno.ai Parakeet CTC 0.6B: english ASR model.
  External Links:
  [Link](https://huggingface.co/nvidia/parakeet-ctc-0.6b) Cited by:
  §III-D.
- \[32\] A. Radford, J. W. Kim, T. Xu, G. Brockman, C. McLeavey, and I.
  Sutskever (2023) Robust speech recognition via large-scale weak
  supervision. In Proceedings of the 40th International Conference on
  Machine Learning, Proceedings of Machine Learning Research, Vol. 202,
  pp. 28492–28518. Cited by: §III-D.
- \[33\] OpenAI Whisper Large-v3 model card. External Links:
  [Link](https://huggingface.co/openai/whisper-large-v3) Cited by:
  §III-D.
