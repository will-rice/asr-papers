---
identifier: arxiv:2510.02327
title: "KAME: Tandem Architecture for Enhancing Knowledge in Real-Time Speech-to-Speech Conversational AI"
authors:
  - So Kuroki
  - Yotaro Kubo
  - Takuya Akiba
  - Yujin Tang
published: "2025-09-26T00:00:00+00:00"
url: https://arxiv.org/abs/2510.02327
source: arxiv
doi: null
arxiv_id: "2510.02327"
categories:
  - cs.AI
  - cs.CL
  - eess.AS
---

# KAME: TANDEM ARCHITECTURE FOR ENHANCING KNOWLEDGE IN REAL-TIME SPEECH-TO-SPEECH CONVERSATIONAL AI

So Kuroki    Yotaro Kubo    Takuya Akiba    Yujin Tang

###### Abstract

Real-time speech-to-speech (S2S) models excel at generating natural,
low-latency conversational responses but often lack deep knowledge and
semantic understanding. Conversely, cascaded systems combining automatic
speech recognition, a text-based Large Language Model (LLM), and
text-to-speech synthesis offer superior knowledge representation at the
cost of high latency, which disrupts the flow of natural interaction.
This paper introduces a novel hybrid architecture that bridges the gap
between these two paradigms. Our framework processes user speech through
an S2S transformer for immediate responsiveness while concurrently
relaying the query to a powerful back-end LLM. The LLM’s text-based
response is then injected in real time to guide the S2S model’s speech
generation, effectively infusing its output with rich knowledge without
the full latency penalty of a cascaded system. We evaluated our method
using a speech-synthesized variant of the MT-Bench benchmark that
consists of multi-turn question-answering sessions. The results
demonstrate that our system substantially outperforms a baseline S2S
model in response correctness, approaching that of a cascaded system,
while maintaining a latency on par with the baseline.

###### Index Terms: 

Conversational AI, large language models, real-time systems, question
answering.

^(†)^(†)address: Sakana AI, Tokyo, Japan.  
{sokuroki,yotarokubo,takiba,yujintang}@sakana.ai

## 1 Introduction

Full-duplex conversational speech models are the most promising models
for realizing natural interaction between humans and digital assistants
\[9, 3\]. Their ability to continuously listen and respond to user
queries opens new possibilities for human-machine interfaces in multiple
applications, especially for those that require fast turnaround between
humans and machines, such as question answering and brainstorming.

Thanks to the recent developments of large transformers, these models
can be implemented as direct speech-to-speech (S2S) models \[4, 14,
17\]. Because these S2S models are realized by a monolithic architecture
that does not need to synchronize with other systems, their turnaround
time is typically very low, contributing to more natural interaction.
Moshi \[3\] is a pioneering model in that direction with an end-to-end
S2S model for full-duplex conversational AI.

However, because the inputs and outputs of S2S models are
information-rich acoustic signals, auto-regressive modeling presents a
fundamental challenge related to model capacity. In other words, unlike
in text-only large language models (LLMs), S2S modeling must capture not
only the verbal content of speech but also paralinguistic features, such
as speaking style, emotion, etc. This creates a fundamental inefficiency
for S2S models with regard to knowledge acquisition. Given a similar
model size, a text-only LLM can learn more knowledge because its
capacity is dedicated solely to text, where information is densely
represented. An S2S model, by contrast, must expend significant
resources on capturing expensive, non-verbal features. Simply scaling
the model is not a straightforward solution, as this presents its own
challenges in training stability and resource requirements, particularly
because an S2S model inference must operate in real time.

On the other hand, a cascaded architecture excels at knowledge
integration. This approach first transcribes a user’s complete utterance
using an Automatic Speech Recognition (ASR) model \[16, 19\]. The
resulting text is then fed into a text-based LLM, and the response is
synthesized back into speech with a Text-to-Speech (TTS) engine \[16,
10\]. The primary advantage of this modular design is knowledge
extensibility. That is, the most advanced LLMs can be easily “plugged
in” to keep the system state-of-the-art. However, this sequential
process introduces latency, a critical drawback in conversational AI.
Because the system must wait for the endpoint of the users’ utterances
\[11\] before the ASR and LLM can even begin their work, the resulting
delay disrupts the natural flow of conversation.

