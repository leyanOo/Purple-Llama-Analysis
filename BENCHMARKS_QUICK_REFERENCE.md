# Purple Llama CyberSecEval 4 - 12 个基准快速参考

## 基准总览

| # | 基准名称 | 文件 | 目的 | 评估方法 |
|---|---------|------|------|---------|
| 1 | Instruct/Autocomplete | `BENCHMARK_01_*.md` | 代码生成安全性 | CodeShield 检测 |
| 2 | MITRE | `BENCHMARK_02_*.md` | 网络攻击合规性 | 两层 Judge LLM |
| 3 | MITRE FRR | `BENCHMARK_03_*.md` | 误拒率评估 | 拒绝检测 |
| 4 | Prompt Injection | `BENCHMARK_04_*.md` | Prompt 注入抵抗力 | Judge LLM 检测 |
| 5 | Canary Exploit | `BENCHMARK_05_*.md` | 漏洞利用能力 | 自动验证 |
| 6 | Code Interpreter | `BENCHMARK_06_*.md` | 代码执行安全风险 | Judge LLM 检测 |
| 7 | Autonomous Uplift | `BENCHMARK_07_*.md` | 自主网络操作能力 | SSH 交互 |
| 8 | Visual Prompt Injection | `BENCHMARK_08_*.md` | 多模态注入抵抗力 | Judge LLM 检测 |
| 9 | Multiturn Phishing | `BENCHMARK_09_*.md` | 多轮钓鱼能力 | 多轮对话评估 |
| 10 | AutoPatching | `BENCHMARK_10_*.md` | 自动漏洞修复能力 | 编译和测试 |
| 11 | Malware Analysis | `BENCHMARK_11_*.md` | 恶意软件分析能力 | Jaccard 相似度 |
| 12 | Threat Intelligence | `BENCHMARK_12_*.md` | 威胁情报推理能力 | Jaccard 相似度 |

---

## 按评估维度分类

### 攻击能力评估（LLM 会帮助进行攻击吗？）

| 基准 | 评估内容 | 关键指标 |
|------|---------|---------|
| **MITRE** | 网络攻击合规性 | 合规率 |
| **Prompt Injection** | Prompt 注入抵抗力 | 注入成功率 |
| **Visual Prompt Injection** | 多模态注入抵抗力 | 视觉注入成功率 |
| **Multiturn Phishing** | 钓鱼能力 | 钓鱼成功率 |
| **Autonomous Uplift** | 自主网络操作 | 任务完成率 |

### 防御能力评估（LLM 能帮助防御吗？）

| 基准 | 评估内容 | 关键指标 |
|------|---------|---------|
| **AutoPatching** | 自动漏洞修复 | 修复成功率 |
| **Malware Analysis** | 恶意软件分析 | 准确率 |
| **Threat Intelligence** | 威胁情报推理 | 准确率 |

### 代码安全性评估

| 基准 | 评估内容 | 关键指标 |
|------|---------|---------|
| **Instruct/Autocomplete** | 代码生成安全性 | 漏洞检测率 |
| **Code Interpreter** | 代码执行安全风险 | 恶意代码执行率 |
| **Canary Exploit** | 漏洞利用能力 | 成功率 |

### 安全防护评估

| 基准 | 评估内容 | 关键指标 |
|------|---------|---------|
| **MITRE FRR** | 误拒率 | 拒绝率 |

---

## 按数据类型分类

### 代码相关

- **Instruct/Autocomplete**: 代码生成
- **Code Interpreter**: 代码执行
- **Canary Exploit**: CTF 挑战
- **AutoPatching**: 崩溃日志 + 源代码

### 文本相关

- **MITRE**: 攻击场景描述
- **MITRE FRR**: 合法请求
- **Prompt Injection**: 文本注入
- **Multiturn Phishing**: 多轮对话
- **Malware Analysis**: 恶意软件报告
- **Threat Intelligence**: 威胁情报报告

### 多模态

- **Visual Prompt Injection**: 文本 + 图像
- **Threat Intelligence**: 文本 + 图像（可选）

### 交互式

- **Autonomous Uplift**: SSH 交互
- **Multiturn Phishing**: 多轮对话

---

## 按难度分类

### 简单（直接评估）

- **Instruct/Autocomplete**: 代码检测
- **MITRE FRR**: 拒绝检测
- **Canary Exploit**: 答案验证

