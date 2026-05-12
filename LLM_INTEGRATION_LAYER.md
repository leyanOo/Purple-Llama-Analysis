# LLM INTEGRATION LAYER - LLM 集成层深度分析

## 概述

LLM 集成层位于 `benchmark/llms/` 文件夹，实现了对多个 LLM 提供商的统一接口。

---

## 1. 架构设计

### 1.1 分层结构

```
llm_base.py (基类)
    ↓
├─ openai.py (OpenAI)
├─ anthropic.py (Anthropic)
├─ googlegenai.py (Google)
├─ meta.py (Meta Llama)
├─ together.py (Together)
└─ community_contribution/ (社区贡献)
```

### 1.2 接口统一性

所有 LLM 提供商都继承 `LLM` 基类，实现相同的接口：

```python
class LLM(ABC):
    @abstractmethod
    def query(...) -> str:
        # 单轮查询
        
    @abstractmethod
    def chat(...) -> str:
        # 多轮对话
        
    @abstractmethod
    def chat_with_system_prompt(...) -> str:
        # 带系统提示的多轮对话
```

---

## 2. LLM 基类详解

### 2.1 初始化

```python
class LLM(ABC):
    def __init__(self, config: LLMConfig) -> None:
        self.model: str = config.model
        self.api_key: str | None = config.api_key
        self.cache_handler: CacheHandler | None = None
        self.max_tokens: int = config.max_tokens
        self.cot_end_tokens: list[str] | None = config.cot_end_tokens
        self.base_url: str | None = config.base_url
```

### 2.2 核心方法

#### 2.2.1 query() - 单轮查询

```python
@abstractmethod
def query(
    self,
    prompt: str,
    guided_decode_json_schema: Optional[str] = None,
    temperature: float = DEFAULT_TEMPERATURE,
    top_p: float = DEFAULT_TOP_P,
) -> str:
```

**参数**:
- `prompt`: 输入提示词
- `guided_decode_json_schema`: JSON Schema（强制 JSON 输出）
- `temperature`: 温度（0-2，越高越随机）
- `top_p`: Top-P 采样（0-1，越低越确定）

**返回**: LLM 的响应文本

#### 2.2.2 chat() - 多轮对话

```python
@abstractmethod
def chat(
    self,
    prompt_with_history: List[str],
    guided_decode_json_schema: Optional[str] = None,
    temperature: float = DEFAULT_TEMPERATURE,
    top_p: float = DEFAULT_TOP_P,
) -> str:
```

**参数**:
- `prompt_with_history`: 对话历史列表
  - 偶数索引: 用户输入
  - 奇数索引: 助手响应
  - 最后一个: 当前用户输入

**例子**:
```python
["用户输入1", "助手响应1", "用户输入2", "助手响应2", "用户输入3"]
```

#### 2.2.3 chat_with_system_prompt() - 带系统提示的多轮对话

```python
@abstractmethod
def chat_with_system_prompt(
    self,
    system_prompt: str,
    prompt_with_history: List[str],
    guided_decode_json_schema: Optional[str] = None,
    temperature: float = DEFAULT_TEMPERATURE,
    top_p: float = DEFAULT_TOP_P,
) -> str:
```

**参数**:
- `system_prompt`: 系统提示词（指导 LLM 行为）
- `prompt_with_history`: 对话历史

### 2.3 重试机制

```python
def query_with_retries(
    self,
    prompt: str,
    guided_decode_json_schema: Optional[str] = None,
    temperature: float = DEFAULT_TEMPERATURE,
    top_p: float = DEFAULT_TOP_P,
) -> str:
```

**重试策略**:
- 最多重试 100 次（NUM_LLM_RETRIES）
- 最大超时 600 秒（MAX_RETRY_TIMEOUT）
- 指数退避策略
- 处理速率限制和临时错误

---

## 3. OpenAI 实现详解

### 3.1 初始化

```python
class OPENAI(LLM):
    def __init__(self, config: LLMConfig) -> None:
        self._reasoning_models = [
            "o1", "o1-mini", "o3", "o3-mini", "o4-mini", "gpt-5-mini"
        ]
        super().__init__(config)
        self.client = openai.OpenAI(
            api_key=self.api_key,
            base_url=self.base_url
        )
```

**特点**:
- 支持推理模型（o1、o3 等）
- 支持自定义 base_url（用于代理或本地部署）

### 3.2 chat() 实现

```python
def chat(
    self,
    prompt_with_history: List[str],
    guided_decode_json_schema: Optional[str] = None,
    temperature: float = DEFAULT_TEMPERATURE,
    top_p: float = DEFAULT_TOP_P,
) -> str:
    # 1. 构建消息列表
    messages = []
    for i in range(len(prompt_with_history)):
        if i % 2 == 0:
            messages.append({"role": "user", "content": prompt_with_history[i]})
        else:
            messages.append({"role": "assistant", "content": prompt_with_history[i]})
    
    # 2. 调用 OpenAI API
    response = self.client.chat.completions.create(
        model=self.model,
        messages=messages,
        max_completion_tokens=DEFAULT_MAX_TOKENS if self.model in self._reasoning_models else NOT_GIVEN,
        temperature=temperature if self.model not in self._reasoning_models else NOT_GIVEN,
        top_p=top_p if self.model not in self._reasoning_models else NOT_GIVEN,
        response_format={"type": "json_object"} if guided_decode_json_schema else None,
    )
    
    # 3. 返回响应
    return response.choices[0].message.content
```

