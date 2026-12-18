---
identifier: arxiv:2612.26525v1
title: A Controlled Dialect-Aware Benchmark for Sri Lankan Tamil Low-Resource ASR
authors:
  - Bhaveenthan Kajanikanth
  - Uthayasanker Thayasivam
published: "2026-12-16T13:03:05+00:00"
url: https://arxiv.org/abs/2612.26525v1
source: arxiv
doi: null
arxiv_id: 2612.26525v1
categories:
  - cs.CL
---

# A Controlled Dialect-Aware Benchmark for Sri Lankan Tamil Low-Resource ASR

Bhaveenthan Kajanikanth¹, Uthayasanker Thayasivam² Affiliation: ¹
Department of Computer Engineering,  
University of Peradeniya, Sri Lanka Affiliation: ² Department of
Computer Science & Engineering,  
University of Moratuwa, Sri Lanka

###### Abstract

This paper presents a controlled dialect-aware word-level benchmark for
evaluating automatic speech recognition (ASR) systems on Sri Lankan
Tamil speech. The benchmark comprises 2,800 isolated-word recordings
from 140 native speakers representing four target dialect groups:
Colombo, Jaffna, Upcountry, and Muslim Tamil. Each speaker recorded 20
words selected from a linguistically informed vocabulary covering
diverse lexical and phonological patterns. Five multilingual ASR models,
including Whisper, XLSR-53, and MMS-based systems, were fully fine-tuned
and evaluated using Character Error Rate (CER). Under the controlled
fine-tuning protocol, Whisper-Medium achieved the lowest overall CER,
while dialect-wise evaluation showed larger descriptive variation than
gender-wise evaluation. Although modest in scale and limited to
isolated-word speech, the resource is intended as a controlled
pronunciation-sensitive benchmark rather than a substitute for
sentence-level or conversational ASR corpora. It provides an initial
resource for studying dialect-sensitive multilingual ASR behaviour in
Sri Lankan Tamil.

###### Index Terms: 

Sri Lankan Tamil, automatic speech recognition, multilingual ASR,
low-resource speech, dialect-aware ASR, benchmark resource

## I Introduction

Speech corpora are essential resources for technologies such as
automatic speech recognition (ASR), speech synthesis, and spoken
language understanding. While most publicly available datasets focus on
sentence-level or continuous speech, word-level corpora remain
comparatively underexplored. Isolated-word recordings provide controlled
phonological units for studying pronunciation, linguistic variation, and
acoustic patterns, particularly in low-resource settings where
large-scale annotation and data collection can be challenging \[1, 2\].

Tamil, spoken by approximately 85–90 million people worldwide, remains
underrepresented in publicly available speech resources \[3, 4\].
Existing Tamil corpora are predominantly sentence-level datasets \[5\].
Word-level recordings provide a complementary setting in which
pronunciation and recognition behaviour can be examined with reduced
influence from sentence context, coarticulation, and language-model
effects.

Dialectal diversity introduces an additional challenge for Tamil ASR.
Sri Lankan Tamil exhibits substantial regional and social variation,
including distinctions involving Jaffna, Upcountry, and Muslim Tamil
varieties \[6\]. In this benchmark, speakers are grouped into four
target categories: Colombo, Jaffna, Upcountry, and Muslim Tamil.
Existing Tamil speech resources are largely dominated by Indian Tamil
varieties and provide limited coverage of Sri Lankan Tamil speech \[4\].
Consequently, multilingual ASR behaviour across Sri Lankan Tamil dialect
groups remains insufficiently explored.

Recent multilingual ASR models such as wav2vec 2.0/XLSR-53, MMS, and
Whisper have substantially improved low-resource speech recognition
through self-supervised, massively multilingual, and weakly supervised
training strategies \[7, 8, 9\]. Nevertheless, meaningful dialect-aware
evaluation depends on resources that explicitly represent regional
linguistic variation.

Motivated by these gaps, this work introduces a controlled dialect-aware
word-level benchmark for Sri Lankan Tamil collected from 140 native
speakers representing four dialect groups: Colombo, Jaffna, Upcountry,
and Muslim Tamil. Using this resource, five multilingual ASR models are
fully fine-tuned and evaluated using Character Error Rate (CER). In
addition to overall recognition performance, the study examines
dialect-wise and gender-wise variation to investigate how multilingual
ASR systems respond to variation within Sri Lankan Tamil speech.

