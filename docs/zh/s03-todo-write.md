# s03: TodoWrite (待办写入)

`s01 > [ s03 ] s04 > s05 > s06 | s07 > s08 > s09 > s10 > s11 > s12`

> *"没有计划的 agent 走哪算哪"* -- 先列步骤再动手, 完成率翻倍。
>
> **Harness 层**: 规划 -- 让模型不偏航, 但不替它画航线。

## 问题

多步任务中, 模型会丢失进度 -- 重复做过的事、跳步、跑偏。对话越长越严重: 工具结果不断填满上下文, 系统提示的影响力逐渐被稀释。一个 10 步重构可能做完 1-3 步就开始即兴发挥, 因为 4-10 步已经被挤出注意力了。

## 解决方案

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
              | [>] task B  <- 进行中  |
              | [x] task C            |
              +-----------------------+
                          |
              if rounds_since_todo >= 3:
                inject <reminder> into tool_result
```

## 工作原理

1. TodoManager 存储带状态的项目列表。同时只能有一个 `in_progress`。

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
<summary>🤖 代码解释：TodoManager 状态验证</summary>

```
TodoManager.update([...]):
    -- 遍历每个待办项
    -- 提取 id、text、status
    -- 统计 in_progress 的数量
    -- 如果 > 1, 抛异常（强制一次只干一件事）
    -- 保存到 self.items
    -- 返回渲染后的清单字符串

"in_progress" 只有一个 → 强制顺序专注
```

</details>

2. `todo` 工具和其他工具一样加入 dispatch map。

```python
TOOL_HANDLERS = {
    # ...base tools...
    "todo": lambda **kw: TODO.update(kw["items"]),
}
```

<details>
<summary>🤖 代码解释：todo 工具注册</summary>

```
TOOL_HANDLERS = {
    ...其他工具...
    "todo": lambda **kw: TODO.update(kw["items"])
}
    -- "todo" 只是一个普通的工具名
    -- 模型看到 todo 工具的定义就知道怎么调用
    -- 调用参数 items 就是待办列表
    -- 效果 = 更新内存中的 TodoManager 状态
```

就像注册 read_file 一样, 不需要改循环。

</details>

3. nag reminder（唠叨提醒）在模型连续 3 轮不调用 `todo` 时注入提示。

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
<summary>🤖 代码解释：nag reminder 唠叨注入</summary>

```
if rounds_since_todo >= 3:
    -- 已经连续 3 轮没有调用 todo 工具了
    -- 在最后一条 user 消息的最前面插入提醒

    <reminder>Update your todos.</reminder>

    -- LLM 下一轮会看到这个提醒
    -- 压力驱动 → LLM 主动去更新 todo 列表
```

"in_progress 只能有一个" 强制顺序专注。nag reminder 创造责任感。

</details>

"同时只能有一个 in_progress" 强制顺序聚焦。nag reminder 制造问责压力 -- 你不更新计划, 系统就追着你问。

## 变更内容

| 组件          | 之前 (s02)           | 之后 (s03)                    |
|---------------|----------------------|-------------------------------|
| 工具          | 4                    | 5 (+todo)                     |
| 规划          | 无                   | TodoManager + 状态管理         |
| 唠叨注入      | 无                   | 3 轮后注入 `<reminder>`        |
| 循环          | 简单分发             | + rounds_since_todo 计数器    |

## 试一试

```sh
cd /home/timywel/AI_Product/agent_learning
python agents/s03_todo_write.py
```

试试这些 prompt (英文 prompt 对 LLM 效果更好, 也可以用中文):

1. `Refactor the file hello.py: add type hints, docstrings, and a main guard`
2. `Create a Python package with __init__.py, utils.py, and tests/test_utils.py`
3. `Review all Python files and fix any style issues`

<details>
<summary>📊 详细交互流程：TodoWrite + Nag 循环</summary>

### 正常流程（两轮）

```
用户 ──→ LLM ──→ stop_reason="tool_use"
              ↓
          工具调用: todo([...])
              ↓
          TodoManager.update() --> 渲染待办清单
              ↓
第2轮:
  LLM ──→ stop_reason="end_turn" ──→ 返回答案
```

### Nag reminder 流程

```
第1轮: 正常工具调用...
第2轮: 正常工具调用...
第3轮:
  LLM ──→ stop_reason="tool_use"
              ↓
          rounds_since_todo >= 3? --> yes
              ↓
          插入 "<reminder>Update your todos.</reminder>"
              ↓
  唠叨压力 --> LLM 调用 todo([...])
```

</details>
