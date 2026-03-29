# s08: Background Tasks

`s01 > s02 > s03 > s04 > s05 > s06 | s07 > [ s08 ] s09 > s10 > s11 > s12`

> *"Run slow operations in the background; the agent keeps thinking"* -- daemon threads run commands, inject notifications on completion.
>
> **Harness layer**: Background execution -- the model thinks while the harness waits.

## Problem

Some commands take minutes: `npm install`, `pytest`, `docker build`. With a blocking loop, the model sits idle waiting. If the user asks "install dependencies and while that runs, create the config file," the agent does them sequentially, not in parallel.

## Solution

```
Main thread                Background thread
+-----------------+        +-----------------+
| agent loop      |        | subprocess runs |
| ...             |        | ...             |
| [LLM call] <---+------- | enqueue(result) |
|  ^drain queue   |        +-----------------+
+-----------------+

Timeline:
Agent --[spawn A]--[spawn B]--[other work]----
             |          |
             v          v
          [A runs]   [B runs]      (parallel)
             |          |
             +-- results injected before next LLM call --+
```

## How It Works

1. BackgroundManager tracks tasks with a thread-safe notification queue.

```python
class BackgroundManager:
    def __init__(self):
        self.tasks = {}
        self._notification_queue = []
        self._lock = threading.Lock()
```

<details>
<summary>🤖 Code Explanation: BackgroundManager state</summary>

```
class BackgroundManager:
    def __init__(self):
        self.tasks = {}                              # task_id -> {status, command}
        self._notification_queue = []               # completed results waiting
        self._lock = threading.Lock()                # thread-safe queue access
```

BackgroundManager has three fields:
- `tasks`: tracks running/pending background jobs.
- `_notification_queue`: thread-safe queue for completed results.
- `_lock`: ensures queue operations are atomic across threads.

</details>

2. `run()` starts a daemon thread and returns immediately.

```python
def run(self, command: str) -> str:
    task_id = str(uuid.uuid4())[:8]
    self.tasks[task_id] = {"status": "running", "command": command}
    thread = threading.Thread(
        target=self._execute, args=(task_id, command), daemon=True)
    thread.start()
    return f"Background task {task_id} started"
```

<details>
<summary>🤖 Code Explanation: daemon thread spawns</summary>

```
def run(self, command):
    task_id = str(uuid.uuid4())[:8]
    self.tasks[task_id] = {"status": "running", "command": command}
    thread = threading.Thread(
        target=self._execute,
        args=(task_id, command),
        daemon=True)            # exits when main program exits
    thread.start()
    return f"Background task {task_id} started"
```

`run()` immediately returns the task_id. The actual subprocess runs in a daemon thread in the background. The agent loop is never blocked.

</details>

3. When the subprocess finishes, its result goes into the notification queue.

```python
def _execute(self, task_id, command):
    try:
        r = subprocess.run(command, shell=True, cwd=WORKDIR,
            capture_output=True, text=True, timeout=300)
        output = (r.stdout + r.stderr).strip()[:50000]
    except subprocess.TimeoutExpired:
        output = "Error: Timeout (300s)"
    with self._lock:
        self._notification_queue.append({
            "task_id": task_id, "result": output[:500]})
```

<details>
<summary>🤖 Code Explanation: Notification queue enqueue</summary>

```
def _execute(self, task_id, command):
    try:
        result = subprocess.run(command, shell=True, ...)
        output = result.stdout + result.stderr
    except subprocess.TimeoutExpired:
        output = "Error: Timeout (300s)"
    with self._lock:
        self._notification_queue.append({
            "task_id": task_id,
            "result": output[:500]})   # enqueue the completed result
```

When the subprocess finishes, `_execute()` enqueues the result into `_notification_queue` (thread-safe via lock). The main agent loop will drain this queue on its next iteration.

</details>

4. The agent loop drains notifications before each LLM call.

```python
def agent_loop(messages: list):
    while True:
        notifs = BG.drain_notifications()
        if notifs:
            notif_text = "\n".join(
                f"[bg:{n['task_id']}] {n['result']}" for n in notifs)
            messages.append({"role": "user",
                "content": f"<background-results>\n{notif_text}\n"
                           f"</background-results>"})
            messages.append({"role": "assistant",
                "content": "Noted background results."})
        response = client.messages.create(...)
```

<details>
<summary>🤖 Code Explanation: Drain notifications before LLM call</summary>

```
def agent_loop(messages):
    while True:
        notifs = BG.drain_notifications()
        if notifs:
            notif_text = "\n".join(
                f"[bg:{n['task_id']}] {n['result']}" for n in notifs)
            messages.append({"role": "user",
                "content": f"<background-results>\n{notif_text}\n</background-results>"})
            messages.append({"role": "assistant",
                "content": "Noted background results."})
        response = ask_LLM(messages)
```

Before every LLM call: drain the notification queue. If any background tasks finished, inject their results as a `<background-results>` block. The LLM sees these results and can reason about them in the next turn.

</details>

The loop stays single-threaded. Only subprocess I/O is parallelized.

## What Changed From s07

| Component      | Before (s07)     | After (s08)                |
|----------------|------------------|----------------------------|
| Tools          | 8                | 6 (base + background_run + check)|
| Execution      | Blocking only    | Blocking + background threads|
| Notification   | None             | Queue drained per loop     |
| Concurrency    | None             | Daemon threads             |

## Try It

```sh
cd /home/timywel/AI_Product/agent_learning
python agents/s08_background_tasks.py
```


<details>
<summary><b>&#128269; Pseudocode: Background Task Loop</b></summary>

<pre><code>BG = BackgroundManager()  # daemon threads + notification queue

while True:
    # Before each LLM call: drain notification queue
    notifs = BG.drain_notifications()
    if notifs:
        messages.append({"role": "user",
            "content": "<background-results>\\n" + format(notifs) + "\\n</background-results>"})
        messages.append({"role": "assistant", "content": "Noted."})

    response = ask_LLM(messages)

    if no_tools_needed:
        return answer                    # done

    for tool_call in response:
        if tool_name == "background_run":
            task_id = spawn_bg(tool_call.input["command"])
            result  = "Background task " + task_id + " started"
        elif tool_name == "check_bg":
            result = BG.status(tool_call.input["task_id"])
        else:
            result = dispatch_map[tool_name](**tool_call.input)
        messages.append(result)

# Background thread
def bg_thread(command):
    result = subprocess.run(command, ...)
    BG.enqueue(result)
</code></pre>

<p><em>Key insight: Loop stays single-threaded. Only subprocess I/O is parallelized. Model never blocks.</em></p>
</details>

<details>
<summary><b>&#128202; Interaction Flow: Background Task Loop</b></summary>

### Timeline (parallel)

```
Agent --[spawn A]--[spawn B]--[other work]----
              |         |
              v         v
         [A running] [B running]    <-- parallel
              |         |
              +----+----+
                   v
         result injected <background-results>
```

### Blocking vs Background

```
Blocking (s07):
  User --> npm install (wait 60s) --> continue

Background (s08):
  User --> background_run("npm install")
              v
          spawn background thread
              v
          model continues working
              v
  thread completes --> inject <background-results>
              v
  model sees result next round
```
</details>

1. `Run "sleep 5 && echo done" in the background, then create a file while it runs`
2. `Start 3 background tasks: "sleep 2", "sleep 4", "sleep 6". Check their status.`
3. `Run pytest in the background and keep working on other things`