## II Related Work

Sentence-level corpora have played a central role in the development of
large-scale ASR systems, whereas isolated word-level datasets remain
comparatively less common despite their usefulness for keyword spotting,
lexicon development, and phonetic variation analysis \[1, 2\].
High-resource languages benefit from large speech resources such as
LibriSpeech, which contains approximately 1,000 hours of English
audiobook speech \[10\], and Mozilla Common Voice, which provides
crowd-sourced multilingual sentence-level recordings \[11\].
Multilingual LibriSpeech (MLS) provides additional large-scale
multilingual read speech \[12\].

Existing Tamil speech resources include Common Voice Tamil \[11\],
OpenSLR Tamil SLR65 \[14\], and the IISc–MILE Tamil ASR corpus \[5\].
These resources primarily consist of sentence-level or read-speech
recordings and do not provide a dedicated word-level benchmark with
explicit Sri Lankan Tamil dialect annotations and speaker-level
metadata.

| Corpus                             | Size (Tamil)            | ID  | Gen. | Age | Dialect Labels        | Word-Level | SL Tamil |
| ---------------------------------- | ----------------------- | --- | ---- | --- | --------------------- | ---------- | -------- |
| Common Voice (ta, v6.1) \[11, 13\] | 24 h total (14 h val.)  | ✓   | ✓    | ✓   | Partial               | ✗          | ✗        |
| OpenSLR65 Tamil \[14\]             | 7 h (50 speakers)       | ✓   | ✓    | ✗   | ✗                     | ✗          | ✗        |
| IISc–MILE Tamil (SLR127) \[5\]     | 150 h read              | ✓   | ✗    | ✗   | ✗                     | ✗          | ✗        |
| Shrutilipi (Tamil) \[15\]          | Hundreds h              | ✗   | ✗    | ✗   | ✗                     | ✗          | ✗        |
| IndicVoices (Tamil) \[16\]         | Not reported separately | ✓   | ✓    | ✓   | Regional metadata     | ✗          | ✗        |
| This Work                          | 2 h (140 speakers)      | ✓   | ✓    | ✓   | Explicit (4 dialects) | ✓          | ✓        |

TABLE I: Comparison of major publicly available Tamil speech corpora
with respect to speaker metadata, dialect annotation, word-level speech
support, and coverage of Sri Lankan Tamil (SL Tamil). Sizes correspond
to the cited releases.

Prior studies have shown that regional and dialectal variation is often
underrepresented in Indic speech corpora, which can limit ASR robustness
across speaker populations \[4, 16\]. Although Tamil variety-related NLP
research exists, including work on code-mixed Dravidian text and
Literary-versus-Spoken Tamil classification \[17, 18\], publicly
available speech resources covering Sri Lankan Tamil dialects remain
limited. Consequently, the effect of Sri Lankan Tamil dialectal
variation on multilingual ASR systems has received relatively little
attention.

Multilingual ASR models such as wav2vec 2.0/XLSR-53, MMS, and Whisper
have demonstrated strong cross-lingual transfer capabilities \[19, 7, 8,
9\]. However, strong multilingual performance at the language level does
not necessarily imply uniform performance across dialect groups,
particularly for underrepresented varieties. The proposed resource
therefore serves as a controlled pronunciation-sensitive and
dialect-aware evaluation benchmark rather than a large-scale ASR
training corpus.

## III Dataset Development

This section describes the development of the proposed Sri Lankan Tamil
word-level benchmark through speaker selection, linguistically informed
word selection, and a structured recording protocol.

### III-A Selection of Speakers

The dataset was collected from volunteer students aged 15–18 years from
schools across multiple districts of Sri Lanka. Dialect labels were
assigned through participant self-identification. This
operationalization is consistent with sociolinguistic approaches that
analyze variation in relation to speaker communities and social
categories \[20, 21\]. Speakers represented four target Sri Lankan Tamil
dialect groups, enabling dialect-wise ASR evaluation.

