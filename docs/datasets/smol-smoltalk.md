# smol-smoltalk

[Hugging Face](https://huggingface.co/datasets/HuggingFaceTB/smol-smoltalk) · [SmolLM2 paper, sections 5–6](https://arxiv.org/html/2502.02737v1)

Hugging Face filtered [SmolTalk](https://huggingface.co/datasets/HuggingFaceTB/smoltalk) for SmolLM2-135M and SmolLM2-360M. The 1.7B model used the full mixture.

| Property | Details |
|---|---|
| Size | 460,341 training conversations and 24,229 test conversations |
| Language | English |
| Teachers | Llama 3.1 405B Instruct for MagPie-Ultra and Qwen2.5-72B-Instruct for constraints, rewriting and summarization |
| License | Apache-2.0 on the card. Check the original licenses for third-party sources. |
| Format | `messages` and `source` |

## Training recipe

The [training recipe](https://github.com/huggingface/alignment-handbook/blob/main/recipes/smollm2/README.md) uses the same two stages for 135M and 360M.

| Stage | Data | Epochs | Maximum sequence length | Learning rate |
|---|---|---:|---:|---:|
| [SFT](https://github.com/huggingface/alignment-handbook/blob/main/recipes/smollm2/sft/config_smol.yaml) | smol-smoltalk | 2 | 8,192 tokens | 1e-3 |
| [DPO](https://github.com/huggingface/alignment-handbook/blob/main/recipes/smollm2/dpo/config_smol.yaml) | UltraFeedback (binarized) | 2 | 1,024 tokens | 1e-6 |

## Observations

- To match the smaller models’ capacity, the team selected shorter MagPie-Ultra conversations, removed difficult examples and reduced rewriting and summarization. They left out function calling and advanced math datasets.
- The [training preview](https://huggingface.co/datasets/HuggingFaceTB/smol-smoltalk/viewer/default/train) labels short chats `smol-magpie-ultra-short` and spells the constraint source `smol-contraints`.
- In a one-epoch comparison on the 1.7B model (Table 10), adding constraints, rewriting and summarization to MagPie-Ultra raised IFEval from 35.49 to 48.16. GSM8K fell from 24.34 to 19.94. The comparison cannot isolate the effect of constraints.

## Recommendation

For a 1B model, compare short conversations with a mix of lengths at the same token budget. Track instruction following and math separately. On prompts in Iberian languages, measure how often the model switches to English.
