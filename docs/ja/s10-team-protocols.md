# s10: Team Protocols (チームプロトコル)

`s01 > s02 > s03 > s04 > s05 > s06 | s07 > s08 > s09 > [ s10 ] s11 > s12`

> *"チームメイト間には統一の通信ルールが必要"* -- 1つの request-response パターンが全協調を駆動。
>
> **Harness層**: プロトコル -- モデル間の構造化されたハンドシェイク。

## 問題

s09 ではチームメイトは作業と通信ができるが、構造化された協調がない:

**シャットダウン**: スレッドを殺すとファイルが中途伴に書かれ、config.json が古くなる。ハンドシェイクが必要 -- 領導が要求し、チームメイトが承認（完了して退出）か拒否（作業継続）する。

**プラン承認**: 領導が「認証モジュールをリファクタリングして」と言うと、チームメイトは即座に開始。高リスク変更はまず審查受けるべき。

两者结构一样: 一方がユニーク ID のリクエストを送り、他方が同じ ID で応答。

## 解決策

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

## 動作原理

1. 領導が request_id を生成、インボックス経由でシャットダウン要求を開始。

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
<summary>🤖 コード解説：shutdown_request シャットダウン要求</summary>

```
handle_shutdown_request("alice"):
    -- req_id = uuid 前8桁を生成
    -- shutdown_requests[req_id] = {target:"alice", status:"pending"}
    -- BUS.send("lead", "alice",
         "Please shut down gracefully.",
         "shutdown_request",
         {request_id: "abc123"})
    -- "Shutdown request abc123 sent" を返す

    -- alice のインボックスが shutdown_request メッセージを受信
    -- alice は approve または reject で応答する必要
```

</details>

2. チームメイトがリクエストを受信、approve/reject で応答。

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
<summary>🤖 コード解説：shutdown_response シャットダウン応答</summary>

```
if tool_name == "shutdown_response":
    req_id = args["request_id"]          # "abc123"
    approve = args["approve"]             # True または False
    shutdown_requests[req_id]["status"] =
        "approved" if approve else "rejected"

    BUS.send(チームメイト, "lead", args.get("reason", ""),  # オプションの拒否理由
        "shutdown_response",
        {request_id: "abc123", approve: True/False})

    -- approve=True: チームメイトが後片づけして退出
    -- approve=False: チームメイトが作業を継続
```

</details>

3. プラン承認は同一パターンを使用。チームメイトがプランを提出（request_id 生成）、領導がレビュー（同一 request_id を参照）。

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
<summary>🤖 コード解説：プラン承認 (同型 FSM)</summary>

```
handle_plan_review(req_id, approve=True):
    -- plan_requests からリクエストを取出
    -- ステータスを更新: "approved" または "rejected"
    -- BUS.send で plan_approval_response をチームメイトに送信

plan_requests = {}
    -- shutdown_requests と完全に同一構造
    -- {req_id: {from, plan, status}}

すべてのリクエスト-応答プロトコルが同じ状態機械を共有:
  pending --approve--> approved
  pending --reject---> rejected
```

プラン承認はシャットダウンと完全に同じ FSM を使用:
- `pending` -> `approved`（チームメイトはプランを実行継続）
- `pending` -> `rejected`（チームメイトは修正して再提出）

同じ `pending -> approved | rejected` 状態機械がすべてのリクエスト-応答プロトコルを駆動。

</details>

1つの FSM、2つの応用。同じ `pending -> approved | rejected` 状態機械を任意のリクエスト-応答プロトコルに適用可能。

## 変更内容

| コンポーネント          | 以前 (s09)       | 以後 (s10)                    |
|---------------|------------------|-------------------------------|
| ツール          | 9                | 12 (+shutdown_req/resp +plan)  |
| シャットダウン      | 自然退出          | リクエスト-応答ハンドシェイク                  |
| プラン承認      | なし               | 提出+審查 + approve            |
| 関連付け      | なし               | 各リクエストが request_id を持つ          |
| FSM           | なし               | pending → approved/rejected   |

## 試してみる

```sh
cd /home/timywel/AI_Product/agent_learning
python agents/s10_team_protocols.py
```

試してみるプロンプト（英文プロンプトはLLMにより效果好し、中文でも可）:

1. `Spawn alice as a coder. Then request her shutdown.`
2. `List teammates to see alice's status after shutdown approval`
3. `Spawn bob with a risky refactoring task. Review and reject his plan.`
4. `Spawn charlie, have him submit a plan, then approve it.`
5. `/team` と入力してステータスを監視

<details>
<summary>📊 詳細なやり取りフロー：リクエスト-応答プロトコルループ</summary>

### シャットダウンプロトコル

```
領導 ──→ LLM ──→ shutdown_request(teammate="alice")
              ↓
          req_id="abc" を生成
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
      領導:
          shutdown_requests["abc"]["status"] = "approved"
```

### プラン承認プロトコル（同型）

```
チームメイト ──→ LLM ──→ plan_request(req_id="xyz", plan="認証モジュールをリファクタリング")
              ↓
          plan_requests["xyz"] = {from:"alice", plan:"...", status:"pending"}
              ↓
      領導:
          read_inbox("lead") --> plan_request {req_id:"xyz", plan:"..."}
              ↓
          LLM --> plan_response(req_id="xyz", approve=false)
              ↓
          BUS.send("lead", "alice", "拒否理由",
                   "plan_approval_response", {req_id:"xyz", approve:false})
```

</details>
