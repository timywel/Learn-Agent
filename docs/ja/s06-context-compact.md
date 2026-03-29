# s06: Context Compact (コンテキスト压缩)

`s01 > s02 > s03 > s04 > s05 > [ s06 ] | s07 > s08 > s09 > s10 > s11 > s12`

> *"コンテキストはいつか満杯になる、空ける方法が必要"* -- 三層圧縮戦略、無限セッション换来。
>
> **Harness層**: 圧縮 -- クリーンな記憶、無限のセッション。

## 問題

コンテキストウィンドウは有限。1000行のファイルを読むだけで約4000トークン。30ファイル読み、20コマンド実行で軽く100kトークン超。压缩しなければ、エージェントは大規模プロジェクトで作業できない。

## 解決策

三層压缩、積極度を次第に増す:

```
Every turn:
+------------------+
| Tool call result |
+------------------+
        |
        v
[Layer 1: micro_compact]        (silent, every turn)
  Replace tool_result > 3 turns old
  with "[Previous: used {tool_name}]"
        |
        v
[Check: tokens > 50000?]
   |               |
   no              yes
   |               |
   v               v
continue    [Layer 2: auto_compact]
          Save transcript to .transcripts/
          LLM summarizes conversation.
          Replace all messages with [summary].
                    |
                    v
            [Layer 3: compact tool]
              Model calls compact explicitly.
              Same summarization as auto_compact.
```

## 動作原理

1. **第1層 -- micro_compact**: 毎回 LLM 呼び出し前、古的工具結果をプレースホルダーに置換。

```python
def micro_compact(messages: list) -> list:
    tool_results = []
    for i, msg in enumerate(messages):
        if msg["role"] == "user" and isinstance(msg.get("content"), list):
            for j, part in enumerate(msg["content"]):
                if isinstance(part, dict) and part.get("type") == "tool_result":
                    tool_results.append((i, j, part))
    if len(tool_results) <= KEEP_RECENT:
        return messages
    for _, _, part in tool_results[:-KEEP_RECENT]:
        if len(part.get("content", "")) > 100:
            part["content"] = f"[Previous: used {tool_name}]"
    return messages
```

<details>
<summary>🤖 コード解説：micro_compact 微压缩</summary>

```
micro_compact(messages):
    -- すべての tool_result を找出
    -- 1〜2個しかない場合は不动
    -- KEEP_RECENT 個を超えた場合：
        -- 古い結果の content を "[Previous: used read_file]" に置換
        -- 最近のいくつかは完全結果を保持

    -- 毎回 LLM 呼び出し前に静黙実行
    -- LLM を呼ばず、情報を失落せず
    -- 長い結果をプレースホルダーに缩短するだけ
```

</details>

2. **第2層 -- auto_compact**: トークンが閾値を超えると、完全な対話をディスクに保存、LLM に要約を依頼。

```python
def auto_compact(messages: list) -> list:
    # Save transcript for recovery
    transcript_path = TRANSCRIPT_DIR / f"transcript_{int(time.time())}.jsonl"
    with open(transcript_path, "w") as f:
        for msg in messages:
            f.write(json.dumps(msg, default=str) + "\n")
    # LLM summarizes
    response = client.messages.create(
        model=MODEL,
        messages=[{"role": "user", "content":
            "Summarize this conversation for continuity..."
            + json.dumps(messages, default=str)[:80000]}],
        max_tokens=2000,
    )
    return [
        {"role": "user", "content": f"[Compressed]\n\n{response.content[0].text}"},
        {"role": "assistant", "content": "Understood. Continuing."},
    ]
```

<details>
<summary>🤖 コード解説：auto_compact 自動压缩</summary>

```
auto_compact(messages):
    -- 1. 完全な対話を .transcripts/{timestamp}.jsonl に保存
         （可恢复、歴史は失落しない）

    -- 2. LLM に要約を依頼
         prompt = "Summarize this conversation for continuity..."

    -- 3. messages が次で置換：
         [{"role": "user", "content": "[Compressed]\n\n" + 要約},
          {"role": "assistant", "content": "Understood. Continuing."}]

    -- コンテキストが ~50000 トークンから ~2000 トークンに
    -- 対話が継続
```

</details>

3. **第3層 -- manual compact**: `compact` ツールが同じ要約メカニズムをオンデマンドでトリガー。

```python
if tool_name == "compact":
    messages[:] = auto_compact(messages)
```

<details>
<summary>🤖 コード解説：compact ツール手動压缩</summary>

```
if tool_name == "compact":
    -- モデルが主動的に compact ツールを呼び出す
    -- auto_compact と同じロジックをトリガー
    -- messages が要約で置換

モデル自分で什么时候该压缩了を判断できる。
```

</details>

4. ループが三層を統合:

```python
def agent_loop(messages: list):
    while True:
        micro_compact(messages)                        # Layer 1
        if estimate_tokens(messages) > THRESHOLD:
            messages[:] = auto_compact(messages)       # Layer 2
        response = client.messages.create(...)
        # ... tool execution ...
        if manual_compact:
            messages[:] = auto_compact(messages)       # Layer 3
```

<details>
<summary>🤖 コード解説：三層をループに統合</summary>

```
def agent_loop(messages):
    while True:
        micro_compact(messages)                        # 第1層: 毎輪静黙実行
        if トークン数 > 閾値:
            messages[:] = auto_compact(messages)       # 第2層: 閾値超過でトリガー
        response = LLMを呼ぶ(messages)
        # ... ツールを実行 ...
        if 手動压缩要求:
            messages[:] = auto_compact(messages)       # 第3層: モデル主動トリガー
```

第1層は毎輪実行（压缩対象なければ零コスト）。第2層はトークン閾値超過時（ディスク保存 + 要約）。第3層はモデルが明示的に `compact` を呼び出す時（第2層と同じロジック）。

</details>

完全な歴史は transcript を通じてディスクに保存される。情報が真に失われるわけではなく、アクティブなコンテキストの外に移動するだけ。

## 変更内容

| コンポーネント          | 以前 (s05)     | 以後 (s06)                    |
|---------------|----------------|-------------------------------|
| ツール          | 5              | 5 (base + compact)            |
| コンテキスト管理    | なし             | 三層压缩メカニズム                   |
| 微压缩        | なし             | 古い結果 → プレースホルダー               |
| 自動压缩      | なし             | トークン 閾値超過でトリガー               |
| 記録          | なし             | .transcripts/ に保存          |

## 試してみる

```sh
cd /home/timywel/AI_Product/agent_learning
python agents/s06_context_compact.py
```

試してみるプロンプト（英文プロンプトはLLMにより效果好し、中文でも可）:

1. `Read every Python file in the agents/ directory one by one` (micro-compact が古い結果を置換するのを観察)
2. `Keep reading files until compression triggers automatically`
3. `Use the compact tool to manually compress the conversation`

<details>
<summary>📊 詳細なやり取りフロー：三層压缩ループ</summary>

### 毎輪: micro_compact

```
毎回复 LLM 呼び出し前:
  tool_result_count > KEEP_RECENT?
      --> old_result.content = "[Previous: used read_file]"
```

### トークン閾値: auto_compact

```
アクティブコンテキスト ~50000 トークン:
  1. .transcripts/{timestamp}.jsonl に保存
  2. LLM が要約
  3. messages = [要約, "continue"]
  4. アクティブコンテキストが ~2000 トークンに
  5. 対話が継続
```

### 手動压缩

```
ユーザー ──→ LLM ──→ compact()
              ↓
          auto_compact と同じ压缩ロジック
              ↓
          messages が压缩され、ループが継続
```

</details>
