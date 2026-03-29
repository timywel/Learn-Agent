# s02: Tool Use (ツール使用)

`s01 > [ s02 ] s03 > s04 > s05 > s06 | s07 > s08 > s09 > s10 > s11 > s12`

> *"加一个工具，只加一个 handler"* -- ループは変わらない。新ツールは dispatch map に登録するだけ。
>
> **Harness層**: ツール分配 -- モデルが届く範囲を広げる。

## 問題

bashだけでは、エージェントは何でもシェル経由で行う。`cat`は予測不能に切り詰め、`sed`は特殊文字で壊れ、すべてのbash呼び出しが制約のないセキュリティ面になる。`read_file`や`write_file`のような専用ツールなら、ツールレベルでパスのサンドボックス化を強制できる。

核心の認識: 加工具不需要改ループ自体。

## 解決策

```
+--------+      +-------+      +------------------+
|  User  | ---> |  LLM  | ---> | Tool Dispatch    |
| prompt |      |       |      | {                |
+--------+      +---+---+      |   bash: run_bash |
                    ^          |   read: run_read |
                    |          |   write: run_wr  |
                    +----------+   edit: run_edit |
                    tool_result | }                |
                                +------------------+

dispatch map は辞書: {ツール名: ハンドラ関数}
1回のルックアップですべての if/elif チェーンを代替。
```

## 動作原理

1. 各ツールにハンドラ関数を定義する。パス沙箱防止逃逸作業ディレクトリ。

```python
def safe_path(p: str) -> Path:
    path = (WORKDIR / p).resolve()
    if not path.is_relative_to(WORKDIR):
        raise ValueError(f"Path escapes workspace: {p}")
    return path

def run_read(path: str, limit: int = None) -> str:
    text = safe_path(path).read_text()
    lines = text.splitlines()
    if limit and limit < len(lines):
        lines = lines[:limit]
    return "\n".join(lines)[:50000]
```

<details>
<summary>🤖 コード解説：パス沙箱 + ファイル読み込み</summary>

```
safe_path("a.txt"):
    -- 相対パスを絶対パスに結合
    -- WORKDIR 内にあるかを判定
    -- 脱出すれば例外を発生させ、機密ファイルの読み書きを防止

run_read("src/main.py", limit=100):
    -- safe_path でパス安全性をチェック
    -- ファイル内容を読み込む
    -- limit があれば、先頭から limit 行のみ取得
    -- 最大 50000 文字を返し、コンテキスト爆発を防止
```

パス沙箱はツールが作業ディレクトリ内のファイルのみ読み書きできることを保証。プロンプトにどんなパスを埋め込んでも大丈夫。

</details>

2. dispatch map がツール名をハンドラ関数にマッピングする。

```python
TOOL_HANDLERS = {
    "bash":       lambda **kw: run_bash(kw["command"]),
    "read_file":  lambda **kw: run_read(kw["path"], kw.get("limit")),
    "write_file": lambda **kw: run_write(kw["path"], kw["content"]),
    "edit_file":  lambda **kw: run_edit(kw["path"], kw["old_text"],
                                        kw["new_text"]),
}
```

<details>
<summary>🤖 コード解説：dispatch map 登録表</summary>

```
TOOL_HANDLERS = {
    "bash":       lambda ...: run_bash(command)      # シェルコマンドを実行
    "read_file":  lambda ...: run_read(path, limit) # 安全ファイル読み込み
    "write_file": lambda ...: run_write(path, content) # 安全ファイル書き込み
    "edit_file":  lambda ...: run_edit(...)          # 精密置換
}

ツール名 = "read_file"
handler = TOOL_HANDLERS["read_file"]  # 查表
結果   = handler(path="a.txt")        # 呼び出し
```

加工具 = 辞書条目1つ追加 + schema 定義追加。ループ自体は全く変わらない。

</details>

3. ループ内で名称によりハンドラを查找。ループ体は s01 と完全同一。

```python
for block in response.content:
    if block.type == "tool_use":
        handler = TOOL_HANDLERS.get(block.name)
        output = handler(**block.input) if handler \
            else f"Unknown tool: {block.name}"
        results.append({
            "type": "tool_result",
            "tool_use_id": block.id,
            "content": output,
        })
```

<details>
<summary>🤖 コード解説：ツール実行ループ</summary>

