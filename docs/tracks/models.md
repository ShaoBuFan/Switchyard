# 模型学习轨道

这条轨道不是训练模型，而是回答平台必须知道的模型问题：**一个模型能做什么、代价多少、什么时候该选它、它会怎样失败。**

训练基础（反向传播、MNIST、PyTorch）在 [`machine_learning`](https://github.com/ShaoBuFan/machine_learning)。本轨道从「模型已经被训练好、要通过 API 服务」开始。

## 与另外两条轨道的关系

```text
machine_learning           Switchyard 模型轨道             平台/Agent
训练原理、梯度、优化   →   服务化知识、评测、能力注册   →   路由依据、价格、Agent 选型
```

- 模型轨道产出的**能力标签、评测分数、价格/延迟基准**写进 `models` / `price_versions`，供网关路由。
- 平台轨道消费这些数据；Agent 轨道用它们选择模型与工具策略。
- 不在 Switchyard 里训练或微调模型；需要时在 `machine_learning` 做实验。

## 主题

### 1. Tokenization 与 token 计数

- BPE/WordPiece 的基本原理；chat template 如何增加 token。
- 不同 Provider 的 tokenizer 不同：同一段中文在 OpenAI、DeepSeek、Anthropic 下 token 数可能差 20%+。
- 计数来源：上游 usage 优先；缺失时按模型 tokenizer 估算；再缺省用字符估算并标 `estimated`。
- 平台用途：TPM 限流、配额预占、成本估算、上下文截断提示。

**实验**：同一组 100 条中英混合文本，对比 `tiktoken`、DeepSeek tokenizer、字符/4 估算的差异；输出 CSV + 误差分布。

### 2. 上下文窗口与输出上限

- `context_window`、`max_output_tokens`、输入+输出的总预算。
- 超长上下文的实际行为：截断、报错、质量下降、价格上升。
- 平台用途：路由过滤（请求长度 > target 上限则跳过）、控制台提示、Agent 上下文管理。

**实验**：构造 4k/32k/128k 输入，测首 token 延迟、总延迟、成本、是否报错；记录各 Provider 的实际限制。

### 3. 采样参数

- `temperature`、`top_p`、`top_k`、`seed`、`stop`、`presence/frequency_penalty`。
- 确定性：哪些 Provider 支持 seed；同一请求多次调用是否稳定。
- 推理模型（reasoning）与普通模型的参数差异；`reasoning_content` 的回传规则。

**实验**：固定 prompt，扫 temperature/top_p，观察输出多样性、工具调用稳定性、JSON 合法率。

### 4. 结构化输出

- JSON mode、JSON schema、function calling 的约束强度。
- 失败模式：截断、额外文本、字段缺失、类型错误、嵌套过深。
- 平台用途：在模型目录里标注 `json` / `json_schema` 能力；控制台提示可靠性。

**实验**：20 个 schema × 5 个模型 × 50 次调用，统计首次合法率、重试后合法率、平均 token 成本。

### 5. 工具调用

- 工具 schema 的表达能力；`tool_choice` 行为；并行工具调用。
- 流式分片：`index`、`id`、`name`、`arguments` 的到达顺序。
- 失败模式：参数 JSON 不完整、调用不存在的工具、漏传必填字段、重复调用。
- 平台用途：路由过滤（请求带 tools 时只选支持工具调用的 target）；Agent 运行时依赖这些语义。

**实验**：用同一组 10 个工具，测各模型的调用准确率、参数合法率、并行调用能力；记录流式分片形状。

### 6. Embeddings 与检索

- 维度、归一化、最大输入、批量限制、价格。
- 用途：控制台搜索、文档检索、Agent 记忆。
- 平台用途：`/v1/embeddings`（P3）的模型目录与计费。

**实验**：同一批文本，比较 2-3 个 embedding 模型的维度、成本、检索召回。

### 7. 多模态

- 图片/音频的 token 计算、尺寸限制、格式支持。
- 平台用途：能力标签、请求体上限、价格估算。
- P3 再展开；P1/P2 不做。

### 8. 评测与路由评分

评测不是刷榜，而是给路由提供可比较的信号：

| 维度 | 指标 | 用途 |
|---|---|---|
| 质量 | 人工/LLM-as-judge 分数、任务成功率 | 路由优先级 |
| 工具调用 | 调用准确率、参数合法率 | Agent 场景路由 |
| 结构化输出 | 首次 JSON 合法率 | 结构化场景路由 |
| 延迟 | TTFT p50/p95、tokens/s | 实时场景路由 |
| 成本 | 每任务成本、每千 token 成本 | 成本上限 |
| 稳定性 | 错误率、超时率、截断率 | 健康度/冷却 |

评测结果存 `eval_runs` / `eval_results`；路由策略可以引用「评测分数 ≥ X」作为条件（P5）。

### 9. 价格与延迟基准

- 每个模型/Provider 的输入、输出、缓存价格；价格版本与生效时间。
- 真实负载下的 TTFT、总延迟、tokens/s；按地区/时段区分。
- 平台用途：控制台定价展示、路由成本估算、毛利分析。

**实验**：固定 20 条 prompt，连续 7 天每天 3 个时段测 TTFT/总延迟/错误率；输出可复现的基准表。

## 实验规范

- 每个实验一个目录，包含 `README.md`、脚本、原始数据、结果 CSV、结论。
- 固定 seed、模型版本、Provider、区域、时间；记录实际跑出来的数字。
- 结论必须写「对平台的含义」：影响哪个字段、哪条路由、哪个价格。
- 失败/异常也记录：限流、超时、内容策略、截断。
- 不在实验里提交真实 API Key；用环境变量。

## 产出物

| 产出 | 消费者 |
|---|---|
| 模型能力表（context、tools、json、vision、reasoning） | `models.capabilities`、路由过滤 |
| token 计数与估算误差 | 限流、配额、成本估算 |
| 评测集与分数 | `eval_*`、路由评分（P5） |
| 价格/延迟基准 | 控制台、路由、毛利分析 |
| 失败模式清单 | 错误映射、控制台提示、Agent 重试策略 |

## 学习路径

1. 复习 `machine_learning` 的反向传播与训练基础（知道模型为什么能工作）。
2. 读 nanoGPT / GPT 结构，理解 token、上下文、采样。
3. 读 OpenAI Chat Completions 与 Anthropic Messages 的协议差异。
4. 做 token 计数与工具调用两个实验。
5. 做结构化输出与延迟/成本基准。
6. 把结论写进模型目录与路由条件。

## 非目标

- 从零训练/微调基础模型
- GPU kernel、推理引擎优化
- 刷公开榜单
- 用客户数据做评测（除非租户显式授权且脱敏）

## 开放问题

- P1 是否引入真正的 tokenizer，还是先用字符估算？（建议估算，P3 引入）
- 评测用人工还是 LLM-as-judge？如何校准？
- 多 Provider 同一模型的分数如何可比？
- 评测频率与成本如何平衡？
