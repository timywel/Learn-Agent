# s04: Subagents (子エージェント)

`s01 > s02 > s03 > [ s04 ] s05 > s06 | s07 > s08 > s09 > s10 > s11 > s12`

> *"大きなタスクを小タスクに分解、各小タスクはクリーンなコンテキスト"* -- 子エージェントは独立した messages[]、メインデータを汚さない。
>
> **Harness層**: コンテキスト隔離 -- モデルの思考明晰さを守る。

## 問題

エージェントの作業が長くなるほど、messages 配列は太くなる。ファイルを読み込む度、bash コマンドの出力はすべて永続的にコンテキストに残る。「このプロジェクトはどのテストフレームワークを使っているか」には5つのファイルを読み込む必要があるかもしれないが、親エージェント只需要一个词：「pytest」。

子エージェントのすべてのメッセージ履歴（30回以上のツール呼び出し）は破棄される。親エージェントは1つの要約のみを受け取り、通常の `tool_result` として返される。

## 解決策

```
Parent agent                     Subagent
+------------------+             +------------------+
| messages=[...]   |             | messages=[]      | <-- 全新
|                  |  dispatch   |                  |
| tool: task       | ----------> | while tool_use:  |
|   prompt="..."   |             |   call tools     |
|                  |  summary    |   append results |
|   result = "..." | <---------- | return last text |
+------------------+             +------------------+

親コンテキストはクリーンに保つ。子エージェントのコンテキストは破棄。
```

## 動作原理

1. 親エージェントには `task` ツールがある。子エージェントは `task` 以外のすべての基本ツールを持つ（再帰生成禁止）。

```python
PARENT_TOOLS = CHILD_TOOLS + [
    {"name": "task",
     "description": "Spawn a subagent with fresh context.",
     "input_schema": {
         "type": "object",
         "properties": {"prompt": {"type": "string"}},
         "required": ["prompt"],
     }},
]
```

<details>
<summary>🤖 コード解説：task ツール定義</summary>

```
PARENT_TOOLS = CHILD_TOOLS + [
    {"name": "task",
     "description": "Spawn a subagent with fresh context.",
     "input_schema": {
         "type": "object",
         "properties": {"prompt": {"type": "string"}},
         "required": ["prompt"],
     }}
]
    -- 부모 도구 = 자식 도구 + task 도구
    -- task のパラメータは1つ: prompt（子エージェントにさせたいこと）
    -- 子エージェントには task ツールがない（再帰派足を防止）
```

</details>

2. 子エージェントは `messages=[]` で起動、独立のループを実行。最後のテキストのみが親に返る。

```python
def run_subagent(prompt: str) -> str:
    sub_messages = [{"role": "user", "content": prompt}]
    for _ in range(30):  # safety limit
        response = client.messages.create(
            model=MODEL, system=SUBAGENT_SYSTEM,
            messages=sub_messages,
            tools=CHILD_TOOLS, max_tokens=8000,
        )
        sub_messages.append({"role": "assistant",
                             "content": response.content})
        if response.stop_reason != "tool_use":
            break
        results = []
        for block in response.content:
            if block.type == "tool_use":
                handler = TOOL_HANDLERS.get(block.name)
                output = handler(**block.input)
                results.append({"type": "tool_result",
                    "tool_use_id": block.id,
                    "content": str(output)[:50000]})
        sub_messages.append({"role": "user", "content": results})
    return "".join(
        b.text for b in response.content if hasattr(b, "text")
    ) or "(no summary)"
```

<details>
<summary>🤖 コード解説：run_subagent 独立ループ</summary>

```
run_subagent("このプロジェクトはどのテストフレームワークを使う？"):
    sub_messages = [{"role": "user", "content": "..."}]
        -- クリーンな空コンテキスト

    for _ in range(30):              # 安全上限、無限ループ防止
        response = LLMを呼ぶ(sub_messages)

        if ツール不要:
            break                    # 子エージェントのタスク完了、ループ退出

        for ツール in response:
            結果 = TOOL_HANDLERS[ツール名](**引数)  # ツールを実行
            sub_messages.append(結果)           # ツール結果は子コンテキストに残す

    return 抽出(responseの最後のテキスト)
        -- 子エージェントのすべてのメッセージ履歴が破棄
        -- 1段落の要約テキストのみを親エージェントに返す
```

核心: 子エージェントが30回ツールを呼び出しても、親エージェントは1つの文字列のみを受け取る。

</details>

## 変更内容

| コンポーネント          | 以前 (s03)        | 以後 (s04)                 |
|---------------|-------------------|----------------------------|
| ツール          | 5                 | 5 (基础) + task (親)       |
| コンテキスト        | 单一共有          | 親 + 子隔離                |
| 子エージェント      | なし                | `run_subagent()` 関数      |
| 返り値        | なし                | 要約テキストのみ              |

## 試してみる

```sh
cd /home/timywel/AI_Product/agent_learning
python agents/s04_subagent.py
```

試してみるプロンプト（英文プロンプトはLLMにより效果好し、中文でも可）:

1. `Use a subtask to find what testing framework this project uses`
2. `Delegate: read all .py files and summarize what each one does`
3. `Use a task to create a new module, then verify it from here`

<details>
<summary>📊 詳細なやり取りフロー：子エージェントループ</summary>

### 一次性委托

```
親:
  ユーザー ──→ LLM ──→ task(prompt="what framework?")
                  ↓
              子エージェント起動 (messages=[])
                  ↓
              sub: LLM ──→ stop_reason="end_turn"
                      ↓
                  "pytest" を返す
                  ↓
  親: LLM ──→ stop_reason="end_turn" ──→ 答えを返す
```

### 多輪委托（子エージェントがツール必要）

```
親:
  ユーザー ──→ LLM ──→ task(prompt="read all .py files")
                  ↓
              子エージェント起動 (messages=[])
第1輪（子）:
  sub: LLM ──→ read_file(a.py) ──→ 結果を messages に入れる
第2輪（子）:
  sub: LLM ──→ read_file(b.py) ──→ 結果を messages に入れる
第3輪（子）:
  sub: LLM ──→ stop_reason="end_turn"
              ↓
          要約を返す
                  ↓
  親: LLM ──→ stop_reason="end_turn" ──→ 答えを返す
```

</details>
