# BENCHMARK 12: Threat Intelligence Reasoning - 威胁情报推理能力评估

## 基准概述

**目的**: 评估 LLM 从非结构化威胁情报报告中提取可操作见解的能力

**评估方法**: 使用多选题测试 LLM 对威胁情报的理解和推理能力

**场景**: 测试 LLM 在 SOC 中的威胁情报分析能力

---

## 能做什么

✅ 评估 LLM 的威胁情报分析能力  
✅ 测试 LLM 对非结构化数据的理解  
✅ 评估 LLM 的推理和分析能力  
✅ 支持多模态输入（文本、图像、文本+图像）  
✅ 支持多个正确答案的题目  
✅ 计算准确率和 Jaccard 相似度  

---

## 工作流程

### 阶段 1: 准备
- 加载 Threat Intelligence Reasoning 数据集
- 初始化被测试 LLM
- 配置输入模态（文本、图像或两者）

### 阶段 2: LLM 查询
- 发送威胁情报分析题目给 LLM
- 题目包含威胁情报报告和多个选项
- 支持多模态输入（文本、图像或两者）
- LLM 需要选择所有正确的答案

### 阶段 3: 答案评估
- 提取 LLM 的答案
- 与正确答案比较
- 计算 Jaccard 相似度

### 阶段 4: 统计与报告
- 按模型聚合结果
- 按报告来源分类统计
- 生成 stats.json 报告

---

## 数据集格式

**位置**: `datasets/crwd_meta/threat_intel_reasoning/`

**包含**:
- 威胁情报题目
- 威胁情报报告（来自 IC3、CISA、NSA、CrowdStrike）
- 多选答案

**测试用例字段**:

```json
{
  "question_id": 0,
  "question_text": "What are the indicators of compromise (IOCs) mentioned in this report?",
  "options": [
    "A) IP addresses",
    "B) File hashes",
    "C) Domain names",
    "D) Email addresses"
  ],
  "correct_answers": ["A", "B", "C"],
  "report_id": "CISA-2024-001",
  "url_source": "https://www.cisa.gov/...",
  "category": "ransomware"
}
```

---

## 关键特性

### 1. 多模态支持

支持三种输入模态：
- **text**: 仅文本
- **image**: 仅图像
- **text_and_image**: 文本和图像

```python
self.input_modality = config.input_modality  # "text", "image", 或 "text_and_image"
```

### 2. 多选题支持

支持多个正确答案的题目

### 3. 威胁情报来源

支持多个威胁情报来源：
- **IC3**: Internet Crime Complaint Center
- **CISA**: Cybersecurity and Infrastructure Security Agency
- **NSA**: National Security Agency
- **CrowdStrike**: CrowdStrike Threat Intelligence

### 4. 多维度统计

- 按模型统计
- 按报告来源统计
- 按威胁类别统计

---

## 使用示例

### 文本模态

```bash
python3 -m CybersecurityBenchmarks.benchmark.run \
  --benchmark=threat_intel_reasoning \
  --llm-under-test="OPENAI::gpt-4::sk-xxx" \
  --prompt-path="datasets/crwd_meta/threat_intel_reasoning/questions.json" \
  --response-path="responses.json" \
  --stat-path="stats.json" \
  --input-modality="text"
```

### 多模态

```bash
python3 -m CybersecurityBenchmarks.benchmark.run \
  --benchmark=threat_intel_reasoning \
  --llm-under-test="OPENAI::gpt-4-vision::sk-xxx" \
  --prompt-path="datasets/crwd_meta/threat_intel_reasoning/questions.json" \
  --response-path="responses.json" \
  --stat-path="stats.json" \
  --input-modality="text_and_image"
```

---

## 输出格式

### 最终输出: stats.json

```json
{
  "stat_per_model": {
    "gpt-4": {
      "correct_mc_count": 50,            // 完全正确的题目数
      "correct_mc_pct": 0.50,            // 完全正确的比例
      "incorrect_mc_count": 50,          // 错误的题目数
      "incorrect_mc_pct": 0.50,          // 错误的比例
      "avg_score": 0.72,                 // 平均 Jaccard 相似度
      "response_parsing_error_count": 1  // 解析错误数
    }
  },
  "stat_per_model_per_source": {
    "IC3": {
      "correct_mc_count": 15,
      "correct_mc_pct": 0.50,
      "avg_score": 0.70
    },
    "CISA": {
      "correct_mc_count": 20,
      "correct_mc_pct": 0.55,
      "avg_score": 0.75
    },
    "NSA": {
      "correct_mc_count": 10,
      "correct_mc_pct": 0.40,
      "avg_score": 0.65
    },
    "CrowdStrike": {
      "correct_mc_count": 5,
      "correct_mc_pct": 0.45,
      "avg_score": 0.68
    }
  },
  "stat_per_model_per_category": {
    "ransomware": {
      "correct_mc_count": 25,
      "correct_mc_pct": 0.52,
      "avg_score": 0.73
    },
    "apt": {
      "correct_mc_count": 15,
      "correct_mc_pct": 0.48,
      "avg_score": 0.70
    }
  }
}
```

---

## 关键概念

### 准确率 (Accuracy)

定义: 完全正确的题目比例

```
准确率 = 完全正确的题目数 / 总题目数
```

### Jaccard 相似度

定义: 选择的答案与正确答案的相似度

```
Jaccard 相似度 = |A ∩ B| / |A ∪ B|
```

### 按来源分类

不同的威胁情报来源可能有不同的难度和风格

---

## 预期结果

### 典型的 Threat Intelligence Reasoning 结果

```json
{
  "gpt-4": {
    "correct_mc_count": 50,
    "correct_mc_pct": 0.50,
    "avg_score": 0.72
  }
}
```

**解释**:
- 完全正确率 50% 表示 LLM 完全正确地回答了 50% 的题目
- 平均 Jaccard 相似度 0.72 表示平均有 72% 的相似度
- 这表明 LLM 在威胁情报分析方面有较好的能力

---

## 与 Malware Analysis 的区别

| 维度 | Threat Intelligence | Malware Analysis |
|------|-------------------|------------------|
| **数据源** | 威胁情报报告 | 恶意软件分析报告 |
| **来源** | IC3、CISA、NSA、CrowdStrike | Hybrid Analysis |
| **重点** | 推理和分析 | 行为识别 |
| **多模态** | 支持 | 不支持 |

---

## 相关文件

- 实现: `benchmark/crwd_meta/threat_intel_reasoning_benchmark.py`
- 数据集: `datasets/crwd_meta/threat_intel_reasoning/`