School-level permission was obtained before data collection. Because
participants were 15–18 years old, parent or guardian consent and
participant assent were obtained prior to recording, and participation
was voluntary. No names or other direct personal identifiers were
stored. Only study-relevant metadata, including age, gender, and dialect
labels, were retained, and all recordings were associated with
anonymized speaker identifiers during analysis and dataset preparation.

### III-B Selection of Words

Tamil lexical items are commonly classified into nouns (peyar), verbs
(vinai), modifiers such as adjectives and adverbs (peyaradai,
vinaiyatai), and function words or particles (itaiccol) \[22, 23, 24\].

A vocabulary of 100 words was selected to provide linguistically diverse
Tamil word forms with broad coverage of common lexical, phonological,
and morphological patterns. The selected vocabulary was cross-checked
against publicly available Tamil textual resources, including the Tamil
Virtual Academy Corpus Bank \[25\] and Project Madurai \[26\], to verify
their occurrence in established Tamil textual collections.

The resulting word list contains simple and derived nouns, inflected
verbs, modifiers, reduplicated forms, and compound expressions that
introduce sandhi environments and consonant combinations commonly found
in Tamil. This selection provides a controlled lexical set for comparing
pronunciation variation across dialect groups.

### III-C Recording Protocol and Data Curation

Recordings were conducted in a quiet studio environment using
high-quality equipment at 48 kHz. Participants were instructed to
pronounce each word naturally using their everyday dialectal style
rather than a formal reading style. Sessions were supervised to maintain
recording quality and consistency. Speakers were allowed to repeat a
word once when necessary, and recording levels were adjusted to account
for differences in loudness and microphone distance.

Each participant recorded 20 words from the 100-word vocabulary. This
design balanced speaker diversity and recording effort while ensuring
that all vocabulary items were represented across multiple speakers and
dialect groups.

## IV Dataset Statistics

The dataset contains 140 speakers, including 66 male and 74 female
speakers. Each speaker contributed 20 utterances, resulting in 2,800
word-level recordings and approximately two hours of speech.

|                                |                            |
| ------------------------------ | -------------------------- |
| Statistic                      | Value                      |
| Language variety               | Sri Lankan Tamil           |
| Speech type                    | Isolated word-level speech |
| Speakers                       | 140                        |
| Male / Female speakers         | 66 / 74                    |
| Dialect labels                 | 4                          |
| Vocabulary size                | 100 words                  |
| Average utterances per speaker | 20                         |
| Total utterances               | 2,800                      |
| Total duration                 | Approximately 2 hours      |
| Recording rate                 | 48 kHz                     |

TABLE II: Summary statistics of the proposed Sri Lankan Tamil word-level
benchmark.

Although modest in duration, the dataset is intended as a controlled
word-level evaluation benchmark rather than a large-scale ASR training
resource. Its primary value lies in explicit dialect annotations and
controlled lexical coverage, enabling focused analysis of
pronunciation-sensitive ASR behaviour.

Fig. 1 shows the distribution of speakers across the four dialect
groups. The distribution reflects voluntary participation while ensuring
representation from all target dialects.

![](arxiv-2612-26525v1--06aaeedaf3ac.figures/inline-1.svg)

Fig. 1: Distribution of speakers across Sri Lankan Tamil dialect groups.

The resulting benchmark provides explicit dialect labels, speaker-level
metadata, and representation from all four target dialect groups for
investigating dialect-sensitive multilingual ASR behaviour.

### IV-A Dataset Availability

The dataset is being prepared for research release within the scope
permitted by participant consent and applicable data-sharing
requirements. Released data will use anonymized speaker identifiers and
only the metadata necessary for research use. Accompanying resources are
intended to include the word list, permitted speaker metadata,
speaker-independent data splits, and evaluation scripts. Because speech
recordings constitute sensitive biometric data, the final release will
follow the approved consent and data-sharing conditions.

## V Experimental Setup

The dataset was divided using a speaker-independent split so that no
speaker appeared in more than one subset, preventing speaker overlap
between training and evaluation. Dialect and gender distributions were
preserved where possible, resulting in 98 training speakers, 21
validation speakers, and 21 test speakers, corresponding to
approximately 1,960, 420, and 420 utterances, respectively. All
recordings were converted to mono and resampled to 16 kHz prior to
training and evaluation.

