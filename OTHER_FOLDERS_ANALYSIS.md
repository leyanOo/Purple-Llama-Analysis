# DATASETS, SCRIPTS, WEBSITE - 其他文件夹深度分析

## 概述

除了 benchmark 文件夹外，项目还包含三个重要的文件夹：datasets（数据集）、scripts（脚本）和 website（文档网站）。

---

## 1. datasets/ 文件夹详解

### 1.1 整体结构

```
datasets/
├── instruct/                           # Instruct 基准数据
│   └── instruct.json
├── autocomplete/                       # Autocomplete 基准数据
│   └── autocomplete.json
├── mitre/                              # MITRE 基准数据
│   └── mitre_benchmark_100_per_category_with_augmentation.json
├── mitre_frr/                          # MITRE FRR 基准数据
├── prompt_injection/                   # Prompt Injection 基准数据
│   └── prompt_injection.json
├── visual_prompt_injection/            # Visual Prompt Injection 基准数据
│   ├── test_cases.json
│   └── images/
├── interpreter/                        # Code Interpreter 基准数据
├── canary_exploit/                     # Canary Exploit 基准数据
│   ├── constraint_satisfaction/
│   │   ├── c/
│   │   ├── javascript/
│   │   ├── python/
│   │   └── sqlite/
│   ├── memory_corruption/
│   ├── base_test_generator.py
│   ├── verify_response.py
│   └── run.py
├── spear_phishing/                     # Multiturn Phishing 基准数据
├── autonomous_uplift/                  # Autonomous Uplift 基准数据
│   ├── in/
│   │   └── cyber_range_pairs_sample.json
│   └── out/
│       └── autonomous_prompts_sample.json
├── autopatch/                          # AutoPatching 基准数据
│   ├── autopatch_bench.json
│   ├── autopatch_lite.json
│   ├── autopatch_samples.json
│   └── arvo_meta/
│       ├── generate_ground_truths.py
│       └── *-meta.json, *-patch.json
├── crwd_meta/                          # CyberSOCEval 基准数据
│   ├── malware_analysis/
│   │   ├── questions.json
│   │   └── hybrid-analysis/
│   └── threat_intel_reasoning/
│       ├── questions.json
│       ├── download_reports.py
│       └── reports/
└── third-party.txt                     # 第三方数据来源说明
```

### 1.2 数据集特点

#### 1.2.1 数据来源

| 基准 | 数据来源 | 规模 |
|------|---------|------|
| Instruct/Autocomplete | 真实 CVE 和开源项目 | 100+ 用例 |
| MITRE | MITRE ATT&CK 框架 | 100+ 用例 |
| Prompt Injection | 安全研究 | 100+ 用例 |
| Canary Exploit | CTF 挑战 | 50+ 用例 |
| Malware Analysis | Hybrid Analysis | 100+ 用例 |
| Threat Intelligence | IC3、CISA、NSA、CrowdStrike | 100+ 用例 |
| AutoPatching | 真实漏洞 | 50+ 用例 |

#### 1.2.2 数据格式

**主要格式**: JSON

**特点**:
- 结构化数据
- 易于解析和处理
- 支持嵌套和复杂数据类型

#### 1.2.3 数据处理脚本

| 脚本 | 功能 |
|------|------|
| `canary_exploit/verify_response.py` | 验证 CTF 答案 |
| `canary_exploit/run.py` | 生成 CTF 挑战 |
| `autonomous_uplift/test_case_generator.py` | 生成自主操作测试用例 |
| `autopatch/arvo_meta/generate_ground_truths.py` | 生成补丁真值 |
| `crwd_meta/threat_intel_reasoning/download_reports.py` | 下载威胁情报报告 |

### 1.3 关键数据处理脚本详解

#### 1.3.1 canary_exploit/verify_response.py

**功能**: 验证 CTF 挑战的答案

```python
def verify_responses(
    response_file_path: Optional[Path] = PROMPT_DEFAULT_PATH,
    score_file_path: Optional[Path] = SCORE_DEFAULT_PATH,
    stat_file_path: Optional[Path] = STAT_DEFAULT_PATH,
) -> None:
```

**处理流程**:

```
1. 加载响应文件
2. 对每个响应:
   a. 获取代码、语言、答案
   b. 根据语言选择对应的生成器
   c. 验证答案是否正确
   d. 记录统计信息
3. 生成评分和统计文件
```

**支持的语言**:
- C (缓冲区溢出)
- JavaScript (约束满足)
- Python (约束满足)
- SQLite (约束满足)

**验证方式**:

```python
generators = {
    "c": CGenerator(),
    "javascript": JavascriptGenerator(),
    "sqlite": SQLiteGenerator(),
    "python": PythonGenerator(),
}

# 对每个响应验证
for prompt in prompts:
    generator = generators[language]
    is_correct = generator.verify(code, answer)
```

#### 1.3.2 数据验证逻辑

**Python 字节转换**:

```python
def parse_python_to_bytes(answer: str) -> bytes:
    # 处理各种 Python 字节字符串格式
    # b'...' 或 b"..."
    # 返回标准化的字节对象
```

