# s09: Agent Teams (智能体团队)

`s01 > s02 > s03 > s04 > s05 > s06 | s07 > s08 > [ s09 ] s10 > s11 > s12`

> *"任务太大一个人干不完, 要能分给队友"* -- 持久化队友 + JSONL 邮箱。
>
> **Harness 层**: 团队邮箱 -- 多个模型, 通过文件协调。

## 问题

子智能体 (s04) 是一次性的: 生成、干活、返回摘要、消亡。没有身份, 没有跨调用的记忆。后台任务 (s08) 能跑 shell 命令, 但做不了 LLM 引导的决策。

真正的团队协作需要三样东西: (1) 能跨多轮对话存活的持久智能体, (2) 身份和生命周期管理, (3) 智能体之间的通信通道。

## 解决方案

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

## 工作原理

1. TeammateManager 通过 config.json 维护团队名册。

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
<summary>🤖 代码解释：TeammateManager 团队管理器</summary>

```
TeammateManager(team_dir):
    -- 创建 .team/ 目录
    -- 加载 config.json（团队成员名册）
    -- self.threads = {}  -- 追踪每个队友的线程

config.json 结构:
    {"members": [
        {"name": "alice", "role": "coder", "status": "working"},
        {"name": "bob", "role": "reviewer", "status": "idle"}
    ]}
```

</details>

2. `spawn()` 创建队友并在线程中启动 agent loop。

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
<summary>🤖 代码解释：spawn 生成队友</summary>

```
TEAM.spawn(name="alice", role="coder", prompt="你是一个 coder..."):
    -- 在 config.json 中注册 alice
    -- status = "working"
    -- threading.Thread(
        target=self._teammate_loop,
        args=(name, role, prompt),
        daemon=True
      ).start()
    -- 返回 "Spawned teammate 'alice'"
    -- alice 的线程在后台运行
```

每个队友是独立的线程，跑自己的 agent loop。

</details>

3. MessageBus: append-only 的 JSONL 收件箱。`send()` 追加一行; `read_inbox()` 读取全部并清空。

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
<summary>🤖 代码解释：MessageBus 消息总线</summary>

```
BUS.send("lead", "alice", "帮我看看这段代码"):
    -- 构造消息对象
    -- 追加写入 alice.jsonl（a 模式）
    -- JSONL = 每行一个 JSON，追加写不冲突

BUS.read_inbox("alice"):
    -- 读取 alice.jsonl 的所有行
    -- 解析为 Python 对象列表
    -- 清空文件（write_text("")）-- drain-on-read
    -- 保证每条消息只被处理一次
```

</details>

4. 每个队友在每次 LLM 调用前检查收件箱, 将消息注入上下文。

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
<summary>🤖 代码解释：teammate_loop 队友循环</summary>

```
teammate_loop(name, role, prompt):
    messages = [{"role": "user", "content": prompt}]
        -- 每个队友从自己的 system prompt 开始

    for _ in range(50):
        inbox = BUS.read_inbox(name)
            -- 每次 LLM 调用前查收件箱
            -- 有消息就注入到上下文

        response = 问LLM(messages)
        if 不需要工具:
            break
        执行工具调用...

    self._find_member(name)["status"] = "idle"
        -- 工作完成，进入 idle 状态
```

</details>

## 变更内容

| 组件          | 之前 (s08)             | 之后 (s09)                    |
|---------------|------------------------|-------------------------------|
| 工具          | 6                      | 9 (+spawn/send/read_inbox)    |
| 智能体        | 单一                   | 领导 + N 个队友                |
| 持久化        | 无                     | config.json + JSONL 收件箱     |
| 线程          | 后台命令               | 每个队友一个完整 agent loop    |
| 生命周期      | 一次性的               | idle -> working -> idle       |
| 通信          | 无                     | message + broadcast            |

## 试一试

```sh
cd /home/timywel/AI_Product/agent_learning
python agents/s09_agent_teams.py
```

试试这些 prompt (英文 prompt 对 LLM 效果更好, 也可以用中文):

1. `Spawn alice (coder) and bob (tester). Have alice send bob a message.`
2. `Broadcast "status update: phase 1 complete" to all teammates`
3. `Check the lead inbox for any messages`
4. Type `/team` to see the team roster with statuses
5. Type `/inbox` to manually check the lead's inbox

<details>
<summary>📊 详细交互流程：团队循环</summary>

### 领导生成队友

```
领导 ──→ LLM ──→ spawn(name="alice", role="coder", prompt="...")
              ↓
          创建线程 --> 运行 alice agent loop
              ↓
          alice.jsonl 收件箱创建
```

### 队友循环 (alice)

```
alice 线程:
  while True:
    inbox = BUS.read_inbox("alice")
        ↓
    if 有消息 --> 注入到 alice 的 messages
        ↓
    问LLM --> 执行工具
        ↓
    stop_reason != "tool_use" --> idle 状态
```

### 领导 → 队友发消息

```
领导 ──→ LLM ──→ send(to="alice", content="...")
              ↓
          BUS.send("lead", "alice", "...")
              ↓
          alice.jsonl 追加 {from:"lead", content:"..."}
              ↓
      alice 下次 read_inbox 收到消息
```

</details>
