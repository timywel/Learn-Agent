# s11: Autonomous Agents (自治智能体)

`s01 > s02 > s03 > s04 > s05 > s06 | s07 > s08 > s09 > s10 > [ s11 ] s12`

> *"队友自己看看板, 有活就认领"* -- 不需要领导逐个分配, 自组织。
>
> **Harness 层**: 自治 -- 模型自己找活干, 无需指派。

## 问题

s09-s10 中, 队友只在被明确指派时才动。领导得给每个队友写 prompt, 任务看板上 10 个未认领的任务得手动分配。这扩展不了。

真正的自治: 队友自己扫描任务看板, 认领没人做的任务, 做完再找下一个。

一个细节: 上下文压缩 (s06) 后智能体可能忘了自己是谁。身份重注入解决这个问题。

## 解决方案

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

## 工作原理

1. 队友循环分两个阶段: WORK 和 IDLE。LLM 停止调用工具 (或调用了 `idle`) 时, 进入 IDLE。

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
<summary>🤖 代码解释：WORK / IDLE 两阶段循环</summary>

```
teammate_loop(name, role, prompt):
    while True:
        # --- WORK 阶段 ---
        messages = [user_prompt]
        for _ in range(50):
            response = 问LLM(messages)
            if 不需要工具: break
            执行工具调用
            if idle_requested: break

        # --- IDLE 阶段 ---
        set_status("idle")
        resume = idle_poll(name, messages)
            -- 60 秒内轮询收件箱和任务看板
            -- 有工作 --> 返回 True，继续 WORK
            -- 无工作 --> 返回 False，关机

        if not resume:
            set_status("shutdown")
            return
```

</details>

2. 空闲阶段循环轮询收件箱和任务看板。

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
<summary>🤖 代码解释：idle_poll 空闲轮询</summary>

```
idle_poll(name):
    for _ in range(12):        # 60s / 5s = 12 次
        sleep(5)

        inbox = BUS.read_inbox(name)
            -- 有消息？ --> 注入到 messages，返回 True

        unclaimed = scan_unclaimed_tasks()
            -- 有未认领任务？
            -- claim_task(id, name) 认领第一个
            -- 注入 <auto-claimed> 到 messages
            -- 返回 True

    return False
        -- 60 秒没有任何动静 --> 超时关机
```

</details>

3. 任务看板扫描: 找 pending 状态、无 owner、未被阻塞的任务。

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
<summary>🤖 代码解释：scan_unclaimed_tasks 扫描任务看板</summary>

```
def scan_unclaimed_tasks():
    unclaimed = []
    for f in sorted(TASKS_DIR.glob("task_*.json")):
        task = json.loads(f.read_text())
        if (task.get("status") == "pending"        # 状态是待处理
                and not task.get("owner")          # 还没有人认领
                and not task.get("blockedBy")):   # 没有前置依赖（不被阻塞）
            unclaimed.append(task)
    return unclaimed
```

扫描 `.tasks/` 目录，找出所有满足以下条件的任务：`pending`（待处理）、无 owner（无人认领）、无 blockedBy（未被阻塞）。返回所有可以被 pickup 的任务。多个队友同时调用会产生竞争，但只有第一个写入的会成功（原子文件写入）。

</details>

4. 身份重注入: 上下文过短 (说明发生了压缩) 时, 在开头插入身份块。

```python
if len(messages) <= 3:
    messages.insert(0, {"role": "user",
        "content": f"<identity>You are '{name}', role: {role}, "
                   f"team: {team_name}. Continue your work.</identity>"})
    messages.insert(1, {"role": "assistant",
        "content": f"I am {name}. Continuing."})
```

<details>
<summary>🤖 代码解释：身份重注入</summary>

```
if len(messages) <= 3:
    -- 说明上下文被压缩过（正常有几十条消息）
    -- 在开头插入身份标签:

    messages = [
        {"role": "user",
         "content": "<identity>You are alice, role: coder, team: alpha...</identity>"},
        {"role": "assistant", "content": "I am alice. Continuing."},
        ...
    ]

    -- 模型重新知道它是谁
    -- 继续工作
```

</details>

## 变更内容

| 组件          | 之前 (s10)       | 之后 (s11)                    |
|---------------|------------------|-------------------------------|
| 工具          | 12               | 14 (+idle, +claim_task)       |
| 自治          | 领导驱动          | 自组织                        |
| 空闲阶段      | 无               | 轮询收件箱 + 任务看板          |
| 任务认领      | 手动              | 自动认领未分配任务             |
| 身份          | 系统提示          | + 压缩后重注入                 |
| 超时          | 无               | 60s 空闲 → 自动关机            |

## 试一试

```sh
cd /home/timywel/AI_Product/agent_learning
python agents/s11_autonomous_agents.py
```

试试这些 prompt (英文 prompt 对 LLM 效果更好, 也可以用中文):

1. `Create 3 tasks on the board, then spawn alice and bob. Watch them auto-claim.`
2. `Spawn a coder teammate and let it find work from the task board itself`
3. `Create tasks with dependencies. Watch teammates respect the blocked order.`
4. Type `/tasks` to see the task board with owners
5. Type `/team` to monitor who is working vs idle

<details>
<summary>📊 详细交互流程：自治循环</summary>

### WORK --> IDLE 转换

```
WORK 阶段:
  LLM --> stop_reason != "tool_use"
              ↓
          进入 IDLE 状态
              ↓
  每 5 秒轮询一次，最长 60 秒:
      |-- 收件箱有消息？ --> 返回 WORK
      |-- 看板有未认领任务？ --> auto-claim --> 返回 WORK
      +-- 60 秒无活动？ --> SHUTDOWN
```

### 身份重注入（压缩后）

```
压缩后的 messages = [
    {"role": "user", "content": "[Compressed] ..."},
    {"role": "assistant", "content": "Continuing."},
]
              ↓
  len(messages) <= 3 --> 是（被压缩过）
              ↓
  注入 "<identity>You are alice, role: coder...</identity>"
              ↓
  模型重新知道它是谁，继续工作
```

</details>
