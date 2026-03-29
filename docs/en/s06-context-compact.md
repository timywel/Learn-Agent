# s06: Context Compact

`s01 > s02 > s03 > s04 > s05 > [ s06 ] | s07 > s08 > s09 > s10 > s11 > s12`

> *"Context will fill up; you need a way to make room"* -- three-layer compression strategy for infinite sessions.
>
> **Harness layer**: Compression -- clean memory for infinite sessions.

## Problem

The context window is finite. A single `read_file` on a 1000-line file costs ~4000 tokens. After reading 30 files and running 20 bash commands, you hit 100,000+ tokens. The agent cannot work on large codebases without compression.

## Solution

Three layers, increasing in aggressiveness:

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

## How It Works

1. **Layer 1 -- micro_compact**: Before each LLM call, replace old tool results with placeholders.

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
<summary>🤖 Code Explanation: Layer 1: micro_compact</summary>

```
def micro_compact(messages):
    tool_results = []
    for msg in messages:
        if msg["role"] == "user" and isinstance(msg.get("content"), list):
            for part in msg["content"]:
                if part.get("type") == "tool_result":
                    tool_results.append(part)
    if len(tool_results) <= KEEP_RECENT:
        return messages                     # nothing to compact
    for part in tool_results[:-KEEP_RECENT]:
        if len(part.get("content", "")) > 100:
            part["content"] = f"[Previous: used {tool_name}]"
    return messages
```

Before every LLM call: if too many old tool results, replace their content with a short placeholder. Silent, every turn, zero extra tokens.

</details>

2. **Layer 2 -- auto_compact**: When tokens exceed threshold, save full transcript to disk, then ask the LLM to summarize.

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
<summary>🤖 Code Explanation: Layer 2: auto_compact</summary>

```
def auto_compact(messages):
    # Save full transcript to disk first (recovery backup)
    transcript_path = TRANSCRIPT_DIR / f"transcript_{int(time.time())}.jsonl"
    with open(transcript_path, "w") as f:
        for msg in messages:
            f.write(json.dumps(msg) + "\n")

    # Ask LLM to summarize the whole conversation
    response = ask_LLM(["Summarize this conversation...", messages])
    return [
        {"role": "user", "content": "[Compressed]\n\n" + response},
        {"role": "assistant", "content": "Understood. Continuing."},
    ]
```

When token count exceeds threshold: save full history to `.transcripts/`, ask the LLM to summarize, replace the entire messages list with a single compressed message. Full history lives on disk, not in context.

</details>

3. **Layer 3 -- manual compact**: The `compact` tool triggers the same summarization on demand.

<details>
<summary>🤖 Code Explanation: Layer 3: manual compact</summary>

```
if tool_name == "compact":
    messages[:] = auto_compact(messages)    # same logic as auto_compact
```

Model explicitly calls `compact` to trigger summarization on demand. Same logic as `auto_compact` but triggered by the model instead of a threshold.

</details>

4. The loop integrates all three:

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
<summary>🤖 Code Explanation: Three layers integrated in loop</summary>

```
def agent_loop(messages):
    while True:
        micro_compact(messages)                        # Layer 1: every turn, silent
        if estimate_tokens(messages) > THRESHOLD:
            messages[:] = auto_compact(messages)       # Layer 2: threshold trigger
        response = ask_LLM(messages)
        # ... execute tools ...
        if manual_compact_requested:
            messages[:] = auto_compact(messages)       # Layer 3: model request
```

Layer 1 runs every turn (zero cost if nothing to compact).
Layer 2 runs when token count exceeds threshold (disk save + summarize).
Layer 3 runs when model explicitly calls `compact` (same as Layer 2 on demand).

</details>

Transcripts preserve full history on disk. Nothing is truly lost -- just moved out of active context.

## What Changed From s05

| Component      | Before (s05)     | After (s06)                |
|----------------|------------------|----------------------------|
| Tools          | 5                | 5 (base + compact)         |
| Context mgmt   | None             | Three-layer compression    |
| Micro-compact  | None             | Old results -> placeholders|
| Auto-compact   | None             | Token threshold trigger    |
| Transcripts    | None             | Saved to .transcripts/     |

## Try It

```sh
cd /home/timywel/AI_Product/agent_learning
python agents/s06_context_compact.py
```


<details>
<summary><b>&#128269; Pseudocode: Three-layer Compression Loop</b></summary>

<pre><code>while True:
    # Layer 1: micro_compact (every turn, silent)
    if tool_result_count > KEEP_RECENT:
        old_result.content = "[Previous: used {tool_name}]"

    # Layer 2: auto_compact (token > THRESHOLD)
    if estimate_tokens(messages) > THRESHOLD:
        save_full_transcript to .transcripts/{timestamp}.jsonl
        summary = ask_LLM("Summarize this conversation...")
        messages = [
            {"role": "user", "content": "[Compressed]\\n\\n" + summary},
            {"role": "assistant", "content": "Understood. Continuing."},
        ]

    response = ask_LLM(messages)

    if no_tools_needed:
        return answer                    # done

    for tool_call in response:
        if tool_name == "compact":
            messages = run_compaction()  # Layer 3: manual
        else:
            result = dispatch_map[tool_name](**tool_call.input)
        messages.append(result)
</code></pre>

<p><em>Key insight: Three-layer compression. History lives on disk, not in active context. Nothing is truly lost.</em></p>
</details>

<details>
<summary><b>&#128202; Interaction Flow: Three-layer Compression Loop</b></summary>

### Every turn: micro_compact

```
Before each LLM call:
  tool_result_count > KEEP_RECENT?
      --> old_result.content = "[Previous: used read_file]"
```

### Token threshold: auto_compact

```
Active context ~50000 tokens:
  1. Save to .transcripts/{timestamp}.jsonl
  2. LLM summarizes
  3. messages = [summary, "continue"]
  4. active context back to ~2000 tokens
  5. conversation continues
```

### Manual compact

```
User --> LLM --> compact()
              |
          same compaction logic as auto_compact
              |
          messages compressed, loop continues
```
</details>

1. `Read every Python file in the agents/ directory one by one` (watch micro-compact replace old results)
2. `Keep reading files until compression triggers automatically`
3. `Use the compact tool to manually compress the conversation`
