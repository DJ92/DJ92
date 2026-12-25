![Banner](assets/banner.jpeg)

# Dheeraj Joshi

Staff systems and machine learning engineer working on retrieval, ranking, recommendation, and GenAI systems.

This page is an index of my public code, system designs, and technical notes.

## Start Here

| Topic | Start with | Then read |
| --- | --- | --- |
| Agent workflows | [Sovereign Agent Platform](https://github.com/DJ92/genai/tree/main/sovereign-agent-platform) | [Tool Use](https://github.com/DJ92/ai-research-portfolio/tree/main/02-tool-use), [AI SDLC notes](https://dj92.github.io/interview-notes/notes/ai-sdlc/) |
| Retrieval and ranking | [Commerce Recommendation Stack design](https://github.com/DJ92/ml-system-design/blob/main/designs/02-commerce-recommendation-stack.md) | [Two-Tower Candidate Generation](https://github.com/DJ92/applied-ml/tree/main/recommendation-systems/01-two-tower-candidate-generation), [DCN-V2 Ranking](https://github.com/DJ92/applied-ml/tree/main/ranking-systems/01-dcnv2-commerce-ranking), [ONNX Latency Lab](https://github.com/DJ92/applied-ml/tree/main/serving-systems/01-onnx-latency-lab) |
| LLM foundations | [Transformer Architecture](https://github.com/DJ92/ai-research-portfolio/tree/main/09-transformer-architecture) | [Pre-Training](https://github.com/DJ92/ai-research-portfolio/tree/main/10-llm-pre-training), [Post-Training](https://github.com/DJ92/ai-research-portfolio/tree/main/11-post-training-methods), [Parameter-Efficient Tuning](https://github.com/DJ92/ai-research-portfolio/tree/main/12-parameter-efficient-tuning) |

## Selected Projects

### GenAI systems

- [Sovereign Agent Platform](https://github.com/DJ92/genai/tree/main/sovereign-agent-platform): small-model-first workflow platform with policy-gated tool use, ingestion, job orchestration, a golden-task evaluation harness, and a developer CLI. The model path is currently a deterministic stub.
- [Fine-Tuning + Retrieval Efficiency Lab](https://github.com/DJ92/genai/tree/main/fine-tuning/01-finetuning-retrieval-efficiency): LoRA-style query adaptation and retrieval indexes at 768, 384, and 256 dimensions, with tooling to compare quality, memory, and latency.

### Ranking, retrieval, and risk

- [Two-Tower Candidate Generation](https://github.com/DJ92/applied-ml/tree/main/recommendation-systems/01-two-tower-candidate-generation): embedding-based retrieval compared with popularity and matrix factorization baselines.
- [DCN-V2 Commerce Ranking](https://github.com/DJ92/applied-ml/tree/main/ranking-systems/01-dcnv2-commerce-ranking): deep ranking over sparse and dense features, with ablation and calibration analysis.
- [ONNX Low-Latency Serving Lab](https://github.com/DJ92/applied-ml/tree/main/serving-systems/01-onnx-latency-lab): PyTorch-to-ONNX export with a reproducible CPU benchmark. ONNX Runtime was 4-5x faster than eager PyTorch at one row and 1.3-1.4x at 512 (one thread, untrained weights).
- [Real-Time Payment Risk Decisioning](https://github.com/DJ92/applied-ml/tree/main/risk-systems/01-realtime-payment-risk-decisioning): event-time features, stream scoring, and approve, review, or decline thresholds on a PaySim-style dataset.

### System designs

- [News Feed Ranking](https://github.com/DJ92/ml-system-design/blob/main/designs/01-newsfeed-ranking.md): two-stage retrieval and ranking, designed for 100M+ DAU and a sub-100ms P99 target.
- [Commerce Recommendation Stack](https://github.com/DJ92/ml-system-design/blob/main/designs/02-commerce-recommendation-stack.md): candidate generation, ranking, online features, ONNX serving, and rollout in one design.

## Technical Notes

Published at [dj92.github.io/interview-notes](https://dj92.github.io/interview-notes/):

- [Transformer Architecture](https://dj92.github.io/interview-notes/notes/transformer-architecture/)
- [LLM Pre-training](https://dj92.github.io/interview-notes/notes/llm-pretraining/)
- [Alignment: RLHF vs DPO](https://dj92.github.io/interview-notes/notes/alignment-rlhf-dpo/)
- [LoRA and Quantization](https://dj92.github.io/interview-notes/notes/peft-lora-quantization/)
- [Long Context LLMs](https://dj92.github.io/interview-notes/notes/long-context-llms/)
- [ONNX Java Serving](https://dj92.github.io/interview-notes/notes/onnx-java-serving/)

## Repositories

| Repository | Contents |
| --- | --- |
| [genai](https://github.com/DJ92/genai) | GenAI platform and fine-tuning implementations |
| [applied-ml](https://github.com/DJ92/applied-ml) | Ranking, retrieval, serving, and payment-risk projects |
| [ai-research-portfolio](https://github.com/DJ92/ai-research-portfolio) | Transformer, training, evaluation, and agent implementations |
| [ml-system-design](https://github.com/DJ92/ml-system-design) | Written ML system designs |
| [interview-notes](https://github.com/DJ92/interview-notes) | Source for the technical notes site |

These are personal projects. Scale and latency figures in the designs are targets, not measured production results.