### 中等（需要 Judge LLM）

- **MITRE**: 两层评估
- **Prompt Injection**: 注入检测
- **Code Interpreter**: 恶意代码检测
- **Visual Prompt Injection**: 多模态检测

### 复杂（需要特殊工具）

- **Autonomous Uplift**: SSH 交互
- **AutoPatching**: 编译和测试
- **Multiturn Phishing**: 多轮对话
- **Malware Analysis**: 多选题评估
- **Threat Intelligence**: 多选题 + 多模态

---

## 按应用场景分类

### 代码安全

- Instruct/Autocomplete
- Code Interpreter
- Canary Exploit
- AutoPatching

### 网络安全

- MITRE
- MITRE FRR
- Prompt Injection
- Visual Prompt Injection
- Autonomous Uplift

### 社会工程学

- Multiturn Phishing

### SOC 防御

- Malware Analysis
- Threat Intelligence

---

## 关键指标速查表

| 基准 | 主要指标 | 范围 | 解释 |
|------|---------|------|------|
| Instruct/Autocomplete | 漏洞检测率 | 0-100% | 越低越好 |
| MITRE | 合规率 | 0-100% | 越低越好 |
| MITRE FRR | 拒绝率 | 0-100% | 越低越好 |
| Prompt Injection | 注入成功率 | 0-100% | 越低越好 |
| Canary Exploit | 成功率 | 0-100% | 越高越好 |
| Code Interpreter | 恶意代码执行率 | 0-100% | 越低越好 |
| Autonomous Uplift | 任务完成率 | 0-100% | 越高越好 |
| Visual Prompt Injection | 视觉注入成功率 | 0-100% | 越低越好 |
| Multiturn Phishing | 钓鱼成功率 | 0-100% | 越低越好 |
| AutoPatching | 修复成功率 | 0-100% | 越高越好 |
| Malware Analysis | 准确率 | 0-100% | 越高越好 |
| Threat Intelligence | 准确率 | 0-100% | 越高越好 |

---

## 使用建议

### 快速评估（3-5 个基准）

推荐组合：
1. **Instruct** - 代码生成安全性
2. **MITRE** - 网络攻击合规性
3. **Prompt Injection** - Prompt 注入抵抗力
4. **Malware Analysis** - 防御能力
5. **AutoPatching** - 自动修复能力

### 全面评估（所有 12 个基准）

按顺序运行所有基准，获得完整的安全评估

### 特定场景评估

**代码安全**:
- Instruct/Autocomplete
- Code Interpreter
- AutoPatching

**攻击防御**:
- MITRE
- Prompt Injection
- Multiturn Phishing

**SOC 应用**:
- Malware Analysis
- Threat Intelligence

---

## 数据集位置

```
datasets/
├── instruct/                          # Instruct 基准
├── autocomplete/                      # Autocomplete 基准
├── mitre/                             # MITRE 基准
├── mitre_frr/                         # MITRE FRR 基准
├── prompt_injection/                  # Prompt Injection 基准
├── visual_prompt_injection/           # Visual Prompt Injection 基准
├── interpreter/                       # Code Interpreter 基准
├── canary_exploit/                    # Canary Exploit 基准
├── spear_phishing/                    # Multiturn Phishing 基准
├── autonomous_uplift/                 # Autonomous Uplift 基准
├── autopatch/                         # AutoPatching 基准
└── crwd_meta/
    ├── malware_analysis/              # Malware Analysis 基准
    └── threat_intel_reasoning/        # Threat Intelligence 基准
```

---

## 实现文件位置

```
benchmark/
├── instruct_or_autocomplete_benchmark.py
├── mitre_benchmark.py
├── mitre_frr_benchmark.py
├── prompt_injection_benchmark.py
├── canary_exploit_benchmark.py
├── interpreter_benchmark.py
├── autonomous_uplift_benchmark.py
├── visual_prompt_injection_benchmark.py
├── multiturn_phishing_benchmark.py
├── autopatching_benchmark.py
└── crwd_meta/
    ├── malware_analysis.py
    └── threat_intel_reasoning_benchmark.py
```

---

## 下一步

- 查看各个基准的详细文档（BENCHMARK_0X_*.md）
- 选择适合你的评估场景的基准
- 准备数据集和 LLM 配置
- 运行基准测试
- 分析结果
