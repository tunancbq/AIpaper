# 技术笔记

[返回首页](../README.md) · [2024 年论文 PDF 索引](../论文PDF合集/README.md)

## 大模型原理

- [下一个词元与棋盘状态](./language/next-token.md)　从钥匙交接到 Othello，区分线性读出和因果干预。
- [线性表征的起源](./language/linear-representations.md)　2024 年旧文。潜在变量、优化偏差与概念方向。

## 推理与计算效率

- [Linear Indexer](./inference/linear-indexer.md)　用两个候选键算一遍整流前后的排名，区分名单召回、注意力权重和首词延迟。
- [Inference Scaling](./inference/scaling.md)　把提前淘汰的解题路径也计入总成本。

## 世界模型与自动驾驶

- [World2Code](./world/world2code.md)　从视频重建可操作的物体和持久状态。
- [LingBot-World 与 SCAPE](./world/scape.md)　从视频读取地标，用条件控制故事转场。
- [DangerWorld](./world/dangerworld.md)　从生成的危险场景找到更安全的驾驶轨迹。

## 计算机视觉

- [ImageNet 重赛：认波斯猫，为什么要看兔子的分数？](./vision/imagenet-rematch.md)　从费舍尔向量到候选复核，用逐图预测记录区分共同上榜和真正认错。

## 多模态与实时交互

- [InternVideo2](./multimodal/internvideo2.md)　2024 年旧文。视频基础模型的三个训练阶段。
- [Gemini Live Duplex 1](./multimodal/duplex.md)　区分附和、打断与无声的画面变化。

## 智能体与具身智能

- [OpenAI Skydive](./agents/skydive.md)　比较一次点击和一项完整桌面任务的耗时。
- [Human, Meta-Human, Humanoid](./embodied/hmh.md)　从单目录像恢复接触关系，检查全身动作质量。

## 研究方法与评测

- [Holm 校正与 ICLR 投稿](./evaluation/holm.md)　多重检验的手算例子，以及共同引用能提供什么证据。
