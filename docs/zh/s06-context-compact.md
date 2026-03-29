# s06: Context Compact (上下文压缩)

`s01 > s02 > s03 > s04 > s05 > [ s06 ] | s07 > s08 > s09 > s10 > s11 > s12`

> *"上下文总会满, 要有办法腾地方"* -- 三层压缩策略, 换来无限会话。
>
> **Harness 层**: 压缩 -- 干净的记忆, 无限的会话。

## 问题

上下文窗口是有限的。读一个 1000 行的文件就吃掉 ~4000 token; 读 30 个文件、跑 20 条命令, 轻松突破 100k token。不压缩, 智能体根本没法在大项目里干活。

## 解决方案

三层压缩, 激进程度递增:

```
Every turn:
+------------------+
| Tool call result |
+------------------+
        |
        v
[Layer 1: micro_compact]        (silent, every turn)
  Replace tool_result > 3 turns old
  with "[Previous: used {tool_name}]"
        |
        v
[Check: tokens > 50000?]
   |               |
   no              yes
   |               |
   v               v
continue    [Layer 2: auto_compact]
              Save transcript to .transcripts/
              LLM summarizes conversation.
              Replace all messages with [summary].
                    |
                    v
            [Layer 3: compact tool]
              Model calls compact explicitly.
              Same summarization as auto_compact.
```

## 工作原理

1. **第一层 -- micro_compact**: 每次 LLM 调用前, 将旧的 tool result 替换为占位符。

```python
def micro_compact(messages: list) -> list:
    tool_results = []
    for i, msg in enumerate(messages):
        if msg["role"] == "user" and isinstance(msg.get("content"), list):
            for j, part in enumerate(msg["content"]):
                if isinstance(part, dict) and part.get("type") == "tool_result":
                    tool_results.append((i, j, part))
    if len(tool_results) <= KEEP_RECENT:
        return messages
    for _, _, part in tool_results[:-KEEP_RECENT]:
        if len(part.get("content", "")) > 100:
            part["content"] = f"[Previous: used {tool_name}]"
    return messages
```

<details>
<summary>🤖 代码解释：micro_compact 微压缩</summary>

```
micro_compact(messages):
    -- 找出所有 tool_result
    -- 如果只有 1-2 个，不动
    -- 如果超过 KEEP_RECENT 个：
        -- 旧的结果 content 替换为 "[Previous: used read_file]"
        -- 保留最近的几个完整结果

    -- 每次 LLM 调用前静默执行
    -- 不调用 LLM，不丢信息
    -- 只是把长结果变短占位符
```

</details>

2. **第二层 -- auto_compact**: token 超过阈值时, 保存完整对话到磁盘, 让 LLM 做摘要。

```python
def auto_compact(messages: list) -> list:
    # Save transcript for recovery
    transcript_path = TRANSCRIPT_DIR / f"transcript_{int(time.time())}.jsonl"
    with open(transcript_path, "w") as f:
        for msg in messages:
            f.write(json.dumps(msg, default=str) + "\n")
    # LLM summarizes
    response = client.messages.create(
        model=MODEL,
        messages=[{"role": "user", "content":
            "Summarize this conversation for continuity..."
            + json.dumps(messages, default=str)[:80000]}],
        max_tokens=2000,
    )
    return [
        {"role": "user", "content": f"[Compressed]\n\n{response.content[0].text}"},
        {"role": "assistant", "content": "Understood. Continuing."},
    ]
```

<details>
<summary>🤖 代码解释：auto_compact 自动压缩</summary>

```
auto_compact(messages):
    -- 1. 保存完整对话到 .transcripts/{timestamp}.jsonl
         （可恢复，历史没有丢失）

    -- 2. 调用 LLM 做摘要
         prompt = "Summarize this conversation for continuity..."

    -- 3. messages 被替换为：
         [{"role": "user", "content": "[Compressed]\n\n" + 摘要},
          {"role": "assistant", "content": "Understood. Continuing."}]

    -- 上下文从 ~50000 tokens 回到 ~2000 tokens
    -- 对话继续
```

</details>

3. **第三层 -- manual compact**: `compact` 工具按需触发同样的摘要机制。

```python
if tool_name == "compact":
    messages[:] = auto_compact(messages)
```

<details>
<summary>🤖 代码解释：compact 工具手动压缩</summary>

```
if tool_name == "compact":
    -- 模型主动调用 compact 工具
    -- 触发和 auto_compact 相同的逻辑
    -- messages 被摘要替换

模型可以自己决定什么时候该压缩了。
```

</details>

4. 循环整合三层:

```python
def agent_loop(messages: list):
    while True:
        micro_compact(messages)                        # Layer 1
        if estimate_tokens(messages) > THRESHOLD:
            messages[:] = auto_compact(messages)       # Layer 2
        response = client.messages.create(...)
        # ... tool execution ...
        if manual_compact:
            messages[:] = auto_compact(messages)       # Layer 3
```

<details>
<summary>🤖 代码解释：三层整合进循环</summary>

```
def agent_loop(messages):
    while True:
        micro_compact(messages)                        # 第一层: 每轮静默执行
        if token数量 > 阈值:
            messages[:] = auto_compact(messages)       # 第二层: 超阈值触发
        response = 问LLM(messages)
        # ... 执行工具 ...
        if manual_compact_requested:
            messages[:] = auto_compact(messages)       # 第三层: 模型主动触发
```

第一层每轮都跑（没东西压缩时零开销）。第二层 token 超阈值时跑（磁盘保存 + 摘要）。第三层模型显式调用 `compact` 时跑（按需触发，逻辑同第二层）。

</details>

完整历史通过 transcript 保存在磁盘上。信息没有真正丢失, 只是移出了活跃上下文。

## 变更内容

| 组件          | 之前 (s05)     | 之后 (s06)                    |
|---------------|----------------|-------------------------------|
| 工具          | 5              | 5 (base + compact)            |
| 上下文管理    | 无             | 三层压缩机制                   |
| 微压缩        | 无             | 旧结果 → 占位符               |
| 自动压缩      | 无             | token 超阈值触发               |
| 记录          | 无             | 保存到 .transcripts/          |

## 试一试

```sh
cd /home/timywel/AI_Product/agent_learning
python agents/s06_context_compact.py
```

试试这些 prompt (英文 prompt 对 LLM 效果更好, 也可以用中文):

1. `Read every Python file in the agents/ directory one by one` (观察 micro-compact 替换旧结果)
2. `Keep reading files until compression triggers automatically`
3. `Use the compact tool to manually compress the conversation`

<details>
<summary>📊 详细交互流程：三层压缩循环</summary>

### 每轮: micro_compact

```
每次 LLM 调用前:
  tool_result_count > KEEP_RECENT?
      --> old_result.content = "[Previous: used read_file]"
```

### Token 阈值: auto_compact

```
活跃上下文 ~50000 tokens:
  1. 保存到 .transcripts/{timestamp}.jsonl
  2. LLM 摘要
  3. messages = [summary, "continue"]
  4. 活跃上下文回到 ~2000 tokens
  5. 对话继续
```

### 手动压缩

```
用户 ──→ LLM ──→ compact()
              ↓
          和 auto_compact 相同的压缩逻辑
              ↓
          messages 被压缩，循环继续
```

</details>
