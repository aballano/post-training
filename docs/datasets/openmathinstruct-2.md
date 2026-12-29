# OpenMathInstruct-2

[Hugging Face](https://huggingface.co/datasets/nvidia/OpenMathInstruct-2) · [NVIDIA paper](https://arxiv.org/html/2410.01560v2)

NVIDIA generated multiple solutions per problem with Llama 3.1 405B Instruct.

| Property | Details |
|---|---|
| Size | 13,972,791 training pairs covering roughly 600,000 distinct problems |
| Language | English |
| License | CC BY 4.0 |
| Format | `problem`, `generated_solution`, `expected_answer`, `problem_source` |

## Reference answers

| Problem source | How NVIDIA set `expected_answer` |
|---|---|
| Original GSM8K and MATH training problems | Kept the source dataset’s answer |
| New problems based on those training sets (`augmented_gsm8k`, `augmented_math`) | Took the most frequent answer across 32 generated solutions, with no minimum vote count (Appendix C.1) |

## Observations

Two `augmented_math` examples in the [train_1M preview](https://huggingface.co/datasets/nvidia/OpenMathInstruct-2/viewer/default/train_1M) show how voting can fail. Row numbers start at 1.

- Row 1 gives 2 as the answer, which makes the denominator zero. For every other value, the equation reduces to `y − 1 = y + 1` and has no solution.
- Row 4 claims four possible sums. The GCD must divide the LCM, but 1,500 leaves a remainder of 6 when divided by 18. No such pair exists.

NVIDIA tested Llama 3.1 8B on a MATH validation split (section 2.2.3). Filtering suspected reasoning errors from solutions with correct answers gave no clear gain. With at least 256,000 training pairs, accuracy changed little when 20% contained wrong answers or mismatched solutions. We don’t know whether a 1B model would tolerate the same errors.

## Recommendation

Choose one split. The 1M, 2M and 5M splits sample the full training set. Start with short solutions to original problems, cap solutions per problem and check generated problems independently before adding them.
