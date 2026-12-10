---
base_model: google/gemma-4-E4B-it
library_name: peft
license: apache-2.0
language:
- en
pipeline_tag: text-generation
datasets:
- databricks/databricks-dolly-15k
tags:
- lora
- qlora
- unsloth
- style-transfer
- shakespeare
---

# Gemma 4 E4B: Shakespeare LoRA

A LoRA adapter for [Gemma 4 E4B-it](https://huggingface.co/google/gemma-4-E4B-it) that answers questions in Early Modern English, in the style of Shakespeare's plays, while trying to keep the content of a normal answer.

Code, evaluation and full write-up: [github.com/mazenelsayedsm/speak-like-shakespeare](https://github.com/mazenelsayedsm/speak-like-shakespeare)

## Example

> **Q:** Which of these should we do, or not do, after a security incident? Deleting forensic artefacts, hiding the incident, informing the security team.
>
> **A:** In the hour of a security breach, thou must never delete the forensic artifacts, nor dost thou hide the security incident. Yet, thou must forthwith inform the security team.

## How it was trained

- **Data:** 1,581 examples, 1,423 of them Shakespearean and 158 in plain modern English. The Shakespearean answers are human answers from Dolly 15k, rewritten by Gemma 4 12B with the instruction to keep every fact, then filtered with ten quality rules. The modern examples use no system prompt, so the adapter stays in normal English when the style prompt is absent.
- **Method:** QLoRA with Unsloth. The base model is in 4-bit NF4. LoRA rank 16, alpha 16, on the attention and MLP projections (about 35M parameters, 0.44% of the model).
- **Settings:** AdamW 8-bit, learning rate 2e-4, linear schedule, effective batch size 8, 2 epochs (396 steps), max length 1,024. The loss is computed on the answer tokens only.
- **Hardware:** one NVIDIA T4 (16 GB).

## How to use it

The adapter was trained with this system prompt. Use the same one to get the style:

```python
from unsloth import FastModel
import torch

SYSTEM = (
    "You are a helpful assistant who speaks like William Shakespeare. "
    "Answer the user's question correctly and completely, but write in Early Modern English "
    "as in Shakespeare's plays (thou, thee, hath, doth, 'tis, prithee), with his rhythm and imagery. "
    "Keep every fact accurate. No stage directions, headings or modern slang."
)

model, processor = FastModel.from_pretrained(
    "addidas9876/gemma-4-e4b-shakespeare-lora", max_seq_length=1024, load_in_4bit=True)
FastModel.for_inference(model)
tok = getattr(processor, "tokenizer", processor)

messages = [{"role": "system", "content": SYSTEM},
            {"role": "user", "content": "Why do cats purr?"}]
prompt = tok.apply_chat_template(messages, tokenize=False,
                                 add_generation_prompt=True, enable_thinking=False)
inputs = tok(prompt, return_tensors="pt", add_special_tokens=False).to("cuda")

with torch.inference_mode():
    out = model.generate(**inputs, max_new_tokens=320, do_sample=True,
                         temperature=0.7, top_p=0.95, top_k=64)
print(tok.decode(out[0, inputs["input_ids"].shape[1]:], skip_special_tokens=True))
```

## Evaluation (200 unseen Dolly questions)

| | Style prompt only | Style prompt + "be short" | This adapter |
|---|---|---|---|
| Style score (classifier, 0–1) | 0.80 | 0.87 | 0.51 |
| Meaning kept (similarity, 0–1) | 0.50 | 0.51 | 0.64 |
| Correctness (LLM judge, 1–5) | 4.54 | 4.20 | 4.22 |
| Answers cut off | 71.5% | 0% | 0% |
| Most common opening word | 100% | 96% | 16% |

Compared with the base model plus a well-written prompt, the adapter is about equally correct, writes a lighter style, and gives more varied and natural answers.

## Limitations

- It can state wrong facts with confidence, especially for trivia, dates and numbers. 8.5% of its answers were graded clearly wrong. Don't use it as a source of facts.
- The style is moderate: it uses archaic words naturally rather than in every sentence.
- It was only evaluated with an automatic judge, not by people.
- It is meant for fun, teaching and experiments, not for anything where accuracy matters.

## Licence

The adapter is released under Apache 2.0, like the Gemma 4 base model. The training data is derived from Dolly 15k (CC BY-SA 3.0).
