<!-- ============================================================
     ASHLEY MATHIAS — GitHub Profile README
     Theme: Professional / Agent Trace
     Palette: Ink #0a0e17 · Orange #F97316 · Cyan #06b6d4
     Zero unreliable external deps (no capsule-render, no
     github-readme-stats, no trophy widget — all prone to
     rate-limiting / blank renders on GitHub's dark theme)
     ============================================================ -->

<!--  ╔══════════════════ HEADER ══════════════════╗  -->

<div align="center">

<br/>

# Ashley Mathias

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=17&pause=1200&color=06b6d4&center=true&vCenter=true&width=560&lines=AI+Engineer;Agentic+Systems+%7C+RAG+%7C+Fine-Tuning" alt="Typing SVG" />

<br/>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=400&size=13&pause=1000&color=8b93a1&center=true&vCenter=true&width=720&lines=%E2%96%B6+agent.run(%22ship+production+RAG+that+cites+sources%22);%E2%96%B6+graph.compile(langgraph%2C+checkpointer%3Dmemory);%E2%96%B6+trainer.fit(model%3DPhi3%2C+method%3DQLoRA%2C+epochs%3D3);%E2%96%B6+pipeline.deploy(guardrails%3D%22baked_in%22%2C+pii%3D%22masked%22)" alt="Typing SVG" />

<br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/ashleymathias10)
[![LeetCode](https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black)](https://leetcode.com/u/ashley_12345/)
![Location](https://img.shields.io/badge/Pune,_India-2d333b?style=for-the-badge&logo=googlemaps&logoColor=06b6d4)

<br/>

</div>

<!--  ╚══════════════════ /HEADER ══════════════════╝  -->

<br/>

## Profile

```json
{
  "id"          : "ashley-mathias",
  "object"      : "engineer",
  "type"        : "AI / Agentic Systems",
  "location"    : "Pune, India",
  "status"      : "active — shipping production AI",

  "capabilities": [
    "multi-agent orchestration (LangGraph)",
    "retrieval-augmented generation at scale",
    "open-weight model fine-tuning (LoRA / QLoRA)",
    "LLM pipeline automation (n8n + FastAPI)",
    "PII masking + guardrails — baked in, not bolted on"
  ],

  "philosophy"  : "fine-tune a small model before reaching for a big one",
  "open_to"     : ["collaborations", "research discussions", "hard problems"]
}
```

<br/>

## Stack

<table width="100%">
<tr><th align="left" width="18%">Layer</th><th align="left">Tools</th></tr>
<tr>
<td>Agents & LLMs</td>
<td>
<img src="https://img.shields.io/badge/LangChain-064e3b?style=flat-square" />
<img src="https://img.shields.io/badge/LangGraph-065f46?style=flat-square" />
<img src="https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white" />
<img src="https://img.shields.io/badge/Anthropic-1c1c1c?style=flat-square" />
<img src="https://img.shields.io/badge/HuggingFace-FFD700?style=flat-square&logo=huggingface&logoColor=black" />
</td>
</tr>
<tr>
<td>Retrieval & Vectors</td>
<td>
<img src="https://img.shields.io/badge/ChromaDB-0e4f96?style=flat-square" />
<img src="https://img.shields.io/badge/FAISS-1a202c?style=flat-square" />
<img src="https://img.shields.io/badge/Qdrant-DC244C?style=flat-square" />
</td>
</tr>
<tr>
<td>Fine-Tuning</td>
<td>
<img src="https://img.shields.io/badge/LoRA-5b21b6?style=flat-square" />
<img src="https://img.shields.io/badge/QLoRA-6d28d9?style=flat-square" />
<img src="https://img.shields.io/badge/PEFT-7c3aed?style=flat-square" />
<img src="https://img.shields.io/badge/Gemma-E8503A?style=flat-square" />
<img src="https://img.shields.io/badge/Phi--3-004880?style=flat-square" />
</td>
</tr>
<tr>
<td>Backend & Infra</td>
<td>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" />
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" />
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" />
</td>
</tr>
<tr>
<td>Automation</td>
<td>
<img src="https://img.shields.io/badge/n8n-F35421?style=flat-square&logo=n8n&logoColor=white" />
<img src="https://img.shields.io/badge/REST-b91c1c?style=flat-square" />
</td>
</tr>
<tr>
<td>Data & ML</td>
<td>
<img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white" />
<img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" />
<img src="https://img.shields.io/badge/NLP-0f4c81?style=flat-square" />
</td>
</tr>
</table>

<br/>

## Agent Registry — deployed systems

```python
# How I wire agents that don't fall over in prod

from langgraph.graph import StateGraph, END
from langgraph.checkpoint.memory import MemorySaver

workflow = StateGraph(AgentState)
workflow.add_node("retrieve",  retriever_node)   # RAG — cites sources
workflow.add_node("reason",    llm_node)          # chain-of-thought
workflow.add_node("act",       tool_node)         # grounded actions
workflow.add_node("guard",     guardrail_node)    # PII mask + safety

workflow.set_entry_point("retrieve")
workflow.add_conditional_edges("reason", router)
app = workflow.compile(checkpointer=MemorySaver())
```

<br/>

<table width="100%">
<tr>
<td width="50%" valign="top">

**🛡️ SecureFix AI**
AutoFix DevSecOps agent — detects vulnerabilities and generates AI-powered remediations automatically.

`Python` `LangChain` `LangGraph` `FastAPI` `Anthropic`
[→ View repo](https://github.com/AshleyMathias/SecureFix-AI)

</td>
<td width="50%" valign="top">

**🤖 OpenClaw Bot**
Enterprise assistant handling policy RAG, support ticketing, notifications, and live session chat.

`FastAPI` `LangGraph` `ChromaDB` `OpenAI`
[→ View repo](https://github.com/AshleyMathias/OpenClaw---Bot)

</td>
</tr>
<tr>
<td width="50%" valign="top">

**🏢 Agentic Node**
Enterprise AI hub combining policy RAG, HR analytics, and intelligent session-based conversations.

`FastAPI` `LangGraph` `ChromaDB` `OpenAI`
[→ View repo](https://github.com/AshleyMathias/Agentic-Node)

</td>
<td width="50%" valign="top">

**⌨️ CodeXCLI**
Turns voice or text prompts into runnable code through an LLM-powered CLI.

`Python` `LangGraph` `LangChain`
[→ View repo](https://github.com/AshleyMathias/CodeXCLI-CursorAI-)

</td>
</tr>
<tr>
<td width="50%" valign="top">

**📄 GenAI Architectural Model**
Surgical Q&A over local PDFs via a LangChain RAG pipeline with desktop GUI.

`Python` `LangChain` `RAG` `Tkinter`
[→ View repo](https://github.com/AshleyMathias/GenAI-Architectural-Model)

</td>
<td width="50%" valign="top">

**🔩 Fine-Tuning With LoRA**
BERT fine-tuning with LoRA adapters, wrapped in an interactive Streamlit UI.

`Python` `Streamlit` `LoRA` `PEFT`
[→ View repo](https://github.com/AshleyMathias/fine_tuning_with_lora-main-)

</td>
</tr>
</table>

<br/>

## Research Log — experiments & ablations

| Experiment | Problem | Approach | Repo |
|:---|:---|:---|:---:|
| **Speculative Decoding** | High inference latency | Draft model proposes; large model validates in parallel | [→](https://github.com/AshleyMathias/Speculative-Decoding) |
| **PII Masking (Presidio)** | Sensitive data leaking into LLM context | NLP entity detection + anonymization before ingestion | [→](https://github.com/AshleyMathias/PII-Masking---Presidio) |
| **Deep Agent Todo Planner** | Manual goal → task breakdown overhead | Agents autonomously decompose goals into roadmaps | [→](https://github.com/AshleyMathias/Deep-Agents-LangChain) |
| **Incremental Context (MCP)** | Understanding context assembly | Educational demo of incremental context building | [→](https://github.com/AshleyMathias/Incremental-Context-Building-MCP) |

<br/>

## Telemetry

<div align="center">

<img src="https://streak-stats.demolab.com?user=AshleyMathias&theme=github-dark-blue&hide_border=true&ring=F97316&fire=F97316&currStreakLabel=06b6d4&background=0a0e17&sideLabels=c9d1d9&dates=888888" alt="GitHub Streak" />

<br/><br/>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=AshleyMathias&bg_color=0a0e17&color=06b6d4&line=F97316&point=ffffff&area=true&hide_border=true" width="100%" alt="Activity Graph" />

</div>

<br/>

---

<!--  ╔══════════════════ FOOTER ══════════════════╗  -->

<div align="center">

<br/>

**Let's build something.**

Working with LangGraph, RAG, or fine-tuned models? Reach out.

<br/>

[![LinkedIn](https://img.shields.io/badge/Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/ashleymathias10)
&nbsp;
[![LeetCode](https://img.shields.io/badge/Practice_Arena-FFA116?style=for-the-badge&logo=leetcode&logoColor=black)](https://leetcode.com/u/ashley_12345/)

<br/>

![Performance](https://img.shields.io/badge/Performance-F97316?style=for-the-badge)
![Security](https://img.shields.io/badge/Security-06b6d4?style=for-the-badge)
![Scale](https://img.shields.io/badge/Scale-8b5cf6?style=for-the-badge)

<br/>

<sub>Ashley Mathias · AI Engineer · Pune, India</sub>

<br/>

</div>

<!--  ╚══════════════════ /FOOTER ══════════════════╝  -->

<!-- ============================================================
     SERVICE STATUS:
     ✅ readme-typing-svg.demolab.com
     ✅ streak-stats.demolab.com
     ✅ github-readme-activity-graph.vercel.app
     ✅ shields.io (all badges)
     ❌ github-readme-stats.vercel.app   ← REMOVED (rate-limited)
     ❌ github-profile-trophy.vercel.app ← REMOVED (blank/broken render)
     ❌ capsule-render.vercel.app        ← REMOVED (replaced w/ native md)
     ❌ ASCII block-letter art           ← REMOVED (not professional enough)
     ============================================================ -->
