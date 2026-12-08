---
type: journal
sphere: Backend
date: 2026-11-27
tags: [Backend, AI, 光聚客, 模型评估, sklearn]
---

# 评测流程与 test.py

> 总览 [day05](day05_00_总览.md) · 起点 · 下一块 → [TP / FP 与方向](day05_02_TP与FP以及混淆矩阵的方向.md)

**为什么需要**：day04 训练时看的是验证集，而验证集参与了「挑哪一轮最好」的决定，它的分数偏乐观。最终成绩要用**从没参与过任何决定**的测试集来算。

## 课堂笔记里的三步

```text
测试集 ──▶ model（加载训练好的参数，一般选 best） ──▶ 按输出算评估指标（得分）
```

## 课程 `test.py` 的结构

```text
① 重建模型：Model() 定义结构，load_state_dict 填入 best_bert.pth（只有分类层 2×768+2 个数）
② 测试集 DataLoader：shuffle=False、drop_last=False —— 评估不需要打乱，也不能丢样本
③ 逐批前向：model.eval() + torch.no_grad()，argmax 得到预测类别
④ 收集：all_preds、all_labels 两个列表
⑤ 交给 sklearn：accuracy / precision / recall / f1（macro 和 weighted 各一组）
                + confusion_matrix + classification_report
⑥ 输出：混淆矩阵热力图 confusion_matrix.png，文字报告 evaluation_report.txt
```

和训练循环相比，**少了损失、反向传播和优化器**，多了「把全部预测收集起来，最后一次性算指标」。指标不能按批算完再平均：精确率、召回率、F1 都不是可以按批平均的量。

## 实测：复现课程的报告

在 M4 上用课程的 `best_bert.pth` 重新跑一遍测试集（1200 条），结果和 `evaluation_report.txt` **完全一致**：

| 真实 \ 预测 | 负面 0 | 正面 1 | 合计 |
|---|---:|---:|---:|
| **负面 0** | **551** | 41 | 592 |
| **正面 1** | 60 | **548** | 608 |

准确率 (551 + 548) / 1200 = **0.9158**。和我自己的 bert-demo（0.914，见 [day04_07](../day04_基于BERT的自定义微调训练/day04_07_评估指标与混淆矩阵.md)）几乎一样：两者都只训练了同一个 768→2 的分类层，上限由冻结的 BERT 决定。

## 课程代码的问题

| # | 问题 | 实测后果 | 改法 |
|---|---|---|---|
| 1 | `torch.load("params/best_bert.pth")` 没写 `map_location` | 参数是在 GPU 上保存的，Mac 上直接报 `RuntimeError: Attempting to deserialize object on a CUDA device` | `torch.load(path, map_location=DEVICE)` |
| 2 | 资料里的 `evaluate_model` 只传了 `input_ids` 和 `attention_mask` | `Model.forward` 要求三个参数，会报 TypeError；而且它按字典取 batch，和元组形式的 `collate_fn` 也对不上 | 课程实际代码 `test.py` 已改成传三个参数 |
| 3 | 热力图坐标写成拼音 `yucebiaoqian`、类别写成 `label0` | matplotlib 默认字体没有中文，写中文会变成方框，所以老师干脆用了拼音 | Mac：`plt.rcParams['font.sans-serif'] = ['Arial Unicode MS']`；Windows：`['SimHei']`；再加 `plt.rcParams['axes.unicode_minus'] = False` |
| 4 | `padding="max_length", max_length=512` | 测试集评论长度中位数 74 字，补到 512 大部分是空位。实测改成 `padding="longest"` 预测结果完全相同，M4 上 42 秒对 51 秒 | 评估和推理用 `padding="longest"` 即可 |

第 4 条为什么结果相同：补上去的位置 `attention_mask` 为 0，BERT 不会关注它们（[day04_03](../day04_基于BERT的自定义微调训练/day04_03_分词器的批量编码.md)），补多补少不影响 [CLS] 的向量。测试集有 12 条评论超过 510 字，两种写法都会把它们截断。

**引出下一块**：报告里出现了 TP、FP、FN、TN，它们以谁为「正」？混淆矩阵的行和列又各代表什么？
