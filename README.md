# NVIDIA Rerank Comparison

A collection of evaluation and comparison scripts for benchmarking the **NVIDIA Rerank** model (`nvidia_reranker`) against **Cohere Rerank** (`cohere_reranker`) across multiple domains using a LLM judge (`mistral_1`).

These scripts are written in ChatDSL and executed via [chatybot](https://github.com/jon2allen/chatybot), a DSL-driven LLM orchestration and evaluation framework.

Additionally, this repository contains vision-language (multimodal) tests to evaluate the **NVIDIA Llama-Nemotron-Rerank-VL-1B-v2** model's capability for layout parsing, visual document classification, and implicit OCR.

---

## Prerequisites: EasyRerank

The multimodal vision scripts require the [EasyRerank](https://pypi.org/project/EasyRerank/) library. It is a premium Python module for semantic document reranking with native support for vision-language models like Llama-Nemotron-Rerank-VL.

Install it via `pip`:
```bash
pip install EasyRerank
```

For more details, visit the [EasyRerank PyPI Page](https://pypi.org/project/EasyRerank/) or the [EasyRerank GitHub Repository](https://github.com/jon2allen/EasyRerank).

---

## Project Structure

### 1. ChatDSL Text Rerank Benchmarks
* **`financial_rerank_comparison.chatdsl`**: Evaluates corporate/financial document retrieval.
* **`history_rerank_comparison.chatdsl`**: Benchmarks historical texts and civil rights documents.
* **`medical_rerank_comparison.chatdsl`**: Compares retrieval precision on medical and pharmaceutical corpora.

### 2. Vision-Language Rerank Tests (Multimodal)
Located in the repository root, these python scripts test layout-parsing and implicit OCR capabilities:
* **`test_horse_vs_claim.py`**: Evaluates the model's ability to separate natural images (e.g., cat, dog, car, horse) from structured document scans (6 different public domain claim forms).
* **`test_find_dol.py`**: Performs fine-grained visual document classification to verify if the model can read text/logos to distinguish a U.S. Department of Labor (DOL) form from a Department of Veterans Affairs (VA) form.

All test images (natural images and claim forms) are stored in the local directory:
📂 `claim_images/`

---

## Running the Evaluation Scripts

### 1. ChatDSL Scripts (Text Evaluation)

#### Setup Chatybot:
Clone and set up [chatybot](https://github.com/jon2allen/chatybot):
```bash
git clone https://github.com/jon2allen/chatybot.git
cd chatybot
source .venv/bin/activate
```

#### Configure Reranker Models:
Configure the rerankers and LLM evaluator APIs:
```bash
chatybot --config-edit
```

#### Launch and Run:
Launch the interactive shell from this repository directory and execute the desired `.chatdsl` script:
```text
chatybot
chat --> /script financial_rerank_comparison.chatdsl
chat --> /script history_rerank_comparison.chatdsl
chat --> /script medical_rerank_comparison.chatdsl
```

### 2. Python Vision Scripts (Multimodal Evaluation)

Ensure your `OPENROUTER_API_KEY` is configured in your environment or a local `.env` file, then run:

```bash
# Run the object vs. claim document separation test
python test_horse_vs_claim.py

# Run the DOL vs. VA specific agency form classification test
python test_find_dol.py
```

*Note: All paths are dynamically resolved relative to the location of the script. No hardcoded absolute system paths are used.*

---

## License

This project is licensed under the [MIT License](LICENSE).
