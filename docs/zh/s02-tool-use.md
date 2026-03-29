# s02: Tool Use (工具使用)

`[ s02 ] s03 > s04 > s05 > s06 | s07 > s08 > s09 > s10 > s11 > s12`

> *"加一个工具, 只加一个 handler"* -- 循环不用动, 新工具注册进 dispatch map 就行。
>
> **Harness 层**: 工具分发 -- 扩展模型能触达的边界。

## 问题

只有 bash 时, 所有操作都走 shell。`cat` 截断不可控, `sed` 遇到特殊字符就跪, 每个 bash 调用都是不受控的安全面。专用工具如 `read_file` 和 `write_file` 可以在工具层面做路径沙箱, 把危险操作锁在工作区内。

核心认识: 加工具不需要改循环本身。

## 解决方案

```
+--------+      +-------+      +------------------+
|  User  | ---> |  LLM  | ---> | Tool Dispatch    |
| prompt |      |       |      | {                |
+--------+      +---+---+      |   bash: run_bash |
                    ^          |   read: run_read |
                    |          |   write: run_wr  |
                    +----------+   edit: run_edit |
                    tool_result | }                |
                                +------------------+

dispatch map 就是个字典: {工具名: 处理函数}
一次查表代替所有 if/elif 链。
```

## 工作原理

1. 每个工具有一个处理函数。路径沙箱防止逃逸工作区。

```python
def safe_path(p: str) -> Path:
    path = (WORKDIR / p).resolve()
    if not path.is_relative_to(WORKDIR):
        raise ValueError(f"Path escapes workspace: {p}")
    return path

def run_read(path: str, limit: int = None) -> str:
    text = safe_path(path).read_text()
    lines = text.splitlines()
    if limit and limit < len(lines):
        lines = lines[:limit]
    return "\n".join(lines)[:50000]
```

<details>
<summary>🤖 代码解释：路径沙箱 + 读文件</summary>

```
safe_path("a.txt"):
    -- 把相对路径拼成绝对路径
    -- 判断是否在 WORKDIR 内
    -- 如果逃逸就抛异常, 防止读写敏感文件

run_read("src/main.py", limit=100):
    -- safe_path 检查路径安全
    -- 读取文件内容
    -- 如果有 limit, 只取前 limit 行
    -- 最大返回 50000 字符, 防止上下文爆炸
```

路径沙箱保证工具只能读写工作区内的文件, 不管 prompt 里塞什么路径。

</details>

2. dispatch map 将工具名映射到处理函数。

```python
TOOL_HANDLERS = {
    "bash":       lambda **kw: run_bash(kw["command"]),
    "read_file":  lambda **kw: run_read(kw["path"], kw.get("limit")),
    "write_file": lambda **kw: run_write(kw["path"], kw["content"]),
    "edit_file":  lambda **kw: run_edit(kw["path"], kw["old_text"],
                                        kw["new_text"]),
}
```

<details>
<summary>🤖 代码解释：dispatch map 注册表</summary>

```
TOOL_HANDLERS = {
    "bash":       lambda ...: run_bash(command)      # 执行 shell 命令
    "read_file":  lambda ...: run_read(path, limit) # 安全读文件
    "write_file": lambda ...: run_write(path, content) # 安全写文件
    "edit_file":  lambda ...: run_edit(...)          # 精准替换
}

工具名 = "read_file"
handler = TOOL_HANDLERS["read_file"]  # 查表
result  = handler(path="a.txt")        # 调用
```

加一个工具 = 加一条字典条目 + 加一个 schema 定义。循环本身纹丝不动。

</details>

3. 循环中按名称查找处理函数。循环体和 s01 完全一样。

```python
for block in response.content:
    if block.type == "tool_use":
        handler = TOOL_HANDLERS.get(block.name)
        output = handler(**block.input) if handler \
            else f"Unknown tool: {block.name}"
        results.append({
            "type": "tool_result",
            "tool_use_id": block.id,
            "content": output,
        })
```

<details>
<summary>🤖 代码解释：工具执行循环</summary>

