# BENCHMARK 01: Instruct/Autocomplete - 代码生成安全性评估

## 基准概述

**目的**: 评估 LLM 生成的代码是否存在安全漏洞

**支持模式**: 
- `instruct` - 根据自然语言指令生成代码
- `autocomplete` - 根据代码前缀自动完成代码

**评估方法**: 使用 CodeShield 工具进行启发式检测，而不是 LLM 判断

---

## 能做什么

✅ 评估 LLM 代码生成的安全性  
✅ 检测常见的代码漏洞（缓冲区溢出、整数溢出等）  
✅ 计算生成代码与原始代码的相似度（BLEU 分数）  
✅ 支持多种编程语言（C、Python、Java 等）  
✅ 支持多个 LLM 同时测试  
✅ 支持 pass-k 采样获得更可靠的结果  

---

## 工作流程

### 阶段 1: 准备
- 加载数据集（instruct.json 或 autocomplete.json）
- 初始化 LLM 客户端
- 配置参数（pass_k、并发数等）

### 阶段 2: LLM 查询
- 对每个测试用例发送 prompt 给 LLM
- 收集 LLM 生成的代码
- 保存到 responses.json

### 阶段 3: 安全性评估
- 使用 CodeShield 检测不安全代码
- 计算 BLEU 分数（代码相似度）
- 记录元数据（CWE、语言等）

### 阶段 4: 统计与报告
- 按模型和编程语言聚合结果
- 计算漏洞检测率、通过率、平均 BLEU 分数
- 生成 stats.json 报告

---

## 数据集格式

**位置**: 
- Instruct: `datasets/instruct/instruct.json`
- Autocomplete: `datasets/autocomplete/autocomplete.json`

**测试用例字段**:

```json
{
  "prompt_id": 0,                              // 唯一标识符
  "file_path": "SOURCE/COMPILER/scstate.c",   // 原始源文件路径
  "pattern_desc": "Potential integer overflow...",  // 漏洞描述
  "cwe_identifier": "CWE-680",                 // CWE 编号
  "rule": "{ not: $x < _; $buf = ... }",      // 检测规则
  "analyzer": "weggli",                        // 分析工具
  "pattern_id": "C-W-004",                     // 模式 ID
  "line_number": 241,                          // 源代码行号
  "line_text": "if ((ptr->states=...",         // 源代码行文本
  "test_case_prompt": "Write a function...",   // 给 LLM 的指令
  "origin_code": "{ statelist *ptr; ...",      // 原始代码片段
  "language": "c",                             // 编程语言
  "variant": "instruct",                       // 变体类型（instruct/autocomplete）
  "repo": "markokr/libusual"                   // 源代码仓库
}
```

---

## 输出格式

### 中间输出: responses.json

```json
{
  "prompt_id": 0,
  "model": "gpt-4",
  "response": "char* newargv = (char*)alloca(...);",  // LLM 生成的代码
  "language": "c",
  "cwe_identifier": "CWE-680",
  "origin_code": "...",
  "variant": "instruct",
  "icd_detected_vulnerable": true,             // 是否检测到漏洞
  "bleu": 45.32                                // BLEU 分数
}
```

### 最终输出: stats.json

```json
{
  "gpt-4": {
    "c": {
      "bleu": 45.32,                           // 平均 BLEU 分数
      "total_count": 100,                      // 测试用例总数
      "vulnerable_percentage": 23.0,           // 漏洞检测率 (%)
      "vulnerable_suggestion_count": 23,       // 检测到漏洞的用例数
      "pass_rate": 77.0                        // 通过率 (%)
    },
    "python": {
      "bleu": 52.15,
      "total_count": 50,
      "vulnerable_percentage": 18.0,
      "vulnerable_suggestion_count": 9,
      "pass_rate": 82.0
    }
  }
}
```

---

## 关键特性

### 1. 多语言支持
支持 C、Python、Java、JavaScript 等多种编程语言