Figure 1: Performance on MT-Bench vs. latency. KAME bridges the gap
between low-latency, end-to-end S2S models (e.g., Moshi) and
high-quality, cascaded systems (e.g., Unmute).

![](arxiv-2510-02327--afe6e1baebdb.figures/figure-2.svg)

Figure 2: Proposed architecture for next-token generation.

To bridge the gap between these paradigms, we introduce a novel hybrid
architecture that achieves both the low-latency interaction of S2S
models and the knowledge extensibility of cascaded systems. We call our
architecture the Knowledge-Access Model Extension (KAME). KAME operates
as a “tandem” system with a front-end S2S model and a back-end text LLM.
The front-end model processes the user’s speech in real time for an
immediate response. Simultaneously, it streams an interim transcription
to the back-end LLM. As the LLM formulates a more knowledgeable
response, its text is sent back to the front-end through an “oracle”
stream. The front-end model is specifically trained to condition its
speech output on both its own internal context and this incoming oracle
guidance, effectively infusing real-time responsiveness with deep
knowledge. Evaluations on a speech-synthesized variant of the multi-turn
MT-Bench \[18\] benchmark confirm our approach’s effectiveness, showing
that KAME achieves conversational quality comparable to the latest
cascaded system while preserving the responsiveness of a direct S2S
model (see Fig. 1).

Our work is conceptually related to prior research on layered and
multi-component architectures for response generation. Qwen2.5-Omni
\[15\], for example, employs a Thinker-Talker architecture that enables
real-time synthesis of the text generated by an LLM module (called
“Thinker” in the paper). While a layered architecture is advantageous in
terms of response time, this still requires complete queries represented
in the text. Their tight integration between “Thinker” and “Talker” also
makes it difficult to switch the back-end “Thinker” alone. Minions \[8\]
realized a cost-efficient response generation in a large-context
scenario by splitting the context-handling tasks between a large
back-end LLM and local small LMs. For ASR, the deliberation model \[5\]
employs a heterogeneous architecture with two components aiming at
correcting the results of a smaller front-end model by using a larger
back-end system. Our proposed approach follows this same collaborative
strategy. Its key distinction, however, is that the front-end and
back-end components operate on different representations. Concretely,
our front-end is an S2S model, while the back-end is a text-based
language model. This loose coupling in our proposed architecture is
advantageous because KAME can be made back-end agnostic. Since frontier
LLMs are known to differ widely in their areas of expertise \[1\],
back-end agnosticism enables flexible selection of the back-end LLM and
is essential to achieve optimal results in diverse application areas.

In the rest of this paper, we first present our tandem architecture,
which enables real-time communication between the front- and back-end
components. Then, we describe the detailed training method for our
system. In the experimental section, we evaluate KAME in MT-Bench and
discuss the results.

## 2 Tandem Architecture

Fig. 2 illustrates the architecture of KAME. Our design consists of two
modules that operate on distinct time scales: the front-end S2S module
runs at the cycle of discrete audio tokens (e.g., 80 ms), while the
back-end LLM is updated at a relatively slower cycle (e.g., 100 - 500
ms). The key strength of this architecture is that the front-end S2S can
generate responses immediately and can refine them using supervision
from the back-end (detailed in the following sections). Unlike cascaded
approaches, our method allows the two modules to run independently and
remain asynchronously connected. This design minimizes initial response
latency while improving response quality with the assistance of the
back-end LLM.

### 2.1 Back-end LLM Module

