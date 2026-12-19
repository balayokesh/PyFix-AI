# PyFix AI

A small, beginner-friendly AI model that explains common Python errors in plain language.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/balayokesh/PyFix-AI/blob/main/PyFix_AI_Inference.ipynb)

Submission for the **Adaptive Intelligence Challenge 2026**, organised by Adaption and HackCulture.

## Overview

Python error messages can be confusing when you are just starting out. PyFix AI is a fine-tuned model that aims to:

- Identify the type of Python error in a code snippet
- Explain why it happens, in beginner-friendly language
- Suggest corrected code
- Give a tip to avoid the same mistake

It is **Gemma 3 4B (pretrained)** fine-tuned with a LoRA adapter, using [Adaption](https://adaptionlabs.ai/)'s AutoScientist. The training data was created with Adaption's "Invent a Dataset" feature.

## Supported error types

`SyntaxError` · `NameError` · `TypeError` · `ValueError` · `IndexError` · `KeyError` · `IndentationError` · `ZeroDivisionError`

## Results

I compared the original base model with PyFix AI on the same 24 broken Python snippets (3 per error type) and checked whether each model named the right error.

| Model | Right error named | Share |
|---|---|---|
| Base model (Gemma 3 4B pretrained) | 8 / 24 | 33% |
| **PyFix AI** | **18 / 24** | **75%** |

<img width="590" height="490" alt="image" src="https://github.com/user-attachments/assets/f3c9a35c-e371-4be1-a81e-ab4685a94c4f" />

### How to read this result

- This is a small, quick check, not a benchmark. 24 snippets means each one moves the score by about 4 percentage points.
- The test snippets were written by me. I have not verified that none resemble the training data.
- The baseline is the *pretrained* Gemma 3 4B, which is not trained to follow instructions, so a large gap over it is expected.
- Only **error identification** is reported. The quality of the suggested fixes and of the explanations has not been evaluated yet.
- Answers are generated deterministically (greedy decoding), so re-running on the same setup should give the same outputs.

## Try it

1. Click the **Open in Colab** badge above.
2. Choose a GPU runtime (Runtime > Change runtime type). An L4 or A100 is recommended.
3. Accept the Gemma license at https://huggingface.co/google/gemma-3-4b-pt and create a Hugging Face access token.
4. Run all cells and paste your token when asked.

The notebook (`PyFix_AI_Inference.ipynb`) loads the base model, attaches the PyFix AI adapter, runs a demo, and reproduces the comparison above. The code runs the base model and PyFix AI on identical prompts and settings, and the only difference is whether the adapter is switched on.

## Model links

- Hugging Face: https://huggingface.co/balayokesh/PyFix-AI
- Kaggle: https://www.kaggle.com/models/balayokeshmani/pyfix-ai

## Known limitations

- Suggested fixes can be wrong or incomplete. Improving fix quality is the main area for future work.
- Only the 8 error types above are covered. Common errors such as `AttributeError`, `ModuleNotFoundError` and `FileNotFoundError` are not.
- It is a 4B-parameter model, so treat its output as a helpful hint and double-check it before relying on it.

## Roadmap

- Evaluate and improve the quality of suggested fixes and explanations
- Add more error types
- Publish the dataset and training details so the work can be reproduced
- Add a simple demo app

## License and acknowledgements

The base model, Gemma 3 4B, is used under the [Gemma Terms of Use](https://ai.google.dev/gemma/terms). Fine-tuning and dataset creation used Adaption's platform. Thanks to Adaption and HackCulture for organising the challenge.