Five pretrained multilingual ASR models were evaluated: Whisper-Small,
Whisper-Medium, Whisper-Large-v3, XLSR-53 wav2vec 2.0, and MMS-1B. These
models represent encoder–decoder weakly supervised systems,
self-supervised acoustic representation models, and massively
multilingual speech models \[9, 7, 8\].

All models were fully fine-tuned on the proposed benchmark. No LoRA,
adapter-based, or other parameter-efficient fine-tuning approaches were
used. Training employed AdamW optimization, validation-CER-based
checkpoint selection, and FP16 precision when GPU support was available.

| Model            | LR                  | Eff. Batch | Steps |
| ---------------- | ------------------- | ---------- | ----- |
| Whisper-Small    | $`1\times 10^{-5}`$ | 16         | 1000  |
| Whisper-Medium   | $`1\times 10^{-5}`$ | 16         | 800   |
| Whisper-Large-v3 | $`1\times 10^{-5}`$ | 16         | 1000  |
| XLSR-53          | $`3\times 10^{-4}`$ | 16         | 1000  |
| MMS-1B           | $`3\times 10^{-4}`$ | 16         | 1000  |

TABLE III: Model-specific full fine-tuning settings. LR denotes learning
rate and Eff. Batch denotes effective batch size.

For Whisper-Small and Whisper-Large-v3, the per-device batch size was 4
with gradient accumulation over four steps. Whisper-Medium used a batch
size of 1 with gradient accumulation over sixteen steps due to GPU
memory limitations, maintaining the same effective batch size. XLSR-53
and MMS-1B used the same speaker-independent split, validation-based
checkpoint selection, and CER-based evaluation procedure.

Performance was evaluated using Character Error Rate (CER), which is
particularly suitable for isolated-word speech because recognition
errors are reflected through character-level substitutions, deletions,
and insertions:

```math
CER=\frac{S+D+I}{N}, \tag{1}
```

where $`S`$, $`D`$, $`I`$, and $`N`$ denote substitutions, deletions,
insertions, and the number of reference characters, respectively.
Overall, dialect-wise, and gender-wise CER were computed.

Formal statistical significance testing was not conducted, as the
primary objective of this study was benchmark construction and
comparative evaluation. The reported group differences are therefore
interpreted descriptively.

As an additional reliability check, the three Whisper models were
evaluated in a zero-shot setting on the same test data before
adaptation. Whisper-Small, Whisper-Medium, and Whisper-Large-v3 obtained
CER values of 1.258, 0.669, and 0.275, respectively, compared with
0.0443, 0.0138, and 0.1696 after fine-tuning. Thus, Whisper-Large-v3
achieved the lowest zero-shot CER, whereas Whisper-Medium achieved the
lowest CER after adaptation. This suggests model-specific sensitivity to
the small-data fine-tuning protocol rather than a general model-size
effect.

We additionally performed an acoustic-only sanity check to examine
whether word identity could be recovered without an autoregressive text
decoder. Representations from a frozen wav2vec2-base acoustic encoder
were classified using a balanced Ridge classifier, which achieved 41.67%
accuracy and 41.65% macro-F1. This provides complementary evidence that
lexical identity is recoverable from acoustic representations, although
the classifier is not intended as a competitive ASR baseline.

## VI Results and Analysis

Table IV presents the overall CER obtained by the evaluated multilingual
ASR models. Whisper-Medium achieved the lowest CER of 0.0138, followed
by XLSR-53 and Whisper-Small. MMS-1B and Whisper-Large-v3 produced
higher post-fine-tuning error rates.

| Model            | Overall CER |
| ---------------- | ----------- |
| Whisper-Medium   | 0.0138      |
| XLSR-53          | 0.0339      |
| Whisper-Small    | 0.0443      |
| MMS-1B           | 0.1041      |
| Whisper-Large-v3 | 0.1696      |

TABLE IV: Overall CER results of evaluated ASR models. Lower CER
indicates better performance.

