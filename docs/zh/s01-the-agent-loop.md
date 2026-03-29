# s01: The Agent Loop (智能体循环)

`[ s01 ] s02 > s03 > s04 > s05 > s06 | s07 > s08 > s09 > s10 > s11 > s12`

> *"One loop & Bash is all you need"* -- 一个工具 + 一个循环 = 一个智能体。
>
> **Harness 层**: 循环 -- 模型与真实世界的第一道连接。

## 问题

语言模型能推理代码, 但碰不到真实世界 -- 不能读文件、跑测试、看报错，没有循环, 每次工具调用你都得手动把结果粘回去。你自己就是那个循环。

## 解决方案

```
+--------+      +-------+      +---------+
|  User  | ---> |  LLM  | ---> |  Tool   |
| prompt |      |       |      | execute |
+--------+      +---+---+      +----+----+
                    ^                |
                    |   tool_result  |
                    +----------------+
                    (loop until stop_reason != "tool_use")
```

一个退出条件控制整个流程。循环持续运行, 直到模型不再调用工具。

## 工作原理

1. 用户 prompt 作为第一条消息。

```python
messages.append({"role": "user", "content": query})
```

<details>
<summary>🤖 代码解释：用户提问 → 第一条消息</summary>

```
用户提问 = "帮我创建一个文件"
messages = [{"role": "user", "content": "帮我创建一个文件"}]
```

把用户的提问封装成对话格式，发送给 LLM。

</details>

2. 将消息和工具定义一起发给 LLM。

```python
response = client.messages.create(
    model=MODEL, system=SYSTEM, messages=messages,
    tools=TOOLS, max_tokens=8000,
)
```

<details>
<summary>🤖 代码解释：发送消息给 LLM</summary>

```
response = 问LLM(
    model      = "claude-sonnet-4-6",    # 用哪个模型
    system     = "你是代码助手",            # 系统提示（角色设定）
    messages   = [用户的第一条消息],       # 对话历史
    tools      = [bash工具的定义],          # 告诉模型可以调用的工具
)
```

第一次调用：模型推理，决定要不要调用工具。

</details>

3. 追加助手响应。检查 `stop_reason` -- 如果模型没有调用工具, 结束。

```python
messages.append({"role": "assistant", "content": response.content})
if response.stop_reason != "tool_use":
    return
```

<details>
<summary>🤖 代码解释：保存回复，判断是否结束</summary>

```
messages.append({"role": "assistant", "content": response})
    -- 把 LLM 的回复加入对话历史
    -- 下一轮 LLM 会看到完整的对话

if stop_reason != "tool_use":
    return  # 不需要工具 → 直接返回答案，循环结束
```

</details>

4. 执行每个工具调用, 收集结果, 作为 user 消息追加。回到第 2 步。

```python
results = []
for block in response.content:
    if block.type == "tool_use":
        output = run_bash(block.input["command"])
        results.append({
            "type": "tool_result",
            "tool_use_id": block.id,
            "content": output,
        })
messages.append({"role": "user", "content": results})
```

<details>
<summary>🤖 代码解释：执行工具，收集结果</summary>

```
for 工具请求 in response:
    工具名 = 工具请求.name           # 如 "bash"
    参数   = 工具请求.input          # 如 {"command": "ls -la"}
    结果   = 执行(工具名, 参数)       # run_bash("ls -la")
    results.append(结果)

messages.append({"role": "user", "content": results})
    -- 把所有工具执行结果塞回 messages
    -- LLM 下一轮会"看到"这些结果
    -- 然后继续推理，决定下一步 → 回到第 2 步
```

</details>

组装为一个完整函数:

```python
def agent_loop(query):
    messages = [{"role": "user", "content": query}]
    while True:
        response = client.messages.create(
            model=MODEL, system=SYSTEM, messages=messages,
            tools=TOOLS, max_tokens=8000,
        )
        messages.append({"role": "assistant", "content": response.content})

        if response.stop_reason != "tool_use":
            return

        results = []
        for block in response.content:
            if block.type == "tool_use":
                output = run_bash(block.input["command"])
                results.append({
                    "type": "tool_result",
                    "tool_use_id": block.id,
                    "content": output,
                })
        messages.append({"role": "user", "content": results})
```

<details>
<summary>🤖 代码解释：完整循环逻辑（重要）</summary>

```
while True:                                    # 无限循环
    response = 问LLM(messages)                # 发消息给模型

    if 不需要工具:                             # stop_reason != "tool_use"
        返回答案                               # 结束

    for 工具请求 in response:                  # 遍历每个工具调用
        工具名 = 工具请求.name                  # 如 "bash"
        参数 = 工具请求.input                  # 如 {"command": "ls"}
        结果 = 执行(工具名, 参数)               # run_bash("ls")
        messages.append(结果)                  # 把结果给 LLM 看

    # 继续循环，LLM 基于工具结果再次推理
```

</details>

不到 30 行, 这就是整个智能体。后面 11 个章节都在这个循环上叠加机制 -- 循环本身始终不变。

## 变更内容

| 组件          | 之前       | 之后                           |
|---------------|------------|--------------------------------|
| Agent loop    | (无)       | `while True` + stop_reason     |
| Tools         | (无)       | `bash` (单一工具)              |
| Messages      | (无)       | 累积式消息列表                 |
| Control flow  | (无)       | `stop_reason != "tool_use"`    |

## 试一试

```sh
cd /home/timywel/AI_Product/agent_learning
python agents/s01_agent_loop.py
# 或使用一键启动器:
bash start.sh
# 或直接运行大模型调用演示:
python demo_llm_calls.py
```

试试这些 prompt (英文 prompt 对 LLM 效果更好, 也可以用中文):

1. `Create a file called hello.py that prints "Hello, World!"`
2. `List all Python files in this directory`
3. `What is the current git branch?`
4. `Create a directory called test_output and write 3 files in it`

<details>
<summary>📊 详细交互流程：单轮 vs 多轮</summary>

### 单轮（无需工具）

```
用户 ──→ LLM ──→ stop_reason="end_turn" ──→ 返回答案 ✅
```

### 两轮（工具 → 结束）

```
用户 ──→ LLM ──→ stop_reason="tool_use"
              ↓
          匹配工具：block.type == "tool_use"
              ↓
          提取参数：block.input["command"]
              ↓
          执行 run_bash()
              ↓
          结果 → 以 user 角色塞回 messages
              ↓
      LLM ──→ stop_reason="end_turn" ──→ 返回答案 ✅
```

### 多轮（循环直到结束）

```
第1轮:
  用户 ──→ LLM ──→ stop_reason="tool_use"
              ↓
          工具请求 #1 ──→ 执行 ──→ 结果塞回 messages
              ↓
第2轮:
  LLM ──→ 工具请求 #2 ──→ 执行 ──→ 结果塞回 messages
              ↓
第3轮:
  LLM ──→ stop_reason="end_turn" ──→ 返回答案 ✅
```

</details>
