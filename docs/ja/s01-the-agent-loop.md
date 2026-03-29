# s01: The Agent Loop (エージェントループ)

`[ s01 ] s02 > s03 > s04 > s05 > s06 | s07 > s08 > s09 > s10 > s11 > s12`

> *"One loop & Bash is all you need"* -- 1つのツール + 1つのループ = 1つのエージェント。
>
> **Harness層**: ループ -- モデルと現実世界の最初の接点。

## 問題

言語モデルはコードの推論ができるが、現実世界に「触れる」ことはできない -- ファイルの読み取り、テストの実行、エラーの確認などができない。ループがなければ、ツールを呼び出すたびに結果を自分で貼り付けなければならない。あなたが你就是そのループ。

## 解決策

```
+--------+      +-------+      +---------+
|  User  | ---> |  LLM  | ---> |  Tool   |
| prompt |      |       |      | execute |
+--------+      +---+---+      +----+----+
                    ^                |
                    |   tool_result  |
                    +----------------+
                    (loop until stop_reason != "tool_use")
```

退出条件を1つ設けて全体のフローを制御する。モデルはツール呼び出しを停止するまでループを継続する。

## 動作原理

1. ユーザーのプロンプトを最初のメッセージとする。

```python
messages.append({"role": "user", "content": query})
```

<details>
<summary>🤖 コード解説：ユーザー質問 → 最初のメッセージ</summary>

```
ユーザーの質問 = "ファイルを1つ作成してください"
messages = [{"role": "user", "content": "ファイルを1つ作成してください"}]
```

ユーザーの質問を担対話フォーマットに封装して、LLMに送信する。

</details>

2. メッセージとツール定義を合わせてLLMに送信する。

```python
response = client.messages.create(
    model=MODEL, system=SYSTEM, messages=messages,
    tools=TOOLS, max_tokens=8000,
)
```

<details>
<summary>🤖 コード解説：LLMにメッセージを送信</summary>

```
response = LLMを呼ぶ(
    model      = "claude-sonnet-4-6",    # 使用するモデル
    system     = "あなたはコードアシスタントです", # システムプロンプト（ロール設定）
    messages   = [ユーザーの最初のメッセージ],       # 対話履歴
    tools      = [bashツールの定義],          # モデルが呼び出せるツール
)
```

初回呼び出し: モデルは推論し、ツールを呼び出すかどうかを決定する。

</details>

3. アシスタントの応答を追加する。`stop_reason` をチェック -- モデルがツールを呼び出さなかったら終了。

```python
messages.append({"role": "assistant", "content": response.content})
if response.stop_reason != "tool_use":
    return
```

<details>
<summary>🤖 コード解説：返信を保存し、終了判断</summary>

```
messages.append({"role": "assistant", "content": response})
    -- LLMの返信を対話履歴に追加
    -- 次のターンでLLMは完全な対話を見る

if stop_reason != "tool_use":
    return  # ツール不要 → 答えを返してループ終了
```

</details>

4. 各ツール呼び出しを実行し、結果を収集してuserメッセージとして追加。第2步に戻る。

```python
results = []
for block in response.content:
    if block.type == "tool_use":
        output = run_bash(block.input["command"])
        results.append({
            "type": "tool_result",
            "tool_use_id": block.id,
            "content": output,
        })
messages.append({"role": "user", "content": results})
```

<details>
<summary>🤖 コード解説：ツールを実行し、結果を収集</summary>

```
for ツール要求 in response:
    ツール名 = ツール要求.name           # 例: "bash"
    引数   = ツール要求.input          # 例: {"command": "ls -la"}
    結果   = 実行(ツール名, 引数)       # run_bash("ls -la")
    results.append(結果)

messages.append({"role": "user", "content": results})
    -- すべてのツール実行結果をmessagesに戻す
    -- LLMは次のターンでこれらの結果を「見る」
    -- その後推論を継続し、次の一手を決定 → 第2步に戻る
```

</details>

完全な関数にまとめる:

```python
def agent_loop(query):
    messages = [{"role": "user", "content": query}]
    while True:
        response = client.messages.create(
            model=MODEL, system=SYSTEM, messages=messages,
            tools=TOOLS, max_tokens=8000,
        )
        messages.append({"role": "assistant", "content": response.content})

        if response.stop_reason != "tool_use":
            return

        results = []
        for block in response.content:
            if block.type == "tool_use":
                output = run_bash(block.input["command"])
                results.append({
                    "type": "tool_result",
                    "tool_use_id": block.id,
                    "content": output,
                })
        messages.append({"role": "user", "content": results})
```

<details>
<summary>🤖 コード解説：完全なループロジック（重要）</summary>

```
while True:                                    # 無限ループ
    response = LLMを呼ぶ(messages)                # メッセージをモデルに送信

    if ツール不要:                             # stop_reason != "tool_use"
        答えを返す                               # 終了

    for ツール要求 in response:                  # 各ツール呼び出しを処理
        ツール名 = ツール要求.name                  # 例: "bash"
        引数 = ツール要求.input                  # 例: {"command": "ls"}
        結果 = 実行(ツール名, 引数)               # run_bash("ls")
        messages.append(結果)                  # 結果をLLMに見せる

    # ループ継続、LLMはツール結果を基に再度推論
```

</details>

30行足らずで、これがエージェントの全体だ。残りの11のチャプターはすべてこのループの上にメカニズムを重ねていく -- ループ自体は変わらない。

## 変更内容

| コンポーネント    | 以前        | 以後                              |
|---------------|------------|-----------------------------------|
| Agentループ    | (なし)      | `while True` + stop_reason        |
| ツール          | (なし)      | `bash`（单一ツール）               |
| メッセージ       | (なし)      | 累積式のメッセージリスト             |
| 制御フロー       | (なし)      | `stop_reason != "tool_use"`       |

## 試してみる

```sh
cd /home/timywel/AI_Product/agent_learning
python agents/s01_agent_loop.py
# または一撃ランチャーを使う:
bash start.sh
# または直接LLM呼び出しデモを走る:
python demo_llm_calls.py
```

試してみるプロンプト（英文プロンプトはLLMにより效果好し、中文でも可）:

1. `Create a file called hello.py that prints "Hello, World!"`
2. `List all Python files in this directory`
3. `What is the current git branch?`
4. `Create a directory called test_output and write 3 files in it`

<details>
<summary>📊 詳細なやり取りフロー：単輪 vs 多輪</summary>

### 単輪（ツール不要）

```
ユーザー ──→ LLM ──→ stop_reason="end_turn" ──→ 答えを返す ✅
```

### 2輪（ツール → 終了）

```
ユーザー ──→ LLM ──→ stop_reason="tool_use"
              ↓
          ツールにマッチ: block.type == "tool_use"
              ↓
          引数を抽出: block.input["command"]
              ↓
          run_bash() を実行
              ↓
          結果をuserロールでmessagesに戻す
              ↓
      LLM ──→ stop_reason="end_turn" ──→ 答えを返す ✅
```

### 多輪（終了までループ）

```
第1輪:
  ユーザー ──→ LLM ──→ stop_reason="tool_use"
              ↓
          ツール要求 #1 ──→ 実行 ──→ 結果をmessagesに戻す
              ↓
第2輪:
  LLM ──→ ツール要求 #2 ──→ 実行 ──→ 結果をmessagesに戻す
              ↓
第3輪:
  LLM ──→ stop_reason="end_turn" ──→ 答えを返す ✅
```

</details>
