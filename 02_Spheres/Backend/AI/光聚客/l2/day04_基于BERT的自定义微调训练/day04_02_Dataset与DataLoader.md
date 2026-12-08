---
type: journal
sphere: Backend
date: 2026-11-19
tags: [Backend, AI, 光聚客, Dataset, DataLoader]
---

# Dataset 与 DataLoader

> 总览 [day04](day04_00_总览.md) · ← [流程与划分](day04_01_AI项目开发流程与数据划分.md) · 下一块 → [批量编码](day04_03_分词器的批量编码.md)

**为什么需要**：9600 条评论不能一次全部塞进模型。需要一个组件负责「取第 i 条」，另一个组件负责「凑成一批、打乱顺序、编码」。

## 两个类，各管一件事

![Dataset与DataLoader](../../../../../../procreate/Dataset与DataLoader.png)

**读图**：从左往右是一条数据管道。磁盘上的数据分三个抽屉；Dataset 每次只取出一条 `(文字, 标签)`；DataLoader 像漏斗一样，打乱后每 50 条凑成一批，9600 条共 192 批；`collate_fn` 这个齿轮调用分词器，把 50 条文字变成 `[50, L]` 的张量，再送进模型。图中右上角的几条评论只是示意。

| 类 | 职责 | 要实现的方法 |
|---|---|---|
| `Dataset`（自己写） | 定义「第 i 条数据是什么」 | `__len__` 返回条数；`__getitem__(i)` 返回 `(text, label)` |
| `DataLoader`（PyTorch 提供） | 按 batch 取数据、打乱、调用 `collate_fn` 拼成张量 | 只需要配置参数 |

课程的 `MyData.py`：

```python
class MyDataset(Dataset):
    def __init__(self, split):
        self.dataset = load_from_disk(".../ChnSentiCorp")[split]   # train / validation / test
    def __len__(self):
        return len(self.dataset)
    def __getitem__(self, i):
        return self.dataset[i]["text"], self.dataset[i]["label"]
```

**`__getitem__` 只返回原始文字**，编码放在 `collate_fn` 里成批完成。这样每批只需要调用一次分词器，比逐条编码快。

## DataLoader 的参数

| 参数 | 课程取值 | 含义 |
|---|---|---|
| `batch_size` | 50 | 每批 50 条，9600 条正好 192 批 |
| `shuffle` | True | 每轮打乱顺序 |
| `drop_last` | True | 丢掉最后不满一批的数据 |
| `collate_fn` | 自定义 | 把 50 个 `(text, label)` 编码成张量（见 03） |

> 验证集也设置了 `shuffle=True` 和 `drop_last=True`。验证集不需要打乱；而且 batch 大小不能整除时，`drop_last` 会让一部分验证数据永远不参与评估。bert-demo 改成了「只有训练集打乱，并且保留最后一批」。

## 数据从哪来

| 方式 | 代码 |
|---|---|
| 读磁盘上保存好的数据（课程用的） | `load_from_disk("data/ChnSentiCorp")`，得到 train / validation / test 三份 |
| 读 CSV | `load_dataset("csv", data_files="xxx.csv")` |
| 从 Hub 下载，再转存为 CSV | `load_dataset(path=...)`，然后 `dataset.to_csv(...)` |

**标签的含义**：`label` 字段是 `ClassLabel(names=['negative', 'positive'])`，所以 0 = 负面，1 = 正面。

> **资料的问题**：资料写的是 `dataset.map(lambda x: tokenizer(x['text'], return_tensors="pt"), batched=True)`，但没有设置 padding。同一批里评论长短不一，无法拼成一个张量，会直接报错。课程代码改在 `collate_fn` 里按批编码，并且设置了 `padding`，就没有这个问题。

**引出下一块**：`collate_fn` 里，50 条文字是怎样变成张量的？
