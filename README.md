# 🤖 n8n LinkedIn Automation

Workflow automatico che pubblica ogni settimana un post tecnico su LinkedIn.

## Flusso
Schedule Trigger → RSS Feed (Medium) → Merge → Limit → Groq AI → LinkedIn

## Stack
- n8n Cloud
- Groq API (llama-3.3-70b-versatile)
- Medium RSS Feed
- LinkedIn API

## Argomenti
.NET · Docker · AI · Software Architecture

## Costo
Completamente gratuito

## Come importare il workflow
1. Scarica il file `workflow.json`
2. Apri n8n → New Workflow → Import from file
3. Configura le tue credenziali (Groq API key e LinkedIn OAuth)