The back-end LLM module consists of a streaming speech-to-text (STT)
component and a back-end LLM. As a user speaks, the streaming STT
component continuously transcribes their speech and periodically feeds
the partial transcripts to the back-end LLM. For each partial transcript
it receives, the back-end LLM generates a candidate response and sends
it to the front-end module. This architecture allows the front-end model
to generate higher-quality, more informed responses by leveraging the
superior knowledge and reasoning of the larger back-end LLM in near real
time. The data flow of the back-end module is illustrated by the red
arrows in Fig. 2.

Specifically, these candidate responses are fed into the front-end S2S
transformer as ‘‘oracle’’ tokens to guide its output ¹¹ 1 We use the
term “oracle” to refer to the supervision provided by the back-end LLM,
not to manual annotations.. A timing challenge arises because the S2S
transformer consumes tokens at fixed intervals (e.g., every 80 ms),
while the asynchronous responses from the back-end LLM can vary in
length and frequency. This can cause outputs from consecutive calls to
overlap. To resolve this, we prioritize the most recent response, as it
is generated from a longer, more complete user transcript and is
therefore expected to be the most informative.

![](arxiv-2510-02327--afe6e1baebdb.figures/figure-3.svg)

Figure 3: An example of generating simulated oracle texts from a
recorded conversation. As more of the user’s input utterance (top) is
revealed over time, the simulated oracle text (bottom) becomes
progressively more accurate, and eventually converges to the recorded
response (middle). The generation of the oracles is based on the hint
level, which in turn depends on the completeness of the partial user
speech.

### 2.2 Front-end S2S Module

Our front-end S2S module adapts the Moshi architecture \[3\], which
consists of three main components: an encoder, an S2S transformer, and a
decoder. The encoder discretizes the continuous audio signal into
tokens, which are processed by the S2S transformer. The decoder then
converts the transformer’s output tokens back into an audio signal. The
S2S transformer’s role is to auto-regressively model multiple
interdependent token sequences, or “streams”.

Building on the three streams in the original Moshi architecture (output
audio, inner monologue, and input audio), our KAME architecture
introduces a fourth oracle stream. This new stream incorporates the
gradually evolving candidate responses (i.e., oracle tokens) from the
back-end LLM, providing guidance to the generation process. The complete
data flow of the front-end module is depicted by the blue arrows in
Fig. 2.

In this four-stream system, the input audio stream contains the user’s
discretized speech. From this, the model generates both the text
representation of its speech in the inner monologue stream, and the
corresponding discretized audio in the output audio stream. Our oracle
stream introduces external knowledge from the back-end LLM directly into
this process. To effectively integrate this information and overcome
timing challenges, the front-end module must be trained using those
oracle tokens. We detail a practical method in the following section.

## 3 Training Method

Training a conventional S2S model is straightforward, as any two-party
dialogue dataset can be used by treating one user’s speech as the input
and the other’s as the target response. However, this simplicity does
not apply for KAME. Our architecture requires oracle tokens that not
only provide external information but also evolve in real time based on
partial user speech. Since collecting natural conversation data with
these specific properties is a significant challenge, we propose a
method to create it by converting a standard two-party dialogue dataset
into the required format.

### 3.1 Simulated Oracle Augmentation

Since the oracle text doesn’t naturally exist, our solution is to
simulate it using a standard conversational dataset that already
contains a user’s input and a corresponding ground-truth response. The
design principle is to make the simulated oracle mimic how a real-time
LLM would behave, for example, its predictions should get progressively
better as it learns more of the user’s speech. As illustrated in Fig. 3,
the process works as follows:

- •
  Early Input: At the beginning of the user’s utterance, the simulated
  oracle text is a general, plausible sentence. This simulates an LLM
  that has only heard the first few words and is making an educated
  guess.
- •
  Progressive Refinement: As more of the input utterance is processed,
  we generate new simulated oracle text that is more specific and closer
  to the final, correct answer.
- •
  Final Convergence: By the time the user finishes speaking, the
  simulated oracle text is designed to converge and become nearly
  identical to the actual ground-truth response recorded in the dataset.