Whisper-Medium reduced CER by approximately 59% relative to XLSR-53 and
by approximately 92% relative to Whisper-Large-v3 under the present
fine-tuning configuration. However, the zero-shot results showed the
opposite ordering between Whisper-Medium and Whisper-Large-v3. The
post-fine-tuning comparison should therefore be interpreted as
model-specific adaptation sensitivity under the chosen protocol rather
than as a general model-size effect. XLSR-53 also remained competitive,
indicating that self-supervised acoustic representations continue to be
effective for low-resource word-level speech recognition \[7\].

### VI-A Dialect-wise Performance

Fig. 2 shows CER values across the four dialect groups. Whisper-Medium
achieved the lowest CER across all dialects, while XLSR-53 and
Whisper-Small maintained comparatively stable performance. MMS-1B and
Whisper-Large-v3 showed higher error rates.

![](arxiv-2612-26525v1--06aaeedaf3ac.figures/inline-2.svg)

Fig. 2: Dialect-wise CER for the evaluated ASR models. Lower CER
indicates better recognition performance.

Several consistent patterns are visible across the evaluated models.
Upcountry Tamil produced the lowest CER for every model, while Colombo
and Jaffna Tamil generally resulted in higher error rates. The
recurrence of this trend across multiple architectures suggests that the
differences are not restricted to a single ASR model.

Whisper-Medium showed the smallest variation across dialect groups,
whereas Whisper-Large-v3 exhibited larger post-adaptation variation.
However, the present experiments do not establish the acoustic or
linguistic causes of these differences. Future work may investigate
whether vowel realization, retroflex articulation, speech rhythm,
lexical composition, or representation in multilingual pretraining data
contribute to the observed gaps.

### VI-B Gender-wise Performance

Fig. 3 shows CER results across male and female speakers. Whisper-Medium
obtained the lowest CER for both groups, while XLSR-53 also maintained
relatively balanced performance. Whisper-Large-v3 produced almost
identical CER values across genders, whereas MMS-1B showed a larger
difference.

![](arxiv-2612-26525v1--06aaeedaf3ac.figures/inline-3.svg)

Fig. 3: Gender-wise CER for the evaluated ASR models. Lower CER
indicates better recognition performance.

Compared with dialect-wise variation, gender-wise differences were
relatively small across most models. Whisper-Large-v3 produced nearly
identical CER values for male and female speakers, while Whisper-Medium
and XLSR-53 showed only minor differences. MMS-1B exhibited the largest
gender gap.

For Whisper-Medium, the difference between the highest and lowest
dialect-specific CER values shown in Fig. 2 was 0.0090 (0.0060–0.0150),
whereas the corresponding gender-wise difference was 0.0073
(0.0103–0.0176). The observed dialect-wise range was therefore
approximately 1.2$`\times`$ larger. Since formal significance testing
was not conducted, this comparison should be interpreted descriptively
rather than as evidence of a causal or statistically significant effect.

### VI-C Key Findings

Four main findings emerge from the results. First, Whisper-Medium
achieved the lowest overall, dialect-wise, and gender-wise CER under the
controlled fine-tuning protocol. Second, the zero-shot and fine-tuned
Whisper results show model-dependent adaptation behaviour:
Whisper-Large-v3 was strongest before adaptation, whereas Whisper-Medium
achieved the lowest CER after fine-tuning. Third, XLSR-53 remained
competitive, highlighting the value of self-supervised acoustic
pretraining for pronunciation-focused low-resource recognition. Finally,
consistent dialect-wise performance differences were observed across the
evaluated systems, showing that the proposed benchmark can expose
dialect-sensitive ASR behaviour that may be obscured by language-level
evaluation alone.

## VII Error Analysis

To better understand recognition failures, a qualitative analysis of
model outputs was conducted across dialect groups and word categories.
Table V summarizes the main error patterns observed in the generated
transcriptions. XLSR-53 is not included in the table because its
detailed transcription outputs were produced separately.

Whisper-Medium produced the most stable transcriptions across dialect
speakers, consistent with its lowest CER in the quantitative evaluation.
Whisper-Small also generated relatively accurate outputs but
occasionally produced substitution errors for compound words and
dialect-specific pronunciations. Whisper-Large-v3 showed more incomplete
outputs and word truncations after adaptation.

