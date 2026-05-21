# AI Clothes Inventory Chatbot using n8n

An AI-powered clothes inventory assistant built using [n8n](https://n8n.io), [Groq AI](https://groq.com), and [Google Sheets](https://www.google.com/sheets/about/).

This project is part of my learning journey in:

- AI Automation
- Workflow Automation
- AI Agents
- Tool Calling
- Inventory Management Systems
- LLM Integrations

I am currently learning and experimenting with:

- AI agents in n8n
- Google Sheets tools
- Groq LLM models
- Conversational AI workflows
- Memory-based AI systems

---

# Features

- AI-powered inventory assistant
- Google Sheets integration
- Real-time stock checking
- Memory support
- Natural language responses
- Tool-based AI workflow
- Fast responses using Groq LLM

---

# Workflow Architecture

## Workflow Screenshot

![Workflow Screenshot](workflow.png)

---

# Tech Stack

- n8n
- Groq AI
- Google Sheets
- Llama Models
- AI Agent Workflows

---

# Workflow Overview

```text
When Chat Message Received
        ↓
AI Agent
   ├── Groq Chat Model
   ├── Simple Memory
   └── Google Sheets Tool
```

The AI Agent:

- receives user queries
- decides when to use tools
- fetches inventory from Google Sheets
- returns natural language responses

---

# Example Queries

```text
available stock
```

```text
what clothes are available
```

```text
show inventory
```

---

# Example Output

```text
Available clothes:

- denim tshirt — 100 available
- cargo jeans — 200 available
- ny cap — 40 available
- formal pant — 500 available

Out of stock:
- djr shirt
```

---

# Google Sheets Structure

| clothes        | quantity | status        |
|----------------|----------|---------------|
| denim tshirt   | 100      | available     |
| cargo jeans    | 200      | available     |
| djr shirt      | 0        | out of stock  |

---

# Learning Goals

This project helped me learn:

- AI tool calling
- Workflow debugging
- Google Sheets automation
- Prompt engineering
- AI memory handling
- Conversational chatbot design

---

# Future Improvements

- WhatsApp integration
- Telegram bot support
- Admin dashboard
- Product image support
- Voice assistant integration
- Database integration
- Deployment on cloud server

---

# Author

## Jamal Ahmad

Learning AI Automation, Machine Learning, and Full Stack AI Development 🚀
