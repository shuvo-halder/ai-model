<div align="center">
  <h1>Prompt Enhancer Fine-tuning</h1>
  <p>Fine-tune a small language model on the Prompt Enhancer dataset using Google Colab</p>
  
  [![Hugging Face Dataset](https://img.shields.io/badge/🤗%20Dataset-prompt--enhancer-FFD21E)](https://huggingface.co/datasets/shuvo-halder/prompt-enhancer)
  [![Colab](https://img.shields.io/badge/Open%20in-Colab-F9AB00?logo=googlecolab)](https://colab.research.google.com/)
</div>

---

## 📖 Overview

This repository contains a ready-to-run Google Colab notebook for fine-tuning a small language model (**TinyLlama-1.1B**) on the **Prompt Enhancer** dataset.

The goal is to train a model that can transform simple or vague prompts into clear, structured, and professional prompts.

## 📊 Dataset

| Name | Size | Format | Link |
|------|------|--------|------|
| **Prompt Enhancer** | ~67.9k | Alpaca | [Hugging Face](https://huggingface.co/datasets/shuvo-halder/prompt-enhancer) |

## 🚀 Quick Start (Google Colab)

1. Open the notebook in Colab
2. Go to **Runtime → Change runtime type → T4 GPU**
3. Run all cells
4. (Optional) Upload the fine-tuned model to Hugging Face

> The notebook uses the first 2000 examples for faster training. You can increase it later.

## 📁 Files

```
.
├── Prompt_Enhancer_Finetune_Colab.ipynb   # Main Colab notebook
└── README.md
```

## 🛠️ Requirements

- Google Colab (Free T4 GPU)
- Hugging Face account (for uploading the model)

## 📌 Notes

- Training is done with **LoRA** (parameter-efficient)
- Base model: `TinyLlama/TinyLlama-1.1B-Chat-v1.0`
- You can change the model name in the notebook if needed

## 👨‍💻 Author

**Shuvo Halder**

- GitHub: [@shuvo-halder](https://github.com/shuvo-halder)
- Hugging Face: [@shuvo-halder](https://huggingface.co/shuvo-halder)

## 📜 License

Apache 2.0

---

⭐ Star the repository if you find it useful!
