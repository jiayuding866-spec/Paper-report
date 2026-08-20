# Paper Report · 论文精读笔记

个人论文精读仓库。按照统一的精读模板（背景 → 动机 → 方法 → 实验 → 消融实验 → 思考/评论）对经典与前沿论文进行深度阅读，**每篇论文一个独立的 Markdown 文件**，长期维护、持续更新。

## 目录结构

```
Paper-report/
├── README.md                        # 仓库说明与论文索引（本文件）
├── template.md                      # 精读模板（后续论文沿用）
└── papers/                          # 论文精读笔记
    ├── 01-VGG-ICLR2015.md           # Very Deep Convolutional Networks for Large-Scale Image Recognition
    ├── 02-GoogLeNet-CVPR2015.md     # Going Deeper with Convolutions
    └── 03-ResNet-CVPR2016.md        # Deep Residual Learning for Image Recognition
```

## 论文索引

| # | 论文 | 会议/年份 | 核心思想 | 关键结果（ILSVRC top-5） | 笔记 |
|---|------|-----------|----------|--------------------------|------|
| 1 | VGG（Very Deep Convolutional Networks） | ICLR 2015 | 全部使用 3×3 小卷积核，把网络加深到 16–19 层 | 单模型 7.1%，双模型集成 6.8%（分类亚军、定位冠军） | [笔记](papers/01-VGG-ICLR2015.md) |
| 2 | GoogLeNet（Going Deeper with Convolutions） | CVPR 2015 | Inception 多分支并行 + 1×1 降维，22 层仅约 700 万参数 | 6.67%（分类冠军，7 模型集成） | [笔记](papers/02-GoogLeNet-CVPR2015.md) |
| 3 | ResNet（Deep Residual Learning） | CVPR 2016 | 残差学习（shortcut 恒等映射），训练 152 层超深网络 | 3.57%（分类冠军，6 模型集成）；另获检测、定位、COCO 冠军 | [笔记](papers/03-ResNet-CVPR2016.md) |

## 本批论文的内在脉络：一场关于「深度」的接力赛

这三篇论文是 2014–2015 年 ImageNet 竞赛的主线，共同回答了同一个问题：**如何让卷积神经网络更深、更强？**

1. **VGG**：证明「深度即性能」，用统一的 3×3 小卷积核规范堆叠到 19 层，但参数量（138M+）与显存开销巨大，且 19 层后出现收益饱和；
2. **GoogLeNet**：在严格控制计算量（约 1.5G 乘加）的前提下加深到 22 层——靠 Inception 模块内部的 1×1 降维把参数压到 VGG 的 1/20，证明「深」不一定要「重」；
3. **ResNet**：指出真正的瓶颈不是参数或计算，而是**优化**——普通网络加深会出现退化（degradation）问题，残差连接 \(y = F(x) + x\) 让 152 层网络可训练，把 top-5 错误率一次性压到 3.57%。

三者叠加构成现代骨干网络设计的基石：小卷积核（VGG）、多分支与 1×1 瓶颈（GoogLeNet）、残差连接（ResNet）至今仍是几乎所有视觉模型（乃至 Transformer、扩散模型）的标准组件。

## 精读模板

每篇笔记严格覆盖以下章节（详见 [template.md](template.md)）：

0. 论文链接 / 代码链接 / 作者信息
1. **背景**：研究领域、问题定义、相关工作
2. **动机**：研究问题、贡献、实际应用
3. **方法**：模型/算法/框架、假设与前提、创新点
4. **实验**：数据集、实验设置、结果与分析、比较基准
5. **消融实验**：实验设计、消融结果、启示
6. **思考 / 评论**：优缺点、局限性、未来方向、实际意义与潜力