```
for 工具请求 in response.content:
    工具名 = 工具请求.name           # 如 "read_file"
    参数   = 工具请求.input          # 如 {"path": "a.txt", "limit": 50}
    handler = TOOL_HANDLERS.get(工具名)  # 查 dispatch map
    结果   = handler(**参数)          # 执行: run_read("a.txt", 50)
    results.append(结果)

messages.append({"role": "user", "content": results})
    -- 把所有工具结果塞回 messages
    -- LLM 下一轮推理会"看到"这些结果
```

工具名不存在时返回 "Unknown tool"，而不是崩溃。

</details>

加一个工具 = 加一个 handler + 加一个 schema 条目。循环永远不变。

组装为一个完整函数:

```python
TOOL_HANDLERS = {
    "bash":       lambda **kw: run_bash(kw["command"]),
    "read_file":  lambda **kw: run_read(kw["path"], kw.get("limit")),
    "write_file": lambda **kw: run_write(kw["path"], kw["content"]),
    "edit_file":  lambda **kw: run_edit(kw["path"], kw["old_text"],
                                        kw["new_text"]),
}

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
                handler = TOOL_HANDLERS.get(block.name)
                output = handler(**block.input) if handler \
                    else f"Unknown tool: {block.name}"
                results.append({
                    "type": "tool_result",
                    "tool_use_id": block.id,
                    "content": output,
                })
        messages.append({"role": "user", "content": results})
```

<details>
<summary>🤖 代码解释：完整工具分发循环</summary>

```
while True:                                    # 无限循环
    response = 问LLM(messages)                # 发消息给模型

    if 不需要工具:                             # stop_reason != "tool_use"
        返回答案                               # 结束

    for 工具请求 in response:                  # 遍历每个工具调用
        工具名 = 工具请求.name                  # 如 "read_file"
        参数 = 工具请求.input                  # 如 {"path": "a.txt"}
        handler = TOOL_HANDLERS[工具名]         # 查 dispatch map
        结果 = handler(**参数)                  # 执行工具
        results.append(结果)

    messages.append({"role": "user", "content": results})
    # 继续循环，LLM 基于工具结果再次推理
```

关键认识: 循环本身不变。只变 TOOL_HANDLERS 字典里的条目。

</details>

## 变更内容

| 组件          | 之前 (s01)         | 之后 (s02)                  |
|---------------|--------------------|-----------------------------|
| 工具          | 1 (bash)           | 4 (bash, read, write, edit) |
| 分发方式      | 硬编码 bash 调用   | `TOOL_HANDLERS` 字典         |
| 路径安全      | 无                 | `safe_path()` 沙箱           |
| 循环          | 不变               | 不变                        |

## 试一试

```sh
cd /home/timywel/AI_Product/agent_learning
python agents/s02_tool_use.py
```

试试这些 prompt (英文 prompt 对 LLM 效果更好, 也可以用中文):

1. `Read the file requirements.txt`
2. `Create a file called greet.py with a greet(name) function`
3. `Edit greet.py to add a docstring to the function`
4. `Read greet.py to verify the edit worked`

<details>
<summary>📊 详细交互流程：工具分发循环</summary>

### 单轮（无需工具）

```
用户 ──→ LLM ──→ stop_reason="end_turn" ──→ 返回答案 ✅
```

### 两轮（工具 → 结束）

```
用户 ──→ LLM ──→ stop_reason="tool_use"
              ↓
          block.type == "tool_use"
              ↓
          提取参数: block.input{"path": "a.txt"}
              ↓
          查表: TOOL_HANDLERS.get("read_file")
              ↓
          run_read("a.txt")
              ↓
          结果 → 以 user 角色塞回 messages
              ↓
      LLM ──→ stop_reason="end_turn" ──→ 返回答案 ✅
```

### 多轮（多个工具）

```
第1轮:
  用户 ──→ LLM ──→ stop_reason="tool_use"
              ↓
          工具调用 #1: write_file → 执行 → 结果
              ↓
      LLM ──→ stop_reason="tool_use"
              ↓
          工具调用 #2: read_file → 执行 → 结果
              ↓
第2轮:
  LLM ──→ stop_reason="end_turn" ──→ 返回答案 ✅
```

</details>
