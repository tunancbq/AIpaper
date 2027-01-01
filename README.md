# AIGC深一度 · AI 论文与技术解读

从一把可以拉开的椅子，到一本长文档里差点漏掉的车票，这里记录「AIGC深一度」做技术解读时追问的问题。每篇都给出论文或官方资料入口，方便你对照方法、实验条件和结论。

[按主题找笔记](./notes/README.md) · [查阅论文 PDF](./论文PDF合集/README.md) · [推荐论文或纠错](./CONTRIBUTING.md)

## 从一个问题开始

| 如果你想弄清楚…… | 建议先看 | 再看 |
| --- | --- | --- |
| 猜对了波斯猫，为什么兔子也在前五？ | [ImageNet 重赛里的复核规则](./notes/vision/imagenet-rematch.md) | [Linear Indexer 的候选重排](./notes/inference/linear-indexer.md) |
| 预测下一个词元，为什么会学到棋盘状态？ | [钥匙在谁手里](./notes/language/next-token.md) | [线性表征的起源](./notes/language/linear-representations.md) |
| 读长文档时怎样少算，又尽量不漏证据？ | [Linear Indexer 的 64 次点积](./notes/inference/linear-indexer.md) | [推理时怎样分配计算预算](./notes/inference/scaling.md) |
| 生成一段视频之后，程序怎么知道世界变了？ | [World2Code 里的椅子](./notes/world/world2code.md) | [SCAPE 里的蓝门](./notes/world/scape.md) |
| AI 一边说话或操作电脑，一边还能听你纠正吗？ | [Gemini 的全双工对话](./notes/multimodal/duplex.md) | [Skydive 的点击响应](./notes/agents/skydive.md) |
| 仿真分数涨了，实际能力提高了多少？ | [DangerWorld 的行驶进度](./notes/world/dangerworld.md) | [人形机器人拖地时的步态](./notes/embodied/hmh.md) |
| AI 能看懂一段视频，能否跟上正在发生的变化？ | [InternVideo2 的多模态训练](./notes/multimodal/internvideo2.md) | [边听边看时的测试方法](./notes/multimodal/duplex.md) |

研究方法专题 · [为什么做 20 次检验，至少误报一次的概率可能达到 64%？从 Holm 校正看近十万份 ICLR 投稿](./notes/evaluation/holm.md)

## 本期细读 · 把椅子拉开以后

[World2Code 论文图 1](https://arxiv.org/abs/2612.41084) 里，客人把一把椅子拉出 34 厘米，绕到前面坐下。几秒钟前，程序还没有为这家咖啡馆建好内部模型。

要判断系统记住了什么，可以多问一句。再进门时，角色能否从椅子原来占着的位置走过去？这个问题把画面连贯、物体位置和碰撞规则分开了。[阅读完整拆解 →](./notes/world/world2code.md)

## 资料怎么读

- **核对数字**　先看测试对象、分母和硬件条件。文中的论文结果来自作者实验，产品性能来自厂商公开测试，教学算例和建议测试会单独说明。
- **寻找原文**　新笔记在文末列出原始资料。2024 年收集的 24 份 PDF 保留原路径，可按研究方向从[论文索引](./论文PDF合集/README.md)进入。
- **追踪更正**　如发现图表、版本或计算有误，欢迎附上原始出处和对应位置。修订记录可在[提交历史](https://github.com/tunancbq/AIpaper/commits/main/)查看。
