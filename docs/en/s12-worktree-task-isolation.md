# s12: Worktree + Task Isolation

`s01 > s02 > s03 > s04 > s05 > s06 | s07 > s08 > s09 > s10 > s11 > [ s12 ]`

> *"Each works in its own directory, no interference"* -- tasks manage goals, worktrees manage directories, bound by ID.
>
> **Harness layer**: Directory isolation -- parallel execution lanes that never collide.

## Problem

By s11, agents can claim and complete tasks autonomously. But every task runs in one shared directory. Two agents refactoring different modules at the same time will collide: agent A edits `config.py`, agent B edits `config.py`, unstaged changes mix, and neither can roll back cleanly.

The task board tracks *what to do* but has no opinion about *where to do it*. The fix: give each task its own git worktree directory. Tasks manage goals, worktrees manage execution context. Bind them by task ID.

## Solution

```
Control plane (.tasks/)             Execution plane (.worktrees/)
+------------------+                +------------------------+
| task_1.json      |                | auth-refactor/         |
|   status: in_progress  <------>   branch: wt/auth-refactor
|   worktree: "auth-refactor"   |   task_id: 1             |
+------------------+                +------------------------+
| task_2.json      |                | ui-login/              |
|   status: pending    <------>     branch: wt/ui-login
|   worktree: "ui-login"       |   task_id: 2             |
+------------------+                +------------------------+
                                    |
                          index.json (worktree registry)
                          events.jsonl (lifecycle log)

State machines:
  Task:     pending -> in_progress -> completed
  Worktree: absent  -> active      -> removed | kept
```

## How It Works

1. **Create a task.** Persist the goal first.

```python
TASKS.create("Implement auth refactor")
# -> .tasks/task_1.json  status=pending  worktree=""
```

<details>
<summary>🤖 Code Explanation: Create task on disk</summary>

```
TASKS.create("Implement auth refactor")
# -> .tasks/task_1.json
#    status=pending, worktree="", blockedBy=[], owner=""
```

Step 1: persist the goal to disk. The task record goes into `.tasks/task_1.json`. No worktree assigned yet, status is `pending`. This is the "control plane" -- what to do.

</details>

2. **Create a worktree and bind to the task.** Passing `task_id` auto-advances the task to `in_progress`.

```python
WORKTREES.create("auth-refactor", task_id=1)
# -> git worktree add -b wt/auth-refactor .worktrees/auth-refactor HEAD
# -> index.json gets new entry, task_1.json gets worktree="auth-refactor"
```

The binding writes state to both sides:

```python
def bind_worktree(self, task_id, worktree):
    task = self._load(task_id)
    task["worktree"] = worktree
    if task["status"] == "pending":
        task["status"] = "in_progress"
    self._save(task)
```

<details>
<summary>🤖 Code Explanation: Create worktree and bind</summary>

```
WORKTREES.create("auth-refactor", task_id=1)
# -> git worktree add -b wt/auth-refactor .worktrees/auth-refactor HEAD
# -> index.json gets new entry
# -> task_1.json updated: worktree="auth-refactor", status="in_progress"

def bind_worktree(self, task_id, worktree):
    task = self._load(task_id)
    task["worktree"] = worktree
    if task["status"] == "pending":
        task["status"] = "in_progress"
    self._save(task)
```

`create(task_id=...)` does two things: creates a git worktree on disk AND binds it to the task by writing `worktree="auth-refactor"` into the task JSON. Status auto-advances to `in_progress`.

</details>

3. **Run commands in the worktree.** `cwd` points to the isolated directory.

```python
subprocess.run(command, shell=True, cwd=worktree_path,
               capture_output=True, text=True, timeout=300)
```

<details>
<summary>🤖 Code Explanation: Execute in worktree dir</summary>

```
subprocess.run(command, shell=True,
               cwd=worktree_path,       # isolated directory
               capture_output=True, text=True, timeout=300)
```

All bash/file tool calls run inside the worktree directory (`cwd=worktree_path`). Task 1 modifies files in `.worktrees/auth-refactor/`. Task 2 modifies files in `.worktrees/ui-login/`. They never touch the same files.

</details>

4. **Close out.** Two choices:
   - `worktree_keep(name)` -- preserve the directory for later.
   - `worktree_remove(name, complete_task=True)` -- remove directory, complete the bound task, emit event. One call handles teardown + completion.

```python
def remove(self, name, force=False, complete_task=False):
    self._run_git(["worktree", "remove", wt["path"]])
    if complete_task and wt.get("task_id") is not None:
        self.tasks.update(wt["task_id"], status="completed")
        self.tasks.unbind_worktree(wt["task_id"])
        self.events.emit("task.completed", ...)
```

<details>
<summary>🤖 Code Explanation: Remove or keep worktree</summary>