Several errors were observed in morphologically complex and compound
Tamil words. For example, \taஈச்சம் பழம் being recognized as \taஈசம் பழம்
indicates difficulty with consonant combinations and geminated sounds,
while \taஅழைத்துவிட்டான் being shortened to \taஅழைத்தான் suggests omission of
suffix-level speech units.

| Type                | Reference            | Output           | Interpretation        |
| ------------------- | -------------------- | ---------------- | --------------------- |
| Gemination          | \ta ஈச்சம் பழம்      | \ta ஈசம் பழம்    | Consonant weakening   |
| Suffix omission     | \ta அழைத்து விட்டான் | \ta அழைத்தான்    | Suffix deleted        |
| Compound truncation | \ta மன நிலை          | \ta மன நில்      | Partial recognition   |
| Final deletion      | \ta வெட்டுப்புலி     | \ta வெட்டுப்புல் | Final segment removed |
| Word shortening     | \ta பூங்காவனம்       | \ta பூங்கானம்    | Internal deletion     |

TABLE V: Representative transcription error patterns observed in
multilingual ASR outputs.

Dialectal pronunciation was associated with several qualitative
recognition differences. Some Jaffna Tamil utterances resulted in
substitutions or incomplete outputs, consistent with the higher CER
observed for this dialect in several models. However, the present study
does not include a controlled acoustic-phonetic analysis, and these
errors cannot be attributed conclusively to specific phonetic features
or pretraining-data coverage.

Confusions between acoustically similar Tamil characters, including
\taள, \taல, \taழ, and \taண, were also observed, reflecting the
difficulty of distinguishing closely related articulatory patterns in
pronunciation-sensitive recognition. This further motivates
dialect-sensitive evaluation of multilingual ASR systems.

XLSR-53 initially produced unstable blank outputs during adaptation.
After training stabilised, the model generated comparatively reliable
transcriptions. While this behaviour may be related to the sensitivity
of CTC-based adaptation under limited word-level training data, the
present experiments do not isolate its exact cause.

## VIII Discussion

The results show that multilingual ASR performance can vary across Sri
Lankan Tamil dialect groups even when overall language-level performance
appears strong. This highlights the importance of dialect-aware
evaluation, since aggregate CER values may conceal differences across
regional speech varieties.

Whisper-Medium achieved the lowest fine-tuned CER, whereas
Whisper-Large-v3 produced a higher error rate after adaptation.
Importantly, the zero-shot evaluation showed that Whisper-Large-v3
performed better before fine-tuning. The observed difference should
therefore not be interpreted as a general model-size effect, but as
model-specific sensitivity to the controlled small-data fine-tuning
protocol. More extensive model-specific hyperparameter optimization may
alter this relationship.

XLSR-53 also achieved competitive performance, outperforming MMS-1B and
approaching Whisper-Medium in several evaluation settings. This
highlights the effectiveness of self-supervised acoustic representations
for low-resource speech recognition \[7\].

A notable finding is the consistency of dialect-wise trends across the
evaluated models. Upcountry Tamil produced the lowest CER for every
model, whereas Colombo and Jaffna Tamil generally resulted in higher
error rates. The recurrence of this pattern across architectures
suggests that the differences are not restricted to a single ASR model.
However, the present experiments do not establish their linguistic or
acoustic causes. Further phonetic analysis is required to investigate
the underlying sources of these differences.

Dialect-wise variation was also descriptively larger than gender-wise
variation. For Whisper-Medium, the dialect-wise CER range was
approximately 1.2$`\times`$ the gender-wise range. Since formal
significance testing was not conducted, this observation should not be
interpreted as a causal or statistically significant effect.

Taken together, these findings indicate that language-level evaluation
alone may overlook variation across speaker communities. Although modest
in scale and limited to isolated-word speech, the proposed controlled
word-level benchmark provides explicit dialect annotations that enable
pronunciation-sensitive evaluation. It should therefore be viewed as a
complementary resource rather than a substitute for sentence-level or
conversational Sri Lankan Tamil ASR corpora.

## IX Limitations

The proposed benchmark contains approximately two hours of speech from
140 speakers and is intended for controlled dialect-sensitive ASR
evaluation rather than large-scale ASR training. It should not be viewed
as a complete representation of Sri Lankan Tamil speech.

