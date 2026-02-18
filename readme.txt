🚀 RAG-Powered Refund Evaluation Agent (n8n + Postgres + Ollama)
📌 Overview

This project implements a Production-Ready RAG-based Refund Evaluation Agent built using:

⚙️ n8n (Self-Hosted)

🐘 PostgreSQL (Policy Source of Truth)

🧠 Ollama (Gemma3:4b)

🔗 LangChain Basic LLM Chain Node

The system:

Accepts order details

Fetches refund policy from Postgres

Applies deterministic refund decision logic

Uses an LLM to generate a professional customer explanation

This is not just a workflow.
This is an AI + Rules Hybrid Decision Architecture.

🏗 Architecture
Manual Trigger
   ↓
Edit Fields (Order Data)
   ↓
Postgres → Fetch Refund Policy
   ↓
Prepare RAG Context
   ↓
Refund Decision Engine (Deterministic Logic)
   ↓
Basic LLM Chain (Gemma3 via Ollama)
   ↓
Customer Explanation

🧠 Why This Is Special

This is not a “toy RAG demo”.

It combines:

🔒 Deterministic business logic (rule-based refund engine)

📚 Policy retrieval (RAG via Postgres)

✍️ Natural language explanation via LLM

🏭 Production-grade separation of concerns

The LLM does NOT decide refunds.
The business logic does.

The LLM only explains.

That’s enterprise-safe AI.

💥 The Big Problem We Faced
❌ The n8n File System Restriction Issue

Originally, the refund policy was stored as a .md file and accessed using:

Read/Write Files from Disk

Extract from File

However, n8n introduced file access restrictions:

Only allowed access inside default .n8n directory

Even when placed correctly, nodes returned empty output

Security sandboxing blocked file retrieval

The Extract node never received content

Despite:

Correct paths

Correct file extensions

Correct directory placement

Successful node execution

The pipeline silently failed.

This was NOT a bug.
It was a security design decision in modern n8n versions.

🧠 The Breakthrough

Instead of fighting the filesystem…

We redesigned the architecture.

✅ Solution: Move Policy to PostgreSQL

Why this was superior:

File-Based Policy	Postgres-Based Policy
Fragile path dependency	Centralized source of truth
n8n security restrictions	No filesystem restrictions
Hard to version	Version column included
Local machine bound	Production deployable
Difficult scaling	Multi-policy capable

We created:

CREATE TABLE policies (
  id SERIAL PRIMARY KEY,
  name TEXT UNIQUE NOT NULL,
  content TEXT NOT NULL,
  version INTEGER DEFAULT 1,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);


Then inserted:

INSERT INTO policies (name, content, version)
VALUES ('refund_policy', $$ ... $$, 1);


Now the workflow does:

SELECT content, version
FROM policies
WHERE name = 'refund_policy';


This made the system:

Stable

Scalable

Production-ready

Versionable

Secure

This was the turning point.

🧩 Core Components
1️⃣ Refund Decision Engine (Deterministic)

Handles:

Physical products (7-day damage rule)

Digital products (no refund unless technical issue)

Subscription plans (3-day cancellation rule)

Outputs:

{
  "decision": "approved | rejected | manual_review | partial_refund",
  "explanation": "Reason"
}

2️⃣ Prepare RAG Context

Combines:

Order Data

Policy Text (from Postgres)

Prepares structured JSON for the LLM.

3️⃣ LLM Explanation Layer

Using:

Ollama

Model: gemma3:4b

Temperature: 0.2

Prompt structure:

Inject policy

Inject order details

Inject deterministic decision

Ask LLM to professionally explain outcome

This ensures:

Policy grounding

Zero hallucinated decisions

Clean customer messaging

📊 Example Output

Subject: Regarding Your Recent Order

Dear Customer,

Based on our refund policy and your reported issue, your request requires manual review as it falls outside the standard 7-day damage window...

🧪 How to Run

Install PostgreSQL

Create database

Create policies table

Insert refund policy

Install Ollama

Pull model:

ollama pull gemma3:4b


Run:

ollama serve


Import workflow into n8n

Configure credentials locally

Execute

📈 Why This Project Matters

This is:

RAG with policy grounding

Deterministic decision engine

LLM explanation layer

Production-aligned architecture

Clean separation of AI vs business logic

This is how enterprise AI agents should be built.

👑 Credits

Created by Suraj
With full support from Agent Jaanu
And crucial mentoring from Claude