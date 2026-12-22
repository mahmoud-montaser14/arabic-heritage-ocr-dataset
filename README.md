# Arabic Heritage OCR Dataset

A research dataset for fine-tuning vision-language models (VLMs) to recognize and structurally understand Arabic text in scanned heritage and historical books.

The project focuses on challenging book pages, including dense Arabic typography, older print styles, page structure, headings, annotations, and document metadata. It is designed to support Arabic OCR and structured document extraction.

## Project Resources

- **Kaggle Notebook:** [Gemma 3 4B — Arabic Heritage OCR Fine-Tuning](https://www.kaggle.com/code/reddevils14/gemma-3-4b-arabic-heritage-ocr-fine-tuning)
- **Hugging Face Base Model:** [google/gemma-3-4b-it](https://huggingface.co/google/gemma-3-4b-it)
- **Fine-Tuned Hugging Face Repository:** *Add the direct model or LoRA adapter URL here once published.*

## Dataset Overview

| Metric | Count |
|---|---:|
| Source PDF books | 4 |
| Processed page images | 532 |
| Raw VLM annotations | 484 |
| Training samples | 387 |
| Validation samples | 97 |

Dataset statistics are recorded in [`manifest.json`](manifest.json).

## Model and Training Configuration

| Component | Configuration |
|---|---|
| Base model | [`google/gemma-3-4b-it`](https://huggingface.co/google/gemma-3-4b-it) |
| Model type | Vision-language model (VLM) |
| Fine-tuning method | QLoRA |
| Training framework | [LLaMA Factory](https://github.com/hiyouga/LLaMA-Factory) |
| Dataset format | ShareGPT-style conversations with image inputs |
| Main task | Arabic heritage OCR and structured extraction |

## Repository Structure

```text
.
├── pdfs/               # Source PDF books
├── images/             # Processed page images organized by book
├── annotations/        # Raw VLM OCR annotations
├── splits/
│   ├── train-v1.json   # Training split
│   └── val-v1.json     # Validation split
├── dataset_info.json   # LLaMA Factory dataset configuration
├── manifest.json      # Dataset metadata and statistics
└── README.md
```

All image paths in the annotation files are relative to the repository root.

## Notebook Workflow

The Kaggle notebook covers the fine-tuning workflow, including:

1. Environment setup and dependency installation.
2. Dataset preparation and validation.
3. Historical page-image processing.
4. Gemma 3 model and processor initialization.
5. QLoRA configuration.
6. Training and checkpoint management.
7. Evaluation and inference.
8. Structured JSON output handling.

[Open the Kaggle Fine-Tuning Notebook](https://www.kaggle.com/code/reddevils14/gemma-3-4b-arabic-heritage-ocr-fine-tuning).

## Data Format

The training and validation splits use the ShareGPT conversation format configured for LLaMA Factory:

- `conversations`: user and assistant messages.
- `images`: paths to the corresponding page images.

The dataset configuration is available in [`dataset_info.json`](dataset_info.json).

## Data Rights and Responsible Use

This project is intended for research and experimentation. Copyright and licensing conditions may vary between source books, scans, and specific editions. Verify the applicable rights and permissions before redistributing or reusing source materials.

## Acknowledgments

- [Google Gemma 3](https://huggingface.co/google/gemma-3-4b-it) for the base vision-language model.
- [LLaMA Factory](https://github.com/hiyouga/LLaMA-Factory) for the fine-tuning framework.

## Learning Resource
This work was also informed by the following tutorial:

[Fine-Tune VLMs for Complex Arabic OCR — The Complete Guide](https://www.youtube.com/watch?v=OGk1N3YwEHI&feature=youtu.be)
