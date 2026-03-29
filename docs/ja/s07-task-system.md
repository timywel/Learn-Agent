# s07: Task System (タスクシステム)

`s01 > s02 > s03 > s04 > s05 > s06 | [ s07 ] s08 > s09 > s10 > s11 > s12`

> *"大きな目標を小タスクに分解、順序付け、ディスクに永続化"* -- ファイルベースのタスクグラフと依存関係、マルチエージェント協調の基盤。
>
> **Harness層**: 永続タスク -- いかなえる会話よりも長命な目標。

## 問題

s03 の TodoManager はメモリ上のフラットなチェックリストに過ぎない: 順序なし、依存関係なし、ステータスは完了か未完了のみ。実際の目標には構造がある -- タスクBはタスクAに依存し、タスクCとDは並行実行でき、タスクEはCとDの両方を待つ。

明示的な関係がなければ、エージェントは実行可能なもの、ブロックされているもの、並行実行可能なものを判断できない。而且清单只活在内存里，上下文压缩 (s06) 一跑就没了。

## 解決策

扁平チェックリストをディスクに永続化する**タスクグラフ**に昇格させる。各タスクは1つのJSONファイルで、ステータス・前方依存 (`blockedBy`)・後方依存 (`blocks`) を持つ。タスクグラフは常に3つの問いに答える:

- **何が実行可能か?** -- `pending` ステータスで `blockedBy` が空のタスク。
- **何がブロックされているか?** -- 未完了の依存を待つタスク。
- **何が完了したか?** -- `completed` のタスク。完了時に後続タスクを自動的にアンブロックする。

```
.tasks/
  task_1.json  {"id":1, "status":"completed"}
  task_2.json  {"id":2, "blockedBy":[1], "status":"pending"}
  task_3.json  {"id":3, "blockedBy":[1], "status":"pending"}
  task_4.json  {"id":4, "blockedBy":[2,3], "status":"pending"}

タスクグラフ (DAG):
                 +----------+
            +--> | task 2   | --+
            |    | pending  |   |
+----------+     +----------+    +--> +----------+
| task 1   |                          | task 4   |
| completed| --> +----------+    +--> | blocked  |
+----------+     | task 3   | --+     +----------+
                 | pending  |
                 +----------+

順序:   task 1 は 2 と 3 より先に完了する必要がある
並行:   task 2 と 3 は同時に実行できる
依存:   task 4 は 2 と 3 の両方を待つ
ステータス: pending -> in_progress -> completed
```

このタスクグラフは s07 以降の全メカニズムの協調バックボーンとなる: バックグラウンド実行 (s08)、マルチエージェントチーム (s09+)、worktree 分離 (s12) はすべてこの同じ構造を読み書きする。

## 動作原理

1. **TaskManager**: タスクごとに1つのJSONファイル、依存グラフ付き CRUD。

```python
class TaskManager:
    def __init__(self, tasks_dir: Path):
        self.dir = tasks_dir
        self.dir.mkdir(exist_ok=True)
        self._next_id = self._max_id() + 1

    def create(self, subject, description=""):
        task = {"id": self._next_id, "subject": subject,
                "status": "pending", "blockedBy": [],
                "blocks": [], "owner": ""}
        self._save(task)
        self._next_id += 1
        return json.dumps(task, indent=2)
```

<details>
<summary>🤖 コード解説：TaskManager タスク作成</summary>

```
TASKS.create("用户認証モジュールを実装"):
    -- 新規 id = _max_id() + 1 を生成
    -- タスクオブジェクトを作成:
         {"id": 1,
          "subject": "用户認証モジュールを実装",
          "status": "pending",
          "blockedBy": [],    -- 前方依存、空 = 直接開始可能
          "blocks": [],       -- 後方依存
          "owner": ""}        -- 未割当
    -- .tasks/task_1.json に保存
```

各タスク1つのJSONファイル、ディスク永続化、压缩しても失落しない。

</details>

2. **依存解除**: タスク完了時に、他のタスクの `blockedBy` からその ID を自動的に除去、後続タスクをアンブロック。

```python
def _clear_dependency(self, completed_id):
    for f in self.dir.glob("task_*.json"):
        task = json.loads(f.read_text())
        if completed_id in task.get("blockedBy", []):
            task["blockedBy"].remove(completed_id)
            self._save(task)
```

<details>
<summary>🤖 コード解説：依存自動解除</summary>

