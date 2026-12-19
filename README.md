# PyFix AI
An AI-Powered Python Error Explainer

### Overview
PyFix AI is a specialised AI model designed to help beginners understand and fix common Python programming errors.
The model is customised using Adaption's Adaptive Data and AutoScientist platform.

### Problem Statement
Beginners frequently encounter confusing Python error messages. Understanding these errors requires technical knowledge that new programmers may not have.

### My Solution
PyFix AI aims to:  
* Identify common Python errors
* Explain errors in beginner-friendly language
* Suggest corrected Python code
* Provide tips to prevent similar mistakes

### Supported Error Types
* SyntaxError  
* NameError  
* TypeError  
* ValueError  
* IndexError  
* KeyError  
* IndentationError  
* ZeroDivisionError  

Target size: 1,000 instruction-response pairs  
Created using Adaption's Invent a Dataset feature.  
Training platform: Adaption AutoScientist

### Evaluation criteria:
We will compare the original base model against the fine-tuned model using Python error examples.
* Error identification accuracy  
* Correctness of suggested fixes  
* Explanation clarity  

### Model Links
Hugging Face: https://huggingface.co/balayokesh/PyFix-AI  
Kaggle: https://www.kaggle.com/models/balayokeshmani/pyfix-ai

Submission for Adaptive Intelligence Challenge 2026
Organised by Adaption and HackCulture.
