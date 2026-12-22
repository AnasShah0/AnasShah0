## Hi, I'm Muhammad Anas Shah 👋

**Computer Vision & Machine Learning Engineer** · Karachi, Pakistan

I build real-time AI systems that run in production: multi-camera GPU video pipelines on NVIDIA DeepStream, detection and tracking, and LLM-based document processing. I also research model architectures, with two IEEE papers published.

- 🎥 Currently building the real-time AI surveillance analytics service for an enterprise video platform (Python · NVIDIA DeepStream · gRPC · Kafka)
- ⚡ Cut multi-camera inference from 7 minutes to 8–10 seconds across 177+ RTSP streams (~50x throughput)
- 🏭 Shipped 12+ production AI systems: ANPR, PPE and safety monitoring, face recognition, visual quality inspection
- 📄 2 IEEE papers at ICIC 2025 (published in IEEE Xplore)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-anas--shah-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/anas-shah)

---

### 🔬 Featured projects

| Project | What it is | Stack |
|---|---|---|
| [**gan-portraits-comics**](https://github.com/AnasShah0/gan-portraits-comics) | pix2pix photo → comic GAN at 512 px with a custom smile-preserving loss (−14% held-out error under hard lighting), plus StyleGAN2 painted portraits and a web app | PyTorch, GANs |
| [**urdu-gpt-from-scratch**](https://github.com/AnasShah0/urdu-gpt-from-scratch) | Character-level Urdu GPT: 60+ seeded ablations showed RoPE + RMSNorm reach lower val loss with 4x fewer parameters (10.8M → 2.7M); retrieval Q&A with a copy head | PyTorch, Transformers |
| [**TransNet-Model**](https://github.com/AnasShah0/TransNet-Model) | TransResNet, a hybrid ResNet + Transformer for skin lesion classification: 97.32% accuracy, 0.999 ROC-AUC on HAM10000 · [IEEE Xplore](https://ieeexplore.ieee.org/abstract/document/11413173/) | PyTorch |
| [**SVD-Compression**](https://github.com/AnasShah0/SVD-Compression) | Adaptive low-rank SVD compression of transformer KV caches: up to 95% memory reduction on GPT-2 models · [IEEE Xplore](https://ieeexplore.ieee.org/abstract/document/11413215/) | PyTorch, HF Transformers |
| [**real-estate-pdf-extraction**](https://github.com/AnasShah0/real-estate-pdf-extraction) | LLM pipeline that turns multi-page real-estate PDFs into structured JSON, with page selection and image filtering | FastAPI, OpenAI, Docker |
| [**ai-recruitment-system**](https://github.com/AnasShah0/ai-recruitment-system) | Resume screening, LLM-generated interview questions and live candidate evaluation from emotion and posture | Flask, OpenCV, OpenAI |

### 🛠️ Tech

**Computer vision:** YOLO (v5/v8/11), multi-object tracking, OCR / ANPR, face recognition, anomaly detection, GANs
**Deep learning:** PyTorch, TensorFlow, ONNX, TensorRT, quantization, transfer learning
**Video & GPU:** NVIDIA DeepStream, GStreamer, RTSP pipelines, CUDA inference
**LLMs:** LangChain, LangGraph, RAG, structured document extraction
**Systems:** gRPC, RabbitMQ, Kafka, Docker, Linux, multiprocessing, resilience patterns

### 📄 Publications (IEEE ICIC 2025)

- **TransResNet: Hybrid CNN-Transformer Architecture for Skin Lesion Classification** · [paper](https://ieeexplore.ieee.org/abstract/document/11413173/) · [code](https://github.com/AnasShah0/TransNet-Model)
- **Low-Rank SVD Compression for Memory-Efficient Transformer Attention Mechanisms** · [paper](https://ieeexplore.ieee.org/abstract/document/11413215/) · [code](https://github.com/AnasShah0/SVD-Compression)
- Dataset: [Balanced and Augmented HAM10000](https://doi.org/10.17632/hpcf9psdy7.1) (Mendeley Data, 2025)