```
TASKS.update(1, status="completed"):
    -- task_1.json をロード
    -- status = "completed"
    -- _clear_dependency(1) を呼び出し

_clear_dependency(1):
    -- すべての task_*.json を走査
    -- task_X の blockedBy に 1 があれば
         -- blockedBy から 1 を除去
         -- task_X.json を保存

    -- task_2 と task_3 の blockedBy=[1] が [] に変化
    -- 它们从 "blocked" 变成 "ready to claim"
```

完了状態を自動伝播、下流タスクをアンブロック。

</details>

3. **ステータス変更 + 依存関連付け**: `update` がステータス遷移と依存エッジを担う。

```python
def update(self, task_id, status=None,
           add_blocked_by=None, add_blocks=None):
    task = self._load(task_id)
    if status:
        task["status"] = status
        if status == "completed":
            self._clear_dependency(task_id)
    self._save(task)
```

<details>
<summary>🤖 コード解説：update ステータス変更 + 依存関連付け</summary>

```
def update(task_id, status=None, add_blocked_by=None, add_blocks=None):
    task = self._load(task_id)
    if status:
        task["status"] = status
        if status == "completed":
            self._clear_dependency(task_id)    # 下流タスクを自動アンブロック
    self._save(task)
```

`update()` はステータス変更と依存関係を同時に処理。`status="completed"` の時、自動的に `_clear_dependency()` を呼び出して当該タスクを待つすべてをアンブロック。

</details>

4. 四つのタスクツールを dispatch map に追加。

```python
TOOL_HANDLERS = {
    # ...base tools...
    "task_create": lambda **kw: TASKS.create(kw["subject"]),
    "task_update": lambda **kw: TASKS.update(kw["task_id"], kw.get("status")),
    "task_list":   lambda **kw: TASKS.list_all(),
    "task_get":    lambda **kw: TASKS.get(kw["task_id"]),
}
```

<details>
<summary>🤖 コード解説：四つのタスクツール</summary>

```
TOOL_HANDLERS = {
    "task_create": lambda **kw: TASKS.create(kw["subject"])
        -- 新規タスクを作成、JSON を返す

    "task_update": lambda **kw: TASKS.update(kw["task_id"], kw.get("status"))
        -- ステータスを更新、依存伝播をトリガー

    "task_list":   lambda **kw: TASKS.list_all()
        -- すべてのタスクを列出

    "task_get":    lambda **kw: TASKS.get(kw["task_id"])
        -- 单一タスクの詳細を取得
}
```

s07 以降、タスクグラフはマルチステップ作業のデフォルト。s03 の Todo は单一次会话内のクイックチェックリストとして残存可能。

</details>

## 変更内容

| コンポーネント          | 以前 (s06)              | 以後 (s07)                       |
|---------------|-------------------------|----------------------------------|
| ツール          | 5                       | 8 (task_create/update/list/get)   |
| 計画モデル      | 扁平リスト（メモリ）         | タスクグラフ + 依存関係（ディスク）          |
| 関係          | なし                      | `blockedBy` + `blocks` エッジ         |
| ステータス追跡      | 完了与否                | pending → in_progress → completed |
| 永続化        | 压缩で消失              | 压缩と再起動都能存活                 |

## 試してみる

```sh
cd /home/timywel/AI_Product/agent_learning
python agents/s07_task_system.py
```

試してみるプロンプト（英文プロンプトはLLMにより效果好し、中文でも可）:

1. `Create 3 tasks: "Setup project", "Write code", "Write tests". Make them depend on each other in order.`
2. `List all tasks and show the dependency graph`
3. `Complete task 1 and then list tasks to see task 2 unblocked`
4. `Create a task board for refactoring: parse -> transform -> emit -> test, where transform and emit can run in parallel after parse`

<details>
<summary>📊 詳細なやり取りフロー：タスクグラフループ</summary>

### 依存付きタスクを作成

```
ユーザー ──→ LLM ──→ task_create("Step 1: parse config")
              ↓
          task_create("Step 2: validate", blockedBy=[1])
              ↓
      タスクグラフを .tasks/task_*.json に書き込み（ディスク）
```

### タスク完了で自動アンブロック

```
第1輪:
  ユーザー ──→ LLM ──→ task_update(1, status="completed")
              ↓
          task_2.json をロード
          blockedBy.remove(1)
          task_2.json を保存
              ↓
  task_2 のステータス: pending --> 割当可能に
```

### 並行実行

```
  task_3 (blocked by 1)
  task_4 (blocked by 1)    <-- task_1 が完了、3 と 4 が同時にアンブロック
              ↓
  2つのタスクを異なるエージェントに並行実行都可能
```

</details>