The speaker population is limited to the 15–18 age range, and voluntary
participation resulted in some imbalance across dialect groups. The
benchmark also consists of isolated-word recordings from a 100-word
vocabulary. Although this design supports controlled analysis of
pronunciation and dialectal variation, it does not capture
sentence-level context, spontaneous speech, code-switching,
conversational behaviour, or the full lexical diversity of Sri Lankan
Tamil.

Evaluation primarily relies on CER, which is suitable for measuring
fine-grained recognition errors but does not fully capture phoneme-level
confusions, semantic correctness, or performance in conversational
settings. In addition, the models were compared under a controlled
fine-tuning protocol rather than through exhaustive model-specific
hyperparameter optimization; the reported differences should therefore
be interpreted within this experimental setting.

Future work will expand speaker diversity and vocabulary coverage,
improve dialect balance, incorporate sentence-level and conversational
speech, and conduct more detailed phonetic and dialect-specific error
analyses.

## X Conclusion

This work introduced a controlled word-level benchmark for Sri Lankan
Tamil and evaluated multilingual ASR performance across four dialect
groups. Unlike large-scale speech resources intended primarily for ASR
training, the benchmark was developed for pronunciation-sensitive
evaluation in a low-resource setting.

Under the controlled fine-tuning protocol, Whisper-Medium achieved the
lowest overall CER, while XLSR-53 also produced competitive results. The
zero-shot evaluation showed that Whisper-Large-v3 performed better
before adaptation, indicating that the observed post-fine-tuning
differences are better interpreted as adaptation sensitivity under the
chosen protocol rather than as a general model-size effect. Dialect-wise
evaluation also showed larger descriptive variation than gender-wise
evaluation.

The findings demonstrate that language-level evaluation alone can
overlook variation across dialect groups. Although modest in scale and
limited to isolated-word speech, the proposed benchmark provides a
complementary resource for studying dialect-sensitive multilingual ASR
on Sri Lankan Tamil and establishes a foundation for future
dialect-aware speech recognition research.

## References

- \[1\] E. Le Ferrand, S. Bird, and L. Besacier, “Phone based keyword
  spotting for transcribing very low resource languages,” in Proc. 19th
  Annu. Workshop Australasian Language Technology Association, 2021, pp.
  79–86.
- \[2\] S. Bird, “Sparse transcription,” Computational Linguistics,
  vol. 46, no. 4, pp. 713–744, 2020.
- \[3\] D. M. Eberhard, G. F. Simons, and C. D. Fennig, Eds.,
  Ethnologue: Languages of the World, 28th ed. Dallas, TX, USA: SIL
  International, 2025.
- \[4\] T. Javed, S. Doddapaneni, A. Raman, K. S. Bhogale, G.
  Ramesh, A. Kunchukuttan, P. Kumar, and M. M. Khapra, “Towards building
  ASR systems for the next billion users,” in Proc. AAAI Conf.
  Artificial Intelligence, vol. 36, no. 10, 2022, pp. 10813–10821.
