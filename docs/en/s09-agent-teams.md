# s09: Agent Teams

`s01 > s02 > s03 > s04 > s05 > s06 | s07 > s08 > [ s09 ] s10 > s11 > s12`

> *"When the task is too big for one, delegate to teammates"* -- persistent teammates + async mailboxes.
>
> **Harness layer**: Team mailboxes -- multiple models, coordinated through files.

## Problem

Subagents (s04) are disposable: spawn, work, return summary, die. No identity, no memory between invocations. Background tasks (s08) run shell commands but can't make LLM-guided decisions.

Real teamwork needs: (1) persistent agents that outlive a single prompt, (2) identity and lifecycle management, (3) a communication channel between agents.

## Solution

```
Teammate lifecycle:
  spawn -> WORKING -> IDLE -> WORKING -> ... -> SHUTDOWN

Communication:
  .team/
    config.json           <- team roster + statuses
    inbox/
      alice.jsonl         <- append-only, drain-on-read
      bob.jsonl
      lead.jsonl

              +--------+    send("alice","bob","...")    +--------+
              | alice  | -----------------------------> |  bob   |
              | loop   |    bob.jsonl << {json_line}    |  loop  |
              +--------+                                +--------+
                   ^                                         |
                   |        BUS.read_inbox("alice")          |
                   +---- alice.jsonl -> read + drain ---------+
```

## How It Works

1. TeammateManager maintains config.json with the team roster.

```python
class TeammateManager:
    def __init__(self, team_dir: Path):
        self.dir = team_dir
        self.dir.mkdir(exist_ok=True)
        self.config_path = self.dir / "config.json"
        self.config = self._load_config()
        self.threads = {}
```

<details>
<summary>🤖 Code Explanation: TeammateManager roster</summary>

```
class TeammateManager:
    def __init__(self, team_dir):
        self.dir = team_dir
        self.dir.mkdir(exist_ok=True)
        self.config_path = self.dir / "config.json"
        self.config = self._load_config()   # load or create roster
        self.threads = {}                    # name -> thread handle
```

`TeammateManager` owns `.team/config.json` -- the team roster. It tracks who is alive and what status each teammate is in (working, idle, shutdown). The roster persists to disk.

</details>

2. `spawn()` creates a teammate and starts its agent loop in a thread.

```python
def spawn(self, name: str, role: str, prompt: str) -> str:
    member = {"name": name, "role": role, "status": "working"}
    self.config["members"].append(member)
    self._save_config()
    thread = threading.Thread(
        target=self._teammate_loop,
        args=(name, role, prompt), daemon=True)
    thread.start()
    return f"Spawned teammate '{name}' (role: {role})"
```

<details>
<summary>🤖 Code Explanation: spawn creates thread</summary>

```
def spawn(self, name, role, prompt):
    member = {"name": name, "role": role, "status": "working"}
    self.config["members"].append(member)
    self._save_config()
    thread = threading.Thread(
        target=self._teammate_loop,
        args=(name, role, prompt),
        daemon=True)
    thread.start()                   # start teammate's loop in background
    return f"Spawned teammate '{name}'"
```

`spawn()` adds the member to the roster, saves config to disk, then starts the teammate's loop in a daemon thread. Returns immediately. The teammate runs independently.

</details>

3. MessageBus: append-only JSONL inboxes. `send()` appends a JSON line; `read_inbox()` reads all and drains.

```python
class MessageBus:
    def send(self, sender, to, content, msg_type="message", extra=None):
        msg = {"type": msg_type, "from": sender,
               "content": content, "timestamp": time.time()}
        if extra:
            msg.update(extra)
        with open(self.dir / f"{to}.jsonl", "a") as f:
            f.write(json.dumps(msg) + "\n")

    def read_inbox(self, name):
        path = self.dir / f"{name}.jsonl"
        if not path.exists(): return "[]"
        msgs = [json.loads(l) for l in path.read_text().strip().splitlines() if l]
        path.write_text("")  # drain
        return json.dumps(msgs, indent=2)
```

<details>
<summary>🤖 Code Explanation: MessageBus append-only</summary>

```
class MessageBus:
    def send(self, sender, to, content, msg_type="message", extra=None):
        msg = {"type": msg_type, "from": sender,
               "content": content, "timestamp": time.time()}
        with open(self.dir / f"{to}.jsonl", "a") as f:
            f.write(json.dumps(msg) + "\n")   # append only

    def read_inbox(self, name):
        msgs = [json.loads(l) for l in open(self.dir / f"{name}.jsonl")]
        open(self.dir / f"{name}.jsonl", "w").write("")   # drain on read
        return json.dumps(msgs)
```

