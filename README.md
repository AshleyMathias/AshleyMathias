<!-- ============================================================
     ASHLEY MATHIAS — GitHub Profile README
     Theme: Model Card / Agent Trace
     Palette: Ink #0a0e17 · Orange #F97316 · Cyan #06b6d4
     All external services: verified working.
     ============================================================ -->

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=slice&color=0:0a0e17,60:0f1f2e,100:F97316&height=220&section=header&text=ASHLEY%20MATHIAS&fontSize=58&fontColor=ffffff&fontAlignY=70&desc=%5B%20AI%20ENGINEER%20%5D%20Agentic%20Systems%20·%20RAG%20·%20Fine-Tuning&descSize=15&descAlignY=85&descColor=06b6d4&animation=fadeIn" width="100%" />

</div>

<br/>

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=14&pause=1000&color=06b6d4&center=true&vCenter=true&width=700&lines=%E2%96%B6+agent.run(%22ship+production+RAG+that+cites+sources%22);%E2%96%B6+graph.compile(langgraph%2C+checkpointer%3Dmemory);%E2%96%B6+trainer.fit(model%3DPhi3%2C+method%3DQLoRA%2C+epochs%3D3);%E2%96%B6+pipeline.deploy(guardrails%3D%22baked_in%22%2C+pii%3D%22masked%22)" alt="Typing SVG" />

</div>