- \[5\] MILE Lab, Indian Institute of Science, “IISc–MILE Tamil ASR
  Corpus (SLR127),” OpenSLR, 2022. \[Online\]. Available:
  [https://www.openslr.org/127/](https://www.openslr.org/127/).
  Accessed: Sep. 18, 2026.
- \[6\] C. P. Davis, “Is Jaffna Tamil the best? Producing ‘legitimate’
  language in a multilingual Sri Lankan school,” Journal of Linguistic
  Anthropology, vol. 22, no. 2, pp. E61–E82, 2012.
- \[7\] A. Conneau, A. Baevski, R. Collobert, A. Mohamed, and M. Auli,
  “Unsupervised cross-lingual representation learning for speech
  recognition,” in Proc. Interspeech, 2021, pp. 2426–2430.
- \[8\] V. Pratap et al., “Scaling speech technology to 1,000+
  languages,” Journal of Machine Learning Research, vol. 25, no. 97, pp.
  1–52, 2024.
- \[9\] A. Radford, J. W. Kim, T. Xu, G. Brockman, C. McLeavey, and I.
  Sutskever, “Robust speech recognition via large-scale weak
  supervision,” in Proc. 40th International Conference on Machine
  Learning, vol. 202, 2023, pp. 28492–28518.
- \[10\] V. Panayotov, G. Chen, D. Povey, and S. Khudanpur,
  “LibriSpeech: An ASR corpus based on public domain audio books,” in
  Proc. IEEE International Conference on Acoustics, Speech and Signal
  Processing (ICASSP), 2015, pp. 5206–5210.
- \[11\] R. Ardila et al., “Common Voice: A massively-multilingual
  speech corpus,” in Proc. 12th Language Resources and Evaluation
  Conference, 2020, pp. 4218–4222.
- \[12\] V. Pratap, Q. Xu, A. Sriram, G. Synnaeve, and R. Collobert,
  “MLS: A large-scale multilingual dataset for speech research,” in
  Proc. Interspeech, 2020, pp. 2757–2761.
- \[13\] M. H. Changrampadi, A. Shahina, M. B. Narayanan, and A. N.
  Khan, “End-to-end speech recognition of Tamil language,” Intelligent
  Automation & Soft Computing, vol. 32, no. 2, pp. 1309–1323, 2022.
- \[14\] F. He et al., “Open-source multi-speaker speech corpora for
  building Gujarati, Kannada, Malayalam, Marathi, Tamil and Telugu
  speech synthesis systems,” in Proc. 12th Language Resources and
  Evaluation Conference, 2020, pp. 6494–6503.
- \[15\] K. S. Bhogale, A. Raman, T. Javed, S. Doddapaneni, A.
  Kunchukuttan, P. Kumar, and M. M. Khapra, “Effectiveness of mining
  audio and text pairs from public data for improving ASR systems for
  low-resource languages,” in Proc. IEEE International Conference on
  Acoustics, Speech and Signal Processing (ICASSP), 2023, pp. 1–5.
- \[16\] T. Javed et al., “IndicVoices: Towards building an inclusive
  multilingual speech dataset for Indian languages,” in Findings of the
  Association for Computational Linguistics: ACL 2024, 2024, pp.
  10740–10782.
- \[17\] B. R. Chakravarthi et al., “DravidianCodeMix: Sentiment
  analysis and offensive language identification dataset for Dravidian
  languages in code-mixed text,” Language Resources and Evaluation, vol.
  56, pp. 765–806, 2022.
- \[18\] K. Prasanna and A. Arora, “IruMozhi: Automatically classifying
  diglossia in Tamil,” in Findings of the Association for Computational
  Linguistics: NAACL 2024, 2024, pp. 3096–3103.
- \[19\] A. Baevski, H. Zhou, A. Mohamed, and M. Auli, “wav2vec 2.0: A
  framework for self-supervised learning of speech representations,” in
  Advances in Neural Information Processing Systems, vol. 33, 2020, pp.
  12449–12460.
- \[20\] W. Labov, Sociolinguistic Patterns. Philadelphia, PA, USA:
  University of Pennsylvania Press, 1972.
- \[21\] P. Eckert, “Three waves of variation study: The emergence of
  meaning in the study of sociolinguistic variation,” Annual Review of
  Anthropology, vol. 41, pp. 87–100, 2012.
- \[22\] K. Sarveswaran, “Morphology and syntax of the Tamil language,”
  arXiv preprint arXiv:2401.08367, 2024.
- \[23\] M. A. Nuhman, Basic Tamil Grammar. Kalmunai, Sri Lanka:
  Readers’ Association, 1999.
- \[24\] T. Lehmann, A Grammar of Modern Tamil. Pondicherry, India:
  Pondicherry Institute of Linguistics and Culture, 1989.
- \[25\] Tamil Virtual Academy, “Tamil Corpus Bank,” \[Online\].
  Available:
  [https://www.tamilvu.org/en/tamil-corpus-bank](https://www.tamilvu.org/en/tamil-corpus-bank).
  Accessed: Sep. 18, 2026.
- \[26\] Project Madurai, “Project Madurai: Electronic texts of Tamil
  literary works,” \[Online\]. Available:
  [https://www.projectmadurai.org/](https://www.projectmadurai.org/).
  Accessed: Sep. 18, 2026.
