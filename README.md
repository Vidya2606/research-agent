# Autonomous Research Agent 🔍

An agentic AI tool that researches any topic on demand — searches the web, collects real sources, synthesizes a grounded report using Claude, and emails it to you automatically.

## Demo

```
$ python agent.py "latest trends in Kubernetes autoscaling"

🚀 Starting research on: latest trends in Kubernetes autoscaling

🔍 Searching for: latest trends in Kubernetes autoscaling
   Found 7 usable results
🤖 Synthesizing report with Claude...

--- REPORT PREVIEW ---
# Research Report: Latest Trends in Kubernetes Autoscaling

## Summary
Kubernetes autoscaling is evolving to address increasingly complex production
workloads, particularly around AI, GPU, and event-driven scenarios. The ecosystem
now relies on multiple specialized tools — HPA, VPA, KEDA, and Karpenter — each
solving different scaling problems, often used in concert rather than isolation...

📧 Sending report to you@gmail.com...
   ✅ Email sent!
```

## How It Works

This project follows a **Search → Filter → Synthesize → Deliver** agentic pipeline:

1. **Search** — Queries DuckDuckGo for technical sources on the topic using site-targeted search operators (kubernetes.io, medium.com, dev.to, cncf.io)
2. **Filter** — Removes irrelevant results (news sites, empty snippets) to ensure only quality technical content reaches Claude
3. **Synthesize** — Sends the real source snippets to Claude with strict grounding rules: every claim must be traceable to a source, no hallucination
4. **Deliver** — Emails the formatted report to your inbox via Gmail

## Prompt Engineering

A key design principle: Claude is explicitly instructed to base the report **only on the provided sources**. This prevents hallucination and ensures every insight is grounded in real content — the same principle behind RAG (Retrieval-Augmented Generation).

```python
STRICT RULES:
- Base your report primarily on the source excerpts provided below.
- Every key claim should be traceable to one of the sources.
- Do not invent statistics or specific numbers not mentioned in the sources.
```

## Setup

### Prerequisites
- Python 3.8+
- An Anthropic API key
- A Gmail account with an App Password

### Installation

```bash
git clone https://github.com/Vidya2606/research-agent.git
cd research-agent
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
pip install ddgs anthropic python-dotenv
```

### Configuration

Create a `.env` file in the project root (never commit this):

```
ANTHROPIC_API_KEY=sk-ant-...
GMAIL_ADDRESS=your-gmail@gmail.com
GMAIL_APP_PASSWORD=xxxx xxxx xxxx xxxx
EMAIL_TO=recipient@gmail.com
```

**Gmail App Password:** Go to myaccount.google.com → Security → 2-Step Verification → App passwords → Create one named `research-agent`.

## Usage

```bash
python agent.py "<your topic>"
```

**Examples:**

```bash
python agent.py "latest trends in Kubernetes autoscaling"
python agent.py "best practices for microservices observability"
python agent.py "how to implement zero-downtime deployments"
```

## Project Structure

```
research-agent/
├── agent.py        # Main agent script
├── .env            # API keys and email config (not committed)
├── .gitignore
└── README.md
```

## Key Concepts

| Concept | What it does here |
|---|---|
| Agentic pipeline | Multi-step autonomous workflow with no human in the loop |
| Grounded generation | Claude is strictly instructed to cite only provided sources |
| Search filtering | Blocks news sites, filters short snippets for quality control |
| Site-targeted search | Uses DuckDuckGo `site:` operators to find technical content |
| SMTP email delivery | Sends formatted report via Gmail using App Password auth |

## Tech Stack

- **Python** — core language
- **Anthropic Claude API** (`claude-haiku-4-5`) — report synthesis
- **ddgs** (DuckDuckGo Search) — web search
- **python-dotenv** — environment variable management
- **smtplib** — email delivery via Gmail SMTP

## Related Projects

- [PR Review Agent](https://github.com/Vidya2606/pr-reviewer) — Agentic GitHub PR reviewer using Claude
- [Doc Chat](https://github.com/Vidya2606/doc-chat) — RAG-powered document Q&A with ChromaDB

---

*Built as part of an AI engineering portfolio. Uses the Anthropic Claude API.*