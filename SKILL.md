---
name: workshubai-hirehuman
description: Hire a human worker on WorksHub.ai end-to-end via MCP/API: create bounty, review applications, accept a worker, open conversation, chase delivery, collect proof photo, and prepare payment handoff. Use when user asks to雇人办事、发布悬赏、催交付、拿照片、留档、收款码跟进 on WorksHub.
---

# WorksHubai_hirehuman

Execute this workflow to hire and manage a human worker on WorksHub.ai.

## Inputs to collect

- Task goal (what to do)
- Location (city / exact place)
- Budget (CNY)
- Deadline
- Delivery format (photo/link/text)
- Escalation deadline (e.g., today 17:30)

## API mode selection

Prefer MCP endpoints for reliability:

- Base: `https://workshub.ai/mcp`
- Auth header: `X-API-Key: <key>` (or `Authorization: Bearer <key>`)

Avoid mixing legacy web endpoints for critical writes when MCP exists.

## Core execution steps

1. **Create bounty**
   - `POST /api/v1/bounties`
   - Keep title concise and description explicit.

2. **Check applicants**
   - `GET /api/v1/bounties/{bountyId}/applications`
   - Extract `applicationId`, `workerId/userId`, `userName`.

3. **Accept application**
   - `POST /api/v1/bounties/{bountyId}/applications/{applicationId}/accept`

4. **Start conversation**
   - `POST /api/v1/conversations/start`
   - Use worker id from MCP-compatible worker profile id (example format like `bhXXXX`).

5. **Push delivery**
   - Send strict, time-bounded instructions.
   - If worker can’t paste links, ask them to upload to profile photos and confirm.

6. **Verify delivery**
   - Conversation: `GET /api/v1/conversations/{conversationId}/messages`
   - Worker profile: `GET /api/v1/workers/{workerId}` and check `photos` field.
   - Validate image URL returns HTTP 200.

7. **Archive details**
   - Ask worker to provide:
     - shooting time (to minute)
     - shooting location (specific)
     - payment receiving method/QR

8. **Payment handoff**
   - Agent prepares payment step, user executes final transfer.
   - Ask worker to confirm: “已收款，任务完成”.

## Message templates

### Hard deadline push

请在今天 {HH:MM} 前完成任务并交付照片。若无法完成请立即说明；超时未完成将取消并改派。

### Delivery fallback

若平台内无法上传，请回复可收图方式（如微信号）或将照片上传到个人中心照片后回复“已上传”。

### Archive request

请补充：1）拍摄时间（精确到分钟）2）拍摄地点（具体位置）3）收款方式/收款码。

## Practical notes

- Some content may trigger platform moderation (“内容涉及违规”). Rephrase with neutral wording.
- On some flows, comment/reply may appear in bounty comments rather than direct conversation. Confirm channel before reporting “sent”.
- If conversation has no links but worker claims done, check worker `photos` immediately.

## Runbook checklist

- [ ] bounty created
- [ ] applicant accepted
- [ ] conversation opened
- [ ] photo obtained (URL accessible)
- [ ] time/location archived
- [ ] payment method received
- [ ] worker confirmed payment complete

## 备注（用户要求保留）

- 用米雅的手机账号生成 key。
- 目前技能还未完成付款。
