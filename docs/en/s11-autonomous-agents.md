# s11: Autonomous Agents

`s01 > s02 > s03 > s04 > s05 > s06 | s07 > s08 > s09 > s10 > [ s11 ] s12`

> *"Teammates scan the board and claim tasks themselves"* -- no need for the lead to assign each one.
>
> **Harness layer**: Autonomy -- models that find work without being told.

## Problem

In s09-s10, teammates only work when explicitly told to. The lead must spawn each one with a specific prompt. 10 unclaimed tasks on the board? The lead assigns each one manually. Doesn't scale.

True autonomy: teammates scan the task board themselves, claim unclaimed tasks, work on them, then look for more.

One subtlety: after context compression (s06), the agent might forget who it is. Identity re-injection fixes this.

## Solution

```
Teammate lifecycle with idle cycle:

+-------+
| spawn |
+---+---+
    |
    v
+-------+   tool_use     +-------+
| WORK  | <------------- |  LLM  |
+---+---+                +-------+
    |
    | stop_reason != tool_use (or idle tool called)
    v
+--------+
|  IDLE  |  poll every 5s for up to 60s
+---+----+
    |
    +---> check inbox --> message? ----------> WORK
    |
    +---> scan .tasks/ --> unclaimed? -------> claim -> WORK
    |
    +---> 60s timeout ----------------------> SHUTDOWN

Identity re-injection after compression:
  if len(messages) <= 3:
    messages.insert(0, identity_block)
```

## How It Works

1. The teammate loop has two phases: WORK and IDLE. When the LLM stops calling tools (or calls `idle`), the teammate enters IDLE.

```python
def _loop(self, name, role, prompt):
    while True:
        # -- WORK PHASE --
        messages = [{"role": "user", "content": prompt}]
        for _ in range(50):
            response = client.messages.create(...)
            if response.stop_reason != "tool_use":
                break
            # execute tools...
            if idle_requested:
                break

        # -- IDLE PHASE --
        self._set_status(name, "idle")
        resume = self._idle_poll(name, messages)
        if not resume:
            self._set_status(name, "shutdown")
            return
        self._set_status(name, "working")
```

<details>
<summary>🤖 Code Explanation: WORK/IDLE lifecycle</summary>

```
def _loop(self, name, role, prompt):
    while True:
        # -- WORK phase --
        messages = [{"role": "user", "content": prompt}]
        for _ in range(50):
            response = ask_LLM(messages)
            if no_tools_needed:
                break
            # execute tools ...
            if idle_requested:
                break

        # -- IDLE phase --
        self._set_status(name, "idle")
        resume = self._idle_poll(name, messages)
        if not resume:
            self._set_status(name, "shutdown")
            return
        self._set_status(name, "working")
```

Two-phase loop:
- WORK: agent runs until `stop_reason != "tool_use"` or calls `idle`.
- IDLE: poll inbox + task board for work, or timeout and shutdown.
- No lead assignment needed -- the teammate finds its own work.

</details>

2. The idle phase polls inbox and task board in a loop.

```python
def _idle_poll(self, name, messages):
    for _ in range(IDLE_TIMEOUT // POLL_INTERVAL):  # 60s / 5s = 12
        time.sleep(POLL_INTERVAL)
        inbox = BUS.read_inbox(name)
        if inbox:
            messages.append({"role": "user",
                "content": f"<inbox>{inbox}</inbox>"})
            return True
        unclaimed = scan_unclaimed_tasks()
        if unclaimed:
            claim_task(unclaimed[0]["id"], name)
            messages.append({"role": "user",
                "content": f"<auto-claimed>Task #{unclaimed[0]['id']}: "
                           f"{unclaimed[0]['subject']}</auto-claimed>"})
            return True
    return False  # timeout -> shutdown
```

<details>
<summary>🤖 Code Explanation: Idle polling loop</summary>

```
def _idle_poll(self, name, messages):
    for _ in range(IDLE_TIMEOUT // POLL_INTERVAL):  # 60s / 5s = 12 polls
        time.sleep(POLL_INTERVAL)
        inbox = BUS.read_inbox(name)
        if inbox:
            messages.append({"role": "user",
                "content": f"<inbox>{inbox}</inbox>"})
            return True                           # message found -> back to work

        unclaimed = scan_unclaimed_tasks()
        if unclaimed:
            claim_task(unclaimed[0]["id"], name)
            messages.append({"role": "user",
                "content": f"<auto-claimed>Task #{unclaimed[0][id]}: {unclaimed[0][subject]}</auto-claimed>"})
            return True                           # task found -> back to work

    return False  # 60s timeout -> shutdown
```

Idle loop polls every 5 seconds. Either a message arrives (back to work) or an unclaimed task is found (auto-claim, back to work). If neither happens in 60s, the teammate shuts itself down.

</details>

3. Task board scanning: find pending, unowned, unblocked tasks.

```python
def scan_unclaimed_tasks() -> list:
    unclaimed = []
    for f in sorted(TASKS_DIR.glob("task_*.json")):
        task = json.loads(f.read_text())
        if (task.get("status") == "pending"
                and not task.get("owner")
                and not task.get("blockedBy")):
            unclaimed.append(task)
    return unclaimed
```