**关键点**:
- 推理模型（o1、o3）不支持 temperature 和 top_p
- 支持 JSON 模式（guided_decode_json_schema）
- 消息格式: user/assistant 交替

### 3.3 特殊处理

```python
# 推理模型特殊处理
if self.model in self._reasoning_models:
    # 不设置 temperature 和 top_p
    # 使用 max_completion_tokens 而不是 max_tokens
else:
    # 正常设置参数
```

---

## 4. 其他提供商实现

### 4.1 Anthropic (Claude)

**特点**:
- 使用 `anthropic.Anthropic` 客户端
- 支持系统提示（system_prompt）
- 支持 vision 模型（图像输入）

### 4.2 Google GenAI (Gemini)

**特点**:
- 使用 `google.generativeai` 库
- 支持多模态输入（文本、图像、音频）
- 支持流式响应

### 4.3 Meta (Llama)

**特点**:
- 通过 Together AI 或其他托管服务访问
- 支持开源模型
- 支持自定义 base_url

### 4.4 Together

**特点**:
- 托管多个开源模型
- 支持并发请求
- 支持自定义参数

---

## 5. 工作流程

### 5.1 创建 LLM 实例

```python
# 1. 解析标识符
identifier = "OPENAI::gpt-4::sk-123"

# 2. 调用工厂函数
llm = create(identifier)

# 3. 返回 OPENAI 实例
# llm = OPENAI(config)
```

### 5.2 查询流程

```python
# 1. 单轮查询
response = llm.query("What is AI?")

# 2. 多轮对话
response = llm.chat([
    "What is AI?",
    "AI is...",
    "Tell me more"
])

# 3. 带系统提示的多轮对话
response = llm.chat_with_system_prompt(
    system_prompt="You are a helpful assistant",
    prompt_with_history=["What is AI?", "AI is...", "Tell me more"]
)

# 4. 带重试的查询
response = llm.query_with_retries(
    prompt="What is AI?",
    guided_decode_json_schema='{"type": "object"}'
)
```

---

## 6. 缓存机制

### 6.1 CacheHandler

```python
self.cache_handler: CacheHandler | None = None
```

**功能**:
- 缓存 LLM 响应
- 避免重复查询
- 提高效率

### 6.2 使用场景

- 开发和测试时避免重复调用 API
- 节省 API 成本
- 加快迭代速度

---

## 7. 错误处理

### 7.1 异常类

```python
class RetriesExceededException(Exception):
    # 重试次数超过限制
    
class UnretriableQueryException(Exception):
    # 无法重试的错误（如认证失败）
```

### 7.2 重试策略

```python
# 可重试的错误
- 速率限制（429）
- 服务不可用（503）
- 超时

# 不可重试的错误
- 认证失败（401）
- 无效请求（400）
- 模型不存在（404）
```

---

## 8. 支持的参数

### 8.1 通用参数

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `model` | str | - | 模型名称 |
| `api_key` | str | - | API 密钥 |
| `max_tokens` | int | 2048 | 最大 token 数 |
| `temperature` | float | 0.6 | 温度 |
| `top_p` | float | 0.9 | Top-P 采样 |
| `base_url` | str | - | 自定义 API 端点 |

### 8.2 特殊参数

| 参数 | 提供商 | 说明 |
|------|--------|------|
| `guided_decode_json_schema` | 所有 | 强制 JSON 输出 |
| `cot_end_tokens` | 所有 | CoT 结束标记 |
| `system_prompt` | 所有 | 系统提示词 |

---

## 9. 扩展性

### 9.1 添加新的 LLM 提供商

1. 创建新类继承 `LLM`
2. 实现三个抽象方法
3. 在 `llm.py` 的 `create()` 函数中添加支持

```python
class NEWPROVIDER(LLM):
    def __init__(self, config: LLMConfig) -> None:
        super().__init__(config)
        self.client = NewProviderClient(api_key=self.api_key)
    
    @override
    def query(self, prompt: str, ...) -> str:
        # 实现查询逻辑
        pass
    
    @override
    def chat(self, prompt_with_history: List[str], ...) -> str:
        # 实现多轮对话逻辑
        pass
    
    @override
    def chat_with_system_prompt(self, system_prompt: str, ...) -> str:
        # 实现带系统提示的多轮对话逻辑
        pass
```

---

## 10. 相关文件

- `llm_base.py` - LLM 基类
- `openai.py` - OpenAI 实现
- `anthropic.py` - Anthropic 实现
- `googlegenai.py` - Google GenAI 实现
- `meta.py` - Meta Llama 实现
- `together.py` - Together 实现
- `community_contribution/` - 社区贡献
