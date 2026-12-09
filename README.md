# ViCo-SAM3

**Vision-Conditioned Alignment for Open-Vocabulary Camouflaged Object Segmentation**

Qiangqiang Zhou, Wenjun Tang, Yong Chen, Dandan Zhu, and Jiawei Xu

[Paper (arXiv:2609.15418)](https://arxiv.org/abs/2609.15418) · [PDF](https://arxiv.org/pdf/2609.15418) · [OVCamo benchmark](https://github.com/lartpang/OVCamo)

## Overview

ViCo-SAM3 takes an image and a text prompt and predicts a pixel-level mask for the requested camouflaged object. Built on SAM3, it adapts text features to the visual context of each image while keeping the pretrained text encoder frozen.

On the OVCamo test split of **3,770 images across 61 categories unseen during task training**, ViCo-SAM3 achieves **0.773 class-aware IoU (cIoU)** and leads all six metrics among the methods compared in the paper.

## Method

- **ViCo (Vision-Conditioned module)** aggregates global image context through attention pooling, then uses a learned gate to add an image-specific residual to the text embedding.
- **ViCoBind (Vision-Conditioned Cross-modal Binding)** uses positional cues and bidirectional cross-attention to exchange information between visual and text features. The fused representation is passed to the SAM3 decoder for mask prediction.

![ViCo-SAM3 architecture showing the SAM3 encoders, ViCo, ViCoBind, and the decoder](assets/fig2-architecture.png)

*Figure 2 from the paper. ViCo adapts text features to the input image and ViCoBind aligns visual and textual features before decoding.*

## Qualitative results

![OVCamo examples comparing segmentation masks from OVCoser and ViCo-SAM3](assets/fig3-segmentation-results.png)

*Figure 3 from the paper. Each column shows an input image, the ground-truth mask (GT), and the predictions from OVCoser and ViCo-SAM3.*

<details>
<summary>Text encoder comparisons and response heatmaps</summary>

![Input images, ground-truth masks, and predictions for three text adaptation strategies](assets/fig1-text-adaptation.png)

*Figure 1 from the paper. From left to right are the input, ground truth, frozen text encoder, fine-tuned text encoder, and ViCo-SAM3.*

![Response heatmaps for a frozen text encoder, a fine-tuned text encoder, and ViCo-SAM3](assets/fig4-response-heatmaps.png)

*Figure 4 from the paper. The last three columns show the response heatmaps for the same text adaptation strategies.*

</details>

## OVCamo results

Selected comparisons from Table 1 of the paper. Both SAM3 and ViCo-SAM3 use CamoPrompts in this comparison.

| Method | cS<sub>m</sub> ↑ | cF<sub>ω</sub> ↑ | cMAE ↓ | cF<sub>m</sub> ↑ | cE<sub>m</sub> ↑ | cIoU ↑ |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| OVCoser | 0.579 | 0.490 | 0.336 | 0.520 | 0.616 | 0.443 |
| BaCLIP | 0.589 | 0.540 | 0.327 | 0.559 | 0.640 | 0.488 |
| SAM3 (zero-shot on OVCamo) | 0.735 | 0.592 | 0.086 | 0.605 | 0.786 | 0.552 |
| **ViCo-SAM3** | **0.889** | **0.838** | **0.015** | **0.859** | **0.947** | **0.773** |

### Component ablation

Selected runs from Table 2. The SAM3 baseline in this experiment trains the decoder with both encoders frozen.

| Configuration | cIoU ↑ |
| :--- | ---: |
| SAM3 baseline | 0.586 |
| Fine-tuned text encoder | 0.695 |
| ViCo | 0.767 |
| ViCo + ViCoBind | **0.773** |

[Full comparison and ablation tables](https://arxiv.org/pdf/2609.15418#page=4)

## Training setup

| Setting | Reported value |
| :--- | :--- |
| Framework | PyTorch |
| Hardware | One NVIDIA GeForce RTX 4090 |
| Input resolution | 384 × 384 |
| Optimizer | AdamW |
| Initial learning rate | `3e-5` |
| Batch size | 4 |
| Training duration | 30 epochs |
| Loss | Binary cross-entropy + weighted IoU |

Dataset downloads and split instructions are available from the [OVCamo repository](https://github.com/lartpang/OVCamo). The base model and its checkpoints are documented in the [SAM 3 repository](https://github.com/facebookresearch/sam3).

## Citation

```bibtex
@article{zhou2026vicosam3,
  title   = {{ViCo-SAM3}: Vision-Conditioned Alignment for Open-Vocabulary Camouflaged Object Segmentation},
  author  = {Zhou, Qiangqiang and Tang, Wenjun and Chen, Yong and Zhu, Dandan and Xu, Jiawei},
  journal = {arXiv preprint arXiv:2609.15418},
  year    = {2026},
  doi     = {10.48550/arXiv.2609.15418},
  url     = {https://arxiv.org/abs/2609.15418}
}
```