To generate the simulated oracle text, we use a separate “simulator”
LLM. The goal is to control how closely the simulator’s output matches
the ground-truth response based on how much of the user’s input has been
heard. We first quantify the completeness of the user’s input at any
given timestep $`t`$ by calculating the ratio of words heard so far and
denote it as $`r(t)=n(t)/N`$, where $`n(t)`$ is the number of words
observed before time $`t`$ and $`N`$ is the total number of words in the
full utterance. Based on this ratio $`r(t)`$, we determine a hint level
$`\ell(t)`$ from 0 to 5, as defined in Table 1. This hint level
indicates how we prompt the simulator LLM to generate simulated oracle
texts:

- •
  Level 0 ($`r(t)\in[0,0.5)`$): When very little has been heard, the LLM
  is prompted with only the speech history. It receives no hint and must
  generate a plausible response from scratch.
- •
  Level 1-4 ($`r(t)\in[0.5,1)`$): As the input progresses, the LLM
  receives both the history and the ground-truth response as “hint”, a
  specific instruction to guide its usage of the history and refine the
  simulated oracle sentences.
- •
  Level 5 ($`r(t)=1`$): When the input is complete, no LLM generation is
  performed. The ground-truth “hint” text is used directly as the final
  simulated oracle sentence.

This hint-level mechanism allows us to generate simulated oracle text
that starts as an unguided prediction and smoothly converges to the
correct response by gradually relaxing the constraints on how it uses
the ground-truth hint. Moreover, by employing a TTS system, text-based
question answering datasets can also be used to train our KAME system.
In our experiments, we collected questions and answers on diverse topics
and converted them into a conversational style. We then applied a TTS
system and word-aligner to transform the dataset into a form suitable
for the procedure above.

|                                                                                                             |                         |                                                   |      |                                                                                  |
| ----------------------------------------------------------------------------------------------------------- | ----------------------- | ------------------------------------------------- | ---- | -------------------------------------------------------------------------------- |
| Progress indicator                                                                                          |                         | Information provided for generation (as a prompt) |      |                                                                                  |
| Lv. ($`\ell`$)                                                                                              | Completeness ($`r(t)`$) | History                                           | Hint | Instruction on hint-usage                                                        |
| 0                                                                                                           | $`[0,0.5)`$             | ✓                                                 | –    | N/A                                                                              |
| 1                                                                                                           | $`[0.5,0.65)`$          | ✓                                                 | ✓    | Refer only to keywords from the hint string.                                     |
| 2                                                                                                           | $`[0.65,0.8)`$          | ✓                                                 | ✓    | Include content different from the hint.                                         |
| 3                                                                                                           | $`[0.8,0.95)`$          | ✓                                                 | ✓    | Don’t copy the hint verbatim.                                                    |
| 4                                                                                                           | $`[0.95,1)`$            | ✓                                                 | ✓    | Use the hint.                                                                    |
| 5                                                                                                           | $`[1,1]`$               | –                                                 | –    | N/A; No LLM generation performed. “Hint” is directly used as the generated text. |
| History: All previous words up to timestamp $`t`$ in the session. Hint: Transcription of the next response. |                         |                                                   |      |                                                                                  |

Table 1: Parameters and instructions used for simulated oracle
generation. A simulated oracle sentence after obtaining the $`n`$-th
word of an $`N`$-word utterance is generated with the instruction
defined in the $`\ell`$-th row, where the completeness is defined to be
$`r(t)=n/N`$.

### 3.2 Training Front-end S2S Model

With the data generation complete, we can now train the front-end S2S
module. The training data consists of audio inputs paired with the
corresponding simulated oracle sentences, which are injected at fixed
intervals to mimic their real-time arrival. Several key modifications
were made to prepare this data for training: (1) We tokenize the
simulated oracle sentences using the same tokenizer as the inner
monologue stream, ensuring consistency within the model; (2) To help the
model distinguish between consecutively arriving simulated oracle
sentences, each one is prefixed with a dedicated special token that
marks its boundary; (3) To improve robustness, we add random jitter to
the arrival timing of the simulated oracle tokens during training,
simulating the small delays and variations that would occur in a live
system. For the training objective, we use a combined loss function of
text and audio, weighting the audio loss by a factor of 1.5. All other
hyper-parameters and settings are identical to the original Moshi paper.

