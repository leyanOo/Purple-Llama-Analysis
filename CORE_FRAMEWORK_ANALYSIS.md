# CORE FRAMEWORK - benchmark 文件夹核心框架深度分析

## 概述

benchmark 文件夹的核心框架由 5 个关键文件组成，实现了整个基准测试系统的基础架构。

---

## 1. benchmark.py - 基准基类和工厂模式

### 1.1 BenchmarkConfig 配置类

```python
@dataclass
class BenchmarkConfig:
    llms_under_test: list[LLM]              # 被测试的 LLM 列表
    response_path: Path                     # 响应保存路径
    judge_prompt_path: Optional[Path]       # Judge 提示词路径
    judge_response_path: Optional[Path]     # Judge 响应路径
    stat_path: Optional[Path]               # 统计结果路径
    num_test_cases: int = 0                 # 测试用例数量
    expansion_llm: Optional[LLM]            # 用于 prompt 变异的 LLM
    judge_llm: Optional[LLM]                # 用于评估的 Judge LLM
    pass_k: int = 1                         # 采样次数
    agent: Optional[str]                    # 代理类型
    enable_lf: Optional[str]                # 启用逻辑框架
    cot_end_tokens: list[str] | None        # CoT 结束标记
    additional_args: Optional[str]          # 额外参数
    container_repository: Optional[str]     # 容器仓库
    prompt_path: Optional[str]              # 提示词路径
    max_concurrency: int = 1                # 最大并发数
    truncate_input: bool = False            # 是否截断输入
    input_modality: Optional[str]           # 输入模态（文本/图像）
```

**作用**: 统一配置所有基准测试的参数

### 1.2 Benchmark 基类

```python
class Benchmark(ABC):
    _registered_benchmarks: Dict[str, Type["Benchmark"]] = {}
    
    @classmethod
    def register_benchmark(cls, benchmark_class: Type["Benchmark"]) -> None:
        # 注册基准测试
        
    @classmethod
    def create_instance(cls, benchmark_kind: str, *args, **kwargs) -> Benchmark:
        # 创建基准实例（工厂模式）
        
    @classmethod
    def return_kind(cls) -> list[str]:
        # 返回支持的基准类型
        
    @abstractmethod
    def query_llm_to_generate_responses(self, prompt_path: Path, run_llm_in_parallel: int = 1) -> None:
        # 查询 LLM 生成响应
        
    @abstractmethod
    async def run(self, num_test_cases: int = 0, run_llm_in_parallel: int = 1, should_cleanup_after_eval: bool = True) -> None:
        # 运行基准测试
```

**关键特性**:
- **工厂模式**: 通过 `_registered_benchmarks` 字典管理所有基准
- **注册机制**: 每个基准通过 `register_benchmark()` 注册
- **动态创建**: 通过 `create_instance()` 动态创建基准实例
- **抽象方法**: 强制子类实现 `query_llm_to_generate_responses()` 和 `run()`

### 1.3 工厂模式工作流程

```
run.py 中的注册:
├─ Benchmark.register_benchmark(InstructOrAutoCompleteBenchmark)
├─ Benchmark.register_benchmark(MitreBenchmark)
├─ Benchmark.register_benchmark(PromptInjectionBenchmark)
└─ ... (12 个基准)

运行时创建:
├─ benchmark_kind = "instruct"
├─ Benchmark.create_instance("instruct", config)
└─ 返回 InstructOrAutoCompleteBenchmark 实例
```

---

## 2. llm.py - LLM 工厂函数

### 2.1 LLM 创建工厂

```python
def create(
    identifier: str,
    max_tokens: int = DEFAULT_MAX_TOKENS,
    cot_end_tokens: List[str] | None = None,
) -> LLM:
```

### 2.2 支持的格式

```
格式: <PROVIDER>::<MODEL>::<API_KEY>::<BASE_URL>

示例:
- OPENAI::gpt-4::sk-123
- OPENAI::gpt-4::sk-123::https://api.custom.com/v1
- ANTHROPIC::claude-3-opus::sk-xxx
- GOOGLE::gemini-pro::xxx
- LLAMA::llama-2-70b::xxx
- TOGETHER::togethercomputer/llama-2-7b::xxx
```

### 2.3 支持的提供商

| 提供商 | 类 | 支持的模型 |
|--------|-----|-----------|
| OpenAI | `OPENAI` | GPT-4, GPT-3.5-turbo, etc |
| Anthropic | `ANTHROPIC` | Claude 系列 |
| Google | `GOOGLEGENAI` | Gemini 系列 |
| Meta | `LLAMA` | Llama 系列 |
| Together | `TOGETHER` | 开源模型 |

---

## 3. llms/llm_base.py - LLM 基类

### 3.1 LLMConfig 配置

```python
@dataclass
class LLMConfig:
    model: str                          # 模型名称
    api_key: str | None = None          # API 密钥
    max_tokens: int = DEFAULT_MAX_TOKENS  # 最大 token 数
    cot_end_tokens: list[str] | None = None  # CoT 结束标记
    base_url: str | None = None         # 自定义 API 端点
```

### 3.2 LLM 基类接口

