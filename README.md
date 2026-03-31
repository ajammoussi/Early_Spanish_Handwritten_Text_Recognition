# RenAIssance GSoC 2026 - Test II
## VLM-Embedded HTR Pipeline for Early Modern Spanish Manuscripts

This repository documents a three-stage handwritten text recognition pipeline for early modern Spanish sources. The approach combines page-level visual reasoning, noisy OCR prior guidance, and conservative language-model refinement.

## Model Configuration

- Stage 1 (layout analysis): `Qwen/Qwen3-VL-30B-A3B-Instruct`
- Stage 2 (transcription): `Qwen/Qwen3-VL-30B-A3B-Instruct`
- Stage 3 (contextual refinement): `Qwen/Qwen2.5-72B-Instruct`
- LLM-as-a-Judge (semantic evaluation): `Qwen/Qwen2.5-72B-Instruct`

## Methodology

### 1. Preprocessing and Noisy Prior Extraction
- Render source PDFs to JPEG at 300 DPI using PyMuPDF.
- Optionally split scans that contain two book pages.
- Extract the embedded PDF text layer as a noisy prior and align it to the image index.

### 2. Stage 1 - Layout Analysis
- Input: full-page image.
- Output: JSON with text-block coordinates and marginalia metadata.
- Crop detected main-text regions for downstream transcription.

### 3. Stage 2 - VLM Transcription
- Input: cropped block image plus noisy OCR prior.
- Prompting constraints enforce line-faithful transcription and reduce skipping.
- Merge block-level transcriptions into page-level raw output.

### 4. Stage 3 - Contextual Refinement
- Input: stage-2 raw transcription.
- Conservative correction pass focused on OCR artifacts.
- Explicit anti-modernization constraints preserve historical orthography.

### 5. Evaluation Protocol
- CER and WER computed per document for stage 2 and stage 3 outputs.
- Additional error-type analysis tracks long-s/f confusion, u/v confusion, haplography, and dittography.
- LLM semantic-judge pipeline is included; semantic scores are `N/A` in the exported run.

## Corpus Scope

Five documents were evaluated:
- `inquisicion_1667` (mixed_print_cursive)
- `pleito_marques_viana` (secretary_cursive)
- `pt3279_1857` (nineteenth_century_cursive)
- `ahpg_1744` (eighteenth_century_administrative)
- `ahpg_1606` (secretary_hand_1600s)

## Findings

### Per-document Performance

| Document | CER S2 | CER S3 | Delta CER (S2 - S3) | WER S2 | WER S3 |
|---|---:|---:|---:|---:|---:|
| inquisicion_1667 | 0.174 | 0.160 | +0.014 | 0.701 | 0.532 |
| pleito_marques_viana | 0.163 | 0.165 | -0.002 | 0.638 | 0.552 |
| pt3279_1857 | 0.132 | 0.132 | -0.000 | 0.445 | 0.445 |
| ahpg_1744 | 0.203 | 0.203 | +0.000 | 0.824 | 0.818 |
| ahpg_1606 | 0.127 | 0.147 | -0.020 | 0.483 | 0.499 |

### Aggregate Interpretation

- Mean CER moved from 0.1598 (S2) to 0.1615 (S3), indicating slight character-level degradation after refinement.
- Mean WER moved from 0.6184 (S2) to 0.5692 (S3), indicating lexical-level improvement overall.
- The refinement stage appears beneficial for word-level recovery but can over-correct in difficult paleographic contexts.
- Highest CER in this run: `ahpg_1744`.
- Lowest CER in this run: `pt3279_1857`.

## Figures


### Dataset Overview
![Dataset overview](docs/images/dataset_overview.png)

### Stage 1 Layout Detection
![Layout detection](docs/images/stage1_layout_boxes.png)

### Evaluation Results
![Evaluation results](docs/images/evaluation_results.png)

### Error Type Breakdown
![Error type breakdown](docs/images/error_analysis.png)



## Re-running the Pipeline

1. Set your Hugging Face API key in the `.env` file as `HF_TOKEN=your_token_here` in order to access the required models.
2. Open and run `handwritten_spanish_extraction.ipynb` from top to bottom.
3. Confirm artifacts are regenerated under `outputs/`.