<details>
<summary>🤖 Code Explanation: Task board scanning</summary>

```
def scan_unclaimed_tasks():
    unclaimed = []
    for f in sorted(TASKS_DIR.glob("task_*.json")):
        task = json.loads(f.read_text())
        if (task.get("status") == "pending"
                and not task.get("owner")         # nobody owns it yet
                and not task.get("blockedBy")):   # nothing blocking it
            unclaimed.append(task)
    return unclaimed
```

Scans `.tasks/` for tasks that are: `pending`, unowned, and unblocked. Returns all tasks ready to be picked up. Multiple teammates can call this and race to claim, but only the first write wins (atomic file write).

</details>

4. Identity re-injection: when context is too short (compression happened), insert an identity block.

```python
if len(messages) <= 3:
    messages.insert(0, {"role": "user",
        "content": f"<identity>You are '{name}', role: {role}, "
                   f"team: {team_name}. Continue your work.</identity>"})
    messages.insert(1, {"role": "assistant",
        "content": f"I am {name}. Continuing."})
```

<details>
<summary>🤖 Code Explanation: Identity re-injection</summary>

```
if len(messages) <= 3:
    messages.insert(0, {"role": "user",
        "content": f"<identity>You are '{name}', role: {role}, "
                   f"team: {team_name}. Continue your work.</identity>"})
    messages.insert(1, {"role": "assistant",
        "content": f"I am {name}. Continuing."})
```

After context compression (s06), the messages list is reduced to just 2 entries. The agent might forget who it is. If `len(messages) <= 3`, inject an `<identity>` block at the start to remind the model of its name, role, and team.

</details>

## What Changed From s10

| Component      | Before (s10)     | After (s11)                |
|----------------|------------------|----------------------------|
| Tools          | 12               | 14 (+idle, +claim_task)    |
| Autonomy       | Lead-directed    | Self-organizing            |
| Idle phase     | None             | Poll inbox + task board    |
| Task claiming  | Manual only      | Auto-claim unclaimed tasks |
| Identity       | System prompt    | + re-injection after compress|
| Timeout        | None             | 60s idle -> auto shutdown  |

## Try It

```sh
cd /home/timywel/AI_Product/agent_learning
python agents/s11_autonomous_agents.py
```


<details>
<summary><b>&#128269; Pseudocode: Autonomous Loop</b></summary>

<pre><code>def teammate_loop(name, role, prompt):
    while True:
        # -- WORK phase --
        messages = [{"role": "user", "content": prompt}]
        for _ in range(50):
            # Identity re-injection after context compression
            if len(messages) <= 3:
                messages.insert(0, {"role": "user",
                    "content": "<identity>You are " + name + ", role: " + role + "...</identity>"})

            response = ask_LLM(messages)
            if no_tools_needed: break
            for tool in response:
                result = dispatch_map[tool.name](**tool.input)
                messages.append(result)
            if tool.name == "idle": break

        # -- IDLE phase --
        self._set_status(name, "idle")
        for _ in range(IDLE_TIMEOUT // POLL_INTERVAL):  # 60s / 5s = 12
            time.sleep(POLL_INTERVAL)
            inbox = BUS.read_inbox(name)
            if inbox:
                messages.append({"role": "user", "content": "<inbox>" + inbox + "</inbox>"})
                break
            unclaimed = scan_unclaimed_tasks()
            if unclaimed:
                claim_task(unclaimed[0]["id"], name)
                messages.append({"role": "user", "content": "<auto-claimed>...</auto-claimed>"})
                break
        else:
            self._set_status(name, "shutdown")
            return
        self._set_status(name, "working")
</code></pre>

<p><em>Key insight: Model finds its own work without being assigned. 60s idle timeout --> auto shutdown.</em></p>
</details>

<details>
<summary><b>&#128202; Interaction Flow: Autonomous Loop</b></summary>

### WORK --> IDLE transition

```
WORK phase:
  LLM --> stop_reason != "tool_use"
              |
          enter IDLE state
              |
  Poll every 5 seconds, up to 60 seconds:
      |-- inbox has message? --> return to WORK
      |-- task board has unclaimed? --> auto-claim --> return to WORK
      +-- 60s no activity? --> SHUTDOWN
```

### Identity re-injection (after compression)

```
compressed messages = [
    {"role": "user", "content": "[Compressed] ..."},
    {"role": "assistant", "content": "Continuing."},
]
              |
  len(messages) <= 3 --> yes (compressed)
              |
  inject "<identity>You are alice, role: coder...</identity>"
              |
  model re-knows who it is, continues working
```
</details>

1. `Create 3 tasks on the board, then spawn alice and bob. Watch them auto-claim.`
2. `Spawn a coder teammate and let it find work from the task board itself`
3. `Create tasks with dependencies. Watch teammates respect the blocked order.`
4. Type `/tasks` to see the task board with owners
5. Type `/team` to monitor who is working vs idle
