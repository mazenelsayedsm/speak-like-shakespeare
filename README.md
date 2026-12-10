# Speak Like Shakespeare

Teaching a small language model to answer questions in Shakespeare's voice, and checking whether fine-tuning is actually better than just asking for the style in a prompt.

Machine Learning course project, December 2026.

> **Q:** How did Dorothy reach Oz?
>
> **Fine-tuned model:** A tornado doth carry Dorothy and her companions from the land of Kansas into the realm of Oz.

## The question

Big models like ChatGPT can switch into a Shakespearean voice if you ask. Small open models are free and run on modest hardware, but they are weaker, so I wanted to know which of these works better on a small model:

- **asking** for the style in the system prompt, or
- **teaching** it, by fine-tuning on examples.

The student model is Gemma 4 E4B, and everything was trained and evaluated on a single free T4 GPU (Colab / Kaggle).

## How it works

```
Dolly 15k ──► Teacher (Gemma 4 12B) ──► Cleaning ──► Student (Gemma 4 E4B + QLoRA) ──► Evaluation
human Q&A     rewrites the human answer   10 rules      1,581 examples, 2 epochs          200 unseen questions
              in Shakespearean English
```

This is sequence-level knowledge distillation, with one change: the teacher never answers the questions itself. It only rewrites the human answers from Dolly, so the facts come from people and only the style comes from the teacher.

**Data.** From the 15,011 Dolly examples I kept open questions, brainstorming, creative writing and classification without a context passage, with answers of 10–150 words, and removed duplicate questions. That left 7,347 questions, split into 200 test, 150 validation and a training pool. The teacher rewrote the 150 validation questions and 1,500 training questions. 88.5% of the rewrites passed the cleaning rules (empty, leftover tokens, meta text, too short/long, lost content, cut off, not styled, overdone, duplicate). I then added 10% plain-English examples with no style prompt, so the model keeps its normal voice when the prompt is absent. Final training set: 1,423 Shakespearean + 158 modern = 1,581 examples.

**Training.** QLoRA with Unsloth: base model frozen in 4-bit NF4, LoRA rank 16 / alpha 16 on the attention and MLP layers (about 35M trainable parameters, 0.44% of the model). AdamW 8-bit, learning rate 2e-4, effective batch size 8, 2 epochs (396 steps). The loss is computed on the answer tokens only.

![Training and validation loss](outputs/loss_curve_run1.png)

Validation loss went from 1.90 to 1.79 during the first epoch and stayed flat in the second, so one epoch would have been enough.

## Evaluation

Five systems, all using the same base model, the same 200 test questions and the same sampling settings (temperature 0.7, top-p 0.95, top-k 64, max 320 new tokens):

| System | What the model gets |
|---|---|
| A | The question only |
| B | Style system prompt + question |
| B2 | B + "Keep your answer short: at most 3-4 sentences (under 100 words)." |
| C | B + three example answers (few-shot) |
| D | The B prompt + the fine-tuned LoRA adapter |

D gets exactly the same prompt as B, so B vs D isolates the effect of training.

How each answer was scored:

- **Style:** a DistilBERT classifier I trained on 16,074 original/modern line pairs from the Shakespeare corpus of Xu et al. (2012). It scores 90.6% on two plays held out from training.
- **Meaning kept:** cosine similarity to the human answer (all-MiniLM-L6-v2).
- **Correctness and readability:** Qwen 2.5 7B as a judge, scoring 1–5. It sees the human reference answer, and the answers are shuffled so it doesn't know which system wrote them.
- **Format:** whether the answer hit the token limit, its length compared with the human answer, and how often it starts with the same word.

## Results