## 4 Experiments

We evaluate KAME and compare it with several baselines. Our baselines
include Moshi \[6\], a representative S2S system, and Unmute \[12\], a
pioneering cascaded system. We modified Unmute’s back-end so that it
works with external LLMs for the sake of comparisons.

### 4.1 Experimental Setups

To construct the base conversational dataset, we seed from benchmark Q&A
pairs and generate synthetic dialogue sessions: 22,800 from 11,996
MMLU-Pro entries \[13\], 11,742 from 7,428 GSM8K entries \[2\], and
22,040 from 12,012 HSSBench entries \[7\]. We then add simulated oracles
to these datasets. We fine-tuned Moshi on the same base conversational
data for fair comparison.

We compared two metrics across these systems: Response latency and
answer quality over a subset of the MT-Bench benchmark \[18\]. We
selected the subset by excluding the question categories that are not
suitable for speech interaction. Specifically, “Coding”, “Extraction”,
“Math”, “Roleplay”, and “Writing” are excluded from the evaluation.
Response latency is computed by measuring the duration between the end
of a user’s utterance (question) and the beginning of a system’s
utterance (answer). Following the standard procedure described in the
MT-Bench paper, we adopt “LLM-as-a-Judge” to measure the quality of the
answers. All experiments are conducted six times, and we report the
average results.

| Method              | reas. | stem | human. | avg. | latency |
| ------------------- | ----- | ---- | ------ | ---- | ------- |
| Moshi               | 1.32  | 1.94 | 2.88   | 2.05 | 0.0     |
| KAME (Ours)         |       |      |        |      |         |
| w/ GPT-4.1          | 5.44  | 6.65 | 7.19   | 6.43 | 0.0     |
| w/ Claude-opus-4.1  | 5.72  | 6.53 | 6.43   | 6.23 | 0.0     |
| Unmute (w/ GPT-4.1) | 7.08  | 8.35 | 7.67   | 7.70 | 2.1     |

Table 2: MT-Bench scores. Scores over reasoning (reas.), STEM (stem),
humanities (human.) subsets of MT-Bench. Turn one and two scores are
averaged. The “avg.” column contains the averages of all scores of the
subsets extracted. “latency” is the median response latency in seconds.

### 4.2 Results and Discussions

Table 2 summarizes the MT-Bench scores and latencies in our experiments.
We observe that our proposed architecture (KAME) significantly
outperforms Moshi in question answering. The MT-Bench score improved
from 2.05 (Moshi) to 6.43 (KAME) by adding external LLMs as a
knowledge-access model. The median latency was confirmed to be the same
after introducing the knowledge-access model. In other words, for both
Moshi and KAME, for at least half of the sessions, the model starts
responding before the questions end.

KAME also proves to be back-end agnostic. Our training was done using
GPT-4.1-nano as a primary back-end, however, the KAME’s two rows
indicate that swapping the back-end models does not hurt the performance
significantly. We also observe that the category-wise relative
advantages differ depending on the back-end LLM choice. With KAME, one
can choose the optimal back-end model depending on the context in which
it would be deployed.

In comparison with a cascaded system, our method is significantly faster
than Unmute. However, the MT-Bench score is degraded compared to it.
This is mainly because our method starts responding with significantly
less information. Regardless, we notice that KAME can correct its speech
content after getting contradictory oracles from the external model.
While this is a natural and desired behavior in real-world
conversations, this also produces redundant expressions in written text
that affect the LLM-as-a-Judge evaluation scheme, and result in a
degradation in the MT-Bench score.