<br/>

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white&label=ashleymathias10)](https://linkedin.com/in/ashleymathias10)
[![LeetCode](https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black&label=ashley__12345)](https://leetcode.com/u/ashley_12345/)
![Location](https://img.shields.io/badge/Pune%2C%20India-0a0e17?style=for-the-badge&logo=googlemaps&logoColor=06b6d4)

</div>

---

<br/>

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

---

## ⬡ &nbsp;`CAPABILITIES`

<div align="center">

| `module` | `tools_loaded` |
|:---|:---|
| **Agents & LLMs** | ![LangChain](https://img.shields.io/badge/LangChain-064e3b?style=flat-square) ![LangGraph](https://img.shields.io/badge/LangGraph-065f46?style=flat-square) ![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white) ![Anthropic](https://img.shields.io/badge/Anthropic-1c1c1c?style=flat-square) ![HuggingFace](https://img.shields.io/badge/HuggingFace-FFD700?style=flat-square&logo=huggingface&logoColor=black) |
| **Retrieval & Vectors** | ![ChromaDB](https://img.shields.io/badge/ChromaDB-0e4f96?style=flat-square) ![FAISS](https://img.shields.io/badge/FAISS-1a202c?style=flat-square) ![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=flat-square) |
| **Fine-Tuning** | ![LoRA](https://img.shields.io/badge/LoRA-5b21b6?style=flat-square) ![QLoRA](https://img.shields.io/badge/QLoRA-6d28d9?style=flat-square) ![PEFT](https://img.shields.io/badge/PEFT-7c3aed?style=flat-square) ![Gemma](https://img.shields.io/badge/Gemma-E8503A?style=flat-square) ![Phi-3](https://img.shields.io/badge/Phi--3-004880?style=flat-square) |
| **Backend & Infra** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) |
| **Automation** | ![n8n](https://img.shields.io/badge/n8n-F35421?style=flat-square&logo=n8n&logoColor=white) ![REST](https://img.shields.io/badge/REST-b91c1c?style=flat-square) |
| **Data & ML** | ![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white) ![NLP](https://img.shields.io/badge/NLP-0f4c81?style=flat-square) |

</div>

<br/>

---

## ⬡ &nbsp;`AGENT REGISTRY` &nbsp;— deployed systems

<br/>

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

### 🛡️ &nbsp;SecureFix AI
AutoFix DevSecOps agent — detects vulnerabilities and generates AI-powered remediations automatically.

`Python` `LangChain` `LangGraph` `FastAPI` `Anthropic`

**[→ View repo](https://github.com/AshleyMathias/SecureFix-AI)**

</td>
<td width="50%" valign="top">

### 🤖 &nbsp;OpenClaw Bot
Enterprise assistant handling policy RAG, support ticketing, notifications, and live session chat.

`FastAPI` `LangGraph` `ChromaDB` `OpenAI`

**[→ View repo](https://github.com/AshleyMathias/OpenClaw---Bot)**

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🏢 &nbsp;Agentic Node
Enterprise AI hub combining policy RAG, HR analytics, and intelligent session-based conversations.

`FastAPI` `LangGraph` `ChromaDB` `OpenAI`

**[→ View repo](https://github.com/AshleyMathias/Agentic-Node)**

</td>
<td width="50%" valign="top">

### ⌨️ &nbsp;CodeXCLI
Turns voice or text prompts into runnable code through an LLM-powered command-line interface.

`Python` `LangGraph` `LangChain`

**[→ View repo](https://github.com/AshleyMathias/CodeXCLI-CursorAI-)**

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 📄 &nbsp;GenAI Architectural Model
Surgical Q&A over local PDFs via a LangChain RAG pipeline with desktop GUI.

`Python` `LangChain` `RAG` `Tkinter`

**[→ View repo](https://github.com/AshleyMathias/GenAI-Architectural-Model)**

</td>
<td width="50%" valign="top">

### 🔩 &nbsp;Fine-Tuning With LoRA
BERT fine-tuning with LoRA adapters, wrapped in an interactive Streamlit UI.

`Python` `Streamlit` `LoRA` `PEFT`

**[→ View repo](https://github.com/AshleyMathias/fine_tuning_with_lora-main-)**

</td>
</tr>
</table>

<br/>

---

## ⬡ &nbsp;`RESEARCH LOG` &nbsp;— experiments & ablations

<br/>

```
[EXP-01] Speculative Decoding      → latency ↓ via draft-model token proposals
[EXP-02] PII Masking (Presidio)    → sensitive data stripped before LLM context
[EXP-03] Deep Agent Todo Planner   → autonomous goal → task decomposition
[EXP-04] Incremental Context (MCP) → educational demo of context assembly
```

| Experiment | Problem | Approach | Repo |
|:---|:---|:---|:---:|
| **Speculative Decoding** | High inference latency | Draft model proposes; large model validates in parallel | [→](https://github.com/AshleyMathias/Speculative-Decoding) |
| **PII Masking (Presidio)** | Sensitive data leaking into LLM context | NLP-based entity detection + anonymization before ingestion | [→](https://github.com/AshleyMathias/PII-Masking---Presidio) |
| **Deep Agent Todo Planner** | Manual goal → task breakdown overhead | Agents autonomously decompose goals into roadmaps | [→](https://github.com/AshleyMathias/Deep-Agents-LangChain) |
| **Incremental Context (MCP)** | Understanding context assembly in MCP | Educational demo of incremental context building | [→](https://github.com/AshleyMathias/Incremental-Context-Building-MCP) |

<br/>

---

## ⬡ &nbsp;`TELEMETRY`

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=AshleyMathias&show_icons=true&count_private=true&theme=github_dark&hide_border=true&title_color=F97316&icon_color=06b6d4&text_color=c9d1d9&bg_color=0a0e17&rank_icon=github" height="165" alt="GitHub Stats" />
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=AshleyMathias&layout=compact&hide_border=true&theme=github_dark&title_color=F97316&text_color=c9d1d9&bg_color=0a0e17&langs_count=8" height="165" alt="Top Languages" />

<br/>

<img src="https://streak-stats.demolab.com?user=AshleyMathias&theme=github-dark-blue&hide_border=true&ring=F97316&fire=F97316&currStreakLabel=06b6d4&background=0a0e17&sideLabels=c9d1d9&dates=888888" alt="GitHub Streak" />

<br/>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=AshleyMathias&bg_color=0a0e17&color=06b6d4&line=F97316&point=ffffff&area=true&hide_border=true" width="100%" alt="Activity Graph" />

</div>

<details>
<summary><b>🏆 &nbsp;Trophy case</b></summary>
<br/>
<div align="center">
<img src="https://github-profile-trophy.vercel.app/?username=AshleyMathias&theme=darkhub&no-frame=true&column=6&margin-w=8" />
</div>
</details>

<br/>

---

<div align="center">

## ⬡ &nbsp;`OPEN CHANNEL`

*Building something with LangGraph, RAG, or fine-tuned models? Let's talk.*

<br/>

[![LinkedIn](https://img.shields.io/badge/Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/ashleymathias10)
&nbsp;
[![LeetCode](https://img.shields.io/badge/Practice%20Arena-FFA116?style=for-the-badge&logo=leetcode&logoColor=black)](https://leetcode.com/u/ashley_12345/)

<br/>

![](https://img.shields.io/badge/Performance-F97316?style=for-the-badge)
![](https://img.shields.io/badge/Security-06b6d4?style=for-the-badge)
![](https://img.shields.io/badge/Scale-8b5cf6?style=for-the-badge)

<br/>

</div>

<img src="https://capsule-render.vercel.app/api?type=slice&color=0:06b6d4,100:F97316&height=120&section=footer&reversal=true" width="100%" />

<!-- ============================================================
     VERIFIED WORKING:
     ✅ capsule-render.vercel.app       (type=slice)
     ✅ readme-typing-svg.demolab.com
     ✅ github-readme-stats.vercel.app  (fixed — prev version was fake URL)
     ✅ streak-stats.demolab.com
     ✅ github-readme-activity-graph.vercel.app
     ✅ github-profile-trophy.vercel.app
     ✅ shields.io
     ============================================================ -->