```
for ツール要求 in response.content:
    ツール名 = ツール要求.name           # 例: "read_file"
    引数   = ツール要求.input          # 例: {"path": "a.txt", "limit": 50}
    handler = TOOL_HANDLERS.get(ツール名)  # dispatch map 查找
    結果   = handler(**引数)          # 実行: run_read("a.txt", 50)
    results.append(結果)

messages.append({"role": "user", "content": results})
    -- すべてのツール結果を messages に戻す
    -- LLM 次のターン推理はこれらの結果を「見える」
```

ツール名が存在しない場合は "Unknown tool" を返し、クラッシュしない。

</details>

加工具 = ハンドラ1つ追加 + schema 条目追加。ループは永久不変。

完全な関数にまとめる:

```python
TOOL_HANDLERS = {
    "bash":       lambda **kw: run_bash(kw["command"]),
    "read_file":  lambda **kw: run_read(kw["path"], kw.get("limit")),
    "write_file": lambda **kw: run_write(kw["path"], kw["content"]),
    "edit_file":  lambda **kw: run_edit(kw["path"], kw["old_text"],
                                        kw["new_text"]),
}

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
                handler = TOOL_HANDLERS.get(block.name)
                output = handler(**block.input) if handler \
                    else f"Unknown tool: {block.name}"
                results.append({
                    "type": "tool_result",
                    "tool_use_id": block.id,
                    "content": output,
                })
        messages.append({"role": "user", "content": results})
```

<details>
<summary>🤖 コード解説：完全なツール分配ループ</summary>

```
while True:                                    # 無限ループ
    response = LLMを呼ぶ(messages)                # メッセージをモデルに送信

    if ツール不要:                             # stop_reason != "tool_use"
        答えを返す                               # 終了

    for ツール要求 in response:                  # 各ツール呼び出しを列挙
        ツール名 = ツール要求.name                  # 例: "read_file"
        引数 = ツール要求.input                  # 例: {"path": "a.txt"}
        handler = TOOL_HANDLERS[ツール名]         # dispatch map 查找
        結果 = handler(**引数)                  # ツールを実行
        results.append(結果)

    messages.append({"role": "user", "content": results})
    # 続行、LLMはツール結果を基に再度推論
```

核心の認識: ループ自体は変わらない。TOOL_HANDLERS 辞書の条目だけが変化する。

</details>

## 変更内容

| コンポーネント      | 以前 (s01)         | 以後 (s02)                  |
|---------------|--------------------|-----------------------------|
| ツール          | 1 (bash)           | 4 (bash, read, write, edit) |
| 分配方式      | 硬コード bash 呼び出し   | `TOOL_HANDLERS` 辞書         |
| パス安全      | なし                 | `safe_path()` 沙箱           |
| ループ          | 不変               | 不変                        |

## 試してみる

```sh
cd /home/timywel/AI_Product/agent_learning
python agents/s02_tool_use.py
```

試してみるプロンプト（英文プロンプトはLLMにより效果好し、中文でも可）:

1. `Read the file requirements.txt`
2. `Create a file called greet.py with a greet(name) function`
3. `Edit greet.py to add a docstring to the function`
4. `Read greet.py to verify the edit worked`

<details>
<summary>📊 詳細なやり取りフロー：ツール分配ループ</summary>

### 単輪（ツール不要）

```
ユーザー ──→ LLM ──→ stop_reason="end_turn" ──→ 答えを返す ✅
```

### 2輪（ツール → 終了）

```
ユーザー ──→ LLM ──→ stop_reason="tool_use"
              ↓
          block.type == "tool_use"
              ↓
          引数を抽出: block.input{"path": "a.txt"}
              ↓
          查找: TOOL_HANDLERS.get("read_file")
              ↓
          run_read("a.txt")
              ↓
          結果 → user ロールで messages に戻す
              ↓
      LLM ──→ stop_reason="end_turn" ──→ 答えを返す ✅
```

### 多輪（複数ツール）

```
第1輪:
  ユーザー ──→ LLM ──→ stop_reason="tool_use"
              ↓
          ツール呼び出し #1: write_file → 実行 → 結果
              ↓
      LLM ──→ stop_reason="tool_use"
              ↓
          ツール呼び出し #2: read_file → 実行 → 結果
              ↓
第2輪:
  LLM ──→ stop_reason="end_turn" ──→ 答えを返す ✅
```

</details>
