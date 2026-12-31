# 🧹 脏数据清洗项目：犯罪记录数据集

[English](README.md) | **简体中文**

![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Processing-150458.svg)
![NumPy](https://img.shields.io/badge/NumPy-Scientific%20Computing-013243.svg)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557C.svg)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)
![Data Cleaning](https://img.shields.io/badge/Focus-Data%20Cleaning-red.svg)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen.svg)

---

## 📌 项目概述

本项目聚焦于对一个包含犯罪记录的真实风格脏数据集进行**数据清洗与预处理**。
该数据集被刻意设计为包含不一致、缺失值、重复记录和格式问题，以模拟现实中的数据难题。

主要目标是将原始的非结构化数据转换为**干净、可直接分析的数据集**，以便用于探索性数据分析（EDA）和机器学习任务。

---

## 🎯 项目目标

- 识别并处理缺失值
- 删除重复记录
- 统一不一致的类别值
- 修复数据类型问题（日期、数字、字符串）
- 清洗并规范化文本字段
- 为后续分析准备数据集（适用于 EDA / 机器学习的格式）

---

## 🛠️ 工具与技术

- Python 🐍
- Pandas
- NumPy
- Jupyter Notebook

---

## 📊 数据集说明

数据集包含犯罪事件记录，存在以下典型问题：

- 多个列中存在缺失值或空值
- 重复条目
- 格式不一致（大小写、拼写差异）
- 数值列和类别列中混有不同的数据类型

该数据集模拟了公共安全和报案系统中常见的现实数据质量问题。

---

## 🔧 数据清洗步骤

### 1. 数据加载与检查
- 使用 Pandas 加载数据集
- 使用 `.info()` 和 `.describe()` 检查数据结构
- 识别缺失值和重复记录

### 2. 处理缺失值
- 根据列的重要程度，删除或填补缺失项
- 确保关键字段的一致性

### 3. 删除重复记录
- 检测重复行
- 删除冗余记录以保证数据完整性

### 4. 标准化
- 统一类别值（例如将 "male"、"m"、"MALE" 统一为 "Male"）
- 修正不一致的文本格式

### 5. 文本清洗
- 去除多余的空格和特殊字符
- 规范化字符串值以保持一致

---

## 📈 清洗结果

清洗之后：

- 数据集结构完整、格式一致
- 缺失值大幅减少或已得到处理
- 重复行已删除
- 数据类型已统一
- 数据集可用于 EDA 和后续分析

## 🔄 数据清洗前后对比

本项目的一个重点是展示**数据清洗对原始脏数据的影响**。

### 📥 清洗前（原始数据集）

原始数据集存在多种问题：

- ❌ 重要列中存在缺失值
- ❌ 重复行
- ❌ 文本格式不一致（如 "male"、"Male"、"MALE"）
- ❌ 数值字段中混有不同的数据类型
- ❌ 日期格式混乱、不统一
- ❌ 文本字段中有多余空格和特殊字符

示例（原始数据片段）：

| victim_gender | victim_phone | weapon_used | severity | case_status | resolution | num_arrests | property_loss_usd | reported_online |
|---------------|--------------|-------------|----------|-------------|------------|-------------|-------------------|-----------------|
| Unknown | 6223265920 | Firearm | 2 | Open | No Arrest | NaN | NaN | True |
| NaN | 241-973-4826 | Firearm | 3 | NaN | NaN | 2.0 | 44839.49 | yes |
| Other | 244-584-7696 | KNIFE | 1 | CLOSED | warning | 2.0 | 15963.38 | YES |
| NaN | 5021227484 | hands | Low | Resolved | NaN | 5.0 | 48680.14 | False |
| M | 9698766873 | Unarmed | MEDIUM | Closed | Warning Issued | 2.0 | 23513.01 | YES |

---

### 📤 清洗后（处理后的数据集）

经过预处理，数据集达到以下状态：

- ✅ 没有重复行
- ✅ 缺失值已处理（删除或填补）
- ✅ 类别值已标准化
- ✅ 所有列的数据类型正确
- ✅ 文本字段已规范化

示例（清洗后数据片段）：

| victim_gender | victim_phone | weapon_used | severity | case_status | resolution | num_arrests | property_loss_usd | reported_online |
|---------------|--------------|-------------|----------|-------------|------------|-------------|-------------------|-----------------|
| Unknown | 622-326-5920 | Firearm | Medium | Open | No Arrest | 0.0 | 0 | Yes |
| Unknown | 241-973-4826 | Firearm | High | Unknown | Unknown | 2.0 | 44839.49 | Yes |
| Other | 244-584-7696 | Knife | Low | Closed | Warning | 2.0 | 15963.38 | Yes |
| Unknown | 502-122-7484 | Hands | Low | Resolved | Unknown | 5.0 | 48680.14 | No |
| Male | 969-876-6873 | Unarmed | Medium | Closed | Warning Issued | 2.0 | 23513.01 | Yes |

---

## 📊 可视化

### 主要犯罪类型

![主要犯罪类型](graphics/top10crimes.png)

### 犯罪严重程度分布

![犯罪严重程度分布](graphics/crimeseverity.png)

---

### 📊 影响总结

| 指标 | 清洗前 | 清洗后 |
|------|--------|--------|
| 缺失值 | 多 | 减少 / 已处理 |
| 重复记录 | 存在 | 已删除 |
| 数据一致性 | 低 | 高 |
| 分析就绪度 | ❌ 无法使用 | ✅ 完全就绪 |

---

### 💡 关键洞察

这一步清楚地表明，**数据清洗不只是预处理，它直接决定了数据能否用于分析或机器学习模型。**

---

## 📁 项目结构

```
├───data
│   ├───cleaned
│   │   └───cleaned_crime_dataset.csv
│   └───raw
│       └───crime_incidents_messy.csv
├───notebooks
│   ├───data_cleaning.ipynb
│   └───.ipynb_checkpoints
├───graphics
├── README.md
└── requirements.txt
```

---

## 💡 主要收获

- 现实中的数据集往往很杂乱，需要大量预处理
- 在开展任何有意义的分析之前，数据清洗是关键步骤
- Pandas 提供了高效处理不一致数据的强大工具
- 注重细节能显著提升数据集质量

---

## 📎 数据集来源

- Kaggle：Messy Crime Dataset for Data Cleaning Practice
  https://www.kaggle.com/datasets/sananshaikh/messy-crime-dataset-for-data-cleaning-practice

---

## 作者

- 李炤（compuser21）
- 志向：数据分析师 / 机器学习工程师
- 专注领域：数据分析、机器学习及实际数据项目
- [GitHub：@compuser21](https://github.com/compuser21)