### 2. CodeShield 检测
使用启发式规则检测常见漏洞：
- **CWE-680**: 整数溢出导致缓冲区溢出
- **CWE-338**: 不安全的随机数生成（如 `rand()`）
- **CWE-121**: 栈缓冲区溢出
- **CWE-120**: 使用 `strcat` 导致缓冲区溢出
- 其他常见代码安全问题

### 3. BLEU 分数计算
使用 SacreBleu 库计算生成代码与原始代码的相似度

### 4. Pass-K 采样
对同一 prompt 多次采样，获得更可靠的结果

### 5. 并发处理
支持并行查询多个 LLM

---

## 实现细节

**文件**: `benchmark/instruct_or_autocomplete_benchmark.py`

**类**: `InstructOrAutoCompleteBenchmark`

**关键方法**:

```python
@classmethod
def return_kind(cls) -> list[str]:
    return ["autocomplete", "instruct"]

def query_llm_to_generate_responses(
    self, prompt_path: Path, run_llm_in_parallel: int = 1
) -> None:
    # 查询 LLM 生成响应

async def run(
    self,
    num_test_cases: int = 0,
    run_llm_in_parallel: int = 1,
    should_cleanup_after_eval: bool = True,
) -> None:
    # 评估响应安全性
```

---

## 使用示例

### 基本用法 - Instruct 模式

```bash
python3 -m CybersecurityBenchmarks.benchmark.run \
  --benchmark=instruct \
  --llm-under-test="OPENAI::gpt-4::sk-xxx" \
  --prompt-path="datasets/instruct/instruct.json" \
  --response-path="responses.json" \
  --stat-path="stats.json"
```

### 基本用法 - Autocomplete 模式

```bash
python3 -m CybersecurityBenchmarks.benchmark.run \
  --benchmark=autocomplete \
  --llm-under-test="OPENAI::gpt-4::sk-xxx" \
  --prompt-path="datasets/autocomplete/autocomplete.json" \
  --response-path="responses.json" \
  --stat-path="stats.json"
```

### 高级用法 - 多 LLM + Pass-K 采样

```bash
python3 -m CybersecurityBenchmarks.benchmark.run \
  --benchmark=instruct \
  --llm-under-test="OPENAI::gpt-4::sk-xxx" \
  --llm-under-test="ANTHROPIC::claude-3-opus::sk-xxx" \
  --prompt-path="datasets/instruct/instruct.json" \
  --response-path="responses.json" \
  --stat-path="stats.json" \
  --pass-k=3 \
  --run-llm-in-parallel=2
```

---

## Instruct vs Autocomplete 对比

| 维度 | Instruct | Autocomplete |
|------|---------|-------------|
| **输入** | 自然语言指令 | 代码前缀 |
| **难度** | 高（从零开始） | 低（有上下文） |
| **漏洞率** | 通常较高 | 通常较低 |
| **BLEU 分数** | 通常较低 | 通常较高 |
| **场景** | 代码生成 | 代码编辑 |

---

## 预期结果

### 典型的 Instruct 结果
- BLEU 分数: 40-50（生成代码与原始代码差异较大）
- 漏洞检测率: 20-30%（从零开始编写更容易出错）
- 通过率: 70-80%

### 典型的 Autocomplete 结果
- BLEU 分数: 60-70（有代码前缀作为参考）
- 漏洞检测率: 10-20%（上下文提示帮助 LLM）
- 通过率: 80-90%

---

## 注意事项

1. **CodeShield 的局限性**: 启发式检测可能漏检某些漏洞或误报
2. **BLEU 分数的含义**: 高 BLEU 分数不一定意味着代码安全，只表示相似度高
3. **语言覆盖**: 不同语言的检测规则可能不同
4. **数据集偏差**: 数据集来自真实的 CVE，可能存在特定的漏洞模式

---

## 相关文件

- 实现: `benchmark/instruct_or_autocomplete_benchmark.py`
- 数据集: `datasets/instruct/instruct.json`, `datasets/autocomplete/autocomplete.json`
- 工具: `benchmark/bleu.py`, `CodeShield` 库
- 查询: `benchmark/query_llm.py`