`send()`: appends one JSON line to the target's inbox file. Never modifies existing lines.
`read_inbox()`: reads all lines, then truncates the file to drain it. Append-only design means no race conditions on writes.

</details>

4. Each teammate checks its inbox before every LLM call, injecting received messages into context.

```python
def _teammate_loop(self, name, role, prompt):
    messages = [{"role": "user", "content": prompt}]
    for _ in range(50):
        inbox = BUS.read_inbox(name)
        if inbox != "[]":
            messages.append({"role": "user",
                "content": f"<inbox>{inbox}</inbox>"})
            messages.append({"role": "assistant",
                "content": "Noted inbox messages."})
        response = client.messages.create(...)
        if response.stop_reason != "tool_use":
            break
        # execute tools, append results...
    self._find_member(name)["status"] = "idle"
```

<details>
<summary>🤖 Code Explanation: Inbox check before each LLM call</summary>

```
def _teammate_loop(self, name, role, prompt):
    messages = [{"role": "user", "content": prompt}]
    for _ in range(50):
        inbox = BUS.read_inbox(name)
        if inbox != "[]":
            messages.append({"role": "user",
                "content": f"<inbox>{inbox}</inbox>"})
            messages.append({"role": "assistant",
                "content": "Noted inbox messages."})
        response = ask_LLM(messages)
        if no_tools_needed:
            break
        # execute tools ...
    self._find_member(name)["status"] = "idle"
```

Before every LLM call: read and drain the inbox. If any messages arrived, inject them as a `<inbox>` block. The teammate reasons about both its task and incoming messages in the same context.

</details>

## What Changed From s08

| Component      | Before (s08)     | After (s09)                |
|----------------|------------------|----------------------------|
| Tools          | 6                | 9 (+spawn/send/read_inbox) |
| Agents         | Single           | Lead + N teammates         |
| Persistence    | None             | config.json + JSONL inboxes|
| Threads        | Background cmds  | Full agent loops per thread|
| Lifecycle      | Fire-and-forget  | idle -> working -> idle    |
| Communication  | None             | message + broadcast        |

## Try It

```sh
cd /home/timywel/AI_Product/agent_learning
python agents/s09_agent_teams.py
```


<details>
<summary><b>&#128269; Pseudocode: Team Loop</b></summary>

<pre><code># Lead agent
TEAM = TeammateManager()
BUS  = MessageBus()

while True:
    response = ask_LLM(messages)

    if no_tools_needed:
        return answer                    # done

    for tool_call in response:
        if tool_name == "spawn":
            name = tool_call.input["name"]
            thread = threading.Thread(target=teammate_loop, args=(name, ...))
            thread.start()
            result = "Spawned " + name
        elif tool_name == "send":
            result = BUS.send(tool_call.input)
        else:
            result = dispatch_map[tool_name](**tool_call.input)
        messages.append(result)

# Teammate loop (independent thread)
def teammate_loop(name, role, prompt):
    messages = [{"role": "user", "content": prompt}]
    for _ in range(50):
        inbox = BUS.read_inbox(name)
        if inbox:
            messages.append({"role": "user", "content": "<inbox>" + inbox + "</inbox>"})
        response = ask_LLM(messages)
        if no_tools_needed: break
        for tool in response:
            result = dispatch_map[tool.name](**tool.input)
            messages.append(result)
    TEAM.set_status(name, "idle")
</code></pre>

<p><em>Key insight: Each teammate runs in an independent thread, communicating via append-only JSONL inboxes.</em></p>
</details>

<details>
<summary><b>&#128202; Interaction Flow: Team Loop</b></summary>

### Lead spawns teammate

```
Lead --> LLM --> spawn(name="alice", role="coder", prompt="...")
              |
          create thread --> run alice agent loop
              |
          alice.jsonl inbox created
```

### Teammate loop (alice)

```
alice thread:
  while True:
    inbox = BUS.read_inbox("alice")
        |
    if messages --> inject into alice messages
        |
    ask_LLM --> execute tools
        |
    stop_reason != "tool_use" --> idle status
```

### Lead --> Teammate sends message

```
Lead --> LLM --> send(to="alice", content="...")
              |
          BUS.send("lead", "alice", "...")
              |
          alice.jsonl appends {from:"lead", content:"..."}
              |
      alice next read_inbox receives the message
```
</details>

1. `Spawn alice (coder) and bob (tester). Have alice send bob a message.`
2. `Broadcast "status update: phase 1 complete" to all teammates`
3. `Check the lead inbox for any messages`
4. Type `/team` to see the team roster with statuses
5. Type `/inbox` to manually check the lead's inbox