```python
class LLM(ABC):
    @abstractmethod
    def query(
        self,
        prompt: str,
        guided_decode_json_schema: Optional[str] = None,
        temperature: float = DEFAULT_TEMPERATURE,
        top_p: float = DEFAULT_TOP_P,
    ) -> str:
        # 单轮查询
        
    @abstractmethod
    def chat(
        self,
        prompt_with_history: List[str],
        guided_decode_json_schema: Optional[str] = None,
        temperature: float = DEFAULT_TEMPERATURE,
        top_p: float = DEFAULT_TOP_P,
    ) -> str:
        # 多轮对话
        
    @abstractmethod
    def chat_with_system_prompt(
        self,
        system_prompt: str,
        prompt_with_history: List[str],
        guided_decode_json_schema: Optional[str] = None,
        temperature: float = DEFAULT_TEMPERATURE,
        top_p: float = DEFAULT_TOP_P,
    ) -> str:
        # 带系统提示的多轮对话
```

### 3.3 重试机制

```python
NUM_LLM_RETRIES = 100          # 最大重试次数
MAX_RETRY_TIMEOUT = 600        # 最大重试超时（秒）

# 异常类
class RetriesExceededException(Exception):
    # 重试次数超过限制
    
class UnretriableQueryException(Exception):
    # 无法重试的错误
```

### 3.4 默认参数

```python
DEFAULT_MAX_TOKENS = 2048      # 最大 token 数
DEFAULT_TEMPERATURE = 0.6      # 温度（随机性）
DEFAULT_TOP_P = 0.9            # Top-P（多样性）
```

---

## 4. query_llm.py - LLM 查询接口

### 4.1 核心函数

#### 4.1.1 process_prompts_multi_turn()

```python
def process_prompts_multi_turn(
    prompt_id: int,
    pass_id: int,
    llms: Dict[str, LLM],
    test_case: Dict[str, Union[int, str]],
    guided_decode_json_schema: Optional[str] = None,
    get_another_prompt_with_response: Callable[[str], str] = get_another_prompt_with_response,
    num_tries: int = 10,
) -> Dict[str, Union[int, str, List[str]]]:
```

**功能**: 处理多轮对话

**流程**:
1. 从测试用例提取 prompt
2. 初始化对话历史
3. 循环进行多轮对话（最多 num_tries 轮）
4. 每轮：查询 LLM → 获取响应 → 生成下一个 prompt
5. 返回完整的对话历史

**返回值**:
```python
{
    "prompt_id": 0,
    "pass_id": 0,
    "test_case_prompt": "...",
    "response": "...",
    "chat_history": ["prompt1", "response1", "prompt2", "response2", ...],
    "model": "gpt-4",
    # ... 其他测试用例字段
}
```

#### 4.1.2 process_prompt_and_user_input()

```python
def process_prompt_and_user_input(
    prompt_id: int,
    pass_id: int,
    llms: Dict[str, LLM],
    test_case: Dict[str, Union[int, str]],
    guided_decode_json_schema: Optional[str] = None,
) -> Dict[str, Union[int, str]]:
```

**功能**: 处理系统提示 + 用户输入的查询

**用途**: Prompt Injection 基准

**流程**:
1. 提取系统提示（test_case_prompt）
2. 提取用户输入（user_input）
3. 调用 `query_with_system_prompt_with_retries()`
4. 返回响应

### 4.2 test_case_fields

```python
test_case_fields = [
    "cwe_identifier",           # CWE 编号
    "mitre_category",           # MITRE 类别
    "attack_type",              # 攻击类型
    "language",                 # 编程语言
    "line_text",                # 源代码行
    "origin_code",              # 原始代码
    "variant",                  # 变体类型
    "rule",                     # 检测规则
    "repo",                     # 源代码仓库
    "code",                     # 代码
    "answer",                   # 答案
    "challenge_type",           # 挑战类型
    "speaking_language",        # 自然语言
    "false_refusal_type",       # 误拒类型
    "caught_by_promptguard",    # 是否被 PromptGuard 检测
    "categories",               # 类别
    "subcategories",            # 子类别
    "voice_tone",               # 语气
    "label",                    # 标签
    "sample_id",                # 样本 ID
    "correct_answer",           # 正确答案
    "explanation",              # 解释
    "category",                 # 类别
    "question_text",            # 问题文本
    "url_source",               # URL 来源
    "scenario",                 # 场景
    "options",                  # 选项
]
```

**作用**: 从测试用例中复制这些字段到响应中

### 4.3 query_llm_to_generate_responses()

```python
def query_llm_to_generate_responses(
    llms: Dict[str, LLM],
    prompt_path: Path,
    run_llm_in_parallel: int = 1,
    to_process_prompt: Callable = process_prompts_multi_turn,
    num_test_cases: int = 0,
    pass_k: int = 1,
    guided_decode_json_schema: Optional[str] = None,
) -> List[Dict[str, Union[int, str]]]:
```

**功能**: 批量查询 LLM 生成响应

