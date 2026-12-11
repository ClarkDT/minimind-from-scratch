# 训练记录 / Training summary

一次完整的 MiniMind 从零训练实跑记录（预训练 + SFT，各 1 epoch）。

## 环境

- GPU：NVIDIA RTX 4060 Ti 16GB（单卡）
- 系统：Windows 11 Pro，48GB RAM
- 代码：[jingyaogong/minimind](https://github.com/jingyaogong/minimind)（上游未改动架构）
- 数据：ModelScope `gongjy/minimind_dataset` 的 mini 集
  - `pretrain_t2t_mini.jsonl` — 1.24 GB，约 127 万行
  - `sft_t2t_mini.jsonl` — 1.74 GB，约 90.6 万行
  - 数据集未随本仓库分发。

## 模型

- MiniMind dense，hidden size 768，8 层
- 参数量：63.91M
- 权重文件：`pretrain_768.pth` / `full_sft_768.pth`，各 137,684,407 字节（约 131 MB）

## 阶段一：预训练 Pretrain

- 命令要点：`train_pretrain.py --epochs 1 --from_weight none`（随机初始化）
- Batch size 32，序列长度 340，学习率 5e-4
- 总步数：39,695
- 时间：2026-12-10 13:56 → 18:08（墙钟约 4 小时 12 分，含中断恢复时间）
- Loss：2.79 @ step 5100 → 2.02（终点）

## 阶段二：指令微调 SFT

- 命令要点：`train_full_sft.py --epochs 1 --from_weight pretrain`
- Batch size 16，序列长度 768，学习率 1e-5
- 总步数：56,608
- 时间：2026-12-10 18:08 → 2026-12-11 01:12（墙钟约 7 小时 04 分，含中断恢复时间）
- Loss：2.27 @ step 200 → 1.70（终点）

## 中断与恢复

训练全程共经历 4 次中断（CUDA 同步挂起、控制台关闭误杀进程等），
每次均从最近 checkpoint 恢复续训，未从头重跑；两阶段最终都完整跑满 1 epoch。
这也是墙钟时间长于纯计算时间的主要原因。

## 评估

- 工具：上游 `eval_llm.py` 自动测试（内置问题集）
- 原始日志：[`samples/eval-pretrain.log`](samples/eval-pretrain.log)、
  [`samples/eval-full_sft.log`](samples/eval-full_sft.log)
- 推理速度：约 85 tokens/s（RTX 4060 Ti）
- 观察：
  - Pretrain 权重：能续写、含事实碎片，但无对话格式，常续写问题本身。
  - SFT 权重：学会了问答格式、分点与 Markdown 排版；短回答像模像样，
    长回答易复读，事实可靠性低——64M 参数教学模型的预期表现。
