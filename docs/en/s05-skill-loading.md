# s05: Skills

`s01 > s02 > s03 > s04 > [ s05 ] s06 | s07 > s08 > s09 > s10 > s11 > s12`

> *"Load knowledge when you need it, not upfront"* -- inject via tool_result, not the system prompt.
>
> **Harness layer**: On-demand knowledge -- domain expertise, loaded when the model asks.

## Problem

You want the agent to follow domain-specific workflows: git conventions, testing patterns, code review checklists. Putting everything in the system prompt wastes tokens on unused skills. 10 skills at 2000 tokens each = 20,000 tokens, most of which are irrelevant to any given task.

## Solution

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

Layer 1: skill *names* in system prompt (cheap). Layer 2: full *body* via tool_result (on demand).

## How It Works

1. Each skill is a directory containing a `SKILL.md` with YAML frontmatter.

```
skills/
  pdf/
    SKILL.md       # ---\n name: pdf\n description: Process PDF files\n ---\n ...
  code-review/
    SKILL.md       # ---\n name: code-review\n description: Review code\n ---\n ...
```

<details>
<summary>🤖 Code Explanation: Skill directory structure</summary>

```
skills/
  pdf/
    SKILL.md       # --- name: pdf ... --- full content
  code-review/
    SKILL.md       # --- name: code-review ... --- full content
```

Each skill is a directory with a `SKILL.md` file inside. The file has YAML frontmatter (name, description) and a body with instructions. The directory name becomes the skill identifier.

</details>

2. SkillLoader scans for `SKILL.md` files, uses the directory name as the skill identifier.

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
<summary>🤖 Code Explanation: SkillLoader parses frontmatter</summary>

```
def __init__(self, skills_dir):
    self.skills = {}
    for f in skills_dir.rglob("SKILL.md"):    # find all SKILL.md files
        text = f.read_text()
        meta, body = self._parse_frontmatter(text)  # split YAML from body
        name = meta.get("name", f.parent.name)       # use dir name as fallback
        self.skills[name] = {"meta": meta, "body": body}

def get_descriptions(self):
    lines = []
    for name, skill in self.skills.items():
        desc = skill["meta"].get("description", "")
        lines.append(f"  - {name}: {desc}")
    return "\n".join(lines)                   # cheap: just names and descriptions

def get_content(self, name):
    return f"<skill name=\"{name}\">\n{skill['body']}\n</skill>"   # full body on demand
```

`get_descriptions()`: fast, ~100 tokens per skill (goes in system prompt).
`get_content()`: loaded only when model calls `load_skill`, ~2000 tokens per skill.

</details>

3. Layer 1 goes into the system prompt. Layer 2 is just another tool handler.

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
<summary>🤖 Code Explanation: Two-layer system</summary>

```
SYSTEM = f"""You are a coding agent.
Skills available:
{SKILL_LOADER.get_descriptions()}"""    # Layer 1: names only (cheap)

TOOL_HANDLERS = {
    "load_skill": lambda **kw: SKILL_LOADER.get_content(kw["name"]),
}                                     # Layer 2: full content on demand
```

Layer 1 (system prompt): skill names + descriptions, always present, ~100 tokens each.
Layer 2 (tool handler): full skill body, loaded only when model calls `load_skill`.
The model knows what skills exist cheaply, and loads full content precisely when needed.

</details>

The model learns what skills exist (cheap) and loads them when relevant (expensive).

## What Changed From s04

| Component      | Before (s04)     | After (s05)                |
|----------------|------------------|----------------------------|
| Tools          | 5 (base + task)  | 5 (base + load_skill)      |
| System prompt  | Static string    | + skill descriptions       |
| Knowledge      | None             | skills/\*/SKILL.md files   |
| Injection      | None             | Two-layer (system + result)|

## Try It

```sh
cd /home/timywel/AI_Product/agent_learning
python agents/s05_skill_loading.py
```


<details>
<summary><b>&#128269; Pseudocode: Skill Loading Loop</b></summary>

<pre><code># System prompt (always present, cheap)
SYSTEM = "You are a coding agent. Skills available: git, test, pdf."

# Agent loop
while True:
    response = ask_LLM(messages)

    if no_tools_needed:
        return answer                    # done

    for tool_call in response:
        if tool_name == "load_skill":
            skill_name = tool_call.input["name"]
            result = SkillLoader.get_content(skill_name)
        else:
            result = dispatch_map[tool_name](**tool_call.input)
        messages.append(result)
</code></pre>

<p><em>Key insight: System prompt holds skill names (cheap), full content loaded on demand (expensive but precise).</em></p>
</details>

<details>
<summary><b>&#128202; Interaction Flow: Skill Loading Loop</b></summary>

### Layer 1: System prompt (always present)

```
System prompt:
  Skills available:
    - git: Git workflow helpers     ~100 tokens
    - test: Testing best practices
    - pdf: PDF processing
```

### On-demand loading flow

```
User --> LLM --> stop_reason="tool_use"
              |
          load_skill("git")
              |
          SkillLoader.get_content("git")
              |
          returns <skill name="git">...full content...</skill>
              |
      LLM --> execute task using git skill
              |
          stop_reason="end_turn" --> Return answer
```
</details>

1. `What skills are available?`
2. `Load the agent-builder skill and follow its instructions`
3. `I need to do a code review -- load the relevant skill first`
4. `Build an MCP server using the mcp-builder skill`
