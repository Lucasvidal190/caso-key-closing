*[Español](README.md) · English*

# Case study: Key Closing

**In seven days, the agent priced 116 of the 163 quotes at a building materials store.** The other 47 were left for a salesperson.

Key Closing is a CRM with AI agents that answer a company's customers on WhatsApp, Instagram and the web. I created and developed it, and real companies use it today.

**[key-closing.com](https://key-closing.com)** · The code is private. This page explains how it works. The screenshots are in Spanish.

**[Open the platform](https://empresa.key-closing.com/login?modo=clave&usuario=agente)** · user **agente** · password **agente**

This is Key Closing, the real product, with a made-up travel agency. You can look through the conversations, contacts and metrics. It is in Spanish.

## The problem

In many small companies, customer messages arrive at night or all at once. By the time someone replies, the customer has bought somewhere else.

## What I built

- Agents that reply, check the catalog, prepare quotes and book meetings.
- An inbox where the team sees every conversation and can take over.
- Metrics that show what still needs a quote and who needs a follow-up.

**Stack:** TypeScript, React, Next.js, PostgreSQL, Supabase, Vercel and models from Anthropic, OpenAI and Google.

## How it works with a real customer

FS Materiales sells building materials in La Plata, Argentina. Its agent is called Ramiro. These screenshots come from its account and are published with its permission. Personal data is hidden.

**1. The customer sends a picture of a list and the agent reads it.**

![Picture of a materials list and what the agent read](docs/lista-del-cliente.png)

**2. The agent finds the prices and replies with the quote.** Code builds the table and the totals, not the model.

![Quote with five products sent on WhatsApp](docs/presupuesto.png)

**3. The team sees what happens with each request.**

![Indicators: 661 conversations, 163 quotes and 22 sales](docs/indicadores.png)

![Daily trend and conversion funnel](docs/rendimiento.png)

*Dashboard data from December 22, 2026, seven-day period. It is one customer and one week: it shows how the product is used, not an average. The FS team closes the sales, so they cannot be credited to the agent alone.*

## Decisions I would make again

**AI talks and code does the math.** A wrong total costs more than a slow reply. See [agente-que-cotiza](https://github.com/Lucasvidal190/agente-que-cotiza).

**A person can always step in.** The agent hands over when the customer asks or when it has no safe answer.

**Test conversations, not only functions.** A change in the instructions can fix one case and break another. See [evaluador-de-agentes](https://github.com/Lucasvidal190/evaluador-de-agentes).

## What I learned

- Most improvements came from reading real conversations, not from changing models.
- One question per message works better than a form disguised as a chat.
- When a fact is missing, saying so is better than filling the gap with a guess.

I developed it with Claude Code: I define the problem, review what it proposes and test it before release.
