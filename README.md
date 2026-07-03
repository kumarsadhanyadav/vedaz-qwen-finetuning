# Vedaz AI – Qwen2.5 Fine-Tuning Assignment

## Candidate

**Rajnish Kumar Sadhan**

---

## Project Overview

This project fine-tunes the Qwen2.5-3B-Instruct Large Language Model using LoRA for an AI Vedic Astrology Assistant.

The model is trained on the provided Vedaz conversation dataset to generate compassionate, safe, and context-aware astrological responses.

---

## Model Used

* Base Model: Qwen2.5-3B-Instruct
* Fine-tuning Method: LoRA
* Framework: Unsloth
* Quantization: 4-bit
* Trainer: TRL SFTTrainer

---

## Project Structure

```
dataset/
deployment/
manual_chats/
finetune_qwen.ipynb
README.md
requirements.txt
```

---

## Training Steps

1. Dataset cleaning
2. Conversation formatting
3. Chat template generation
4. LoRA configuration
5. Fine-tuning
6. Saving trained adapter

---

## Hyperparameters

* Epochs: 3
* Batch Size: 2
* Gradient Accumulation: 4
* Learning Rate: 2e-4
* LoRA Rank: 16

---

## Output

The project generates a LoRA adapter named:

```
qwen_astrology_lora
```

---

## Safety Features

The assistant:

* avoids deterministic predictions
* avoids predicting death
* avoids medical diagnosis
* recommends professional help during crisis situations
* provides empathetic responses

---

## Technologies Used

* Python
* Hugging Face Transformers
* TRL
* PEFT
* Unsloth
* PyTorch
* Google Colab

---

## Author

Rajnish Kumar Sadhan
