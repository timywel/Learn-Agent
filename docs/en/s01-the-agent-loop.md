# s01: The Agent Loop

`[ s01 ] s02 > s03 > s04 > s05 > s06 | s07 > s08 > s09 > s10 > s11 > s12`

> *"One loop & Bash is all you need"* -- one tool + one loop = an agent.
>
> **Harness layer**: The loop -- the model's first connection to the real world.

## Problem

A language model can reason about code, but it can't *touch* the real world -- can't read files, run tests, or check errors. Without a loop, every tool call requires you to manually copy-paste results back. You become the loop.

## Solution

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

One exit condition controls the entire flow. The loop runs until the model stops calling tools.

## How It Works

1. User prompt becomes the first message.

```python
messages.append({"role": "user", "content": query})
```

<details>
<summary>🤖 Code Explanation: User prompt becomes the first message</summary>

```
user_query = "Create a file for me"
messages = [{"role": "user", "content": "Create a file for me"}]
```

Wrap the user's query in the standard chat format, send it to the LLM.

</details>

2. Send messages + tool definitions to the LLM.

```python
response = client.messages.create(
    model=MODEL, system=SYSTEM, messages=messages,
    tools=TOOLS, max_tokens=8000,
)
```

<details>
<summary>🤖 Code Explanation: Send messages to LLM</summary>

```
response = ask_LLM(
    model      = "claude-sonnet-4-6",    # which model to use
    system     = "You are a coding agent", # system prompt (role definition)
    messages   = [user first message],    # conversation history
    tools      = [bash tool definition],  # tools the model can call
)
```

First call: the model decides whether to call a tool.

</details>

3. Append the assistant response. Check `stop_reason` -- if the model didn't call a tool, we're done.

```python
messages.append({"role": "assistant", "content": response.content})
if response.stop_reason != "tool_use":
    return
```

<details>
<summary>🤖 Code Explanation: Save response, check if done</summary>

```
messages.append({"role": "assistant", "content": response})
    -- add LLM's reply to conversation history
    -- next round the LLM sees the full conversation

if stop_reason != "tool_use":
    return  # no tool needed -> return the answer, loop ends
```

</details>

4. Execute each tool call, collect results, append as a user message. Loop back to step 2.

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
<summary>🤖 Code Explanation: Execute tools, collect results</summary>

```
for tool_request in response:
    tool_name = tool_request.name           # e.g. "bash"
    params    = tool_request.input         # e.g. {"command": "ls -la"}
    result    = execute(tool_name, params)  # run_bash("ls -la")
    results.append(result)

messages.append({"role": "user", "content": results})
    -- feed all tool results back into messages
    -- LLM "sees" these results in the next round
    -- then continues reasoning, decides next step -> back to step 2
```

</details>

Assembled into one function:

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
<summary>🤖 Code Explanation: Full loop logic (important)</summary>

```
while True:                                    # infinite loop
    response = ask_LLM(messages)                # send messages to model

    if no_tools_needed:                         # stop_reason != "tool_use"
        return answer                           # done

    for tool_request in response:               # loop through each tool call
        tool_name = tool_request.name           # e.g. "bash"
        params    = tool_request.input         # e.g. {"command": "ls"}
        result    = execute(tool_name, params)  # run_bash("ls")
        messages.append(result)                 # show result to LLM

    # continue loop, LLM reasons again based on tool results
```

</details>

That's the entire agent in under 30 lines. Everything else in this course layers on top -- without changing the loop.

## What Changed

| Component     | Before     | After                          |
|---------------|------------|--------------------------------|
| Agent loop    | (none)     | `while True` + stop_reason     |
| Tools         | (none)     | `bash` (one tool)              |
| Messages      | (none)     | Accumulating list              |
| Control flow  | (none)     | `stop_reason != "tool_use"`    |

## Try It

```sh
cd /home/timywel/AI_Product/agent_learning
python agents/s01_agent_loop.py
```


<details>
<summary><b>&#128269; Pseudocode: Model Reasoning Loop</b></summary>

<pre><code>while True:
    response = ask_LLM(messages)

    if no_tools_needed:
        return answer                    # done

    for tool_call in response:
        tool_name = tool_call.name         # e.g. "bash"
        params    = tool_call.input        # e.g. {"command": "ls"}
        result    = execute(tool_name, params)
        messages.append(result)            # show result to LLM

    # continue loop, LLM reasons based on tool results
</code></pre>

<p><em>Key insight: The loop is the agent. Everything else is just what goes into it.</em></p>
</details>

<details>
<summary><b>&#128202; Interaction Flow: Model Reasoning Loop</b></summary>

### One-shot (no tools)

```
User --> LLM --> stop_reason="end_turn" --> Return answer
```

### Two-turn (tool --> done)

```
User --> LLM --> stop_reason="tool_use"
             |
         block.type == "tool_use"
             |
         extract block.input["command"]
             |
         run_bash()
             |
         result --> append to messages as user role
             |
      LLM --> stop_reason="end_turn" --> Return answer
```

### Multi-turn (loop until done)

```
Round 1:
  User --> LLM --> stop_reason="tool_use"
              |
          tool_call #1 --> execute --> result to messages
              |
Round 2:
  LLM --> tool_call #2 --> execute --> result to messages
              |
Round 3:
  LLM --> stop_reason="end_turn" --> Return answer
```
</details>

1. `Create a file called hello.py that prints "Hello, World!"`
2. `List all Python files in this directory`
3. `What is the current git branch?`
4. `Create a directory called test_output and write 3 files in it`