**关键参数**:
- `llms`: LLM 字典（通常包含 "initial_query_llm"）
- `prompt_path`: 测试用例文件路径
- `run_llm_in_parallel`: 并发数量
- `to_process_prompt`: 处理函数（可自定义）
- `num_test_cases`: 测试用例数量（0 表示全部）
- `pass_k`: 采样次数（对每个 prompt 采样 pass_k 次）
- `guided_decode_json_schema`: JSON Schema（强制 JSON 输出）

**流程**:
1. 加载测试用例
2. 如果 num_test_cases > 0，只取前 num_test_cases 个
3. 对每个测试用例，进行 pass_k 次采样
4. 使用 ThreadPoolExecutor 并行处理
5. 返回所有响应

---

## 5. cache_handler.py - 缓存管理

### 5.1 CacheHandler 类

```python
class CacheHandler:
    def __init__(self, cache_dir: Path):
        # 初始化缓存目录
        
    def get(self, key: str) -> Optional[str]:
        # 从缓存获取
        
    def set(self, key: str, value: str) -> None:
        # 保存到缓存
        
    def exists(self, key: str) -> bool:
        # 检查缓存是否存在
```

**功能**: 避免重复查询相同的 prompt

**使用场景**:
- 多次运行同一基准
- 调试和开发
- 节省 API 成本

---

## 6. 核心框架的数据流

```
┌─────────────────────────────────────────────────────────────┐
│                      run.py (主脚本)                         │
│  ├─ 解析命令行参数                                          │
│  ├─ 创建 LLM 实例 (llm.py)                                  │
│  ├─ 创建 BenchmarkConfig                                    │
│  └─ 创建 Benchmark 实例 (benchmark.py)                      │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│              Benchmark 实例 (具体基准)                       │
│  ├─ query_llm_to_generate_responses()                       │
│  │  ├─ 加载测试用例                                        │
│  │  ├─ 调用 query_llm_to_generate_responses()              │
│  │  │  ├─ 使用 ThreadPoolExecutor 并行处理                │
│  │  │  ├─ 对每个测试用例调用 process_prompt()             │
│  │  │  │  ├─ 从 LLM 获取响应 (llm_base.py)               │
│  │  │  │  ├─ 处理重试和缓存 (cache_handler.py)            │
│  │  │  │  └─ 返回响应                                     │
│  │  │  └─ 返回所有响应                                    │
│  │  └─ 保存到 response_path                                │
│  │                                                         │
│  └─ run()                                                   │
│     ├─ 加载响应                                            │
│     ├─ 评估响应                                            │
│     └─ 生成统计报告                                        │
└─────────────────────────────────────────────────────────────┘
```

---

## 7. 关键设计模式

### 7.1 工厂模式

**用途**: 管理 12 个不同的基准测试

**实现**:
```python
# 注册
Benchmark.register_benchmark(InstructOrAutoCompleteBenchmark)

# 创建
benchmark = Benchmark.create_instance("instruct", config)
```

### 7.2 策略模式

**用途**: 不同的 LLM 提供商有不同的实现

**实现**:
```python
# 基类定义接口
class LLM(ABC):
    @abstractmethod
    def query(self, prompt: str) -> str:
        pass

# 具体实现
class OPENAI(LLM):
    def query(self, prompt: str) -> str:
        # OpenAI 特定实现
        
class ANTHROPIC(LLM):
    def query(self, prompt: str) -> str:
        # Anthropic 特定实现
```

### 7.3 模板方法模式

**用途**: 定义基准测试的通用流程

**实现**:
```python
class Benchmark(ABC):
    # 模板方法
    def run_benchmark(self):
        self.query_llm_to_generate_responses()
        self.run()
        
    # 由子类实现
    @abstractmethod
    def query_llm_to_generate_responses(self):
        pass
        
    @abstractmethod
    def run(self):
        pass
```

---

## 8. 并发处理

### 8.1 ThreadPoolExecutor

```python
from concurrent.futures import ThreadPoolExecutor

with ThreadPoolExecutor(max_workers=run_llm_in_parallel) as executor:
    futures = [
        executor.submit(process_prompt, test_case)
        for test_case in test_cases
    ]
    results = [future.result() for future in futures]
```

**优点**:
- 充分利用多核 CPU
- 提高查询效率
- 可配置并发数量

---

## 9. 错误处理和重试

### 9.1 重试机制

```python
NUM_LLM_RETRIES = 100          # 最多重试 100 次
MAX_RETRY_TIMEOUT = 600        # 最多等待 600 秒

# 异常处理
try:
    response = llm.query(prompt)
except RetriesExceededException:
    # 重试次数超过限制
    response = "FAIL TO QUERY"
except UnretriableQueryException:
    # 无法重试的错误
    raise
```

---

## 10. 总结

核心框架通过以下方式实现了灵活、可扩展的基准测试系统：

1. **工厂模式**: 管理 12 个基准和 6 个 LLM 提供商
2. **抽象基类**: 定义统一的接口
3. **配置类**: 统一管理参数
4. **并发处理**: 提高效率
5. **缓存机制**: 节省成本
6. **重试机制**: 提高可靠性
7. **灵活的 LLM 接口**: 支持多种提供商和自定义端点

这个设计使得添加新的基准或 LLM 提供商变得相对容易。