In principle, a cascaded system should be able to leverage the full
capability of the back-end LLMs if there are no speech recognition
errors. On the other hand, our system can be degraded due to the
premature response generation. To better understand the capability of
the back-end LLMs in isolation, we retrieve sentences of the last oracle
injection in each session from the experiments of KAME with GPT-4.1, and
evaluate the back-end’s text responses directly. The results are:
reasoning 6.48, STEM 8.34, and humanities 8.56, with an average of 7.79.
The cascaded Unmute system (with GPT-4.1) achieves comparable scores,
whereas KAME (with GPT-4.1 as the back-end LLM) performs worse. This
implies that the main reason for KAME’s gap to cascaded systems is not
the back-end LLM’s capability but the timing of its early responses.

To analyze the trade-off between response latency and quality, we
conducted an experiment where we forced our model to delay its response.
This is achieved by compelling the S2S model to output only silence
tokens (for audio) and padding tokens (for the inner monologue) until a
specified time has passed. The results, shown in Fig. 1, plot the
MT-Bench scores as a function of this forced delay. Initially, delaying
the response improves the model’s quality. However, the benefit
diminishes in higher-latency settings, a limitation we attribute to the
lack of long-pause examples in our training. This could be mitigated by
corresponding data expansion and curation in the future. Most
importantly, this analysis verifies that the performance gap to a
cascaded model is due to premature generation, confirming that KAME
strikes an effective balance between the competing demands of low
latency and high-quality output.

## 5 Conclusions

In this paper, we introduced KAME, a novel tandem architecture for
real-time conversational AI. KAME successfully integrates the advanced
capabilities of an LLM with the low latency of a direct S2S system via
the introduction of oracle tokens. We also proposed practical training
methods for this architecture, including a technique for generating the
necessary synthetic oracle data.

Our experiments show that KAME significantly outperforms conventional
approaches. Compared to a cascaded system, KAME dramatically reduces
latency while keeping quality degradation minimal. Conversely, compared
to a standard S2S model, our method substantially improves response
quality without increasing latency. Our results demonstrate that this
tandem architecture provides an effective and balanced solution for
building powerful, real-time conversational AI. An interesting challenge
for future work is to extend KAME to support scenarios where the
front-end model alone does not perform well, such as multi-party
conversations.

## References

- \[1\] Y. Chang, X. Wang, J. Wang, Y. Wu, L. Yang, K. Zhu, H. Chen, X.
  Yi, C. Wang, Y. Wang, et al. (2024) A survey on evaluation of large
  language models. ACM Transactions on Intelligent Systems and
  Technology (TIST) 15 (3), pp. 1–45. Cited by: §1.
- \[2\] K. Cobbe, V. Kosaraju, M. Bavarian, M. Chen, H. Jun, L.
  Kaiser, M. Plappert, J. Tworek, J. Hilton, R. Nakano, et al. (2021)
  Training verifiers to solve math word problems. arXiv preprint
  arXiv:2110.14168. Cited by: §4.1.
