# s12: Worktree + Task Isolation (Worktree タスク隔離)

`s01 > s02 > s03 > s04 > s05 > s06 | s07 > s08 > s09 > s10 > s11 > [ s12 ]`

> *"各自のディレクトリで作業し、互いに干渉しない"* -- タスクは目標を管理、worktree はディレクトリを管理、ID で紐付け。
>
> **Harness層**: ディレクトリ隔離 -- 決して衝突しない並列実行レーン。

## 問題

s11 までにエージェントは自律的にタスクを奪取して完了できるようになった。しかしすべてのタスクが1つの共有ディレクトリで実行される。2つのエージェントが同時に異なるモジュールをリファクタリングすると衝突する: A が `config.py` を編集し、B も `config.py` を編集、未コミットの変更が混ざり合い、どちらもクリーンにロールバックできない。

タスクボードは*何をやるか*を追跡するが、*どこでやるか*には関知しない。解決方法: 各タスクに独立した git worktree ディレクトリを与える。タスクが目標を管理し、worktree が実行コンテキストを管理。タスク ID で紐付ける。

## 解決策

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

## 動作原理

1. **タスクを作成する。** まず目標を永続化。

```python
TASKS.create("Implement auth refactor")
# -> .tasks/task_1.json  status=pending  worktree=""
```

<details>
<summary>🤖 コード解説：TASKS.create タスク作成</summary>

```
TASKS.create("認証リファクタリングを実装"):
    -- .tasks/task_1.json に書き込み
    -- status = "pending"
    -- worktree = ""
    -- return task_id = 1

.task_1.json 内容:
{
    "id": 1,
    "description": "認証リファクタリングを実装",
    "status": "pending",
    "worktree": "",
    "owner": null
}
```

目標を先に永続化してからリソースを割当。タスク ID は後続で worktree を紐付ける鍵。

</details>

2. **worktree を作成してタスクに紐付ける。** `task_id` を渡すとタスクが自動的に `in_progress` に遷移。

```python
WORKTREES.create("auth-refactor", task_id=1)
# -> git worktree add -b wt/auth-refactor .worktrees/auth-refactor HEAD
# -> index.json gets new entry, task_1.json gets worktree="auth-refactor"
```

紐付けは両側に状態を書き込み:

```python
def bind_worktree(self, task_id, worktree):
    task = self._load(task_id)
    task["worktree"] = worktree
    if task["status"] == "pending":
        task["status"] = "in_progress"
    self._save(task)
```

<details>
<summary>🤖 コード解説：タスク作成 → worktree → 紐付け</summary>

```
1. TASKS.create("認証リファクタリングを実装"):
     .tasks/task_1.json に書き込み
     status="pending", worktree=""

2. WORKTREES.create("auth-refactor", task_id=1):
     git worktree add -b wt/auth-refactor .worktrees/auth-refactor HEAD
     index.json に新規条目を追加

3. bind_worktree(task_id=1, worktree="auth-refactor"):
     task_1.json: worktree="auth-refactor", status="in_progress"
```

タスクと worktree は task_id で双方向に紐付け。

</details>

3. **worktree 内でコマンドを実行。** `cwd` が隔離ディレクトリを指す。

```python
subprocess.run(command, shell=True, cwd=worktree_path,
               capture_output=True, text=True, timeout=300)
```

<details>
<summary>🤖 コード解説：cwd 隔離実行</summary>

```
worktree "auth-refactor" 内でコマンドを実行:
    -- worktree_path = ".worktrees/auth-refactor"
    -- subprocess.run(command, cwd=worktree_path, ...)
    -- すべてのファイル操作が隔離ディレクトリ内で実行

worktree "ui-login" 内でコマンドを実行:
    -- worktree_path = ".worktrees/ui-login"
    -- subprocess.run(command, cwd=worktree_path, ...)
    -- 2つのタスクの操作が完全に隔離、絶対に衝突しない
```

`cwd` パラメータで各コマンド実行を作業ディレクトリ内に制限し、ディレクトリレベルの隔離を実現。

</details>

4. **終了処理。** 2つの選択:
   - `worktree_keep(name)` -- ディレクトリを保持して後続利用可。
   - `worktree_remove(name, complete_task=True)` -- ディレクトリを削除、紐付きタスクを完了、イベントを発行。1回の呼び出しで後片付け + 完了を処理。

