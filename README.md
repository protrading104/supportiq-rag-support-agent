# 💬 SupportIQ — RAG Customer Support Agent

AI support agent built with **n8n + RAG (vector search)**. Customers write in a **website chat widget** (n8n hosted chat); the agent answers **only from the company knowledge base** (plans, shipping, returns, warranty, FAQ), names the policy it quotes, remembers the conversation, and escalates to a human in Telegram when it should. No hallucinated prices or made-up policies.

> 💼 **Available for hire** — [my Fiverr profile](https://www.fiverr.com/protrading104)

## 🎬 Live demo

Customer asks in the website chat → the agent retrieves the matching policy passages and answers with the exact numbers:

https://github.com/user-attachments/assets/8591abd4-6ebd-4417-81bd-43c73efa2475

| The agent | Grounded answers + memory |
|---|---|
| ![n8n agent canvas](media/agent-canvas.png) | ![website chat demo](media/chat-demo.png) |

*Right: "Do you ship to the UK?" → 9.90 EUR per the shipping policy; the follow-up "And to Germany?" is answered from conversation memory.*

## How it works

```
1) Indexing (run on every KB change):
   KB markdown files ─► chunk ─► Gemini embeddings ─► vector store (key: supportiq_kb)

2) Answering:
   Website chat message ─► AI Agent (Gemini)
        ├─ tool: knowledge_base — vector search over the KB (top-4 passages)
        ├─ tool: notify_team   — escalation ping to the team's Telegram
        └─ memory: per-session buffer (10 turns)
   ─► grounded reply back into the chat widget
```

- **Grounded answers**: the agent is instructed to answer only with retrieved facts and cite the policy ("per our shipping policy…").
- **Escalation**: no answer in the KB / angry customer / asks for a human → one-line summary to the team, polite hand-off to the customer.
- Replies in the customer's language automatically.

## Repo contents

| Path | What it is |
|---|---|
| `workflows/supportiq-index-kb.json` | Indexing workflow: fetch KB files → embed → vector store |
| `workflows/supportiq-rag-agent.json` | The RAG agent with a hosted website-chat trigger |
| `knowledge-base/` | Demo KB: NordicGear outdoor store — plans, shipping, returns & warranty, FAQ |

## Quick start

1. Import both JSONs, attach **Google Gemini** (and **Telegram** for escalations) credentials.
2. Run the **indexing** workflow once.
3. Put your ops chat id into `notify_team`, open the Chat Trigger's hosted chat URL (or hit Test chat in the editor) and ask about shipping.

## Stack

n8n · AI Agent + Simple Vector Store · Google Gemini (chat + embeddings) · n8n hosted chat · Telegram (escalations)

---
*Want a support bot that knows YOUR docs? → [Hire me on Fiverr](https://www.fiverr.com/protrading104)*
