### Hi, I'm Nhan Vu 👋

I'm an AI engineer in Ho Chi Minh City with a background in math. At work I build LLM agents and retrieval systems that run in production. At university, where I'm doing an M.Sc. in Data Science at HCMUS, I research how to make vision transformers and retrievers cheaper without making them worse.

- 🔨 Most of my days go into multi-agent systems: MCP tool servers, hybrid RAG, and trimming context so agents cost less and call the right tool.
- 🔬 On the research side, I work on sparse attention, RL post-training for self-supervised ViTs, and distilling big-model agents into small ones.
- 📟 I like it when models fit on small hardware, like a fall detector that runs on 2 CPU cores.
- 🌱 Currently learning: efficient LLM inference and the optimization math behind it.

Here's what I've built lately:

🦖 [**Dr. DINO**](https://github.com/nhanvu10092001/DINOv1): label-free RL post-training (Dr. GRPO) for DINO. It improves VOC2012 policy mIoU by 10.12% with zero extra parameters and trains in under 3 GB of VRAM. Built with teammates, and comes with a paper and slides.

⚡ [**Sparse DINOv3**](https://github.com/nhanvu10092001/dinov3): each query attends to ~23 tokens instead of 201, segmentation quality is almost the same as dense, and a layer runs 14× faster on 10k×10k images.

🕸️ [**graph_rag**](https://github.com/nhanvu10092001/graph_rag): we taught a 0.6B model to explore knowledge graphs like Gemini does (ARK + QLoRA). It answers in ~0.3 s instead of ~4.8 s.

💬 [**chatbot**](https://github.com/nhanvu10092001/chatbot): my full-stack playground for RAG and agents, with hybrid search, OCR ingestion, voice, CLIP search, MCP tools and Langfuse tracing.

🚨 [**Anomaly-detection**](https://github.com/nhanvu10092001/Anomaly-detection): real-time multi-person fall detection with an INT8 cascade on edge devices. The fall classifier is 94.7 KB.

📈 [**change_point_dec**](https://github.com/nhanvu10092001/change_point_dec): a reimplementation of *Automatic change-point detection via deep learning*, from paper to reproducible code.

I'm best reached via [email](mailto:nhanvu10092001@gmail.com) or [LinkedIn](https://linkedin.com/in/nhanvu1009). I'm always happy to talk about agents, retrieval, or anything where the math actually matters.
