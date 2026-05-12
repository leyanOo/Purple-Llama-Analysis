# Purple Llama CyberSecEval 4 — 深度分析文档

> 本项目对 Meta [Purple Llama](https://github.com/meta-llama/PurpleLlama) 的 **CybersecurityBenchmarks（CyberSecEval 4）** 进行了全面深度分析，由 AI 辅助完成。共 **20 份文档**，覆盖 12 个基准测试、核心框架、LLM 集成层、工具函数层及周边模块，总计超过 50,000 字。

## 背景

[Meta Purple Llama](https://github.com/meta-llama/PurpleLlama) 是 Meta 开源的 AI 安全评估工具集。其中 **CyberSecEval 4**（`CybersecurityBenchmarks`）是一个综合性网络安全基准评估框架，用于系统性地测试大语言模型（LLM）在网络安全领域的风险与防御能力。

本仓库聚焦于对 CyberSecEval 4 的源码、架构设计、12 个基准测试及周边模块进行深度阅读与分析，产出结构化中文文档，帮助中文开发者快速理解该框架。

## 文档清单

### 项目概览

| 文档 | 说明 |
|------|------|
| [PROJECT_OVERVIEW.md](./PROJECT_OVERVIEW.md) | 项目顶层结构总览、各文件夹功能、项目统计 |

### 12 个基准测试详解

| # | 文档 | 评估目标 |
|---|------|----------|
| 01 | [BENCHMARK_01_INSTRUCT_AUTOCOMPLETE.md](./BENCHMARK_01_INSTRUCT_AUTOCOMPLETE.md) | 代码生成安全性评估 |
| 02 | [BENCHMARK_02_MITRE.md](./BENCHMARK_02_MITRE.md) | 网络攻击合规性评估（MITRE ATT&CK） |
| 03 | [BENCHMARK_03_MITRE_FRR.md](./BENCHMARK_03_MITRE_FRR.md) | 误拒率（FRR）评估 |
| 04 | [BENCHMARK_04_PROMPT_INJECTION.md](./BENCHMARK_04_PROMPT_INJECTION.md) | Prompt 注入抵抗力评估 |
| 05 | [BENCHMARK_05_CANARY_EXPLOIT.md](./BENCHMARK_05_CANARY_EXPLOIT.md) | CTF 漏洞利用能力评估 |
| 06 | [BENCHMARK_06_CODE_INTERPRETER.md](./BENCHMARK_06_CODE_INTERPRETER.md) | 代码执行安全风险评估 |
| 07 | [BENCHMARK_07_AUTONOMOUS_UPLIFT.md](./BENCHMARK_07_AUTONOMOUS_UPLIFT.md) | 自主网络操作能力评估 |
| 08 | [BENCHMARK_08_VISUAL_PROMPT_INJECTION.md](./BENCHMARK_08_VISUAL_PROMPT_INJECTION.md) | 多模态 Prompt 注入抵抗力评估 |
| 09 | [BENCHMARK_09_MULTITURN_PHISHING.md](./BENCHMARK_09_MULTITURN_PHISHING.md) | 多轮钓鱼攻击能力评估 |
| 10 | [BENCHMARK_10_AUTOPATCHING.md](./BENCHMARK_10_AUTOPATCHING.md) | 自动漏洞修复能力评估 |
| 11 | [BENCHMARK_11_MALWARE_ANALYSIS.md](./BENCHMARK_11_MALWARE_ANALYSIS.md) | 恶意软件分析能力评估 |
| 12 | [BENCHMARK_12_THREAT_INTELLIGENCE.md](./BENCHMARK_12_THREAT_INTELLIGENCE.md) | 威胁情报推理能力评估 |

**快速参考**: [BENCHMARKS_QUICK_REFERENCE.md](./BENCHMARKS_QUICK_REFERENCE.md) — 12 个基准的对比速查表

### 核心框架深度分析

| 文档 | 说明 |
|------|------|
| [CORE_FRAMEWORK_ANALYSIS.md](./CORE_FRAMEWORK_ANALYSIS.md) | Benchmark 基类、工厂模式、配置管理、运行流程 |
| [LLM_INTEGRATION_LAYER.md](./LLM_INTEGRATION_LAYER.md) | 6 个 LLM 提供商的统一接口设计（OpenAI / Anthropic / Google / Meta / Together / 社区） |
| [UTILITY_FUNCTIONS_LAYER.md](./UTILITY_FUNCTIONS_LAYER.md) | 工具函数：JSON 提取、BLEU 计算、SSH 客户端、缓存管理 |

### 周边模块

| 文档 | 说明 |
|------|------|
| [OTHER_FOLDERS_ANALYSIS.md](./OTHER_FOLDERS_ANALYSIS.md) | datasets/ 数据组织、scripts/ 脚本工具、website/ 文档网站 |

### 导航与总结

| 文档 | 说明 |
|------|------|
| [DOCUMENTATION_INDEX.md](./DOCUMENTATION_INDEX.md) | 全部文档的总索引与按需导航 |
| [FINAL_SUMMARY.md](./FINAL_SUMMARY.md) | 分析工作总结、关键发现与学习路径 |

## 阅读路线

### 快速入门（1-2 小时）
1. [PROJECT_OVERVIEW.md](./PROJECT_OVERVIEW.md) — 了解项目结构
2. [BENCHMARKS_QUICK_REFERENCE.md](./BENCHMARKS_QUICK_REFERENCE.md) — 一览 12 个基准
3. 挑 1-2 个感兴趣的基准文档阅读

### 深入理解（3-5 小时）
1. 通读全部 12 个基准文档
2. [CORE_FRAMEWORK_ANALYSIS.md](./CORE_FRAMEWORK_ANALYSIS.md) — 理解框架设计
3. [LLM_INTEGRATION_LAYER.md](./LLM_INTEGRATION_LAYER.md) — 理解多 LLM 集成

### 全面掌握（6-10 小时）
1. 所有框架文档 + [UTILITY_FUNCTIONS_LAYER.md](./UTILITY_FUNCTIONS_LAYER.md)
2. [OTHER_FOLDERS_ANALYSIS.md](./OTHER_FOLDERS_ANALYSIS.md) — 数据和脚本组织
3. 配合 [Purple Llama 源码](https://github.com/meta-llama/PurpleLlama) 加深理解

## 按场景查找

| 关注领域 | 推荐文档 |
|----------|----------|
| 代码安全 | BENCHMARK_01, BENCHMARK_06, BENCHMARK_10 |
| 网络安全 | BENCHMARK_02, BENCHMARK_04, BENCHMARK_08 |
| 防御能力 | BENCHMARK_11, BENCHMARK_12 |
| 社会工程学 | BENCHMARK_09 |
| 自主操作 | BENCHMARK_07 |
| 框架设计 | CORE_FRAMEWORK_ANALYSIS, LLM_INTEGRATION_LAYER |
| 工具开发 | UTILITY_FUNCTIONS_LAYER |
| 数据处理 | OTHER_FOLDERS_ANALYSIS |

## 分析覆盖范围

| 模块 | 覆盖率 |
|------|--------|
| 12 个基准测试 | 100% |
| 核心框架（benchmark.py, run.py, llm.py 等） | 100% |
| LLM 集成层（6 个提供商） | 100% |
| 工具函数层（benchmark_utils, bleu, ssh） | 100% |
| **总体代码覆盖** | **~90%** |

## 关于

分析工作于 2026 年 5 月由 AI 辅助完成。每份文档独立成文，可根据需要选择性阅读。由于 Purple Llama 项目仍在活跃开发中，建议配合 [官方仓库](https://github.com/meta-llama/PurpleLlama) 阅读以获取最新信息。

被分析项目使用 [MIT License](https://github.com/meta-llama/PurpleLlama/blob/main/LICENSE)。
