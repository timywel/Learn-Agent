# s04: Subagents

`s01 > s02 > s03 > [ s04 ] s05 > s06 | s07 > s08 > s09 > s10 > s11 > s12`

> *"Break big tasks down; each subtask gets a clean context"* -- subagents use independent messages[], keeping the main conversation clean.
>
> **Harness layer**: Context isolation -- protecting the model's clarity of thought.

## Problem

As the agent works, its messages array grows. Every file read, every bash output stays in context permanently. "What testing framework does this project use?" might require reading 5 files, but the parent only needs the answer: "pytest."

## Solution

```
Parent agent                     Subagent
+------------------+             +------------------+
| messages=[...]   |             | messages=[]      | <-- fresh
|                  |  dispatch   |                  |
| tool: task       | ----------> | while tool_use:  |
|   prompt="..."   |             |   call tools     |
|                  |  summary    |   append results |
|   result = "..." | <---------- | return last text |
+------------------+             +------------------+

Parent context stays clean. Subagent context is discarded.
```

## How It Works

1. The parent gets a `task` tool. The child gets all base tools except `task` (no recursive spawning).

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
<summary>🤖 Code Explanation: Parent has task tool, child has base tools</summary>

```
PARENT_TOOLS = CHILD_TOOLS + [
    {"name": "task",
     "description": "Spawn a subagent with fresh context.",
     "input_schema": {...}},
]
```

Parent: gets all child tools PLUS the `task` tool (can spawn subtasks).
Child: gets all base tools EXCEPT `task` (no recursive spawning).
This ensures the subagent cannot create more subagents.

</details>

2. The subagent starts with `messages=[]` and runs its own loop. Only the final text returns to the parent.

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
<summary>🤖 Code Explanation: Subagent runs its own loop, returns summary</summary>

```
def run_subagent(prompt):
    sub_messages = [{"role": "user", "content": prompt}]
    for _ in range(30):           # safety limit
        response = ask_LLM(sub_messages)
        sub_messages.append({"role": "assistant", "content": response})

        if no_tools_needed:
            break                  # done, exit loop

        for block in response:
            if block.type == "tool_use":
                output = dispatch_map[block.name](**block.input)
                sub_messages.append({"role": "user",
                    "content": [{"type": "tool_result", ...}]})

    return extract_text(response)  # only the final text goes back
```

The child's entire message history (30+ tool calls) is discarded. The parent receives exactly one paragraph of text as a `tool_result`. Parent context stays clean.

</details>

The child's entire message history (possibly 30+ tool calls) is discarded. The parent receives a one-paragraph summary as a normal `tool_result`.

## What Changed From s03

| Component      | Before (s03)     | After (s04)               |
|----------------|------------------|---------------------------|
| Tools          | 5                | 5 (base) + task (parent)  |
| Context        | Single shared    | Parent + child isolation  |
| Subagent       | None             | `run_subagent()` function |
| Return value   | N/A              | Summary text only         |

## Try It

```sh
cd /home/timywel/AI_Product/agent_learning
python agents/s04_subagent.py
```


<details>
<summary><b>&#128269; Pseudocode: Subagent Loop</b></summary>

<pre><code># Parent agent loop
while True:
    response = ask_LLM(parent_messages)

    if no_tools_needed:
        return answer                    # done

    for tool_call in response:
        if tool_name == "task":
            sub_prompt = tool_call.input["prompt"]
            summary    = subagent_loop(sub_prompt)  # fresh messages[]
            result     = summary        # only summary pollutes parent
        else:
            result = dispatch_map[tool_name](**tool_call.args)
        parent_messages.append(result)


# Subagent loop (isolated context)
def subagent_loop(prompt):
    sub_messages = [{"role": "user", "content": prompt}]
    for _ in range(30):           # safety limit
        response = ask_LLM(sub_messages)

        if no_tools_needed:
            return extract_text(response)

        for tool in response:
            result = dispatch_map[tool.name](**tool.input)
            sub_messages.append(result)
    return "(reached max iterations)"
</code></pre>

<p><em>Key insight: Subagent ran 30+ tool calls, but parent only received one summary text.</em></p>
</details>

<details>
<summary><b>&#128202; Interaction Flow: Subagent Loop</b></summary>

### One-shot delegation

```
Parent:
  User --> LLM --> task(prompt="what framework?")
                  |
              subagent starts (messages=[])
                  |
              sub: LLM --> stop_reason="end_turn"
                      |
                  return "pytest"
                  |
  Parent: LLM --> stop_reason="end_turn" --> Return answer
```

### Multi-turn delegation (subagent needs tools)

```
Parent:
  User --> LLM --> task(prompt="read all .py files")
                  |
              subagent starts (messages=[])
Round 1 (sub):
  sub: LLM --> read_file(a.py) --> result to messages
Round 2 (sub):
  sub: LLM --> read_file(b.py) --> result to messages
Round 3 (sub):
  sub: LLM --> stop_reason="end_turn"
              |
          return summary
                  |
  Parent: LLM --> stop_reason="end_turn" --> Return answer
```
</details>

1. `Use a subtask to find what testing framework this project uses`
2. `Delegate: read all .py files and summarize what each one does`
3. `Use a task to create a new module, then verify it from here`
