# s12: Worktree + Task Isolation (Worktree 任务隔离)

`s01 > s02 > s03 > s04 > s05 > s06 | s07 > s08 > s09 > s10 > s11 > [ s12 ]`

> *"各干各的目录, 互不干扰"* -- 任务管目标, worktree 管目录, 按 ID 绑定。
>
> **Harness 层**: 目录隔离 -- 永不碰撞的并行执行通道。

## 问题

到 s11, 智能体已经能自主认领和完成任务。但所有任务共享一个目录。两个智能体同时重构不同模块 -- A 改 `config.py`, B 也改 `config.py`, 未提交的改动互相污染, 谁也没法干净回滚。

任务板管 "做什么" 但不管 "在哪做"。解法: 给每个任务一个独立的 git worktree 目录, 用任务 ID 把两边关联起来。

## 解决方案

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
                          index.json (worktree 注册表)
                          events.jsonl (生命周期日志)

State machines:
  Task:     pending -> in_progress -> completed
  Worktree: absent  -> active      -> removed | kept
```

## 工作原理

1. **创建任务。** 先把目标持久化。

```python
TASKS.create("Implement auth refactor")
# -> .tasks/task_1.json  status=pending  worktree=""
```

<details>
<summary>🤖 代码解释：TASKS.create 创建任务</summary>

```
TASKS.create("实现认证重构"):
    -- 写入 .tasks/task_1.json
    -- status = "pending"
    -- worktree = ""
    -- return task_id = 1

.task_1.json 内容:
{
    "id": 1,
    "description": "实现认证重构",
    "status": "pending",
    "worktree": "",
    "owner": null
}
```

先持久化目标，再分配资源。任务 ID 是后续绑定 worktree 的钥匙。

</details>

2. **创建 worktree 并绑定任务。** 传入 `task_id` 自动将任务推进到 `in_progress`。

```python
WORKTREES.create("auth-refactor", task_id=1)
# -> git worktree add -b wt/auth-refactor .worktrees/auth-refactor HEAD
# -> index.json gets new entry, task_1.json gets worktree="auth-refactor"
```

绑定同时写入两侧状态:

```python
def bind_worktree(self, task_id, worktree):
    task = self._load(task_id)
    task["worktree"] = worktree
    if task["status"] == "pending":
        task["status"] = "in_progress"
    self._save(task)
```

<details>
<summary>🤖 代码解释：创建任务 → worktree → 绑定</summary>

```
1. TASKS.create("实现认证重构"):
     写入 .tasks/task_1.json
     status="pending", worktree=""

2. WORKTREES.create("auth-refactor", task_id=1):
     git worktree add -b wt/auth-refactor .worktrees/auth-refactor HEAD
     index.json 新增一条记录

3. bind_worktree(task_id=1, worktree="auth-refactor"):
     task_1.json: worktree="auth-refactor", status="in_progress"
```

任务和 worktree 通过 task_id 双向绑定。

</details>

3. **在 worktree 中执行命令。** `cwd` 指向隔离目录。

```python
subprocess.run(command, shell=True, cwd=worktree_path,
               capture_output=True, text=True, timeout=300)
```

<details>
<summary>🤖 代码解释：cwd 隔离执行</summary>

```
在 worktree "auth-refactor" 中执行命令:
    -- worktree_path = ".worktrees/auth-refactor"
    -- subprocess.run(command, cwd=worktree_path, ...)
    -- 所有文件操作都在隔离目录内

在 worktree "ui-login" 中执行命令:
    -- worktree_path = ".worktrees/ui-login"
    -- subprocess.run(command, cwd=worktree_path, ...)
    -- 两个任务的操作完全隔离，永不碰撞
```

`cwd` 参数让每次命令执行都限制在对应 worktree 目录内，实现目录级隔离。

</details>

4. **收尾。** 两种选择:
   - `worktree_keep(name)` -- 保留目录供后续使用。
   - `worktree_remove(name, complete_task=True)` -- 删除目录, 完成绑定任务, 发出事件。一个调用搞定拆除 + 完成。

```python
def remove(self, name, force=False, complete_task=False):
    self._run_git(["worktree", "remove", wt["path"]])
    if complete_task and wt.get("task_id") is not None:
        self.tasks.update(wt["task_id"], status="completed")
        self.tasks.unbind_worktree(wt["task_id"])
        self.events.emit("task.completed", ...)
