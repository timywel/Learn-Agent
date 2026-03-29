# s03: TodoWrite

`s01 > s02 > [ s03 ] s04 > s05 > s06 | s07 > s08 > s09 > s10 > s11 > s12`

> *"An agent without a plan drifts"* -- list the steps first, then execute.
>
> **Harness layer**: Planning -- keeping the model on course without scripting the route.

## Problem

On multi-step tasks, the model loses track. It repeats work, skips steps, or wanders off. Long conversations make this worse -- the system prompt fades as tool results fill the context. A 10-step refactoring might complete steps 1-3, then the model starts improvising because it forgot steps 4-10.

## Solution

```
+--------+      +-------+      +---------+
|  User  | ---> |  LLM  | ---> | Tools   |
| prompt |      |       |      | + todo  |
+--------+      +---+---+      +----+----+
                    ^                |
                    |   tool_result  |
                    +----------------+
                          |
              +-----------+-----------+
              | TodoManager state     |
              | [ ] task A            |
              | [>] task B  <- doing  |
              | [x] task C            |
              +-----------------------+
                          |
              if rounds_since_todo >= 3:
                inject <reminder> into tool_result
```

## How It Works

1. TodoManager stores items with statuses. Only one item can be `in_progress` at a time.

```python
class TodoManager:
    def update(self, items: list) -> str:
        validated, in_progress_count = [], 0
        for item in items:
            status = item.get("status", "pending")
            if status == "in_progress":
                in_progress_count += 1
            validated.append({"id": item["id"], "text": item["text"],
                              "status": status})
        if in_progress_count > 1:
            raise ValueError("Only one task can be in_progress")
        self.items = validated
        return self.render()
```

<details>
<summary>🤖 Code Explanation: TodoManager stores validated items</summary>

```
def update(items):
    validated = []
    in_progress_count = 0
    for item in items:
        status = item.get("status", "pending")
        if status == "in_progress":
            in_progress_count += 1
        validated.append({id, text, status})
    if in_progress_count > 1:
        raise ValueError("Only one task can be in_progress")  # enforce one at a time
    self.items = validated
    return self.render()
```

The TodoManager stores the full task list in memory. Only one item is allowed to be `in_progress` at any time -- this forces sequential focus.

</details>

2. The `todo` tool goes into the dispatch map like any other tool.

```python
TOOL_HANDLERS = {
    # ...base tools...
    "todo": lambda **kw: TODO.update(kw["items"]),
}
```

<details>
<summary>🤖 Code Explanation: todo tool in dispatch map</summary>

```
TOOL_HANDLERS = {
    # ...base tools...
    "todo": lambda **kw: TODO.update(kw["items"]),
}
```

`todo` is just another tool. It goes into `TOOL_HANDLERS` the same way as `read_file` or `bash`. The loop never changes.

</details>

3. A nag reminder injects a nudge if the model goes 3+ rounds without calling `todo`.

```python
if rounds_since_todo >= 3 and messages:
    last = messages[-1]
    if last["role"] == "user" and isinstance(last.get("content"), list):
        last["content"].insert(0, {
            "type": "text",
            "text": "<reminder>Update your todos.</reminder>",
        })
```

<details>
<summary>🤖 Code Explanation: Nag reminder injection</summary>

```
if rounds_since_todo >= 3 and messages:
    last = messages[-1]
    if last["role"] == "user" and isinstance(last.get("content"), list):
        last["content"].insert(0, {
            "type": "text",
            "text": "<reminder>Update your todos.</reminder>",
        })
```

If the model hasn't called `todo` for 3+ rounds, inject a `<reminder>` tag into the last tool result. The LLM sees it on the next turn and is pressured to call `todo` to dismiss it.

</details>

The "one in_progress at a time" constraint forces sequential focus. The nag reminder creates accountability.

## What Changed From s02

| Component      | Before (s02)     | After (s03)                |
|----------------|------------------|----------------------------|
| Tools          | 4                | 5 (+todo)                  |
| Planning       | None             | TodoManager with statuses  |
| Nag injection  | None             | `<reminder>` after 3 rounds|
| Agent loop     | Simple dispatch  | + rounds_since_todo counter|

## Try It

```sh
cd /home/timywel/AI_Product/agent_learning
python agents/s03_todo_write.py
```


<details>
<summary><b>&#128269; Pseudocode: TodoWrite + Nag Loop</b></summary>

<pre><code>while True:
    if rounds_since_todo >= 3:
        inject "<reminder>Update your todos.</reminder>"   # nag

    response = ask_LLM(messages)

    if no_tools_needed:
        return answer                    # done

    for tool_call in response:
        tool_name = tool_call.name
        if tool_name == "todo":
            result = TodoManager.update(tool_call.items)
        else:
            result = dispatch_map[tool_name](**tool_call.args)
        messages.append(result)
</code></pre>

<p><em>Key insight: Only one in_progress task at a time + nag reminders = focused sequential work + accountability.</em></p>
</details>

<details>
<summary><b>&#128202; Interaction Flow: TodoWrite + Nag Loop</b></summary>

### Normal flow (two-turn)

```
User --> LLM --> stop_reason="tool_use"
              |
          tool_call: todo([...])
              |
          TodoManager.update() --> render todo list
              |
Round 2:
  LLM --> stop_reason="end_turn" --> Return answer
```

### Nag reminder flow

```
Round 1: normal tool calls...
Round 2: normal tool calls...
Round 3:
  LLM --> stop_reason="tool_use"
              |
          rounds_since_todo >= 3? --> yes
              |
          inject "<reminder>Update your todos.</reminder>"
              |
  Nag pressure --> LLM calls todo([...])
```
</details>

1. `Refactor the file hello.py: add type hints, docstrings, and a main guard`
2. `Create a Python package with __init__.py, utils.py, and tests/test_utils.py`
3. `Review all Python files and fix any style issues`
