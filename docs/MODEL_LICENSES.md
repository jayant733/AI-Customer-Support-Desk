# Model Licenses and Attribution

[Home](../README.md) · [Documentation Index](INDEX.md) · [License](../LICENSE)

## Application Code

Original Rails application code, scripts, and documentation in this repository are licensed under the [MIT License](../LICENSE).

## Third-Party Models

The optional retrieval services in `modal_app/` integrate with two upstream Qwen models:

| Role | Model ID | Upstream License | Model Card |
| --- | --- | --- | --- |
| Embeddings | `Qwen/Qwen3-Embedding-4B` | Apache License 2.0 | [Hugging Face](https://huggingface.co/Qwen/Qwen3-Embedding-4B) |
| Reranking | `Qwen/Qwen3-Reranker-4B` | Apache License 2.0 | [Hugging Face](https://huggingface.co/Qwen/Qwen3-Reranker-4B) |

No model weights, tokenizers, or inference API credentials are bundled in this repository. Refer to [Apache-2.0.txt](../THIRD_PARTY_LICENSES/Apache-2.0.txt) and the upstream model cards before distributing or deploying weights.
