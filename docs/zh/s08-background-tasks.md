# s08: Background Tasks (后台任务)

`s01 > s02 > s03 > s04 > s05 > s06 | s07 > [ s08 ] s09 > s10 > s11 > s12`

> *"慢操作丢后台, agent 继续想下一步"* -- 后台线程跑命令, 完成后注入通知。
>
> **Harness 层**: 后台执行 -- 模型继续思考, harness 负责等待。

## 问题

有些命令要跑好几分钟: `npm install`、`pytest`、`docker build`。阻塞式循环下模型只能干等。用户说 "装依赖, 顺便建个配置文件", 智能体却只能一个一个来。

## 解决方案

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

## 工作原理

1. BackgroundManager 用线程安全的通知队列追踪任务。

```python
class BackgroundManager:
    def __init__(self):
        self.tasks = {}
        self._notification_queue = []
        self._lock = threading.Lock()
```

2. `run()` 启动守护线程, 立即返回。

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
<summary>🤖 代码解释：background_run 后台启动</summary>

```
BG.run("npm install"):
    -- 生成 task_id = uuid 前 8 位
    -- 记录 self.tasks[task_id] = {"status": "running", ...}
    -- 启动守护线程，执行 self._execute(task_id, command)
    -- 立即返回 "Background task xxx started"
    -- 模型不用等，继续干活
```

</details>

3. 子进程完成后, 结果进入通知队列。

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
<summary>🤖 代码解释：_execute 后台执行</summary>

```
_execute(task_id, "npm install"):
    -- subprocess.run("npm install", ...)
    -- 捕获 stdout + stderr
    -- 300 秒超时
    -- 线程安全地加入通知队列:
        self._notification_queue.append(
            {"task_id": xxx, "result": "安装成功..."})

    -- 后台线程结束（守护线程）
```

</details>

4. 每次 LLM 调用前排空通知队列。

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
<summary>🤖 代码解释：agent_loop 排空通知队列</summary>

```
def agent_loop(messages):
    while True:
        notifs = BG.drain_notifications()  # 取出所有已完成的后台任务结果
        if notifs:
            notif_text = "[bg:abc123] 安装成功\n[b"
            messages.append({"role": "user",
                "content": "<background-results>\n" + notif_text + "\n</background-results>"})
            messages.append({"role": "assistant", "content": "Noted."})
        response = 问LLM(messages)
```

每次 LLM 调用前：排空通知队列。如果有后台任务完成了，把结果作为 `<background-results>` 块注入 messages。LLM 下一轮就能看到这些结果并基于它们继续推理。

</details>

循环保持单线程。只有子进程 I/O 被并行化。

## 变更内容

| 组件          | 之前 (s07)           | 之后 (s08)                    |
|---------------|----------------------|-------------------------------|
| 工具          | 8                    | 6 (base + background_run + check) |
| 执行方式      | 仅阻塞               | 阻塞 + 后台线程               |
| 通知          | 无                   | 队列每次 LLM 调用前排空       |
| 并发          | 无                   | 守护线程                     |

## 试一试

```sh
cd /home/timywel/AI_Product/agent_learning
python agents/s08_background_tasks.py
```

试试这些 prompt (英文 prompt 对 LLM 效果更好, 也可以用中文):

1. `Run "sleep 5 && echo done" in the background, then create a file while it runs`
2. `Start 3 background tasks: "sleep 2", "sleep 4", "sleep 6". Check their status.`
3. `Run pytest in the background and keep working on other things`

<details>
<summary>📊 详细交互流程：后台任务循环</summary>

### 时间线（并行）

```
Agent --[spawn A]--[spawn B]--[other work]----
              |         |
              v         v
         [A running] [B running]    <-- 并行
              |         |
              +----+----+
                   v
         结果注入 <background-results>
```

### 阻塞 vs 后台

```
阻塞式 (s07):
  用户 ──→ npm install（等 60 秒）──→ 继续

后台式 (s08):
  用户 ──→ background_run("npm install")
              v
          启动后台线程
              v
          模型继续干活
              v
  线程完成 --> 注入 <background-results>
              v
          模型下一轮看到结果
```

</details>
