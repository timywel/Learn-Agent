# s03: TodoWrite (待办写入)

`s01 > [ s03 ] s04 > s05 > s06 | s07 > s08 > s09 > s10 > s11 > s12`

> *"計画のない agent は彷徨う"* -- まずステップを書き出してから実行。完成率が倍以上になる。
>
> **Harness層**: 計画 -- モデルにコースを保たせるが、航路をスクリプト化了しない。

## 問題

マルチステップタスクで、モデルは進捗を見失う -- 重复做过的事，跳步，跑偏。对话越长越严重：工具结果不断填满上下文，系统提示的影响力逐渐被稀释。一个 10 步重构可能做完 1-3 步就开始即兴发挥，因为 4-10 步已经被挤出注意力了。

## 解決策

```
+--------+      +-------+      +---------+
|  User  | ---> |  LLM  | ---> | Tools   |
| prompt |      |       |      | + todo  |
+--------+      +---+---+      +----+----+
                    ^                |
                    |   tool_result  |
                    +----------------+
                          |
              +-----------+-----------+
              | TodoManager state     |
              | [ ] task A            |
              | [>] task B  <- 進行中  |
              | [x] task C            |
              +-----------------------+
                          |
              if rounds_since_todo >= 3:
                inject <reminder> into tool_result
```

## 動作原理

1. TodoManager はステータス付きのアイテムリストを保持。同時に `in_progress` は1つのみ。

```python
class TodoManager:
    def update(self, items: list) -> str:
        validated, in_progress_count = [], 0
        for item in items:
            status = item.get("status", "pending")
            if status == "in_progress":
                in_progress_count += 1
            validated.append({"id": item["id"], "text": item["text"],
                              "status": status})
        if in_progress_count > 1:
            raise ValueError("Only one task can be in_progress")
        self.items = validated
        return self.render()
```

<details>
<summary>🤖 コード解説：TodoManager 狀態検証</summary>

```
TodoManager.update([...]):
    -- 各待办項目を列挙
    -- id、text、status を抽出
    -- in_progress の数を統計
    -- もし > 1 、例外を発生（同時に1つのみ强制）
    -- self.items に保存
    -- レンンダリング後のリスト文字列を返す

"in_progress" は1つのみ → 逐次集中を强制
```

</details>

2. `todo` ツールは他のツールと同様に dispatch map に登録。

```python
TOOL_HANDLERS = {
    # ...base tools...
    "todo": lambda **kw: TODO.update(kw["items"]),
}
```

<details>
<summary>🤖 コード解説：todo ツール登録</summary>

```
TOOL_HANDLERS = {
    ...他のツール...
    "todo": lambda **kw: TODO.update(kw["items"])
}
    -- "todo" は単なる一般的なツール名
    -- モデルが todo ツールの定義を見ると呼び出し方がわかる
    -- 呼び出し引数 items は待办リスト
    -- 効果 = メモリ内の TodoManager 狀態を更新
```

read_file の登録と同様に、ループ変更不要。

</details>

3. nag reminder（催促提醒）はモデルが連続 3 輪 `todo` を呼ばなかった場合に注入。

```python
if rounds_since_todo >= 3 and messages:
    last = messages[-1]
    if last["role"] == "user" and isinstance(last.get("content"), list):
        last["content"].insert(0, {
            "type": "text",
            "text": "<reminder>Update your todos.</reminder>",
        })
```

<details>
<summary>🤖 コード解説：nag reminder 催促注入</summary>

```
if rounds_since_todo >= 3:
    -- すでに3輪連続で todo ツールを呼んでいない
    -- 最後の user メッセージの先頭に提醒を挿入

    <reminder>Update your todos.</reminder>

    -- LLM の次のターンはこの提醒を見る
    -- 压力驱动 → LLM は主動的に todo リストを更新
```

「in_progress は1つのみ」逐次集中を强制。nag reminder は问责压力を作る。

</details>

「同時 に 1 つ の in_progress」の制約は逐次聚焦を强制。nag reminder は问责压力 -- 計画を更新しなければ、システムが追いかけ询问する。

## 変更内容

| コンポーネント          | 以前 (s02)           | 以後 (s03)                    |
|---------------|----------------------|-------------------------------|
| ツール          | 4                    | 5 (+todo)                     |
| 計画          | なし                   | TodoManager + 狀態管理         |
| 催促注入      | なし                   | 3 輪後に `<reminder>` 注入        |
| ループ          | 単純分配             | + rounds_since_todo カウンター    |

## 試してみる

```sh
cd /home/timywel/AI_Product/agent_learning
python agents/s03_todo_write.py
```

試してみるプロンプト（英文プロンプトはLLMにより效果好し、中文でも可）:

1. `Refactor the file hello.py: add type hints, docstrings, and a main guard`
2. `Create a Python package with __init__.py, utils.py, and tests/test_utils.py`
3. `Review all Python files and fix any style issues`

<details>
<summary>📊 詳細なやり取りフロー：TodoWrite + Nag ループ</summary>

### 正常フロー（2輪）

```
ユーザー ──→ LLM ──→ stop_reason="tool_use"
              ↓
          ツール呼び出し: todo([...])
              ↓
          TodoManager.update() --> 待办リストをレンンダリング
              ↓
第2輪:
  LLM ──→ stop_reason="end_turn" ──→ 答えを返す
```

### Nag reminder フロー

```
第1輪: 正常ツール呼び出し...
第2輪: 正常ツール呼び出し...
第3輪:
  LLM ──→ stop_reason="tool_use"
              ↓
          rounds_since_todo >= 3? --> yes
              ↓
          "<reminder>Update your todos.</reminder>" を挿入
              ↓
  催促压力 --> LLM は todo([...]) を呼び出す
```

</details>
