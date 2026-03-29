# s09: Agent Teams (エージェントチーム)

`s01 > s02 > s03 > s04 > s05 > s06 | s07 > s08 > [ s09 ] s10 > s11 > s12`

> *"タスクが大きすぎて一人では無理、チームメイトに委託"* -- 永続チームメイト + 非同期メールボックス。
>
> **Harness層**: チームメールボックス -- 複数モデル、ファイルで協調。

## 問題

サブエージェント (s04) は使い捨て: 生成、作业、返回摘要、消亡。アイデンティティなし、呼び出しをまたいだ記憶なし。バックグラウンドタスク (s08) はシェルコマンドを実行できるが、LLM誘導の意思決定はできない。

本物のチームワークには3つのものが必要: (1) 複数の対話を超えて存続する永続エージェント、(2) アイデンティティとライフサイクル管理、(3) エージェント間の通信チャネル。

## 解決策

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

## 動作原理

1. TeammateManager が config.json を通じてチーム名簿を維持。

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
<summary>🤖 コード解説：TeammateManager チーム管理器</summary>

```
TeammateManager(team_dir):
    -- .team/ ディレクトリを作成
    -- config.json をロード（チームメンバ名簿）
    -- self.threads = {}  -- 各チームメイトのスレッドを追跡

config.json 構造:
    {"members": [
        {"name": "alice", "role": "coder", "status": "working"},
        {"name": "bob", "role": "reviewer", "status": "idle"}
    ]}
```

</details>

2. `spawn()` がチームメイトを作成、スレッド内で agent loop を起動。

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
<summary>🤖 コード解説：spawn チームメイト生成</summary>

```
TEAM.spawn(name="alice", role="coder", prompt="あなたは coder..."):
    -- config.json に alice を登録
    -- status = "working"
    -- threading.Thread(
        target=self._teammate_loop,
        args=(name, role, prompt),
        daemon=True
      ).start()
    -- "Spawned teammate 'alice'" を返す
    -- alice のスレッドがバックグラウンドで実行
```

各チームメイトは独立したスレッドで、自分の agent loop を実行。

</details>

3. MessageBus: 追記専用の JSONL インボックス。`send()` が1行追加; `read_inbox()` がすべて読んで空にする。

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
<summary>🤖 コード解説：MessageBus メッセージバス</summary>

```
BUS.send("lead", "alice", "このコードを確認して"):
    -- メッセージオブジェクトを構成
    -- alice.jsonl に追記（a モード）
    -- JSONL = 1行1JSON、追記書き込みで競合なし

BUS.read_inbox("alice"):
    -- alice.jsonl のすべての行を読む
    -- Python オブジェクトリストに解析
    -- ファイルを空にする（write_text("")）-- drain-on-read
    -- 各メッセージが必ず1回だけ処理されることを保証
```

</details>

4. 各チームメイトは毎回复 LLM 呼び出し前にインボックスをチェック、受信メッセージをコンテキストに注入。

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
<summary>🤖 コード解説：teammate_loop チームメイトループ</summary>

```
teammate_loop(name, role, prompt):
    messages = [{"role": "user", "content": prompt}]
        -- 各チームメイトは自分のシステムプロンプトから開始

    for _ in range(50):
        inbox = BUS.read_inbox(name)
            -- 毎回复 LLM 呼び出し前にインボックスを checks
            -- メッセージがあればコンテキストに注入

        response = LLMを呼ぶ(messages)
        if ツール不要:
            break
        ツールを実行...

    self._find_member(name)["status"] = "idle"
        -- 作業完了、idle ステータスになる
```

</details>

## 変更内容

| コンポーネント          | 以前 (s08)             | 以後 (s09)                    |
|---------------|------------------------|-------------------------------|
| ツール          | 6                      | 9 (+spawn/send/read_inbox)    |
| エージェント        | 单一                   | 领导 + N チームメイト                |
| 永続化        | なし                     | config.json + JSONL インボックス     |
| スレッド          | バックグラウンドコマンド               | 各チームメイト1つの完全な agent loop    |
| ライフサイクル      | 使い捨て               | idle -> working -> idle       |
| 通信          | なし                     | message + broadcast            |

## 試してみる

```sh
cd /home/timywel/AI_Product/agent_learning
python agents/s09_agent_teams.py
```

試してみるプロンプト（英文プロンプトはLLMにより效果好し、中文でも可）:

1. `Spawn alice (coder) and bob (tester). Have alice send bob a message.`
2. `Broadcast "status update: phase 1 complete" to all teammates`
3. `Check the lead inbox for any messages`
4. `/team` と入力してステータス付きチーム名簿を確認
5. `/inbox` と入力してリーズのインボックスを手動確認

<details>
<summary>📊 詳細なやり取りフロー：チームループ</summary>

### 領導がチームメイトを生成

```
領導 ──→ LLM ──→ spawn(name="alice", role="coder", prompt="...")
              ↓
          スレッドを作成 --> alice agent loop を実行
              ↓
          alice.jsonl インボックスが作成
```

### チームメイトループ (alice)

```
alice スレッド:
  while True:
    inbox = BUS.read_inbox("alice")
        ↓
    if メッセージ --> alice の messages に注入
        ↓
    LLM ──→ ツールを実行
        ↓
    stop_reason != "tool_use" --> idle ステータス
```

### 領導 → チームメイトがメッセージ送信

```
領導 ──→ LLM ──→ send(to="alice", content="...")
              ↓
          BUS.send("lead", "alice", "...")
              ↓
          alice.jsonl に {from:"lead", content:"..."} を追記
              ↓
      alice の次回 read_inbox がメッセージを受信
```

</details>
