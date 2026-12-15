# Agentic AI - MCP Chapter 04 & 05

## Overview

This README Belongs To The **TuranAgent** Repository And Specifically Covers The Materials Of **Chapter 04** And **Chapter 05** From The Agentic AI Course, Focused On The **Model Context Protocol (MCP)**.

The Goal Of These Chapters Is To Teach How To Build, Connect, And Extend AI Agents Using MCP Servers And Clients, Combined With Google Gemini.

---

## What You Will Learn

- How To Create An MCP Server With Tools
- How To Build An MCP Client (Chatbot)
- How To Connect One Chatbot To Multiple MCP Servers
- How To Expose Resources And Prompt Templates
- How To Use Special Commands (`@folders`, `/prompts`, etc.)
- How To Perform Component-Level Evaluation Of Research Sources
- Best Practices For Clean Schemas Compatible With Gemini

---

## Requirements

- Python 3.10 Or Higher
- Node.js (Required For Official MCP Servers Such As Filesystem And Fetch)
- Google Gemini API Key
- The Following Python Packages:

```bash
pip install "mcp>=2.0" arxiv google-generativeai nest_asyncio yfinance requests
```

---

## Chapter Overview

### Chapter 04 – Model Context Protocol (MCP)

| Notebook | Description |
|----------|-------------|
| 04_01 | Basic Chatbot Without MCP |
| 04_02 | Creating An MCP Server With Tools |
| 04_03 | Creating An MCP Client And Connecting It To The Server |
| 04_04 | Connecting The Chatbot To Multiple Reference Servers |
| 04_05 | Adding Resources And Prompt Templates |

### Chapter 05 – Evaluation

| Notebook | Description |
|----------|-------------|
| 05_01 | Component-Level Evaluation Of Research Sources Using Preferred Domains |

### Exercise

| Notebook | Description |
|----------|-------------|
| 03-04-MKH-Exercise-AgenticAl-Colab | Practice Exercise Related To Agentic AI Concepts |

---

## How To Run The MCP Chatbot

1. Download Or Clone The Repository
2. Navigate To The Project Folder Containing The MCP Files
3. Set Your Gemini API Key:

```powershell
$env:GOOGLE_API_KEY = "Your-API-Key-Here"
```

4. Run The Chatbot:

```powershell
python mcp_chatbot.py
```

---

## Available Special Commands (04_05)

| Command | Description |
|---------|-------------|
| `@folders` | List All Available Research Topics |
| `@topic_name` | Show Papers Related To A Specific Topic |
| `/prompts` | List Available Prompt Templates |
| `/prompt generate_search_prompt topic=... num_papers=2` | Execute A Prompt Template |
| `quit` | Exit The Chatbot |

---

## Important Notes

- This Codebase Is Updated For **mcp Version 2.x** (`MCPServer` Instead Of `FastMCP`)
- All Tool Schemas Are Cleaned To Be Compatible With Gemini
- The Recommended Model Is `gemini-2.0-flash`
- Official MCP Servers (`filesystem`, `fetch`) Require Node.js And `npx`
- Always Run The Chatbot From A Normal Terminal (Not Inside Google Colab)

---

## Recommended Workflow

1. Start With Notebook `04_02` To Create The Research Server
2. Continue With `04_03` To Build The Client
3. Move To `04_04` For Multi-Server Support
4. Finish With `04_05` To Add Resources And Prompts
5. Practice Evaluation Concepts In `05_01`

---

## Author

**AliSolaxay35**  
GitHub Repository: [TuranAgent](https://github.com/AliSolaxay35/TuranAgent)
