# s05: Skills (スキル加载)

`s01 > s02 > s03 > s04 > [ s05 ] s06 | s07 > s08 > s09 > s10 > s11 > s12`

> *"使う知識を、必要な時に臨時でロード"* -- tool_result 経由で注入、system prompt に詰め込まない。
>
> **Harness層**: オンデマンド知識 -- モデルが口を開けて要求した时才给的領域專門性。

## 問題

エージェントに特定分野のワークフロー守らせたい：git 約定、テストパターン、コードレビューチェックリスト。すべてをシステムプロンプトに詰め込むと浪费 -- 10個のスキル、每个2000トークン、合計20,000トークン、現在のタスクに無関係のものが大部分。

## 解決策

```
System prompt (Layer 1 -- always present):
+--------------------------------------+
| You are a coding agent.              |
| Skills available:                    |
|   - git: Git workflow helpers        |  ~100 tokens/skill
|   - test: Testing best practices     |
+--------------------------------------+

When model calls load_skill("git"):
+--------------------------------------+
| tool_result (Layer 2 -- on demand):  |
| <skill name="git">                   |
|   Full git workflow instructions...  |  ~2000 tokens
|   Step 1: ...                        |
| </skill>                             |
+--------------------------------------+
```

第1層: システムプロンプトにスキル名（低コスト）。第2層: tool_result にフル内容をオンデマンド。

## 動作原理

1. 各スキルはディレクトリで、YAML frontmatter 付きの `SKILL.md` ファイルを含む。

```
skills/
  pdf/
    SKILL.md       # ---\n name: pdf\n description: Process PDF files\n ---\n ...
  code-review/
    SKILL.md       # ---\n name: code-review\n description: Review code\n ---\n ...
```

<details>
<summary>🤖 コード解説：スキルディレクトリ構造</summary>

```
skills/
  pdf/
    SKILL.md       # --- name: pdf ... --- フル内容
  code-review/
    SKILL.md       # --- name: code-review ... --- フル内容
```

各スキルはディレクトリ1つ、中に `SKILL.md` ファイル1つ。ファイルには YAML frontmatter (name, description) と説明文がある。ディレクトリ名がスキル識別子になる。

</details>

2. SkillLoader は再帰的に `SKILL.md` ファイルをスキャンし、ディレクトリ名をスキル識別子として使用。

```python
class SkillLoader:
    def __init__(self, skills_dir: Path):
        self.skills = {}
        for f in sorted(skills_dir.rglob("SKILL.md")):
            text = f.read_text()
            meta, body = self._parse_frontmatter(text)
            name = meta.get("name", f.parent.name)
            self.skills[name] = {"meta": meta, "body": body}

    def get_descriptions(self) -> str:
        lines = []
        for name, skill in self.skills.items():
            desc = skill["meta"].get("description", "")
            lines.append(f"  - {name}: {desc}")
        return "\n".join(lines)

    def get_content(self, name: str) -> str:
        skill = self.skills.get(name)
        if not skill:
            return f"Error: Unknown skill '{name}'."
        return f"<skill name=\"{name}\">\n{skill['body']}\n</skill>"
```

<details>
<summary>🤖 コード解説：SkillLoader スキルローダー</summary>

```
SkillLoader.__init__(skills_dir):
    -- rglob 再帰的にすべての SKILL.md ファイルをスキャン
    -- frontmatter を解析して meta と body を取得
    -- ディレクトリ名をスキル名として使用
    -- self.skills[name] = {meta, body}

SkillLoader.get_content("git"):
    -- self.skills["git"] を查找
    -- <skill name="git">...body...</skill> を返す
    -- モデルが tool_result でフルスキル内容を見る
```

モデル知道自己有哪些スキル（安い）、需要的时才加载完整内容（高いが正確）。

</details>

3. 第1層はシステムプロンプトに書く。第2層は dispatch map 内のただのツール。

```python
SYSTEM = f"""You are a coding agent at {WORKDIR}.
Skills available:
{SKILL_LOADER.get_descriptions()}"""

TOOL_HANDLERS = {
    # ...base tools...
    "load_skill": lambda **kw: SKILL_LOADER.get_content(kw["name"]),
}
```

<details>
<summary>🤖 コード解説：2層注入メカニズム</summary>

```
# Layer 1: システムプロンプト（常に存在、安い）
SYSTEM = "You are a coding agent. Skills available:\n  - git: Git workflow helpers\n..."

# Layer 2: ツール呼び出し時に注入（オンデマンド、精密）
TOOL_HANDLERS = {
    "load_skill": lambda **kw: SKILL_LOADER.get_content(kw["name"])
}
    -- モデルが load_skill("git") を呼び出す
    -- <skill name="git">...フル内容...</skill> を返す
    -- tool_result として messages に注入
```

システムプロンプトにスキル名（安い約100トークン/スキル）、オンデマンドでフル内容をロード（高い約2000トークン/スキル、でも必要なもののみ）。

</details>

## 変更内容

| コンポーネント          | 以前 (s04)       | 以後 (s05)                    |
|---------------|------------------|-------------------------------|
| ツール          | 5 (base + task)  | 5 (base + load_skill)         |
| システムプロンプト      | 静的文字列        | + スキル説明リスト                 |
| 知識          | なし               | skills/*/SKILL.md ファイル        |
| 注入方式      | なし               | 双層（system + tool_result） |

## 試してみる

```sh
cd /home/timywel/AI_Product/agent_learning
python agents/s05_skill_loading.py
```

試してみるプロンプト（英文プロンプトはLLMにより效果好し、中文でも可）:

1. `What skills are available?`
2. `Load the agent-builder skill and follow its instructions`
3. `I need to do a code review -- load the relevant skill first`
4. `Build an MCP server using the mcp-builder skill`

<details>
<summary>📊 詳細なやり取りフロー：スキルロードループ</summary>

### Layer 1: システムプロンプト（常に存在）

```
システムプロンプト:
  Skills available:
    - git: Git workflow helpers     ~100 トークン
    - test: Testing best practices
    - pdf: PDF processing
```

### オンデマンドロードフロー

```
ユーザー ──→ LLM ──→ stop_reason="tool_use"
              ↓
          load_skill("git")
              ↓
          SkillLoader.get_content("git")
              ↓
          <skill name="git">...フル内容...</skill> を返す
              ↓
      LLM ──→ git スキルを使用してタスクを実行
              ↓
          stop_reason="end_turn" ──→ 答えを返す
```

</details>
