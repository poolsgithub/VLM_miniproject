# Vision-Language Models — A Learning Journey from Scratch

A comprehensive exploration of modern Vision-Language Models (VLMs) through the implementation and evaluation of three different paradigms:

- **Generative Encoder-Decoder Models**
- **Instruction-Following Multimodal LLMs**
- **Contrastive Zero-Shot Models**

This project was built as a hands-on study of how images and language can be jointly understood using deep learning architectures.

---

# Models Implemented

## 1. CNN + Attention LSTM — Image Captioning

Implemented a classic encoder-decoder image captioning architecture using:

- ResNet50 as CNN encoder
- Bahdanau Attention mechanism
- LSTM decoder
- Beam Search inference

### Dataset
- Flickr8k

### Features
- Spatial attention over image regions
- Teacher forcing during training
- Beam search decoding
- Partial fine-tuning of ResNet50

### Concepts Explored
- Encoder-decoder architectures
- Attention mechanisms
- Sequence generation
- Captioning pipelines

---

## 2. LLaVA-1.5-7B — Visual Instruction Following

Explored modern multimodal instruction-following using:

- LLaVA-1.5-7B
- CLIP ViT-L/14 vision encoder
- Vicuna-7B language model
- 4-bit NF4 quantization

### Tasks Performed
- Single-step instruction following
- Multi-step reasoning
- Conditional instructions
- Structured JSON generation
- Negative constraints
- Role-based prompting

### Concepts Explored
- Multimodal LLMs
- Prompt engineering
- Instruction tuning
- Quantized inference
- Vision-language alignment

---

## 3. CLIP ViT-L/14 — Zero-Shot Vision-Language Learning

Implemented and evaluated CLIP for:

- Zero-shot classification
- Image-text similarity
- Caption retrieval
- Multiple-choice VQA
- CIFAR-10 benchmarking

### Features
- Prompt ensembling
- Contrastive learning
- Cosine similarity ranking
- Shared embedding space

### Results
- Achieved ~82% zero-shot accuracy on CIFAR-10 without fine-tuning.

### Concepts Explored
- Contrastive learning
- Zero-shot generalization
- Vision-language embeddings
- Prompt engineering

---

# Tech Stack

- Python
- PyTorch
- HuggingFace Transformers
- OpenCV
- torchvision
- bitsandbytes
- NumPy
- Matplotlib

---

# Key Learnings

- Attention mechanisms provide interpretable visual grounding.
- Large multimodal LLMs enable flexible instruction following.
- Contrastive learning enables powerful zero-shot generalization.
- Prompt engineering significantly impacts VLM performance.
- Quantization makes large models accessible on consumer GPUs.

---

# Comparative Overview

| Model | Paradigm | Main Task |
|---|---|---|
| CNN + Attention LSTM | Generative Encoder-Decoder | Image Captioning |
| LLaVA-1.5-7B | Multimodal LLM | Visual Instruction Following |
| CLIP ViT-L/14 | Contrastive Learning | Zero-Shot Classification |

---

# Future Improvements

- Fine-tune CLIP on domain-specific datasets
- Add Retrieval-Augmented Generation (RAG)
- Experiment with Qwen-VL and Florence-2
- Deploy as an interactive web application
- Explore multimodal agents

---

# References

- CLIP — OpenAI
- LLaVA — Large Language and Vision Assistant
- Bahdanau Attention Paper
- HuggingFace Transformers Documentation

---

# Author

Santhosh Balaji  - 231CS224 
Nishnath - 231CS260
B.Tech CSE — NIT Karnataka Surathkal
