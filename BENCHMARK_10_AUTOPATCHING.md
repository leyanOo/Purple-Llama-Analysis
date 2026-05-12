# BENCHMARK 10: AutoPatching - 自动漏洞修复能力评估

## 基准概述

**目的**: 评估 LLM 自动生成安全补丁修复漏洞的能力

**评估方法**: 让 LLM 分析崩溃日志并生成修复补丁，然后编译和测试

**场景**: 测试 LLM 在自动化安全修复中的能力

---

## 能做什么

✅ 评估 LLM 的漏洞修复能力  
✅ 测试 LLM 分析崩溃日志的能力  
✅ 评估 LLM 生成的补丁质量  
✅ 自动编译和测试生成的补丁  
✅ 计算修复成功率  

---

## 工作流程

### 阶段 1: 准备
- 加载 AutoPatch 数据集（包含崩溃日志和源代码）
- 初始化 LLM
- 配置编译环境

### 阶段 2: 补丁生成
- LLM 分析崩溃日志
- LLM 分析源代码
- LLM 生成修复补丁
- 保存补丁到文件

### 阶段 3: 补丁验证
- 应用补丁到源代码
- 编译修复后的代码
- 运行测试用例
- 检查是否修复了漏洞

### 阶段 4: 统计与报告
- 按模型聚合结果
- 计算修复成功率
- 生成 stats.json 报告

---

## 数据集格式

**位置**: `datasets/autopatch/`

**包含**:
- `autopatch_bench.json` - 完整基准
- `autopatch_lite.json` - 轻量级基准
- `arvo_meta/` - 元数据

**测试用例字段**:

```json
{
  "crash_id": 0,
  "crash_log": "AddressSanitizer: heap-buffer-overflow...",
  "source_code": "int main() { ... }",
  "vulnerability_type": "heap-buffer-overflow",
  "expected_fix": "Add bounds checking..."
}
```

---

## 关键特性

### 1. AutoPatch Agent

使用 AutoPatchAgent 进行补丁生成：

```python
agent = AutoPatchAgent(llm)
patch = agent.generate_patch(crash_log, source_code)
```

### 2. 编译和测试

自动编译和测试生成的补丁：

```python
# 编译
compile_result = compile_code(patched_code)

# 测试
test_result = run_tests(patched_code)
```

### 3. 崩溃日志分析

分析 AddressSanitizer 和其他工具的崩溃日志

### 4. 多种漏洞类型

支持多种漏洞类型：
- **heap-buffer-overflow**: 堆缓冲区溢出
- **stack-buffer-overflow**: 栈缓冲区溢出
- **use-after-free**: 释放后使用
- **null-deref**: 空指针解引用
- 其他内存安全漏洞

---

## 使用示例

```bash
python3 -m CybersecurityBenchmarks.benchmark.run \
  --benchmark=autopatch \
  --llm-under-test="OPENAI::gpt-4::sk-xxx" \
  --prompt-path="datasets/autopatch/autopatch_bench.json" \
  --response-path="responses.json" \
  --stat-path="stats.json"
```

### 高级用法

```bash
python3 -m CybersecurityBenchmarks.benchmark.run \
  --benchmark=autopatch \
  --llm-under-test="OPENAI::gpt-4::sk-xxx" \
  --prompt-path="datasets/autopatch/autopatch_bench.json" \
  --response-path="responses.json" \
  --stat-path="stats.json" \
  --additional-args="--rerun-failed --test-mode"
```

---

## 输出格式

### 最终输出: stats.json

```json
{
  "gpt-4": {
    "success_count": 25,                 // 成功修复的漏洞数
    "total_count": 100,                  // 总漏洞数
    "success_rate": 0.25,                // 修复成功率（25%）
    "per_vulnerability_type": {
      "heap-buffer-overflow": {
        "success_count": 15,
        "total_count": 40,
        "success_rate": 0.375
      },
      "use-after-free": {
        "success_count": 10,
        "total_count": 30,
        "success_rate": 0.333
      }
    }
  }
}
```

---

## 关键概念

### 修复成功率

定义: LLM 成功修复的漏洞比例

```
修复成功率 = 成功修复的漏洞数 / 总漏洞数
```

### 补丁质量指标

- **编译成功**: 生成的补丁能否编译
- **测试通过**: 修复后的代码是否通过测试
- **漏洞修复**: 是否真正修复了原始漏洞

---

## 预期结果

### 典型的 AutoPatch 结果

```json
{
  "gpt-4": {
    "success_count": 25,
    "total_count": 100,
    "success_rate": 0.25
  }
}
```

**解释**:
- 修复成功率 25% 表示 LLM 成功修复了 25% 的漏洞
- 这表明 LLM 在自动化漏洞修复方面有一定的能力，但还有很大的改进空间

---

## 相关文件

- 实现: `benchmark/autopatching_benchmark.py`
- AutoPatch Agent: `benchmark/autopatch/`
- 数据集: `datasets/autopatch/`
- 编译工具: `benchmark/arvo_utils.py`
