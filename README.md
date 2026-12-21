# Arabic Heritage OCR Dataset

Private dataset for Arabic heritage book OCR and
multimodal document understanding.

## Directory Structure

- pdfs/: Original source PDF books.
- images/: Processed page images organized by book.
- annotations/: Raw VLM OCR JSONL annotations.
- splits/: Train and validation JSON datasets.
- dataset_info.json: LLaMA Factory dataset configuration.
- manifest.json: Dataset information and statistics.

## Model

Base model: google/gemma-3-4b-it

Training framework: LLaMA Factory

Method: QLoRA

Task: Arabic Heritage OCR and Structured Extraction

## Image Paths

All image paths are relative to the repository root.

## Privacy

Private research dataset. Redistribution of source scans
must comply with applicable copyright and edition rights.
