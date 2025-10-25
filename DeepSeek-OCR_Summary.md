# DeepSeek-OCR: Contexts Optical Compression  
### Summary and Review  
**Authors:** Haoran Wei, Yaofeng Sun, Yukun Li  
**Institution:** DeepSeek-AI  
**Date:** October 2025  
**Source:** [arXiv:2510.18234v1](https://arxiv.org/abs/2510.18234v1)

---

## 🧠 English Summary

### 1. Background & Motivation
Large Language Models (LLMs) struggle with *long-context processing* because computational cost grows quadratically with sequence length.  
The DeepSeek-OCR project explores an innovative idea: **using visual modality (images) to compress text information**, transforming text into 2D optical representations (“vision tokens”) that can encode long contexts efficiently.

This “optical compression” leverages OCR as a testbed — turning text into images (compression) and decoding it back (decompression).

---

### 2. Architecture Overview
DeepSeek-OCR combines:
- **DeepEncoder (≈380M parameters)**: compresses images into vision tokens.
- **DeepSeek3B-MoE-A570M (decoder)**: reconstructs the textual output.

**DeepEncoder** integrates:
- *SAM-base (80M)* for local window attention.
- *CLIP-large (300M)* for global attention.
- *16× convolutional compressor* for reducing tokens before decoding.

It supports multiple resolutions:
- Tiny (64 tokens, 512×512)
- Small (100 tokens, 640×640)
- Base (256 tokens, 1024×1024)
- Large (400 tokens, 1280×1280)
- Gundam mode (multi-view fusion for ultra-high resolution).

---

### 3. Training and Data
The model is trained using a **multi-stage pipeline**:
1. Train *DeepEncoder* with OCR and general vision data.
2. Train *DeepSeek-OCR* (encoder + decoder) jointly.

**Datasets include:**
- **OCR 1.0**: 30M PDFs, 10M scene OCR samples.
- **OCR 2.0**: 10M charts, 5M chemical formulas, 1M geometry data.
- **General vision**: 20% of total data (captioning, detection, grounding).
- **Text-only**: 10% of data for preserving linguistic ability.

---

### 4. Key Results

#### 📊 Compression Performance (Fox benchmark)
| Compression Ratio | Accuracy |
|--------------------|-----------|
| <10× | ~97% |
| 10–12× | ~90% |
| 20× | ~60% |

DeepSeek-OCR achieves **10× optical text compression** with minimal accuracy loss.

#### 📈 OCR Practical Results (OmniDocBench)
- Outperforms GOT-OCR2.0 using only 100 vision tokens.
- Outperforms MinerU2.0 (needs 7000+ tokens) with only 800 tokens.
- Capable of processing 200k+ pages/day on a single A100 GPU.

---

### 5. Qualitative Capabilities
DeepSeek-OCR supports:
- **Deep parsing**: structured data extraction from charts, geometry, chemical formulas.
- **Multilingual recognition**: ~100 languages supported.
- **General visual understanding**: object detection, captioning, grounding.

---

### 6. Discussion & Insights
The paper draws an analogy between **optical compression** and **human memory decay**:
older information can be visually “blurred” (compressed) to simulate *forgetting* while maintaining detail for recent contexts.

This approach could enable:
- Efficient long-context LLMs.
- Theoretically infinite memory with hierarchical token compression.

---

### 7. Conclusion
DeepSeek-OCR demonstrates that:
- Visual encoding can achieve **7–20× context compression**.
- OCR can act as a scalable bridge between text and vision for efficient long-context understanding.
- The technique opens pathways for *memory optimization, historical compression,* and *multi-modal reasoning.*

---

## 🔍 Critical Review

**Strengths:**
- Innovative concept linking OCR to long-context compression.
- Strong empirical results with high efficiency.
- Scalable training pipeline and public availability.

**Limitations:**
- Focused mainly on OCR; full generalization to arbitrary text-to-vision compression not yet proven.
- Limited analysis of semantic degradation at high compression ratios.
- Dependence on large GPU resources for production-scale training.

**Future Directions:**
- Integrating optical compression directly into LLM training loops.
- Studying semantic loss vs. compression ratio trade-offs.
- Applying optical compression to conversational memory or multimodal agents.

---

## 🀄 中文总结

### 1. 背景与动机
大型语言模型（LLMs）在处理长上下文时计算量随序列长度平方增长。  
**DeepSeek-OCR** 提出一种新思路：利用**视觉模态（图像）进行文本压缩**，通过“光学映射”将文本转换为二维视觉标记，实现高效的上下文编码。

这种“光学压缩”以 OCR（光学字符识别）为实验平台，通过图像压缩与文本解码实现双向映射。

---

### 2. 模型架构
模型由两部分组成：
- **DeepEncoder**：负责图像特征提取与压缩；
- **DeepSeek3B-MoE-A570M**：作为解码器重建文本。

DeepEncoder 由以下模块组成：
- SAM-base 局部注意力；
- CLIP-large 全局注意力；
- 16× 卷积压缩模块。

支持多种分辨率模式（Tiny/Small/Base/Large/Gundam）。

---

### 3. 数据与训练
训练采用两阶段：
1. 预训练 DeepEncoder；
2. 联合训练完整 DeepSeek-OCR。

数据来源：
- OCR 1.0：3000 万页 PDF；
- OCR 2.0：图表、化学式、几何图形；
- 通用视觉任务：20%；
- 纯文本任务：10%。

---

### 4. 实验结果

#### 🔹 压缩性能（Fox 数据集）
- 10× 压缩下准确率达 **97%**；
- 20× 压缩仍保留 **60%** 准确率；
- 验证“视觉压缩”在信息保持上的潜力。

#### 🔹 OCR 实际表现（OmniDocBench）
- 仅用 100 个视觉标记超越 GOT-OCR2.0；
- 以 <800 个标记超越 MinerU2.0（需7000+）；
- 单卡（A100）每日可生成 20 万页训练数据。

---

### 5. 主要功能
- **深层解析（Deep Parsing）**：解析图表、化学式、几何图；
- **多语言识别**：支持约100种语言；
- **通用视觉理解**：图像描述、检测、定位。

---

### 6. 讨论与启示
作者将“光学压缩”类比为**人类记忆衰退机制**：  
旧信息通过分辨率降低实现“遗忘”，新信息保持清晰。

这一机制为：
- 超长上下文模型；
- 视觉化记忆优化；
- 高效多模态理解  
提供了新方向。

---

### 7. 结论
DeepSeek-OCR 证明：
- 视觉模态可实现 **7–20 倍上下文压缩**；
- 模型具备极高的效率与可扩展性；
- “光学上下文压缩”是一条值得深入探索的新路径。

---

### ✳️ 总体评价
| 优势 | 局限 |
|------|------|
| 创新性强，首次提出“上下文光学压缩”概念 | 仅在OCR任务上验证，泛化仍待测试 |
| 压缩性能显著，效率领先 | 语义损失评估不充分 |
| 工程实现完善，训练规模大 | 对硬件资源依赖较高 |

**未来方向：**
- 将光学压缩机制融入LLM记忆系统；
- 探索语义保真度与压缩比之间的平衡；
- 推动多模态长上下文推理的发展。

---

**Repository:** [github.com/deepseek-ai/DeepSeek-OCR](http://github.com/deepseek-ai/DeepSeek-OCR)