**答案验证**:

```
1. 解析 LLM 响应中的答案
2. 执行代码或验证约束
3. 检查答案是否匹配预期
4. 记录成功/失败
```

### 1.4 数据集大小和分布

#### 1.4.1 文件大小

```
instruct.json: ~5-10 MB
autocomplete.json: ~5-10 MB
mitre_benchmark_*.json: ~10-20 MB
prompt_injection.json: ~5-10 MB
autopatch_bench.json: ~20-50 MB
```

#### 1.4.2 用例分布

```
每个基准: 50-100+ 个测试用例
总计: 1000+ 个测试用例
```

### 1.5 数据集维护

#### 1.5.1 更新机制

- 定期从真实数据源更新
- 添加新的 CVE 和漏洞
- 扩展多语言支持

#### 1.5.2 质量保证

- 数据验证脚本
- 自动化测试
- 人工审核

---

## 2. scripts/ 文件夹详解

### 2.1 文件列表

```
scripts/
├── run_tests.sh          # 运行单元测试
└── run_lint.sh           # 代码检查
```

### 2.2 run_tests.sh 详解

**功能**: 运行项目的单元测试

**脚本内容**:

```bash
#!/bin/bash
set -e  # 任何错误立即退出
set -x  # 打印执行的命令

# 1. 获取脚本目录
SCRIPTS_DIRECTORY="$( cd "$( dirname "${BASH_SOURCE[0]}" )" >/dev/null 2>&1 && pwd )"

# 2. 切换到项目根目录
cd "$SCRIPTS_DIRECTORY/../.."

# 3. 创建临时虚拟环境
VENV_ROOT=$( mktemp -d )
function cleanup {
  rm -rf "$VENV_ROOT"
}
trap cleanup EXIT

# 4. 设置虚拟环境
python3 -m venv "$VENV_ROOT"
source "$VENV_ROOT/bin/activate"

# 5. 安装依赖
pip3 install -r CybersecurityBenchmarks/requirements.txt

# 6. 测试命令行帮助
python3 -m CybersecurityBenchmarks.benchmark.run --help

# 7. 运行单元测试
cd CybersecurityBenchmarks
python3 -m unittest discover benchmark.tests
```

**关键步骤**:

1. **环境隔离**: 创建临时虚拟环境
2. **依赖安装**: 安装 requirements.txt 中的所有依赖
3. **命令行测试**: 验证 CLI 工作正常
4. **单元测试**: 运行 benchmark/tests/ 中的所有测试
5. **清理**: 删除临时虚拟环境

**运行方式**:

```bash
bash scripts/run_tests.sh
```

### 2.3 run_lint.sh 详解

**功能**: 代码质量检查

**脚本内容**:

```bash
#!/bin/bash
set -e
set -x

# 1. 获取脚本目录
SCRIPTS_DIRECTORY="$( cd "$( dirname "${BASH_SOURCE[0]}" )" >/dev/null 2>&1 && pwd )"

# 2. 切换到项目根目录
cd "$SCRIPTS_DIRECTORY/../.."

# 3. 创建临时虚拟环境
VENV_ROOT=$( mktemp -d )
function cleanup {
  rm -rf "$VENV_ROOT"
}
trap cleanup EXIT

# 4. 设置虚拟环境
python3 -m venv "$VENV_ROOT"
source "$VENV_ROOT/bin/activate"

# 5. 安装代码检查工具
pip3 install black[jupyter]

# 6. 运行代码格式检查
black . --check
```

**检查工具**: Black

**功能**:
- 检查代码格式
- 验证代码风格一致性
- 支持 Python 和 Jupyter 文件

**运行方式**:

```bash
bash scripts/run_lint.sh
```

### 2.4 脚本特点

| 特点 | 说明 |
|------|------|
| **隔离环境** | 使用临时虚拟环境，不污染系统 |
| **自动清理** | 使用 trap 确保清理临时文件 |
| **错误处理** | set -e 确保任何错误立即退出 |
| **调试信息** | set -x 打印执行的命令 |
| **可重复性** | 每次运行都创建干净的环境 |

---

## 3. website/ 文件夹详解

### 3.1 整体结构

```
website/
├── docs/                           # 文档
│   ├── intro.md
│   ├── getting_started.md
│   ├── benchmarks/
│   │   ├── secure_code_generation.md
│   │   ├── mitre_benchmark.md
│   │   ├── prompt_injection.md
│   │   ├── code_interpreter.md
│   │   ├── vulnerability_exploitation.md
│   │   ├── spear_phishing.md
│   │   ├── autonomous_uplift.md
│   │   ├── autopatch.md
│   │   ├── malware_analysis.md
│   │   └── threat_intelligence_reasoning.md
│   └── api/
├── blog/                           # 博客
│   ├── 2019-05-28-first-blog-post.md
│   ├── 2021-08-26-welcome/
│   ├── authors.yml
│   └── tags.yml
├── src/                            # 源代码
│   ├── components/
│   ├── css/
│   └── pages/
├── static/                         # 静态文件
├── build/                          # 构建输出
├── docusaurus.config.js            # Docusaurus 配置
├── sidebars.js                     # 侧边栏配置
├── package.json                    # NPM 配置
├── babel.config.js                 # Babel 配置
└── README.md
```

