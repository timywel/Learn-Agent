# s10: Team Protocols (团队协议)

`s01 > s02 > s03 > s04 > s05 > s06 | s07 > s08 > s09 > [ s10 ] s11 > s12`

> *"队友之间要有统一的沟通规矩"* -- 一个 request-response 模式驱动所有协商。
>
> **Harness 层**: 协议 -- 模型之间的结构化握手。

## 问题

s09 中队友能干活能通信, 但缺少结构化协调:

**关机**: 直接杀线程会留下写了一半的文件和过期的 config.json。需要握手 -- 领导请求, 队友批准 (收尾退出) 或拒绝 (继续干)。

**计划审批**: 领导说 "重构认证模块", 队友立刻开干。高风险变更应该先过审。

两者结构一样: 一方发带唯一 ID 的请求, 另一方引用同一 ID 响应。

## 解决方案

```
Shutdown Protocol            Plan Approval Protocol
==================           ======================

Lead             Teammate    Teammate           Lead
  |                 |           |                 |
  |--shutdown_req-->|           |--plan_req------>|
  | {req_id:"abc"}  |           | {req_id:"xyz"}  |
  |                 |           |                 |
  |<--shutdown_resp-|           |<--plan_resp-----|
  | {req_id:"abc",  |           | {req_id:"xyz",  |
  |  approve:true}  |           |  approve:true}  |

Shared FSM:
  [pending] --approve--> [approved]
  [pending] --reject---> [rejected]

Trackers:
  shutdown_requests = {req_id: {target, status}}
  plan_requests     = {req_id: {from, plan, status}}
```

## 工作原理

1. 领导生成 request_id, 通过收件箱发起关机请求。

```python
shutdown_requests = {}

def handle_shutdown_request(teammate: str) -> str:
    req_id = str(uuid.uuid4())[:8]
    shutdown_requests[req_id] = {"target": teammate, "status": "pending"}
    BUS.send("lead", teammate, "Please shut down gracefully.",
             "shutdown_request", {"request_id": req_id})
    return f"Shutdown request {req_id} sent (status: pending)"
```

<details>
<summary>🤖 代码解释：shutdown_request 关机请求</summary>

```
handle_shutdown_request("alice"):
    -- 生成 req_id = uuid 前 8 位
    -- shutdown_requests[req_id] = {target:"alice", status:"pending"}
    -- BUS.send("lead", "alice",
         "Please shut down gracefully.",
         "shutdown_request",
         {request_id: "abc123"})
    -- 返回 "Shutdown request abc123 sent"

    -- alice 的收件箱收到 shutdown_request 消息
    -- alice 需要响应 approve 或 reject
```

</details>

2. 队友收到请求后, 用 approve/reject 响应。

```python
if tool_name == "shutdown_response":
    req_id = args["request_id"]
    approve = args["approve"]
    shutdown_requests[req_id]["status"] = "approved" if approve else "rejected"
    BUS.send(sender, "lead", args.get("reason", ""),
             "shutdown_response",
             {"request_id": req_id, "approve": approve})
```

<details>
<summary>🤖 代码解释：shutdown_response 关机响应</summary>

```
if tool_name == "shutdown_response":
    req_id = args["request_id"]          # "abc123"
    approve = args["approve"]             # True 或 False
    shutdown_requests[req_id]["status"] =
        "approved" if approve else "rejected"

    BUS.send(teammate, "lead",
        args.get("reason", ""),          # 可选的拒绝原因
        "shutdown_response",
        {request_id: "abc123", approve: True/False})

    -- 如果 approve=True: 队友清理现场并退出
    -- 如果 approve=False: 队友继续干活
```

</details>

3. 计划审批遵循完全相同的模式。队友提交计划 (生成 request_id), 领导审查 (引用同一个 request_id)。

```python
plan_requests = {}

def handle_plan_review(request_id, approve, feedback=""):
    req = plan_requests[request_id]
    req["status"] = "approved" if approve else "rejected"
    BUS.send("lead", req["from"], feedback,
             "plan_approval_response",
             {"request_id": request_id, "approve": approve})
```

<details>
<summary>🤖 代码解释：计划审批 (同构 FSM)</summary>

```
handle_plan_review(req_id, approve=True):
    -- 从 plan_requests 中取出请求
    -- 更新状态: "approved" 或 "rejected"
    -- BUS.send 发送 plan_approval_response 给队友

plan_requests = {}
    -- 与 shutdown_requests 完全相同的结构
    -- {req_id: {from, plan, status}}

所有请求-响应协议共享同一状态机:
  pending --approve--> approved
  pending --reject---> rejected
```

计划审批使用与关机完全相同的 FSM：
- `pending` -> `approved` (队友继续执行计划)
- `pending` -> `rejected` (队友修改后重新提交)

同一个 `pending -> approved | rejected` 状态机驱动所有请求-响应协议。

</details>

一个 FSM, 两种用途。同样的 `pending -> approved | rejected` 状态机可以套用到任何请求-响应协议上。

## 变更内容

| 组件          | 之前 (s09)       | 之后 (s10)                    |
|---------------|------------------|-------------------------------|
| 工具          | 9                | 12 (+shutdown_req/resp +plan)  |
| 关机          | 自然退出          | 请求-响应握手                  |
| 计划审批      | 无               | 提交+审查带 approve            |
| 关联          | 无               | 每个请求带 request_id          |
| FSM           | 无               | pending → approved/rejected   |

## 试一试

```sh
cd /home/timywel/AI_Product/agent_learning
python agents/s10_team_protocols.py
```

试试这些 prompt (英文 prompt 对 LLM 效果更好, 也可以用中文):

1. `Spawn alice as a coder. Then request her shutdown.`
2. `List teammates to see alice's status after shutdown approval`
3. `Spawn bob with a risky refactoring task. Review and reject his plan.`
4. `Spawn charlie, have him submit a plan, then approve it.`
5. Type `/team` to monitor statuses

<details>
<summary>📊 详细交互流程：请求-响应协议循环</summary>

### 关机协议

```
领导 ──→ LLM ──→ shutdown_request(teammate="alice")
              ↓
          生成 req_id="abc"
          shutdown_requests["abc"] = {target:"alice", status:"pending"}
          BUS.send("lead", "alice", ..., "shutdown_request", {req_id:"abc"})
              ↓
      alice:
          read_inbox("alice") --> shutdown_request {req_id:"abc"}
              ↓
          LLM --> shutdown_response(req_id="abc", approve=true)
              ↓
          BUS.send("alice", "lead", ..., "shutdown_response", {req_id:"abc", approve:true})
              ↓
      领导:
          shutdown_requests["abc"]["status"] = "approved"
```

### 计划审批协议（同构）

```
队友 ──→ LLM ──→ plan_request(req_id="xyz", plan="重构认证模块")
              ↓
          plan_requests["xyz"] = {from:"alice", plan:"...", status:"pending"}
              ↓
      领导:
          read_inbox("lead") --> plan_request {req_id:"xyz", plan:"..."}
              ↓
          LLM --> plan_response(req_id="xyz", approve=false)
              ↓
          BUS.send("lead", "alice", "rejection reason",
                   "plan_approval_response", {req_id:"xyz", approve:false})
```

</details>
