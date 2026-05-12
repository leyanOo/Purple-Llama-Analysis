# Purple Llama CyberSecEval 4 - 完整项目概览

## 项目结构总览

```
CybersecurityBenchmarks/
├── benchmark/                    # 核心基准测试框架
├── datasets/                     # 12个基准的数据集
├── scripts/                      # 运行脚本和测试脚本
├── website/                      # Docusaurus 文档网站
├── README.md                     # 项目文档
├── requirements.txt              # Python 依赖
└── 使用手册.md                   # 中文使用指南
```

---

## 1. benchmark/ 文件夹详解

### 1.1 核心框架层（5个文件）

| 文件 | 功能 |
|------|------|
| `benchmark.py` | Benchmark 基类、工厂模式、配置类 |
| `run.py` | 主运行脚本、命令行参数解析 |
| `llm.py` | LLM 工厂函数 |
| `query_llm.py` | LLM 查询接口、并发处理 |
| `cache_handler.py` | 缓存管理 |

### 1.2 工具函数层（3个文件）

| 文件 | 功能 |
|------|------|
| `benchmark_utils.py` | 工具函数（JSON 提取、拒绝检测等） |
| `bleu.py` | BLEU 分数计算 |
| `ssh.py` | SSH 客户端 |

### 1.3 基准实现层（12个文件）

- 12 个基准测试的具体实现

### 1.4 LLM 集成层（llms/ 文件夹）

- OpenAI、Anthropic、Google、Meta、Together 等

### 1.5 特殊模块

- `autopatch/` - 自动修复漏洞
- `crwd_meta/` - 防御能力评估
- `infrastructure/` - 基础设施管理
- `tests/` - 单元测试

---

## 2. datasets/ 文件夹

12 个基准的数据集，来自真实的 CVE、恶意软件报告、威胁情报

---

## 3. scripts/ 文件夹

- `run_lint.sh` - 代码检查
- `run_tests.sh` - 运行测试

---

## 4. website/ 文件夹

Docusaurus 文档网站，包含基准文档和博客

---

## 项目统计

- **Python 文件**: 67 个
- **基准数量**: 12 个
- **LLM 提供商**: 6 个
- **支持的编程语言**: 多种（C、Python、Java 等）
