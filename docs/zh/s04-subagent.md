# s04: Subagents (子智能体)

`s01 > s02 > s03 > [ s04 ] s05 > s06 | s07 > s08 > s09 > s10 > s11 > s12`

> *"大任务拆小, 每个小任务干净的上下文"* -- 子智能体用独立 messages[], 不污染主对话。
>
> **Harness 层**: 上下文隔离 -- 守护模型的思维清晰度。

## 问题

智能体工作越久, messages 数组越胖。每次读文件、跑命令的输出都永久留在上下文里。"这个项目用什么测试框架?" 可能要读 5 个文件, 但父智能体只需要一个词: "pytest"。

子智能体的全部消息历史（可能 30+ 次工具调用）都被丢弃。父智能体只收到一段摘要, 作为一个普通的 `tool_result`。

## 解决方案

```
Parent agent                     Subagent
+------------------+             +------------------+
| messages=[...]   |             | messages=[]      | <-- 全新
|                  |  dispatch   |                  |
| tool: task       | ----------> | while tool_use:  |
|   prompt="..."   |             |   call tools     |
|                  |  summary    |   append results |
|   result = "..." | <---------- | return last text |
+------------------+             +------------------+

父上下文保持干净。子智能体上下文被丢弃。
```

## 工作原理

1. 父智能体有一个 `task` 工具。子智能体拥有除 `task` 外的所有基础工具 (禁止递归生成)。

```python
PARENT_TOOLS = CHILD_TOOLS + [
    {"name": "task",
     "description": "Spawn a subagent with fresh context.",
     "input_schema": {
         "type": "object",
         "properties": {"prompt": {"type": "string"}},
         "required": ["prompt"],
     }},
]
```

<details>
<summary>🤖 代码解释：task 工具定义</summary>

```
PARENT_TOOLS = CHILD_TOOLS + [
    {"name": "task",
     "description": "Spawn a subagent with fresh context.",
     "input_schema": {
         "type": "object",
         "properties": {"prompt": {"type": "string"}},
         "required": ["prompt"],
     }}
]
    -- 父工具体 = 子工具 + task 工具
    -- task 只有一个参数: prompt（要子智能体做的事）
    -- 子智能体没有 task 工具（防止递归派生）
```

</details>

2. 子智能体以 `messages=[]` 启动, 运行自己的循环。只有最终文本返回给父智能体。

```python
def run_subagent(prompt: str) -> str:
    sub_messages = [{"role": "user", "content": prompt}]
    for _ in range(30):  # safety limit
        response = client.messages.create(
            model=MODEL, system=SUBAGENT_SYSTEM,
            messages=sub_messages,
            tools=CHILD_TOOLS, max_tokens=8000,
        )
        sub_messages.append({"role": "assistant",
                             "content": response.content})
        if response.stop_reason != "tool_use":
            break
        results = []
        for block in response.content:
            if block.type == "tool_use":
                handler = TOOL_HANDLERS.get(block.name)
                output = handler(**block.input)
                results.append({"type": "tool_result",
                    "tool_use_id": block.id,
                    "content": str(output)[:50000]})
        sub_messages.append({"role": "user", "content": results})
    return "".join(
        b.text for b in response.content if hasattr(b, "text")
    ) or "(no summary)"
```

<details>
<summary>🤖 代码解释：run_subagent 独立循环</summary>

```
run_subagent("这个项目用什么测试框架？"):
    sub_messages = [{"role": "user", "content": "..."}]
        -- 干净的空上下文

    for _ in range(30):              # 安全上限，防止无限循环
        response = 问LLM(sub_messages)

        if 不需要工具:
            break                    # 子智能体完成任务，退出循环

        for 工具 in response:
            结果 = dispatch_map[工具名](**参数)  # 执行工具
            sub_messages.append(结果)           # 工具结果留在子上下文

    return 提取response中的文本
        -- 子智能体的全部消息历史被丢弃
        -- 只返回一段摘要文字给父智能体
```

关键：子智能体做了 30 次工具调用，但父智能体只收到一个字符串。

</details>

## 变更内容

| 组件          | 之前 (s03)        | 之后 (s04)                 |
|---------------|-------------------|----------------------------|
| 工具          | 5                 | 5 (基础) + task (父)       |
| 上下文        | 单一共享          | 父 + 子隔离                |
| 子智能体      | 无                | `run_subagent()` 函数      |
| 返回值        | 无                | 只返回摘要文本              |

## 试一试

```sh
cd /home/timywel/AI_Product/agent_learning
python agents/s04_subagent.py
```

试试这些 prompt (英文 prompt 对 LLM 效果更好, 也可以用中文):

1. `Use a subtask to find what testing framework this project uses`
2. `Delegate: read all .py files and summarize what each one does`
3. `Use a task to create a new module, then verify it from here`

<details>
<summary>📊 详细交互流程：子智能体循环</summary>

### 一次性委托

```
父:
  用户 ──→ LLM ──→ task(prompt="what framework?")
                  ↓
              子智能体启动 (messages=[])
                  ↓
              sub: LLM ──→ stop_reason="end_turn"
                      ↓
                  返回 "pytest"
                  ↓
  父: LLM ──→ stop_reason="end_turn" ──→ 返回答案
```

### 多轮委托（子智能体需要工具）

```
父:
  用户 ──→ LLM ──→ task(prompt="read all .py files")
                  ↓
              子智能体启动 (messages=[])
第1轮（子）:
  sub: LLM ──→ read_file(a.py) ──→ 结果入 messages
第2轮（子）:
  sub: LLM ──→ read_file(b.py) ──→ 结果入 messages
第3轮（子）:
  sub: LLM ──→ stop_reason="end_turn"
              ↓
          返回摘要
                  ↓
  父: LLM ──→ stop_reason="end_turn" ──→ 返回答案
```

</details>
