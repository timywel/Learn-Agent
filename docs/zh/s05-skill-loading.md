# s05: Skills (技能加载)

`s01 > s02 > s03 > s04 > [ s05 ] s06 | s07 > s08 > s09 > s10 > s11 > s12`

> *"用到什么知识, 临时加载什么知识"* -- 通过 tool_result 注入, 不塞 system prompt。
>
> **Harness 层**: 按需知识 -- 模型开口要时才给的领域专长。

## 问题

你希望智能体遵循特定领域的工作流: git 约定、测试模式、代码审查清单。全塞进系统提示太浪费 -- 10 个技能, 每个 2000 token, 就是 20,000 token, 大部分跟当前任务毫无关系。

## 解决方案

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

第一层: 系统提示中放技能名称 (低成本)。第二层: tool_result 中按需放完整内容。

## 工作原理

1. 每个技能是一个目录, 包含 `SKILL.md` 文件和 YAML frontmatter。

```
skills/
  pdf/
    SKILL.md       # ---\n name: pdf\n description: Process PDF files\n ---\n ...
  code-review/
    SKILL.md       # ---\n name: code-review\n description: Review code\n ---\n ...
```

<details>
<summary>🤖 代码解释：技能目录结构</summary>

```
skills/
  pdf/
    SKILL.md       # --- name: pdf ... --- 完整内容
  code-review/
    SKILL.md       # --- name: code-review ... --- 完整内容
```

每个技能是一个目录, 里面有一个 `SKILL.md` 文件。文件有 YAML frontmatter (name, description) 和正文内容。目录名就是技能标识符。

</details>

2. SkillLoader 递归扫描 `SKILL.md` 文件, 用目录名作为技能标识。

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
<summary>🤖 代码解释：SkillLoader 技能加载器</summary>

```
SkillLoader.__init__(skills_dir):
    -- rglob 递归扫描所有 SKILL.md 文件
    -- 解析 frontmatter 得到 meta 和 body
    -- 用目录名作为技能名
    -- self.skills[name] = {meta, body}

SkillLoader.get_content("git"):
    -- 查 self.skills["git"]
    -- 返回 <skill name="git">...body...</skill>
    -- 模型在 tool_result 中看到完整技能内容
```

模型知道有哪些技能 (便宜), 需要时再加载完整内容 (贵但精确)。

</details>

3. 第一层写入系统提示。第二层不过是 dispatch map 中的又一个工具。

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
<summary>🤖 代码解释：两层注入机制</summary>

```
# Layer 1: 系统提示（始终存在，便宜）
SYSTEM = "You are a coding agent. Skills available:\n  - git: Git workflow helpers\n..."

# Layer 2: 工具调用时注入（按需，精确）
TOOL_HANDLERS = {
    "load_skill": lambda **kw: SKILL_LOADER.get_content(kw["name"])
}
    -- 模型调用 load_skill("git")
    -- 返回 <skill name="git">...完整内容...</skill>
    -- 作为 tool_result 注入到 messages
```

系统提示放技能名称（便宜 ~100 tokens/skill），按需加载完整内容（贵 ~2000 tokens/技能，但只加载需要的）。

</details>

## 变更内容

| 组件          | 之前 (s04)       | 之后 (s05)                    |
|---------------|------------------|-------------------------------|
| 工具          | 5 (base + task)  | 5 (base + load_skill)         |
| 系统提示      | 静态字符串        | + 技能描述列表                 |
| 知识          | 无               | skills/*/SKILL.md 文件        |
| 注入方式      | 无               | 双层（system + tool_result） |

## 试一试

```sh
cd /home/timywel/AI_Product/agent_learning
python agents/s05_skill_loading.py
```

试试这些 prompt (英文 prompt 对 LLM 效果更好, 也可以用中文):

1. `What skills are available?`
2. `Load the agent-builder skill and follow its instructions`
3. `I need to do a code review -- load the relevant skill first`
4. `Build an MCP server using the mcp-builder skill`

<details>
<summary>📊 详细交互流程：技能加载循环</summary>

### Layer 1: 系统提示（始终存在）

```
System prompt:
  Skills available:
    - git: Git workflow helpers     ~100 tokens
    - test: Testing best practices
    - pdf: PDF processing
```

### 按需加载流程

```
用户 ──→ LLM ──→ stop_reason="tool_use"
              ↓
          load_skill("git")
              ↓
          SkillLoader.get_content("git")
              ↓
          返回 <skill name="git">...full content...</skill>
              ↓
      LLM ──→ 使用 git 技能执行任务
              ↓
          stop_reason="end_turn" ──→ 返回答案
```

</details>
