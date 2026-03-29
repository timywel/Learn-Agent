# s02: Tool Use

`s01 > [ s02 ] s03 > s04 > s05 > s06 | s07 > s08 > s09 > s10 > s11 > s12`

> *"Adding a tool means adding one handler"* -- the loop stays the same; new tools register into the dispatch map.
>
> **Harness layer**: Tool dispatch -- expanding what the model can reach.

## Problem

With only `bash`, the agent shells out for everything. `cat` truncates unpredictably, `sed` fails on special characters, and every bash call is an unconstrained security surface. Dedicated tools like `read_file` and `write_file` let you enforce path sandboxing at the tool level.

The key insight: adding tools does not require changing the loop.

## Solution

```
+--------+      +-------+      +------------------+
|  User  | ---> |  LLM  | ---> | Tool Dispatch    |
| prompt |      |       |      | {                |
+--------+      +---+---+      |   bash: run_bash |
                    ^           |   read: run_read |
                    |           |   write: run_wr  |
                    +-----------+   edit: run_edit |
                    tool_result | }                |
                                +------------------+

The dispatch map is a dict: {tool_name: handler_function}.
One lookup replaces any if/elif chain.
```

## How It Works

1. Each tool gets a handler function. Path sandboxing prevents workspace escape.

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
<summary>🤖 Code Explanation: Path sandboxing</summary>

```
def safe_path(path_str):
    resolved = (WORKDIR / path_str).resolve()
    if not resolved.is_relative_to(WORKDIR):
        raise ValueError("Path escapes workspace")   # block escape attempts
    return resolved

def run_read(path_str, limit=None):
    text = safe_path(path_str).read_text()            # read only within sandbox
    if limit:
        text = "\n".join(text.splitlines()[:limit])  # optionally truncate
    return text[:50000]
```

Every tool that touches the filesystem goes through `safe_path()` first. The agent can never read or write outside `WORKDIR`.

</details>

2. The dispatch map links tool names to handlers.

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
<summary>🤖 Code Explanation: Dispatch map lookup</summary>

```
TOOL_HANDLERS = {
    "bash":       handler for bash commands,
    "read_file":  handler for reading files,
    "write_file": handler for writing files,
    "edit_file":  handler for editing files,
}
```

A simple dict replaces any if/elif chain. One entry per tool. Adding a new tool = adding one entry here.

</details>

3. In the loop, look up the handler by name. The loop body itself is unchanged from s01.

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
<summary>🤖 Code Explanation: Handler dispatch in loop</summary>

```
for block in response.content:
    if block.type == "tool_use":
        handler = TOOL_HANDLERS.get(block.name)   # lookup by tool name
        if handler:
            output = handler(**block.input)        # call the handler
        else:
            output = f"Unknown tool: {block.name}" # graceful fallback
        results.append({"type": "tool_result",
                        "tool_use_id": block.id,
                        "content": output})
```

The loop body from s01 is unchanged. Only the dispatch inside the loop is different -- now it looks up any handler from the dict instead of hardcoding `run_bash`.

</details>

Add a tool = add a handler + add a schema entry. The loop never changes.

## What Changed From s01

| Component      | Before (s01)       | After (s02)                |
|----------------|--------------------|----------------------------|
| Tools          | 1 (bash only)      | 4 (bash, read, write, edit)|
| Dispatch       | Hardcoded bash call | `TOOL_HANDLERS` dict       |
| Path safety    | None               | `safe_path()` sandbox      |
| Agent loop     | Unchanged          | Unchanged                  |

## Try It

```sh
cd /home/timywel/AI_Product/agent_learning
python agents/s02_tool_use.py
```


<details>
<summary><b>&#128269; Pseudocode: Tool Dispatch Loop</b></summary>

<pre><code>while True:
    response = ask_LLM(messages)

    if no_tools_needed:
        return answer                    # done

    for tool_call in response:
        tool_name = tool_call.name         # e.g. "read_file"
        params    = tool_call.input
        handler   = dispatch_map[tool_name]  # TOOL_HANDLERS["read_file"]
        result    = handler(**params)
        messages.append(result)

    # continue loop
</code></pre>

<p><em>Key insight: The loop does not change at all. Adding a tool = adding one handler + one schema.</em></p>
</details>

<details>
<summary><b>&#128202; Interaction Flow: Tool Dispatch Loop</b></summary>

### One-shot

```
User --> LLM --> stop_reason="end_turn" --> Return answer
```

### Two-turn (tool --> done)

```
User --> LLM --> stop_reason="tool_use"
              |
          block.type == "tool_use"
              |
          extract block.input{"path": "a.txt"}
              |
          lookup handler: TOOL_HANDLERS.get("read_file")
              |
          run_read("a.txt")
              |
          result --> append as user message
              |
      LLM --> stop_reason="end_turn" --> Return answer
```

### Multi-turn (multiple tools)

```
Round 1:
  User --> LLM --> stop_reason="tool_use"
              |
          tool_call #1: write_file --> execute --> result
              |
      LLM --> stop_reason="end_turn" --> Return answer
```
</details>

1. `Read the file requirements.txt`
2. `Create a file called greet.py with a greet(name) function`
3. `Edit greet.py to add a docstring to the function`
4. `Read greet.py to verify the edit worked`
