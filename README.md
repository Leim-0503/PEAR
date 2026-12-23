# PEAR
**Point–Edge Visual Alignment and Ring Reconstruction for High-Precision Building Polygon Extraction from Remote Sensing Imagery**

Jinlong Hu · Zhiqi Xia · Yi Zhang · Tao Zhang · Yikang Zhou · Shunping Ji

[Results](#benchmark-results) · [Visual comparisons](#visual-comparisons) · [Model weights](#model-weights) · [中文简介](#中文简介)

![Corner drift, shortcuts across recesses, and short-edge ordering errors before and after refinement](figures/geometry.png)

A polygon can overlap a roof closely and still cross itself. On WHU Aerial, among matched predictions with IoU ≥ 0.90, the invalid polygon rate falls from **18.18%** with P2PFormer to **7.26%** with PEAR. The examples above show three ways the boundary can go wrong, even when the building is detected.

## How PEAR reconstructs a footprint

![PEAR architecture with high-resolution detection, point–edge visual alignment and ring assembly](figures/architecture.png)

1. **Locate corners.** Sample high-resolution features around each predicted corner to correct its location.
2. **Choose a successor.** Compare features along each candidate segment and across its two sides. A segment spanning a recess may form a valid ring while erasing part of the building outline.
3. **Close the ring.** Match directed edges and merge cycles. If the assembled ring fails the validity check, recover the vertex sequence with coarse-to-fine ordering.

<details><summary>See the three mechanisms on individual buildings</summary>

![Local corner refinement, visual successor scoring and coarse-to-fine ordering](figures/mechanisms.png)

</details>

## Benchmark results

All models below use ResNet-50. Each cell shows **P2PFormer → PEAR** under the local evaluation protocol. AP and AP90 are reported on a 0–100 scale. IPR counts invalid outer rings among all raw predictions, including unmatched detections.

| Test set | Polygon AP ↑ | AP90 ↑ | IPR (%) ↓ | Latency (ms/image) ↓ |
|:--|--:|--:|--:|--:|
| WHU Aerial | 72.39 → **75.02** | 43.99 → **53.23** | 19.61 → **7.04** | 154.2 → 199.8 |
| WHU-Mix Test-I | 60.55 → **63.05** | 21.64 → **26.21** | 20.90 → **6.73** | 98.6 → 166.0 |
| WHU-Mix Test-II | 50.43 → **52.21** | 15.70 → **18.20** | 22.40 → **8.13** | 101.2 → 169.5 |
| SpaceNet 2 Las Vegas | 58.84 → **60.74** | 10.18 → **11.86** | 10.80 → **4.41** | 142.3 → 177.0 |

Across the four splits, mean Polygon AP improves by **2.20 points** and mean IPR falls from **18.43% to 6.58%**. Each split carries equal weight. Latency includes polygon assembly on one RTX 3090 at batch size 1, excluding disk I/O. PEAR predicts one exterior ring per instance and does not model interior holes.

## Visual comparisons

![Seven WHU-Mix examples comparing ground truth, HiSup, SAMPolyBuild-auto, GCP, LineFormer, P2PFormer and PEAR](figures/whu-mix.jpg)

Rows **a–e** show WHU-Mix Test-I and **f–g** show Test-II. Yellow marks reference boundaries, teal marks valid predictions and red marks invalid predictions. The number below each prediction is its IoU with the target building. These are selected examples. [Open the full-resolution comparison](figures/whu-mix.jpg).

## Model weights

[Download the v1.0 release](https://github.com/Leim-0503/PEAR/releases/tag/v1.0) · [SHA-256 checksums](SHA256SUMS)

| Dataset | Epoch | Tensor-only weights |
|:--|--:|:--|
| WHU Aerial | 50 | [PEAR-WHU-Aerial.safetensors](https://github.com/Leim-0503/PEAR/releases/download/v1.0/PEAR-WHU-Aerial.safetensors) |
| WHU-Mix (both splits) | 24 | [PEAR-WHU-Mix.safetensors](https://github.com/Leim-0503/PEAR/releases/download/v1.0/PEAR-WHU-Mix.safetensors) |
| SpaceNet 2 Las Vegas | 50 | [PEAR-SpaceNet2-Vegas.safetensors](https://github.com/Leim-0503/PEAR/releases/download/v1.0/PEAR-SpaceNet2-Vegas.safetensors) |

Each file contains 615 tensors verified against the corresponding evaluated checkpoint. The weights require a compatible PEAR implementation. Training and inference code remain private.

## 中文简介

PEAR 从高分辨率遥感影像中直接提取建筑多边形。模型利用局部影像特征修正角点位置，沿候选边及其法向两侧采样，判断相邻角点之间的连线是否贴合真实边界，最后通过有向图匹配与粗细两级排序重建闭合外环。

在四个测试划分上，PEAR 相对 P2PFormer 的平均多边形 AP 提升 2.20 个百分点，平均非法多边形率从 18.43% 降至 6.58%。本仓库提供论文图示、评测结果和模型权重。训练与推理源码不公开。
