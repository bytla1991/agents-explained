# Agents, Explained Simply

A free, plain-language course in two separate tracks: **Building Agents** with Microsoft Agent Framework, and **Building Chatbots** for the web, Microsoft Teams and Microsoft 365 Copilot.

![Agents, Explained Simply](og.png)

## What's inside

The course has two independent tracks and twelve short stops. Start with either one.

**Building Agents**
1. What is an AI agent? Model, instructions, tools, skills, memory
2. Which Microsoft piece does what: Agent Framework, Foundry, Foundry Agent Service, channels
3. Your first agent in Python and C#
4. Tools: function tools, MCP servers, Foundry Toolboxes
5. Agent Skills: writing a `SKILL.md` and how agents load it
6. Workflows and multi-agent patterns
7. Hosting: evaluate, host in Foundry Agent Service, observe

**Building Chatbots**

8. What is a chatbot? Channels, conversations, and three kinds of chatbot brain
9. Conversations and memory: conversation state and `AgentSession`
10. Streaming to a web chat with AG-UI (with a live simulation)
11. Teams and Microsoft 365 Copilot: Teams SDK, Microsoft 365 Agents SDK, Foundry publishing
12. Case study: migrating a Bot Framework intent bot to an orchestrator with skills

Plus a quiz with a shareable completion badge, a searchable glossary and a list of reference repositories.

## Features

- One self-contained `index.html`: no build step, no framework
- Calm, classic light design (inspired by the WordPress Twenty Ten look) with an optional dark mode
- Syntax-highlighted Python, C#, shell and `SKILL.md` samples, each with a Copy button
- Reading progress, "read" ticks and a side navigation rail
- Hand-drawn SVG diagrams and an interactive agent-loop animation
- Works on phones, respects reduced-motion settings

## Run it locally

Open `index.html` in any browser. That's it.

## Deploy

### Azure Static Web Apps (Free plan)
1. In the Azure portal, create a **Static Web App** on the **Free** plan.
2. Connect this GitHub repository.
3. Build preset: **Custom**. App location: `/`. Output location: leave empty.
4. Azure adds a GitHub Action and publishes the site on every push.

### GitHub Pages
**Settings → Pages →** deploy from branch `main`, folder `/ (root)`.

After deploying, set the `og:url` meta tag at the top of `index.html` to your live address so link previews and the LinkedIn share button point to it.

## Sources

Code samples follow Microsoft Learn's Agent Framework documentation as of December 2026. APIs change between releases, so check Learn for your version.

## Author

**Jashwanth**: software developer building conversational AI on Azure with Microsoft Foundry, Bot Framework and Microsoft Agent Framework.

[LinkedIn](https://www.linkedin.com/in/bhargava-jaswanth-ytla-2600b2b2/) · [GitHub](https://github.com/bytla1991)

Not affiliated with Microsoft. Licensed under MIT.