| System | Style ↑ | Meaning ↑ | Correct (1–5) ↑ | Clear errors ↓ | Cut off ↓ | Length vs human | Same opening ↓ |
|---|---|---|---|---|---|---|---|
| A · no prompt | 0.01 | 0.70 | 4.34 | 4.0% | 72% | 3.75× | 24% |
| B · style prompt | 0.80 | 0.50 | 4.54 | 1.0% | 71.5% | 5.16× | 100% |
| B2 · style prompt + "be short" | **0.87** | 0.51 | 4.20 | 5.5% | **0%** | **1.26×** | 96% |
| C · few-shot | 0.75 | 0.55 | 4.53 | 3.0% | 6% | 2.71× | 97% |
| D · fine-tuned | 0.51 | 0.64 | 4.22 | 8.5% | **0%** | 1.43× | **16%** |

![Results by system](outputs/results_chart_run1.png)

*Clear errors* = answers the judge graded 1 or 2. *Same opening* = share of answers that start with that system's most common first word.

What I took from this:

- **The plain style prompt (B) rambles.** 71.5% of its answers ran into the length limit and every single one started with "Hark". The fine-tuned model with the same prompt was never cut off and varied its openings. Without any prompt (A), 72% were cut off too, so the rambling is the base model's habit rather than something the style causes.
- **One extra sentence fixed most of that.** B2 only adds "keep your answer short", and it removed all cut-offs while giving the strongest style of all five systems. My first baseline was too weak; if I had only compared against B, fine-tuning would have looked much better than it is.
- **Against the good prompt, it's mostly a tie.** B2 and D have the same correctness (4.20 vs 4.22, p = 0.74). B2 has a stronger style; D sounds more natural, varies its openings and stays closer in meaning to the human answers, partly because its style is lighter.
- **The student copied its teacher's style level almost exactly** (0.51 vs 0.53 on its own training data). The style strength was limited by the data I generated, not by the method.
- **Short answers hallucinate more.** D gave 8.5% clearly wrong answers, but asking the prompted model to be short also raised its errors from 1% to 5.5%. A long answer can hedge; a short one has to commit to a fact.
- **The judge likes length.** The same model dropped from 4.54 to 4.20 just by being asked for shorter answers, so B's correctness score is inflated. It also gave 5/5 to two different wrong heights for Mount Elbert.

An example (question: *"What are five fun ideas for a first date?"*):

> **B (prompt only):** Hark, gentle friend, thou seekest sport for a first meeting… Firstly, a stroll through a verdant garden… Secondly, a visit to a fair and lively market… Thirdly, a gentle game of draughts or chess… Fourthly, a shared venture to witness the celestial pageant… a profound and wondrous thing to share with a newly
>
> *(cut off inside idea four)*

> **D (fine-tuned):** Hearken, for I shall impart five merry deeds for thy first encounter:
> 1. Journey to a local pub, where thou mayest share a pint of ale.
> 2. Seek out a fine feast at a new tavern to sample their offerings.
> 3. Visit a local brewery, and there partake in the brew of thy choosing.
> 4. Take a stroll through a park, where thou mayest share a picnic.
> 5. Attend a live show, such as a play or a concert.

More good and bad examples are in [`outputs/examples.md`](outputs/examples.md).

## Running it

Everything is in one notebook, [`shakespeare_llm.ipynb`](shakespeare_llm.ipynb).

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mazenelsayedsm/speak-like-shakespeare/blob/main/shakespeare_llm.ipynb)

1. Accept the Gemma 4 licence on Hugging Face and create a read token.
2. Add the token as a secret named `HF_TOKEN` (Colab: key icon on the left; Kaggle: Add-ons → Secrets, and tick it for the notebook). Never paste the token into a cell.
3. Pick a GPU runtime (T4 is enough) and run the cells in order.

