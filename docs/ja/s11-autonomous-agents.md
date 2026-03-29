# s11: Autonomous Agents (自律エージェント)

`s01 > s02 > s03 > s04 > s05 > s06 | s07 > s08 > s09 > s10 > [ s11 ] s12`

> *"チームメイトが自らボードを見て、自分でタスクを奪取"* -- 領導が逐一分配する必要がない、自組織化。
>
> **Harness層**: 自律 -- モデルが指示なしで仕事を見つける。

## 問題

s09-s10 では、チームメイトは明示的に指示された時のみ作業する。領導は各チームメイトを特定のプロンプトで spawn する必要がある。タスクボードに未割当タスクが10個あるなら、領導が手動で各タスクを分配する必要がある。扩展しない。

本当の自律: チームメイトが自らタスクボードをスキャンし、未割当タスクを奪取し、作業し、完了したら次を探す。

一つの细节: コンテキスト压缩 (s06) 後エージェントが自分のアイデンティティを忘れる可能性がある。アイデンティティ再注入がこれを解决。

## 解決策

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

## 動作原理

1. チームメイトループは WORK と IDLE の2つのフェーズ。LLM がツール呼び出しを停止した時（または `idle` ツールを呼んだ時）、IDLE に入る。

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
<summary>🤖 コード解説：WORK / IDLE 二段階ループ</summary>

```
teammate_loop(name, role, prompt):
    while True:
        # --- WORK フェーズ ---
        messages = [user_prompt]
        for _ in range(50):
            response = LLMを呼ぶ(messages)
            if ツール不要: break
            ツールを実行
            if idle要求: break

        # --- IDLE フェーズ ---
        set_status("idle")
        resume = idle_poll(name, messages)
            -- 60 秒内にインボックスとタスクボードをポーリング
            -- 仕事あり --> True を返して継続 WORK
            -- 仕事なし --> False を返してシャットダウン

        if not resume:
            set_status("shutdown")
            return
```

</details>

2. アイドルフェーズはインボックスとタスクボードをポーリング。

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
<summary>🤖 コード解説：idle_poll アイドルポーリング</summary>

```
idle_poll(name):
    for _ in range(12):        # 60秒 / 5秒 = 12 回
        sleep(5)

        inbox = BUS.read_inbox(name)
            -- メッセージあり？ --> messages に注入、True を返す

        unclaimed = scan_unclaimed_tasks()
            -- 未割当タスクあり？
            -- claim_task(id, name) で最初の1つを奪取
            -- <auto-claimed> を messages に注入
            -- True を返す

    return False
        -- 60 秒何もなかった --> タイムアウトでシャットダウン
```

</details>

3. タスクボードスキャン: pending、owner なし、blockedBy なしのタスクを探す。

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
<summary>🤖 コード解説：scan_unclaimed_tasks タスクボードスキャン</summary>

```
def scan_unclaimed_tasks():
    unclaimed = []
    for f in sorted(TASKS_DIR.glob("task_*.json")):
        task = json.loads(f.read_text())
        if (task.get("status") == "pending"        # ステータスが保留
                and not task.get("owner")          # まだ誰も奪取してない
                and not task.get("blockedBy")):   # 前置依存なし（ブロックなし）
            unclaimed.append(task)
    return unclaimed
```

`.tasks/` ディレクトリを走査し、`pending`（保留）、owner なし、blockedBy なしのタスクをすべて找出。複数チームメイトが同時に呼び出すと競争が発生するが、最初に書き込んだものだけが成功（原子ファイル書き込み）。

</details>

4. アイデンティティ再注入: コンテキストが短すぎる（压缩が発生した）場合にアイデンティティブロックを挿入。

```python
if len(messages) <= 3:
    messages.insert(0, {"role": "user",
        "content": f"<identity>You are '{name}', role: {role}, "
                   f"team: {team_name}. Continue your work.</identity>"})
    messages.insert(1, {"role": "assistant",
        "content": f"I am {name}. Continuing."})
```

<details>
<summary>🤖 コード解説：アイデンティティ再注入</summary>

```
if len(messages) <= 3:
    -- コンテキストが压缩されたことを示す（通常は数十件のメッセージがある）
    -- 先頭にアイデンティティタグを挿入:

    messages = [
        {"role": "user",
         "content": "<identity>You are alice, role: coder, team: alpha...</identity>"},
        {"role": "assistant", "content": "I am alice. Continuing."},
        ...
    ]

    -- モデルは自分が誰かを再び認知
    -- 作業を継続
```

</details>

## 変更内容

| コンポーネント          | 以前 (s10)       | 以後 (s11)                    |
|---------------|------------------|-------------------------------|
| ツール          | 12               | 14 (+idle, +claim_task)       |
| 自律          | 領導驱动          | 自組織化                        |
| アイドルフェーズ      | なし               | インボックス + タスクボード ポーリング          |
| タスク奪取      | 手動              | 未割当タスクを自動奪取             |
| アイデンティティ          | システムプロンプト          | + 压缩後の再注入                 |
| タイムアウト          | なし               | 60秒アイドル → 自動シャットダウン            |

## 試してみる

```sh
cd /home/timywel/AI_Product/agent_learning
python agents/s11_autonomous_agents.py
```

試してみるプロンプト（英文プロンプトはLLMにより效果好し、中文でも可）:

1. `Create 3 tasks on the board, then spawn alice and bob. Watch them auto-claim.`
2. `Spawn a coder teammate and let it find work from the task board itself`
3. `Create tasks with dependencies. Watch teammates respect the blocked order.`
4. `/tasks` と入力してオーナー付きタスクボードを確認
5. `/team` と入力して誰が作業中かアイドルかを監視

<details>
<summary>📊 詳細なやり取りフロー：自律ループ</summary>

### WORK --> IDLE 遷移

```
WORK フェーズ:
  LLM --> stop_reason != "tool_use"
              ↓
          IDLE ステータスに迁入
              ↓
  5 秒ごとにポーリング、最大 60 秒:
      |-- インボックスにメッセージ？ --> WORK にに戻る
      |-- ボードに未割当タスク？ --> auto-claim --> WORK にに戻る
      +-- 60 秒活動なし？ --> SHUTDOWN
```

### アイデンティティ再注入（压缩後）

```
压缩後の messages = [
    {"role": "user", "content": "[Compressed] ..."},
    {"role": "assistant", "content": "Continuing."},
]
              ↓
  len(messages) <= 3 --> はい（压缩済み）
              ↓
  "<identity>You are alice, role: coder...</identity>" を注入
              ↓
  モデルは自分が誰かを再び認知、作業を継続
```

</details>
