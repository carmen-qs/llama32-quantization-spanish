# llama32-quantization-spanish

Code and results for the article **Evaluation of Quantized Small Language Models for Offline Use on Low-Cost Hardware in Rural Peru** (L. C. Quispe Soca, Universidad Nacional de San Cristóbal de Huamanga, Peru).

The study quantizes Llama 3.2 1B and 3B Instruct to GGUF (Q8_0, Q4_K_M, Q3_K_M) with llama.cpp and compares each version with the 16-bit original on 2 478 Spanish multiple-choice questions in three school subjects (reading comprehension, mathematics, history). Speed and memory were measured with `llama-bench` on a low-cost phone and on a 4 GB laptop.

## Contents
- `cuantizacion_llama32_gguf.ipynb`: notebook that builds the GGUF files, runs the evaluation (Kaggle, 2×T4) and computes the statistics (paired Newcombe interval, exact McNemar with Holm correction, bootstrap).
- `resultados/`: per-model answers (`det_*.csv`), accuracy tables and figures.

## How to reproduce
1. Open the notebook on Kaggle with a GPU T4 and Internet on.
2. Add a Hugging Face token as the secret `HF_TOKEN` (access to the Llama 3.2 models must be accepted on Hugging Face).
3. Run all cells. The datasets are downloaded from their original sources.

## Data and models
The questions are **not** redistributed here. Please use the originals:
- Belebele: Bandarkar et al., 2024.
- Global-MMLU: Singh et al., 2025 (`CohereLabs/Global-MMLU`).
- Llama 3.2: Meta, under the Llama 3.2 Community License.

## License
MIT for the code (see `LICENSE`).