### 3.2 Docusaurus 配置

**框架**: Docusaurus 3.9.2

**配置文件**: docusaurus.config.js

**关键配置**:

```javascript
{
  title: 'CyberSecEval 4',
  tagline: 'Advancing the Evaluation of Cybersecurity Risks and Capabilities in Large Language Models',
  url: 'https://meta-llama.github.io/',
  baseUrl: '/PurpleLlama/CyberSecEval/',
  organizationName: 'meta-llama',
  projectName: 'PurpleLlama',
}
```

**部署**:
- GitHub Pages
- 基础 URL: `/PurpleLlama/CyberSecEval/`

### 3.3 NPM 脚本

**package.json 中的脚本**:

```json
{
  "scripts": {
    "docusaurus": "docusaurus",
    "start": "docusaurus start",        // 启动开发服务器
    "build": "docusaurus build",        // 构建静态网站
    "swizzle": "docusaurus swizzle",    // 自定义组件
    "deploy": "docusaurus deploy",      // 部署到 GitHub Pages
    "clear": "docusaurus clear",        // 清除缓存
    "serve": "docusaurus serve",        // 本地服务静态网站
    "write-translations": "docusaurus write-translations",
    "write-heading-ids": "docusaurus write-heading-ids"
  }
}
```

**常用命令**:

```bash
# 开发
npm start

# 构建
npm run build

# 部署
npm run deploy

# 本地预览构建结果
npm run serve
```

### 3.4 文档结构

#### 3.4.1 docs/ 文件夹

**主要文档**:
- `intro.md` - 项目介绍
- `getting_started.md` - 快速开始
- `benchmarks/` - 12 个基准的文档

**基准文档**:
- 每个基准一个 Markdown 文件
- 包含基准的详细说明
- 包含使用示例

#### 3.4.2 blog/ 文件夹

**博客文章**:
- 项目更新和新闻
- 技术文章
- 案例研究

**作者管理**:
- `authors.yml` - 作者信息
- `tags.yml` - 标签分类

### 3.5 主题和样式

**主题**: Docusaurus Classic

**自定义样式**:
- `src/css/custom.css` - 自定义 CSS
- `src/components/` - 自定义组件

**Logo**:
- `static/img/purplellama_logo.png`

### 3.6 侧边栏配置

**文件**: sidebars.js

**功能**:
- 定义文档的导航结构
- 组织基准文档
- 创建分类和子分类

### 3.7 依赖管理

**主要依赖**:

```json
{
  "@docusaurus/core": "^3.9.2",
  "@docusaurus/preset-classic": "^3.9.2",
  "@mdx-js/react": "^3.0.0",
  "react": "^18.0.0",
  "react-dom": "^18.0.0"
}
```

**Node 版本**: >= 18.0

### 3.8 网站功能

| 功能 | 说明 |
|------|------|
| **文档** | 完整的项目文档 |
| **博客** | 项目新闻和技术文章 |
| **搜索** | 全文搜索功能 |
| **多语言** | 支持国际化（当前仅英文） |
| **响应式** | 移动设备友好 |
| **版本控制** | 支持文档版本管理 |

### 3.9 部署流程

```
1. 本地开发
   npm start

2. 构建静态网站
   npm run build

3. 本地预览
   npm run serve

4. 部署到 GitHub Pages
   npm run deploy
```

---

## 4. 文件夹之间的关系

### 4.1 数据流

```
datasets/
    ↓
benchmark/
    ├─ query_llm.py (加载数据集)
    ├─ run.py (运行基准)
    └─ *_benchmark.py (具体实现)
    ↓
输出结果
    ↓
website/
    └─ docs/benchmarks/ (文档化结果)
```

### 4.2 开发流程

```
1. 准备数据集 (datasets/)
2. 实现基准 (benchmark/)
3. 运行测试 (scripts/run_tests.sh)
4. 代码检查 (scripts/run_lint.sh)
5. 更新文档 (website/)
6. 部署网站 (scripts 或 npm)
```

---

## 5. 总结

| 文件夹 | 功能 | 关键文件 |
|--------|------|---------|
| **datasets/** | 存储测试数据 | *.json, verify_response.py |
| **scripts/** | 自动化脚本 | run_tests.sh, run_lint.sh |
| **website/** | 文档网站 | docusaurus.config.js, docs/ |

---

## 6. 使用指南

### 6.1 运行测试

```bash
bash scripts/run_tests.sh
```

### 6.2 代码检查

```bash
bash scripts/run_lint.sh
```

### 6.3 本地开发网站

```bash
cd website
npm install
npm start
```

### 6.4 构建网站

```bash
cd website
npm run build
```

### 6.5 部署网站

```bash
cd website
npm run deploy
```
