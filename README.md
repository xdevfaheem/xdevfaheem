I build multi-agent workflows, AI agents, real-time voice systems, RAG pipelines, and multi-tenant Python backends, APIs and stuff. On the side I tinker with my linux system, tools, low-level computing, and build my own voice and SaaS tooling.

## Side projects which survived

- **[P.R.I.M.E.](https://github.com/xdevfaheem/prime)**: Always-on personal voice assistant which lives on my server over WebRTC. Any thin client (browser, Python script, ESP32-S3) just streams mic audio up and plays PCM back. Async bounded-queue pipeline with `ai-coustics` noise suppression/VAD, `smart-turn` v3.2 ONNX, race-free STT commit, clean barge-ins, 20 ms RTP pacing, `mem0` memory, and MCP tools. Got median EOU latency down from `3.29 s` to `1.73 s` (−48%, p95 −61%), `127 ms` p50 TTS TTFB, and `3 ms` p50 STT wait after turn end.
- **[saas-base](https://github.com/xdevfaheem/saas-base)**: FastAPI + SvelteKit SaaS boilerplate with auth, billing, db, blob storage, payments, admin ui, performance monitoring (sentry) and Docker deploy setup. I made it, so i can reuse it for B2C/B2B apps, i build (in future). 
- **[Briefr](https://briefrr.pages.dev/)** *(in progress)*: Personalized briefing app built on `saas-base`. Tell it what you care about in plain English and get one clean brief on your schedule (Exa search, LLM query rewriting, URL dedup, Resend email digest).

## Open source & older stuff

- **[chunkifyr](https://github.com/xdevfaheem/chunkifyr)** ([PyPI](https://pypi.org/project/chunkifyr/)): Text chunking library for RAG (semantic, cluster, syntactic, and LLM-based chunkers) covering PDF, DOCX, TXT, and web pages.
- **[text_embedder](https://github.com/xdevfaheem/text_embedder)** ([PyPI](https://pypi.org/project/text-embedder/)): Wrapper around Hugging Face embedding models with 6 pooling modes, 4 similarity metrics, and int8/4-bit/binary quantization (including auto mixed-precision).
- **[Transformers](https://github.com/xdevfaheem/Transformers)**: PyTorch implementation of the Transformer architecture from scratch (*Attention Is All You Need*).
- **[LMBuilder](https://github.com/xdevfaheem/LMBuilder)** *(on hold)*: Earlier library for building and pre-training custom LLMs (configurable architectures, dataset prep, logging, checkpointing).

## Courses

- Natural Language Processing Specialization — DeepLearning.AI (Coursera, 2023)
- Machine Learning Specialization — DeepLearning.AI & Stanford Online (Coursera, 2022)
- Certificates are in [`certs/`](https://github.com/xdevfaheem/xdevfaheem/tree/main/certs)

## Say hi

- Email: [xdevfaheem@gmail.com](mailto:xdevfaheem@gmail.com)
- LinkedIn: [linkedin.com/in/xdevfaheem](https://www.linkedin.com/in/xdevfaheem)
