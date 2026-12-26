![Banner](assets/banner.jpeg)

# Dheeraj Joshi

Staff machine learning engineer in digital advertising, specializing in large-scale personalization, ranking, and low-latency serving. I also work on agentic AI systems and open-source LLMs.

I have designed and built systems that serve millions of users. The work here is personal: code, system designs, and notes that show how I approach the same kinds of problems. [Homepage](https://dj92.github.io/)

## Featured Results

**The loss mattered more than the model.** I compared seven retrieval models on real shopping clicks, predicting the next item from a catalog of 17,870:

| Model | Right item in the top 100 |
| --- | --- |
| Two-tower, binary loss without a temperature | 14.4% |
| Popularity | 40.4% |
| Item co-occurrence | 82.3% |
| Two-tower, softmax loss with logQ correction | 83.7% |

Both two-tower rows use the same network. The best one beat co-occurrence by only 1.4 points, and co-occurrence was faster to train and to serve. [Method, limits, and raw data](https://github.com/DJ92/applied-ml/tree/main/recommendation-systems/01-two-tower-candidate-generation#results)

**Why ONNX Runtime beats PyTorch on small batches.** I benchmarked a DCN-V2 ranking model on one CPU thread:

| Rows per call | ONNX Runtime vs eager PyTorch |
| --- | --- |
| 1 | 4-5x faster |
| 512 | 1.3-1.4x faster |

About 77% of PyTorch's one-row latency was fixed per-call overhead, so the gain depends on the batch size you serve. The model had untrained weights, so this measures latency only. [Method, limits, and raw data](https://github.com/DJ92/applied-ml/tree/main/serving-systems/01-onnx-latency-lab#results)

## Where to Look

| Area | Code | Design and notes |
| --- | --- | --- |
| Retrieval and ranking | [Two-Tower Retrieval](https://github.com/DJ92/applied-ml/tree/main/recommendation-systems/01-two-tower-candidate-generation), [DCN-V2 Ranking](https://github.com/DJ92/applied-ml/tree/main/ranking-systems/01-dcnv2-commerce-ranking) | [Commerce Recommendation Stack](https://github.com/DJ92/ml-system-design/blob/main/designs/02-commerce-recommendation-stack.md), [News Feed Ranking](https://github.com/DJ92/ml-system-design/blob/main/designs/01-newsfeed-ranking.md), [Two-Tower Retrieval note](https://dj92.github.io/tech-notes/notes/two-tower-retrieval/) |
| Low-latency serving | [ONNX Latency Lab](https://github.com/DJ92/applied-ml/tree/main/serving-systems/01-onnx-latency-lab) | [ONNX vs PyTorch Latency](https://dj92.github.io/tech-notes/notes/onnx-vs-pytorch-latency/), [ONNX Java Serving](https://dj92.github.io/tech-notes/notes/onnx-java-serving/) |
| Agent platforms | [Sovereign Agent Platform](https://github.com/DJ92/genai/tree/main/sovereign-agent-platform), [Tool Use](https://github.com/DJ92/ai-research-portfolio/tree/main/02-tool-use) | [AI SDLC](https://dj92.github.io/tech-notes/notes/ai-sdlc/) |
| LLM training and alignment | [Transformer](https://github.com/DJ92/ai-research-portfolio/tree/main/09-transformer-architecture), [Pre-Training](https://github.com/DJ92/ai-research-portfolio/tree/main/10-llm-pre-training), [SFT and DPO](https://github.com/DJ92/ai-research-portfolio/tree/main/11-post-training-methods), [LoRA](https://github.com/DJ92/ai-research-portfolio/tree/main/12-parameter-efficient-tuning) | [RLHF vs DPO](https://dj92.github.io/tech-notes/notes/alignment-rlhf-dpo/), [LoRA and Quantization](https://dj92.github.io/tech-notes/notes/peft-lora-quantization/) |
| Evaluation and safety | [Prompt Injection Detector](https://github.com/DJ92/ai-research-portfolio/tree/main/05-agent-safety) | [LLM Evaluation](https://dj92.github.io/tech-notes/notes/llm-evaluation/) |

## Selected Projects

### GenAI systems

- [Sovereign Agent Platform](https://github.com/DJ92/genai/tree/main/sovereign-agent-platform): small-model-first workflow platform with policy-gated tool use, ingestion, job orchestration, a golden-task evaluation harness, and a developer CLI. The model path is currently a deterministic stub.
- [Fine-Tuning + Retrieval Efficiency Lab](https://github.com/DJ92/genai/tree/main/fine-tuning/01-finetuning-retrieval-efficiency): LoRA-style query adaptation and retrieval indexes at 768, 384, and 256 dimensions, with tooling to compare quality, memory, and latency.

### Ranking, retrieval, and risk

- [Two-Tower Candidate Generation](https://github.com/DJ92/applied-ml/tree/main/recommendation-systems/01-two-tower-candidate-generation): next-click retrieval on real shopping sessions, compared with popularity, matrix factorization, and item co-occurrence.
- [DCN-V2 Commerce Ranking](https://github.com/DJ92/applied-ml/tree/main/ranking-systems/01-dcnv2-commerce-ranking): deep ranking over sparse and dense features, with ablation and calibration analysis.
- [ONNX Low-Latency Serving Lab](https://github.com/DJ92/applied-ml/tree/main/serving-systems/01-onnx-latency-lab): PyTorch-to-ONNX export, a reproducible CPU benchmark, and a scoring path with a mock feature store.
- [Real-Time Payment Risk Decisioning](https://github.com/DJ92/applied-ml/tree/main/risk-systems/01-realtime-payment-risk-decisioning): event-time features, stream scoring, and approve, review, or decline thresholds on a PaySim-style dataset.

## Repositories

| Repository | Contents |
| --- | --- |
| [genai](https://github.com/DJ92/genai) | GenAI platform and fine-tuning implementations |
| [applied-ml](https://github.com/DJ92/applied-ml) | Ranking, retrieval, serving, and payment-risk projects |
| [ai-research-portfolio](https://github.com/DJ92/ai-research-portfolio) | Transformer, training, evaluation, and agent implementations |
| [ml-system-design](https://github.com/DJ92/ml-system-design) | Written ML system designs |
| [tech-notes](https://github.com/DJ92/tech-notes) | Source for my [technical notes site](https://dj92.github.io/tech-notes/) |
