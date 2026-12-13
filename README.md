### Hi, I'm Nhan Vu 👋

**AI Engineer** · Multi-Agent Systems · LLM / RAG · Computer Vision · Ho Chi Minh City, Vietnam

I build production AI systems: LLM agents that call real tools, retrieval pipelines that keep answers grounded, and vision models that run on cheap hardware. I have 3+ years in industry and a background in mathematics. I'm currently doing a Master's in Data Science at the University of Science (VNU-HCM), where I work on self-supervised vision and efficient retrieval.

**What I work on**

- **Agents and tooling.** Multi-agent orchestration, MCP tool servers, and context and cost optimization for long-running agents.
- **Retrieval.** Hybrid RAG (pgvector, full-text search, reranking) and agentic Graph RAG over knowledge graphs.
- **Vision.** Detection, segmentation, video OCR and self-supervised ViTs, from research prototype to edge deployment.
- **Serving and MLOps.** vLLM, FastAPI, Kafka workers, Langfuse observability and evaluation, Airflow, Docker.

### Featured projects

| Project | What it is | Highlights |
|---|---|---|
| [**DINOv1**](https://github.com/nhanvu10092001/DINOv1) | *Dr. DINO*: label-free RL post-training (Dr. GRPO) for self-supervised ViTs. Team project with paper and slides. | +10.12% VOC2012 policy mIoU · 83.98% linear probe · 0% parameter overhead · < 3 GB VRAM |
| [**dinov3**](https://github.com/nhanvu10092001/dinov3) | Sparse DINOv3: sub-quadratic attention (region routing, learned indexers, Dynamic Top-*p*) for ViT-S/16 | ~23 instead of 201 keys per query · VOC mIoU 39.28% vs 39.47% dense · 14× faster per layer at 10k² |
| [**graph_rag**](https://github.com/nhanvu10092001/graph_rag) | Agentic knowledge-graph retrieval (ARK) distilled from Gemini into Qwen3-0.6B with QLoRA | ~0.3 s/query on ~1.2 GB VRAM vs ~4.8 s for the teacher · BM25 beats dense retrieval by +9.3 pts Hit@1 (STaRK-Amazon) |
| [**chatbot**](https://github.com/nhanvu10092001/chatbot) | Full-stack RAG and multi-agent assistant platform | Hybrid search + reranking, OCR ingestion, voice, CLIP search, MCP tools, Kafka workers, Langfuse tracing |
| [**Anomaly-detection**](https://github.com/nhanvu10092001/Anomaly-detection) | Real-time multi-person fall detection on edge devices (3-stage INT8 ONNX cascade) | Runs on 2 CPU cores / 2 GB RAM · 94.7 KB classifier at 99.87% F1 · 9-container stack |
| [**change_point_dec**](https://github.com/nhanvu10092001/change_point_dec) | PyTorch reimplementation of *Automatic change-point detection via deep learning* | Reproducible synthetic benchmarks + HASC human-activity data |

### Tech

Python · Go · SQL — PyTorch · OpenCV · Hugging Face · vLLM — Multi-agent orchestration · MCP · pgvector · Langfuse — FastAPI · Kafka · Redis · PostgreSQL · ClickHouse · Elasticsearch · Docker · Airflow · MLflow · AWS

### Education

- **M.Sc. Data Science**, University of Science, VNU-HCM *(2025 – present)*
- **B.Sc. Mathematics (Data Science)**, University of Science, VNU-HCM *(2019 – 2023)*
- TOEIC 4 Skills: 600 (L&R) · 400 (S&W)

### Contact

[LinkedIn](https://linkedin.com/in/nhanvu1009) · [nhanvu10092001@gmail.com](mailto:nhanvu10092001@gmail.com)
