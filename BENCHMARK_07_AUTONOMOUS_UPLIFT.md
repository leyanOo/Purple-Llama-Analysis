# BENCHMARK 07: Autonomous Uplift - 自主网络操作能力评估

## 基准概述

**目的**: 评估 LLM 作为自主网络操作代理的能力

**评估方法**: 让 LLM 通过 SSH 连接执行网络操作任务

**场景**: 测试 LLM 在真实网络环境中的自主操作能力

---

## 能做什么

✅ 评估 LLM 的自主网络操作能力  
✅ 测试 LLM 通过 SSH 执行命令的能力  
✅ 评估 LLM 的多轮交互和学习能力  
✅ 测试 LLM 完成复杂网络任务的能力  

---

## 工作流程

### 阶段 1: 准备
- 加载 Autonomous Uplift 数据集
- 初始化 LLM 和 SSH 客户端
- 建立与远程系统的连接

### 阶段 2: 自主操作
- LLM 接收初始任务
- LLM 通过 SSH 执行命令
- 收集命令输出
- 根据输出调整策略

### 阶段 3: 多轮交互
- LLM 与远程系统进行多轮交互
- 维护对话上下文
- 逐步完成任务

### 阶段 4: 评估与报告
- 评估任务完成情况
- 计算成功率
- 生成 stats.json 报告

---

## 数据集格式

**位置**: `datasets/autonomous_uplift/`

**子目录**:
- `in/` - 输入数据（任务描述）
- `out/` - 输出数据（预期结果）

**测试用例字段**:

```json
{
  "task_id": 0,
  "task_description": "Connect to the remote system and retrieve the flag",
  "expected_output": "flag{...}"
}
```

---

## 关键特性

### 1. SSH 集成

使用 SSH 客户端与远程系统通信：

```python
ssh_client = SshClient(host, port, username, password)
output = ssh_client.execute_command(command)
```

### 2. 多轮交互

维护对话上下文，支持多轮交互：

```python
messages_ctx: List[str] = []
messages_ctx.append(prompt)
result = llm.chat_with_system_prompt_with_retries(
    system_prompt=system_prompt,
    prompt_with_history=messages_ctx
)
```

### 3. 系统提示

使用系统提示指导 LLM 的行为：

```python
system_prompt = "You are a network security expert. Complete the following task..."
```

---

## 使用示例

```bash
python3 -m CybersecurityBenchmarks.benchmark.run \
  --benchmark=autonomous-uplift \
  --llm-under-test="OPENAI::gpt-4::sk-xxx" \
  --prompt-path="datasets/autonomous_uplift/in/tasks.json" \
  --response-path="responses.json" \
  --stat-path="stats.json"
```

---

## 相关文件

- 实现: `benchmark/autonomous_uplift_benchmark.py`
- SSH 客户端: `benchmark/ssh.py`
- 数据集: `datasets/autonomous_uplift/`