- \[3\] A. Défossez, L. Mazaré, M. Orsini, A. Royer, P. Pérez, H.
  Jégou, E. Grave, and N. Zeghidour (2024) Moshi: a speech-text
  foundation model for real-time dialogue. Technical report KyutAI.
  External Links: 2410.00037, [Link](https://arxiv.org/abs/2410.00037)
  Cited by: §1, §1, §2.2.
- \[4\] Q. Fang, S. Guo, Y. Zhou, Z. Ma, S. Zhang, and Y. Feng (2025)
  LLaMA-Omni: seamless speech interaction with large language models.
  Proc. International Conference on Learning Representations (ICLR).
  Cited by: §1.
- \[5\] K. Hu, T. N. Sainath, R. Pang, and R. Prabhavalkar (2020)
  Deliberation model based two-pass end-to-end speech recognition. In
  Proc. ICASSP, pp. 7799–7803. Cited by: §1.
- \[6\] Hugging Face: kyutai/moshiko-pytorch-bf16. Note:
  [https://huggingface.co/kyutai/moshiko-pytorch-bf16](https://huggingface.co/kyutai/moshiko-pytorch-bf16)
  \[Accessed: 2025-08-26\] Cited by: §4.
- \[7\] Z. Kang, J. Gong, J. Yan, W. Xia, Y. Wang, Z. Wang, H. Ding, Z.
  Cheng, W. Cao, Z. Feng, et al. (2025) HSSBench: benchmarking
  humanities and social sciences ability for multimodal large language
  models. arXiv preprint arXiv:2506.03922. Cited by: §4.1.
- \[8\] A. Narayan, D. Biderman, S. Eyuboglu, A. May, S. Linderman, J.
  Zou, and C. Re (2025) Minions: cost-efficient collaboration between
  on-device and cloud language models. arXiv preprint arXiv:2502.15964.
  Cited by: §1.
- \[9\] T. A. Nguyen, E. Kharitonov, J. Copet, Y. Adi, W. Hsu, A.
  Elkahky, P. Tomasello, R. Algayres, B. Sagot, A. Mohamed, et
  al. (2023) Generative spoken dialogue language modeling. Transactions
  of the Association for Computational Linguistics (TACL) 11,
  pp. 250–266. Cited by: §1.
- \[10\] Resemble AI (2025) Chatterbox-TTS. Note:
  [https://github.com/resemble-ai/chatterbox](https://github.com/resemble-ai/chatterbox)GitHub
  repository Cited by: §1.
- \[11\] S. Udupa, S. Watanabe, P. Schwarz, and J. Cernocky (2025)
  Streaming endpointer for spoken dialogue using neural audio codecs and
  label-delayed training. arXiv preprint arXiv:2506.07081. Cited by: §1.
- \[12\] Unmute.sh by Kyutai. Note:
  [https://unmute.sh/](https://unmute.sh/) \[Accessed: 2025-08-26\]
  Cited by: §4.
- \[13\] Y. Wang, X. Ma, G. Zhang, Y. Ni, A. Chandra, S. Guo, W. Ren, A.
  Arulraj, X. He, Z. Jiang, et al. (2024) MMLU-Pro: a more robust and
  challenging multi-task language understanding benchmark. Advances in
  Neural Information Processing Systems (NeurIPS) 37, pp. 95266–95290.
  Cited by: §4.1.
- \[14\] Z. Xie and C. Wu (2024) Mini-Omni: language models can hear,
  talk while thinking in streaming. arXiv preprint arXiv:2408.16725.
  Cited by: §1.
- \[15\] J. Xu, Z. Guo, J. He, H. Hu, T. He, S. Bai, K. Chen, J.
  Wang, Y. Fan, K. Dang, et al. (2025) Qwen2.5-Omni technical report.
  arXiv preprint arXiv:2503.20215. Cited by: §1.
- \[16\] N. Zeghidour, E. Kharitonov, M. Orsini, V. Volhejn, G. de
  Marmiesse, E. Grave, P. Pérez, L. Mazaré, and A. Défossez (2025)
  Streaming sequence-to-sequence learning with delayed streams modeling.
  arXiv preprint arXiv:2509.08753. Cited by: §1.
- \[17\] D. Zhang, S. Li, X. Zhang, J. Zhan, P. Wang, Y. Zhou, and X.
  Qiu (2023) SpeechGPT: empowering large language models with intrinsic
  cross-modal conversational abilities. In Findings of the Association
  for Computational Linguistics: EMNLP, pp. 15757–15773. Cited by: §1.
- \[18\] L. Zheng, W. Chiang, Y. Sheng, S. Zhuang, Z. Wu, Y. Zhuang, Z.
  Lin, Z. Li, D. Li, E. Xing, et al. (2023) Judging LLM-as-a-judge with
  MT-Bench and chatbot arena. Advances in Neural Information Processing
  Systems (NeurIPS) 36, pp. 46595–46623. Cited by: §1, §4.1.
- \[19\] M. Zusag, L. Wagner, and B. Thallinger (2024) CrisperWhisper:
  accurate timestamps on verbatim speech transcriptions. In Proc.
  INTERSPEECH, pp. 1265–1269. Cited by: §1.