```python
def remove(self, name, force=False, complete_task=False):
    self._run_git(["worktree", "remove", wt["path"]])
    if complete_task and wt.get("task_id") is not None:
        self.tasks.update(wt["task_id"], status="completed")
        self.tasks.unbind_worktree(wt["task_id"])
        self.events.emit("task.completed", ...)
```

<details>
<summary>🤖 コード解説：worktree_remove 拆除 + 完了</summary>

```
worktree_remove("auth-refactor", complete_task=True):
    -- git worktree remove .worktrees/auth-refactor
    -- 物理的に worktree ディレクトリを削除

    if complete_task:
        TASKS.update(task_id=1, status="completed")
        -- task_1 を完了にマーク

        TASKS.unbind_worktree(task_id=1)
        -- task_1 の worktree フィールドを空に

        events.jsonl に task.completed イベントを書き込み
```

</details>

5. **イベントストリーム。** ライフサイクルの各ステップが `.worktrees/events.jsonl` に書き込み:

```json
{
  "event": "worktree.remove.after",
  "task": {"id": 1, "status": "completed"},
  "worktree": {"name": "auth-refactor", "status": "removed"},
  "ts": 1730000000
}
```

イベントタイプ: `worktree.create.before/after/failed`、`worktree.remove.before/after/failed`、`worktree.keep`、`task.completed`。

クラッシュ後は `.tasks/` + `.worktrees/index.json` から現場を再構築。会话メモリは揮発性だが、ファイル状態は永続的。

<details>
<summary>🤖 コード解説：events.jsonl イベントストリーム</summary>

```
events.jsonl の1行1JSON イベント:

{"event": "worktree.create.before", "ts": ...}
{"event": "worktree.create.after",  "ts": ...}
{"event": "worktree.remove.before", "ts": ...}
{"event": "worktree.remove.after",  "ts": ...}
{"event": "task.completed",         "ts": ...}

イベント駆動:
    -- リスナーがイベントタイプを購読してさらに処理
    -- ログは監査とクラッシュ再構築に使用可能
    -- .tasks/ + index.json で完全な状態を回復
```

イベントストリームが完全なライフサイクル可視性を提供、監査、デバッグ、クラッシュ回復をサポート。

</details>

## 変更内容

| コンポーネント              | 以前 (s11)               | 以後 (s12)                                  |
|-------------------|--------------------------|---------------------------------------------|
| 協調              | タスクボード（owner/status）    | タスクボード + 明示的な worktree 紐付け                  |
| 実行範囲          | 共有ディレクトリ                 | タスクスコープ隔離ディレクトリ                           |
| 回復可能          | タスク状態のみ             | タスク状態 + worktree インデックス                    |
| 拆除              | タスク完了                | 明示的な keep/remove                           |
| ライフサイクル可視性    | ログに暗黙                | `.worktrees/events.jsonl` 明示的イベント           |

## 試してみる

```sh
cd /home/timywel/AI_Product/agent_learning
python agents/s12_worktree_task_isolation.py
```

試してみるプロンプト（英文プロンプトはLLMにより效果好し、中文でも可）:

1. `Create tasks for backend auth and frontend login page, then list tasks.`
2. `Create worktree "auth-refactor" for task 1, then bind task 2 to a new worktree "ui-login".`
3. `Run "git status --short" in worktree "auth-refactor".`
4. `Keep worktree "ui-login", then list worktrees and inspect events.`
5. `Remove worktree "auth-refactor" with complete_task=true, then list tasks/worktrees/events.`

<details>
<summary>📊 詳細なやり取りフロー：Worktree 隔離ループ</summary>

### タスク作成 --> worktree --> 紐付け

```
1. TASKS.create("認証モジュールをリファクタリング")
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

### 隔離実行

```
タスク 1 (alice) が auth-refactor/ ディレクトリで作業
タスク 2 (bob)   が ui-login/ ディレクトリで作業

alice が auth-refactor/src/auth.py を編集   <-- 隔離
bob   が ui-login/src/login.py を編集     <-- 隔離
         ↓
    2つのタスクが絶対に衝突せず、安全に並列化可能
```

### 清理

```
worktree_remove("auth-refactor", complete_task=True):
      ↓
  git worktree remove .worktrees/auth-refactor
      ↓
  TASKS.update(task_id=1, status="completed")
      ↓
  events.jsonl に追加: task.completed
```

</details>