```
def remove(self, name, force=False, complete_task=False):
    self._run_git(["worktree", "remove", wt["path"]])
    if complete_task and wt.get("task_id") is not None:
        self.tasks.update(wt["task_id"], status="completed")
        self.tasks.unbind_worktree(wt["task_id"])
        self.events.emit("task.completed", ...)    # emit lifecycle event
```

Two exit paths:
- `worktree_keep()`: preserve the directory, agent can return later.
- `worktree_remove(complete_task=True)`: remove the directory, mark the task completed, emit `task.completed` event. One call handles both teardown and completion.

</details>

5. **Event stream.** Every lifecycle step emits to `.worktrees/events.jsonl`:

```json
{
  "event": "worktree.remove.after",
  "task": {"id": 1, "status": "completed"},
  "worktree": {"name": "auth-refactor", "status": "removed"},
  "ts": 1730000000
}
```

Events emitted: `worktree.create.before/after/failed`, `worktree.remove.before/after/failed`, `worktree.keep`, `task.completed`.

<details>
<summary>🤖 Code Explanation: Event stream</summary>

```
{
  "event": "worktree.remove.after",
  "task": {"id": 1, "status": "completed"},
  "worktree": {"name": "auth-refactor", "status": "removed"},
  "ts": 1730000000
}
```

Every lifecycle step (create/before/after/failed, remove/before/after/failed, keep, task.completed) appends a JSON line to `.worktrees/events.jsonl`. After a crash, state reconstructs from `.tasks/` + `.worktrees/index.json`. Conversation memory is volatile; file state is durable.

</details>

After a crash, state reconstructs from `.tasks/` + `.worktrees/index.json` on disk. Conversation memory is volatile; file state is durable.

## What Changed From s11

| Component          | Before (s11)               | After (s12)                                  |
|--------------------|----------------------------|----------------------------------------------|
| Coordination       | Task board (owner/status)  | Task board + explicit worktree binding       |
| Execution scope    | Shared directory           | Task-scoped isolated directory               |
| Recoverability     | Task status only           | Task status + worktree index                 |
| Teardown           | Task completion            | Task completion + explicit keep/remove       |
| Lifecycle visibility | Implicit in logs         | Explicit events in `.worktrees/events.jsonl` |

## Try It

```sh
cd /home/timywel/AI_Product/agent_learning
python agents/s12_worktree_task_isolation.py
```


<details>
<summary><b>&#128269; Pseudocode: Worktree Isolation Loop</b></summary>

<pre><code>WORKTREES = WorktreeManager()

# In LLM loop:
for tool_call in response:
    if tool_name in ("bash", "read_file", ...):
        wt = WORKTREES.get_worktree(current_worktree)
        result = execute(tool_call, cwd=wt["path"])  # in isolated dir
    elif tool_name == "worktree_remove":
        if complete_task=True:
            TASKS.update(task_id, status="completed")
        result = WORKTREES.remove(name, force, complete_task)
        # emit event to events.jsonl
    else:
        result = dispatch_map[tool_name](**tool_call.input)
</code></pre>

<p><em>Key insight: Each task has its own git worktree directory. File modifications never collide.</em></p>
</details>

<details>
<summary><b>&#128202; Interaction Flow: Worktree Isolation Loop</b></summary>

### Create task --> worktree --> bind

```
1. TASKS.create("refactor auth module")
      |
   .tasks/task_1.json  status=pending  worktree=""      |
2. WORKTREES.create("auth-refactor", task_id=1)
      |
   git worktree add -b wt/auth-refactor .worktrees/auth-refactor HEAD
      |
3. bind_worktree(task_id=1, worktree="auth-refactor")
      |
   task_1.json: worktree="auth-refactor", status="in_progress"
```

### Isolated execution

```
Task 1 (alice) works in auth-refactor/ directory
Task 2 (bob)   works in ui-login/ directory

alice modifies auth-refactor/src/auth.py   <-- isolated
bob   modifies ui-login/src/login.py     <-- isolated
         |
    two tasks never collide, safe to parallelize
```

### Cleanup

```
worktree_remove("auth-refactor", complete_task=True):
      |
  git worktree remove .worktrees/auth-refactor
      |
  TASKS.update(task_id=1, status="completed")
      |
  events.jsonl appends: task.completed
```
</details>

1. `Create tasks for backend auth and frontend login page, then list tasks.`
2. `Create worktree "auth-refactor" for task 1, then bind task 2 to a new worktree "ui-login".`
3. `Run "git status --short" in worktree "auth-refactor".`
4. `Keep worktree "ui-login", then list worktrees and inspect events.`
5. `Remove worktree "auth-refactor" with complete_task=true, then list tasks/worktrees/events.`
