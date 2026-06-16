# NVIDIA Rerank Comparison

A collection of evaluation and comparison scripts for benchmarking the **NVIDIA Rerank** model (`nvidia_reranker`) against **Cohere Rerank** (`cohere_reranker`) across multiple domains using a LLM judge (`mistral_1`).

These scripts are written in ChatDSL and executed via [chatybot](https://github.com/jon2allen/chatybot), a DSL-driven LLM orchestration and evaluation framework.

## Structure

This repository contains comparison suites for three distinct domain-specific document corpora:

1. **Financial/Company Rerank Comparison** (`financial_rerank_comparison.chatdsl`)
   * Evaluates performance on 20 detailed company/financial documents.
   * Benchmarks queries related to commercial banking, AI/cloud infrastructure, pharma drug pipelines, oil/energy, and payments/fintech.
2. **History Rerank Comparison** (`history_rerank_comparison.chatdsl`)
   * Benchmarks queries against historical narratives and documents.
3. **Medical Rerank Comparison** (`medical_rerank_comparison.chatdsl`)
   * Compares retrieval precision on medical, clinical, and anatomical texts.

Each script:
* Loads a domain-specific document corpus.
* Issues matching queries to both Cohere and NVIDIA reranking models.
* Uses an LLM judge (`mistral_1`) to score both models on precision, recall, ordering, score spread, and domain accuracy.
* Generates detailed evaluation reports and executive summaries in the respective output directories (e.g. `financial_rerank_comparison/`).

## Getting Started

To execute these evaluation scripts, you need the **chatybot** interpreter. 

1. Clone and install [chatybot](https://github.com/jon2allen/chatybot).
2. Configure your API keys for the reranking models and the LLM judge in your environment/chatybot config.
3. Run the scripts using the chatybot interpreter:
   ```bash
   # Example command to run a ChatDSL script
   chatybot financial_rerank_comparison.chatdsl
   ```

## License

This project is licensed under the [MIT License](LICENSE).