```

<details>
<summary>🤖 代码解释：worktree_remove 拆除 + 完成</summary>

```
worktree_remove("auth-refactor", complete_task=True):
    -- git worktree remove .worktrees/auth-refactor
    -- 物理删除 worktree 目录

    if complete_task:
        TASKS.update(task_id=1, status="completed")
        -- task_1 标记为完成

        TASKS.unbind_worktree(task_id=1)
        -- task_1 的 worktree 字段清空

        events.jsonl 写入 task.completed 事件
```

</details>

5. **事件流。** 每个生命周期步骤写入 `.worktrees/events.jsonl`:

```json
{
  "event": "worktree.remove.after",
  "task": {"id": 1, "status": "completed"},
  "worktree": {"name": "auth-refactor", "status": "removed"},
  "ts": 1730000000
}
```

事件类型: `worktree.create.before/after/failed`, `worktree.remove.before/after/failed`, `worktree.keep`, `task.completed`。

崩溃后从 `.tasks/` + `.worktrees/index.json` 重建现场。会话记忆是易失的; 磁盘状态是持久的。

<details>
<summary>🤖 代码解释：events.jsonl 事件流</summary>

```
events.jsonl 每行一个 JSON 事件:

{"event": "worktree.create.before", "ts": ...}
{"event": "worktree.create.after",  "ts": ...}
{"event": "worktree.remove.before", "ts": ...}
{"event": "worktree.remove.after",  "ts": ...}
{"event": "task.completed",         "ts": ...}

事件驱动:
    -- 监听器可以订阅事件类型做进一步处理
    -- 日志可用于审计和崩溃重建
    -- .tasks/ + index.json 可恢复完整状态
```

事件流提供完整的生命周期可见性，支持审计、调试和崩溃恢复。

</details>

## 变更内容

| 组件              | 之前 (s11)               | 之后 (s12)                                  |
|-------------------|--------------------------|---------------------------------------------|
| 协调              | 任务板（owner/status）    | 任务板 + 显式 worktree 绑定                  |
| 执行范围          | 共享目录                 | 任务作用域隔离目录                           |
| 可恢复性          | 只有任务状态             | 任务状态 + worktree 索引                    |
| 拆除              | 任务完成                | 显式 keep/remove                           |
| 生命周期可见性    | 日志隐含                | `.worktrees/events.jsonl` 显式事件           |

## 试一试

```sh
cd /home/timywel/AI_Product/agent_learning
python agents/s12_worktree_task_isolation.py
```

试试这些 prompt (英文 prompt 对 LLM 效果更好, 也可以用中文):

1. `Create tasks for backend auth and frontend login page, then list tasks.`
2. `Create worktree "auth-refactor" for task 1, then bind task 2 to a new worktree "ui-login".`
3. `Run "git status --short" in worktree "auth-refactor".`
4. `Keep worktree "ui-login", then list worktrees and inspect events.`
5. `Remove worktree "auth-refactor" with complete_task=true, then list tasks/worktrees/events.`

<details>
<summary>📊 详细交互流程：Worktree 隔离循环</summary>

### 创建任务 --> worktree --> 绑定

```
1. TASKS.create("重构认证模块")
      ↓
   .tasks/task_1.json  status=pending  worktree=""

2. WORKTREES.create("auth-refactor", task_id=1)
      ↓
   git worktree add -b wt/auth-refactor .worktrees/auth-refactor HEAD
      ↓
3. bind_worktree(task_id=1, worktree="auth-refactor")
      ↓
   task_1.json: worktree="auth-refactor", status="in_progress"
```

### 隔离执行

```
任务 1 (alice) 在 auth-refactor/ 目录工作
任务 2 (bob)   在 ui-login/ 目录工作

alice 修改 auth-refactor/src/auth.py   <-- 隔离
bob   修改 ui-login/src/login.py     <-- 隔离
         ↓
    两个任务永不碰撞，可以安全并行
```

### 清理

```
worktree_remove("auth-refactor", complete_task=True):
      ↓
  git worktree remove .worktrees/auth-refactor
      ↓
  TASKS.update(task_id=1, status="completed")
      ↓
  events.jsonl 追加: task.completed
```

</details>
