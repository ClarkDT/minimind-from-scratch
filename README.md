# MiniMind From Scratch — 64M 参数从零训练实录

把一个 63.91M 参数的语言模型从随机权重开始，在一张消费级显卡上完整跑完
**预训练（Pretrain）→ 指令微调（SFT）** 两阶段的真实记录：训练配置、loss 曲线要点、
原始对话样本，以及两个阶段的权重文件。

> A complete from-scratch training run of a 63.91M-parameter LLM (pretrain + SFT)
> on a single RTX 4060 Ti, following the [MiniMind](https://github.com/jingyaogong/minimind)
> teaching project. Weights, logs and verbatim sample dialogues included — hallucinations
> and repetition loops left in, honestly.

## 这是什么 / What this is

- **模型**：MiniMind dense 架构，hidden size 768，8 层，**63.91M 参数**，从随机初始化开始训练
- **上游项目**：[jingyaogong/minimind](https://github.com/jingyaogong/minimind)（Apache 2.0）。
  本仓库只包含本次训练的产物（权重、日志、样本），模型代码与训练脚本请使用上游仓库。
- **定位**：教学 / 学习产物，不是可用产品。64M 参数的模型会幻觉、会复读，下面的样本如实展示。

## 训练配置 / Training setup

| | Pretrain | SFT |
|---|---|---|
| 数据 | `pretrain_t2t_mini.jsonl`（1.24 GB，约 127 万行） | `sft_t2t_mini.jsonl`（1.74 GB，约 90.6 万行） |
| 数据来源 | ModelScope `gongjy/minimind_dataset`（mini 集） | 同左 |
| 步数 | 39,695 steps（1 epoch） | 56,608 steps（1 epoch） |
| Batch size | 32 | 16 |
| 序列长度 | 340 | 768 |
| 学习率 | 5e-4 | 1e-5 |
| 耗时（墙钟） | 约 4 小时 12 分 | 约 7 小时 04 分 |
| Loss | 2.79 @ step 5100 → **2.02**（终点） | 2.27 @ step 200 → **1.70**（终点） |
| 起点权重 | 随机初始化（`--from_weight none`） | 本次预训练权重 |

- **硬件**：单张 NVIDIA RTX 4060 Ti 16GB（Windows 11，48GB RAM）
- **日期**：2026-12-10 下午开训，2026-12-11 凌晨完成 SFT
- **小插曲**：训练中途经历了 4 次中断（CUDA 同步挂起 / 控制台关闭误杀），
  全部从 checkpoint 恢复续训，最终两阶段均完整跑满 1 epoch。

更详细的记录见 [TRAINING.md](TRAINING.md)。

## 权重下载 / Weights

两个阶段的权重在 [Releases](../../releases) 中（每个约 131 MB）：

- `pretrain_768.pth` — 预训练结束权重
- `full_sft_768.pth` — SFT 结束权重（对话用这个）

## 怎么跑 / How to run

使用上游 MiniMind 代码，把权重放进其 `out/` 目录后运行评估脚本：

```bash
git clone https://github.com/jingyaogong/minimind.git
cd minimind
# 将下载的 full_sft_768.pth 放入 out/ 目录
python eval_llm.py --weight full_sft
```

推理速度（RTX 4060 Ti）：约 85 tokens/s。

## 原始样本 / Verbatim samples

以下为 SFT 权重在上游 `eval_llm.py` 自动测试中的原始输出，未做任何修饰。
完整日志见 [`samples/eval-full_sft.log`](samples/eval-full_sft.log) 与
[`samples/eval-pretrain.log`](samples/eval-pretrain.log)。

它学会了对话格式和分点作答的样子：

> 💬: 你有什么特长？
>
> 🧠: 我是一个基于深度学习的AI模型，专注于提供准确、高效、精准的信息和帮助。我擅长处理和分析大量的信息，但也充满挑战和不确定性。如果你对某些概念或主题感兴趣，我很乐意为你提供帮助！

> 💬: 解释什么是机器学习
>
> 🧠: 机器学习是一种人工智能的子领域，其目的是让计算机能够从数据中学习并自我改进，而无需明确编程。……（随后能列出数据收集、预处理、特征工程、模型选择、模型优化等步骤，条理像模像样）

但 64M 参数的上限也一目了然——长回答容易陷入复读，事实经常似是而非：

> 💬: 为什么天空是蓝色的
>
> 🧠: 天空是蓝色的，这主要是由于大气层对太阳光的散射作用。……而红色和橙色光的波长较长，波长较短，波长较短，波长较短，波长较短，……（陷入复读直至截断）

> 💬: 推荐一些中国的美食
>
> 🧠: 当然可以！中国美食多样，从家常菜到川菜、粤菜，各有独特的特色……### 宫保鸡丁
> - **材料**：鸡腿、鸡胸肉、花生米、花生米、花生米、花生米、……（花生米 × N）

预训练权重（未经 SFT）的输出则更原始：能续写、知道一些事实碎片，
但完全没有对话格式，常把问题本身续写下去（见 `samples/eval-pretrain.log`）。
Pretrain → SFT 前后的对比，是这次实跑最直观的收获。

## 致谢 / Credits

- 模型架构、训练脚本与数据集：[MiniMind](https://github.com/jingyaogong/minimind)
  by [@jingyaogong](https://github.com/jingyaogong)，Apache License 2.0。
- 本仓库的权重由上述代码与 mini 数据集训练得到，按 Apache 2.0 分享。
  数据集本身未随本仓库分发，请从上游 / ModelScope 获取。
