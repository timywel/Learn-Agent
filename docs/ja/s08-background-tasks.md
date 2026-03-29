# s08: Background Tasks (バックグラウンドタスク)

`s01 > s02 > s03 > s04 > s05 > s06 | s07 > [ s08 ] s09 > s10 > s11 > s12`

> *"遅い操作はバックグラウンドへ、エージェントは次を考え続ける"* -- バックグラウンドスレッドがコマンドを実行し、完了後に通知を注入。
>
> **Harness層**: バックグラウンド実行 -- モデルが思考継続、Harness が待機担当。

## 問題

一部のコマンドは数分かかる: `npm install`、`pytest`、`docker build`。阻塞式ループではモデルはずっと待つしかない。ユーザーが「依存関係をインストール、その間に設定ファイルを作成して」と言っても、エージェントは並列ではなく逐次的に処理してしまう。

## 解決策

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

## 動作原理

1. BackgroundManager はスレッドセーフな通知キューでタスクを追跡。

```python
class BackgroundManager:
    def __init__(self):
        self.tasks = {}
        self._notification_queue = []
        self._lock = threading.Lock()
```

2. `run()` がデーモンスレッドを起動、即座にリターン。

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
<summary>🤖 コード解説：background_run バックグラウンド起動</summary>

```
BG.run("npm install"):
    -- task_id = uuid 前8桁を生成
    -- self.tasks[task_id] = {"status": "running", ...} を記録
    -- デーモンスレッドを起動、self._execute(task_id, command) を実行
    -- 即座に "Background task xxx started" を返す
    -- モデルは待つ必要なし、継続作業可能
```

</details>

3. 子プロセスが完了すると、結果が通知キューに入る。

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
<summary>🤖 コード解説：_execute バックグラウンド実行</summary>

```
_execute(task_id, "npm install"):
    -- subprocess.run("npm install", ...)
    -- stdout + stderr をキャプチャ
    -- 300 秒タイムアウト
    -- スレッドセーフに通知キューに追加:
        self._notification_queue.append(
            {"task_id": xxx, "result": "インストール成功..."})

    -- バックグラウンドスレッド終了（デーモンスレッド）
```

</details>

4. 毎回复 LLM 呼び出し前に通知キューをドレイン。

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
<summary>🤖 コード解説：agent_loop 通知キューをドレイン</summary>

```
def agent_loop(messages):
    while True:
        notifs = BG.drain_notifications()  # 完了したバックグラウンドタスク結果をすべて取出
        if notifs:
            notif_text = "[bg:abc123] インストール成功\n[b"
            messages.append({"role": "user",
                "content": "<background-results>\n" + notif_text + "\n</background-results>"})
            messages.append({"role": "assistant", "content": "了解。"})
        response = LLMを呼ぶ(messages)
```

毎回复 LLM 呼び出し前: 通知キューをドレイン。バックグラウンドタスクが完了 있으면、結果を `<background-results>` ブロックとして messages に注入。LLM の次のターンでこれらの結果を見て基に推論可能。

</details>

ループは单一线程のまま維持。サブプロセス I/O のみが並列化される。

## 変更内容

| コンポーネント          | 以前 (s07)           | 以後 (s08)                    |
|---------------|----------------------|-------------------------------|
| ツール          | 8                    | 6 (base + background_run + check) |
| 実行方式      | 僅阻塞               | 阻塞 + バックグラウンドスレッド               |
| 通知          | なし                   | キュー毎回复 LLM 呼び出し前にドレイン       |
| 並发          | なし                   | デーモンスレッド                     |

## 試してみる

```sh
cd /home/timywel/AI_Product/agent_learning
python agents/s08_background_tasks.py
```

試してみるプロンプト（英文プロンプトはLLMにより效果好し、中文でも可）:

1. `Run "sleep 5 && echo done" in the background, then create a file while it runs`
2. `Start 3 background tasks: "sleep 2", "sleep 4", "sleep 6". Check their status.`
3. `Run pytest in the background and keep working on other things`

<details>
<summary>📊 詳細なやり取りフロー：バックグラウンドタスクループ</summary>

### タイムライン（並列）

```
Agent --[spawn A]--[spawn B]--[other work]----
              |         |
              v         v
         [A running] [B running]    <-- 並列
              |         |
              +----+----+
                   v
         結果を <background-results> に注入
```

### 阻塞 vs バックグラウンド

```
阻塞式 (s07):
  ユーザー ──→ npm install（60秒待つ）──→ 継続

バックグラウンド式 (s08):
  ユーザー ──→ background_run("npm install")
              v
          バックグラウンドスレッドを起動
              v
          モデルは継続作業
              v
  スレッド完了 --> <background-results> を注入
              v
          モデルの次のターンで結果が見える
```

</details>