| Section | What it does |
|---|---|
| 00 | Install packages |
| 01 | Settings, paths, prompts, Hugging Face login |
| 02 | Shared helpers: model loading, chat formatting, batched resumable generation, style metrics |
| 03 | The systems being compared (A, B, B2, C, D) |
| 04 | Load Dolly, filter, split into test / validation / training pool, leakage check |
| 05 | Teacher rewrites with Gemma 4 12B (knowledge distillation) |
| 06 | Clean the rewrites and build the training set |
| 07 | Baseline answers A, B, B2, C |
| 08 | QLoRA fine-tuning |
| 09 | The fine-tuned model (D) answers the test questions |
| 10 | Train the DistilBERT style classifier |
| 11 | Automatic scores: style, meaning similarity, length |
| 12 | LLM judge (Qwen 2.5 7B) |
| 13 | Results table, significance tests, charts, examples |
| 14 | Gradio demo: base vs fine-tuned side by side, with a B / B2 switch |

Some practical notes, learned the hard way:

- **Runtime.** The whole pipeline takes several hours on a free T4, so I ran it over several sessions. Every generation step appends to a JSONL file on Google Drive after each batch and continues where it stopped after a disconnect.
- **GPU memory.** Only load one model on the GPU at a time. After a kernel restart, run sections 01 and 02, then jump to the section you need.
- **Kaggle.** Install packages, restart the kernel, then run the rest. If you get a Pillow `_imaging` error, force-reinstall Pillow and restart. The Drive paths in section 01 need to be changed to `/kaggle/working`.

The trained adapter is on Hugging Face: [addidas9876/gemma-4-e4b-shakespeare-lora](https://huggingface.co/addidas9876/gemma-4-e4b-shakespeare-lora).

## Repository layout

```
shakespeare_llm.ipynb    full pipeline, with the outputs of my run
requirements.txt
MODEL_CARD.md            model card of the LoRA adapter on Hugging Face
outputs/
  answers_*.jsonl        answers of each system to the 200 test questions
  judge_run1.jsonl       raw grades from the LLM judge
  scores_run1.csv        every score for every answer
  results_table_run1.csv
  significance_run1.csv  Wilcoxon tests, D against each other system
  cleaning_report.csv    why teacher rewrites were rejected
  examples.md            good examples and failure cases
  *.png                  loss curve and results chart
Chat_Like_Shakespeare_…pdf   presentation slides
```

The full generated dataset, checkpoints and adapter weights are not in this repo because of their size.

## Limitations

- No human evaluation. I designed a blind A/B rating sheet but didn't have time to run it, so correctness relies on an AI judge whose biases I measured but never calibrated against people.
- Each system was generated once with sampling, so results would move a little between runs.
- The teacher was asked for a natural, readable style, and the student reproduced that moderate level. A stronger-style dataset might change the comparison with B2.
- Only one model (Gemma 4 E4B) and one style were tested. A weaker base model may gain more from fine-tuning.
- The style classifier is conservative on explanatory text: it rarely mistakes modern text for Shakespeare, but it underrates some clearly styled answers. I use it to compare systems rather than as an absolute score.

Next things I would try: a stronger-style dataset compared against B2, fine-tuning combined with the short prompt, a single training epoch, and human ratings.

## Credits

- Dataset: [databricks-dolly-15k](https://huggingface.co/datasets/databricks/databricks-dolly-15k) (CC BY-SA 3.0). The question and answer files in `outputs/` are derived from it and share that licence.
- Shakespeare corpus: Xu, Ritter, Dolan, Grishman and Cherry (2012), *Paraphrasing for Style*, COLING.
- Models: [Gemma 4](https://huggingface.co/google/gemma-4-E4B-it) (Google DeepMind, Apache 2.0), Qwen 2.5 7B Instruct, DistilBERT, all-MiniLM-L6-v2.
- Libraries: Unsloth, Hugging Face Transformers, TRL, PEFT, sentence-transformers, SciPy, Gradio.
- Background: Hinton, Vinyals and Dean (2015), *Distilling the Knowledge in a Neural Network*; Kim and Rush (2016), *Sequence-Level Knowledge Distillation*; Hu et al. (2021), *LoRA*; Dettmers et al. (2023), *QLoRA*.

Code is released under the MIT licence.

Mazen Morsy
