# LoMeVQA: A Comprehensive Benchmark for Longitudinal Medical VQA

**Zhilin Wu, Zhangkai Ni, Chengmei Yang, Longzhen Yang, Yihang Liu, Ying Wen, and Lianghua He**

[[Paper](https://arxiv.org/abs/2607.27806)] · [[Code](https://github.com/pepperbubble/LoMeVQA)] · [[Dataset](https://huggingface.co/datasets/charl1ee/LoMeVQA)]

This is the official repository for **LoMeVQA**, a comprehensive benchmark for evaluating longitudinal medical visual question answering and temporal reasoning over medical images acquired across multiple patient visits.

## Abstract

In clinical practice, patients often undergo multiple imaging examinations over successive visits, yielding longitudinal data. Modeling such temporal information is crucial for reliable assessment of disease progression and treatment response. However, despite the rapid advancement of multimodal large language models (MLLMs), longitudinal medical visual reasoning remains largely underexplored.

To fill this gap, we propose **LoMeVQA**, a comprehensive benchmark consisting of **206K longitudinal visual question answering (VQA) pairs** for temporal medical image analysis. LoMeVQA covers five tasks: **progress classification, progress description, progress report generation, differential region grounding, and differential region description**.

To construct the dataset, we develop an automated pipeline that (1) organizes patient records chronologically, (2) extracts clinically meaningful entities via a medical knowledge graph, and (3) models their temporal evolution to guide large language models in generating high-quality longitudinal VQA pairs. Extensive evaluations demonstrate that both general-purpose and medical-domain MLLMs perform poorly on LoMeVQA, revealing substantial limitations in temporal reasoning.

To address these limitations, we introduce **MedLong-8B**, which achieves state-of-the-art performance across all tasks. Beyond benchmarking, we conduct detailed analyses that uncover key failure modes and shed light on how to improve longitudinal medical visual reasoning.

## Dataset

The LoMeVQA dataset is publicly available on Hugging Face:

🤗 **[LoMeVQA Dataset](https://huggingface.co/datasets/charl1ee/LoMeVQA)**

## Citation

If you find LoMeVQA useful in your research, please cite our paper:

```bibtex
@misc{wu2026lomevqacomprehensivebenchmarklongitudinal,
  title         = {LoMeVQA: A Comprehensive Benchmark for Longitudinal Medical VQA},
  author        = {Zhilin Wu and Zhangkai Ni and Chengmei Yang and Longzhen Yang and Yihang Liu and Ying Wen and Lianghua He},
  year          = {2026},
  eprint        = {2607.27806},
  archivePrefix = {arXiv},
  primaryClass  = {cs.CV},
  url           = {https://arxiv.org/abs/2607.27806}
}
```
