# 💬 SupportIQ — RAG Customer Support Agent

AI support agent built with **n8n + RAG (vector search)**. Customers write to a Telegram bot; the agent answers **only from the company knowledge base** (plans, shipping, returns, warranty, FAQ), names the policy it quotes, remembers the conversation, and escalates to a human when it should. No hallucinated prices or made-up policies.

> 💼 **Available for hire** — [my Fiverr profile](https://www.fiverr.com/protrading104)

## How it works

```
1) Indexing (run on every KB change):
   KB markdown files ─► chunk ─► Gemini embeddings ─► vector store (key: supportiq_kb)

2) Answering:
   Telegram message ─► AI Agent (Gemini)
        ├─ tool: knowledge_base — vector search over the KB (top-4 passages)
        ├─ tool: notify_team   — escalation ping to the ops chat
        └─ memory: per-chat buffer (10 turns)
   ─► grounded reply back to the customer
```

- **Grounded answers**: the agent is instructed to answer only with retrieved facts and cite the policy ("per our shipping policy…").
- **Escalation**: no answer in the KB / angry customer / asks for a human → one-line summary to the team, polite hand-off to the customer.
- Replies in the customer's language automatically.

## Repo contents

| Path | What it is |
|---|---|
| `workflows/supportiq-index-kb.json` | Indexing workflow: fetch KB files → embed → vector store |
| `workflows/supportiq-rag-agent.json` | The Telegram RAG agent (with a manual test path) |
| `knowledge-base/` | Demo KB: NordicGear outdoor store — plans, shipping, returns & warranty, FAQ |

## Quick start

1. Import both JSONs, attach **Telegram**, **Google Gemini** credentials.
2. Run the **indexing** workflow once.
3. Put your ops chat id into `notify_team`, activate the agent, message your bot.

## Stack

n8n · AI Agent + Simple Vector Store · Google Gemini (chat + embeddings) · Telegram Bot API

---
*Want a support bot that knows YOUR docs? → [Hire me on Fiverr](https://www.fiverr.com/protrading104)*
