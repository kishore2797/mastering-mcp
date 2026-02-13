<p align="center">
  <strong>🔌</strong>
</p>

<h1 align="center">Mastering MCP — From Zero to Production</h1>

<p align="center">
  <strong>A hands-on, project-driven tutorial series to master the Model Context Protocol</strong>
</p>

<p align="center">
  <a href="#-learning-path"><img src="https://img.shields.io/badge/📚_Tutorials-8-blue?style=for-the-badge" alt="8 Tutorials" /></a>
  <a href="#-prerequisites"><img src="https://img.shields.io/badge/📈_Level-Beginner_to_Intermediate-green?style=for-the-badge" alt="Beginner to Intermediate" /></a>
  <a href="#-tech-stack"><img src="https://img.shields.io/badge/🛠_Stack-Python_|_JSON--RPC_|_MCP-orange?style=for-the-badge" alt="Tech Stack" /></a>
</p>

<p align="center">
  <a href="#part-1-foundations">📐 Foundations</a> ·
  <a href="#part-2-server-primitives">🔧 Server Primitives</a> ·
  <a href="#part-3-clients--production">🚀 Clients & Production</a> ·
  <a href="#-faq">❓ FAQ</a> ·
  <a href="#-tutorial-repos-at-a-glance">🔗 All repos</a>
</p>

---

## 👤 Who Is This For?

| If you are... | This series will... |
|---------------|---------------------|
| Building an **AI app** that needs external data or tools | Show you how to expose them via MCP so any MCP-aware host can use them |
| Integrating **Cursor, Claude Desktop, or other hosts** with your backend | Teach you the protocol and give you runnable servers for each primitive |
| A **developer** curious about standardizing LLM context and tools | Explain the spec, the three primitives (Tools, Resources, Prompts), and transports |
| A **backend or full-stack dev** new to MCP | Take you from zero to a production-style MCP server and client with examples |

No prior MCP experience required. Basic Python and the idea of client/server are enough.

---

## 💡 Why This Exists

MCP (Model Context Protocol) is becoming the **standard way** for LLM applications to connect to external data and tools. Most guides give you one snippet and leave you to figure out the rest. This series gives you **eight focused tutorials**, each with a **runnable example** and a clear path from concepts to production.

**Each tutorial is a separate repo** with its own README, example folder, and setup — so you can clone, run, and learn one concept at a time.

> **This is not a single long doc.** Each repo is a working codebase you run, extend, and deploy.

---

## ✨ What Makes This Different?

| | Single-Post Tutorials | Official Spec Only | **This Series** |
|---|------------------------|-------------------|-----------------|
| **Runnable code** | One snippet | None | Full example per tutorial |
| **Concepts → Production** | Rarely | Spec only | 8-step progression |
| **Separate repos** | No | N/A | One repo per topic |
| **Tools, Resources, Prompts** | Mixed | Defined | One tutorial each |
| **Transports & clients** | Often skipped | In spec | Dedicated tutorials |
| **Free to use** | Yes | Yes | Yes |

---

## 🎯 Skills You'll Gain

By the end of this series, you'll be able to:

- **Explain** what MCP is, who hosts/clients/servers are, and how the three primitives work
- **Build** an MCP server in Python with Tools, Resources, and Prompts
- **Run** servers over stdio, SSE, and Streamable HTTP
- **Write** an MCP client that connects to a server and calls tools, reads resources, and uses prompts
- **Harden** an MCP server for production (security, auth, deployment)

---

## 📂 How It's Organized

```
mastering-mcp (this repo)          <-- You are here: roadmap, index, links
│
├── Part 1: Foundations
│   ├── mcp-01-what-is-mcp           <-- Separate repo
│   └── mcp-02-your-first-server     <-- Separate repo
│
├── Part 2: Server Primitives
│   ├── mcp-03-tools                  <-- Separate repo
│   ├── mcp-04-resources              <-- Separate repo
│   ├── mcp-05-prompts                <-- Separate repo
│   └── mcp-06-transports             <-- Separate repo
│
└── Part 3: Clients & Production
    ├── mcp-07-mcp-client             <-- Separate repo
    └── mcp-08-production-mcp         <-- Separate repo
```

**Each numbered repo** has its own README, `example/` folder with runnable code, and `requirements.txt`. You can jump to any tutorial; the recommended order is sequential.

---

## 🛤️ Learning Path

### How to Use This Series

```
For each tutorial:

  1. READ    ──→ Theory in this repo (understand the "why")
  2. CLONE   ──→ Tutorial repo (get the code)
  3. RUN     ──→ Follow Quick Start or run the example/
  4. BREAK   ──→ Change parameters, add a tool or resource
  5. NEXT    ──→ Move on when you're comfortable
```

### Time Estimate

| Part | Tutorials | Estimated Time |
|------|-----------|----------------|
| Part 1: Foundations | 2 tutorials | 1–2 hours |
| Part 2: Server Primitives | 4 tutorials | 2–4 hours |
| Part 3: Clients & Production | 2 tutorials | 1–2 hours |
| **Total** | **8 tutorials** | **4–8 hours** |

---

## 📋 Prerequisites

- **Python 3.10+** — [python.org](https://www.python.org/downloads/)
- **pip** (or uv) for installing the MCP SDK
- **(Optional)** Node.js for [MCP Inspector](https://github.com/modelcontextprotocol/inspector): `npx -y @modelcontextprotocol/inspector`

---

## 🛠 Tech Stack

| Layer | Technology |
|-------|------------|
| **Protocol** | Model Context Protocol (JSON-RPC 2.0) |
| **Python SDK** | Official [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk) (`mcp`) |
| **Server** | FastMCP (included in SDK) |
| **Transports** | stdio, SSE, Streamable HTTP |

---

## 📐 Part 1: Foundations

> Understand MCP and run your first server.

---

### 📘 Tutorial 01 — What Is MCP?

**Repo:** [**mcp-01-what-is-mcp**](https://github.com/kishore2797/mcp-01-what-is-mcp)

**What you'll learn:**
- What the Model Context Protocol is and why it exists
- Hosts, clients, and servers
- The three primitives: Tools, Resources, Prompts
- Security and trust principles

**Key concepts:** Protocol vs. implementation, JSON-RPC, capability negotiation.

**Why it matters:** You need a clear mental model before building. This tutorial gives you the map.

---

### 🚀 Tutorial 02 — Your First MCP Server

**Repo:** [**mcp-02-your-first-server**](https://github.com/kishore2797/mcp-02-your-first-server)

**What you'll learn:**
- Create a minimal FastMCP server with one tool
- Run it with stdio and test with MCP Inspector
- Understand server lifecycle and initialization

**Key concepts:** FastMCP, `@mcp.tool()`, stdio transport.

**Why it matters:** The fastest way to see MCP in action is to run a server and call a tool. This tutorial gets you there in minutes.

---

## 🔧 Part 2: Server Primitives

> Master Tools, Resources, Prompts, and Transports.

---

### 🔧 Tutorial 03 — Tools

**Repo:** [**mcp-03-tools**](https://github.com/kishore2797/mcp-03-tools)

**What you'll learn:**
- Expose multiple tools with descriptions and argument schemas
- Handle different parameter types and optional args
- Call tools from a client and from MCP Inspector

**Key concepts:** Tool schema, side effects, tool errors.

**Why it matters:** Tools are how the LLM (or user) takes action. Getting the schema and behavior right is critical.

---

### 📂 Tutorial 04 — Resources

**Repo:** [**mcp-04-resources**](https://github.com/kishore2797/mcp-04-resources)

**What you'll learn:**
- Expose data via URI-identified resources
- Static vs. dynamic resources and URI templates
- List and read resources from a client

**Key concepts:** Resource URI, MIME types, templated resources.

**Why it matters:** Resources feed context into the LLM. They're like GET endpoints for your data.

---

### 💬 Tutorial 05 — Prompts

**Repo:** [**mcp-05-prompts**](https://github.com/kishore2797/mcp-05-prompts)

**What you'll learn:**
- Define reusable prompt templates with arguments
- Use prompts to structure LLM interactions (e.g. “explain for X audience”)
- List and run prompts from a client

**Key concepts:** Prompt arguments, message templates, workflow starters.

**Why it matters:** Prompts standardize how users and hosts trigger common flows without hardcoding strings.

---

### 🔌 Tutorial 06 — Transports

**Repo:** [**mcp-06-transports**](https://github.com/kishore2797/mcp-06-transports)

**What you'll learn:**
- stdio (subprocess), SSE, and Streamable HTTP
- When to use each transport (local vs. remote, Inspector vs. Cursor)
- Run the same server over different transports

**Key concepts:** Transport choice, Streamable HTTP URL, MCP Inspector connection.

**Why it matters:** Your server must speak the transport your host expects. This tutorial removes the guesswork.

---

## 🚀 Part 3: Clients & Production

> Build a client and harden for production.

---

### 🖥️ Tutorial 07 — Building an MCP Client

**Repo:** [**mcp-07-mcp-client**](https://github.com/kishore2797/mcp-07-mcp-client)

**What you'll learn:**
- Connect to an MCP server from Python (stdio or HTTP)
- List tools, resources, and prompts
- Call a tool, read a resource, and get a prompt

**Key concepts:** ClientSession, StdioServerParameters, streamable HTTP client.

**Why it matters:** Automating or testing your server requires a client. This tutorial gives you a reusable script pattern.

---

### 🏭 Tutorial 08 — Production MCP

**Repo:** [**mcp-08-production-mcp**](https://github.com/kishore2797/mcp-08-production-mcp)

**What you'll learn:**
- Security and trust (user consent, tool safety, data privacy)
- Environment-based config and deployment
- Logging, health checks, and operational tips

**Key concepts:** Auth, rate limiting, deployment (Docker, process managers).

**Why it matters:** Shipping MCP to real users means thinking about security and ops. This tutorial ties it together.

---

## 🔗 Tutorial Repos at a Glance

| # | Tutorial | Repo | Key Topic | Difficulty |
|---|----------|------|-----------|------------|
| 01 | What Is MCP? | [mcp-01-what-is-mcp](https://github.com/kishore2797/mcp-01-what-is-mcp) | Concepts, architecture | Beginner |
| 02 | Your First Server | [mcp-02-your-first-server](https://github.com/kishore2797/mcp-02-your-first-server) | Minimal FastMCP, stdio | Beginner |
| 03 | Tools | [mcp-03-tools](https://github.com/kishore2797/mcp-03-tools) | Expose and call tools | Beginner |
| 04 | Resources | [mcp-04-resources](https://github.com/kishore2797/mcp-04-resources) | URI resources, list/read | Beginner |
| 05 | Prompts | [mcp-05-prompts](https://github.com/kishore2797/mcp-05-prompts) | Prompt templates | Beginner |
| 06 | Transports | [mcp-06-transports](https://github.com/kishore2797/mcp-06-transports) | stdio, SSE, Streamable HTTP | Intermediate |
| 07 | MCP Client | [mcp-07-mcp-client](https://github.com/kishore2797/mcp-07-mcp-client) | Python client | Intermediate |
| 08 | Production MCP | [mcp-08-production-mcp](https://github.com/kishore2797/mcp-08-production-mcp) | Security, deployment | Intermediate |

---

## ❓ FAQ

**Q: Do I need Cursor or Claude to use MCP?**  
A: No. You can run the example in each repo and use the [MCP Inspector](https://github.com/modelcontextprotocol/inspector) to explore servers. Cursor and Claude Desktop are optional hosts.

**Q: Can I use another language?**  
A: Yes. The protocol is JSON-RPC. There are [TypeScript](https://github.com/modelcontextprotocol/typescript-sdk) and other SDKs. This series uses the [Python SDK](https://github.com/modelcontextprotocol/python-sdk).

**Q: Where is the official spec?**  
A: [modelcontextprotocol.io/specification](https://modelcontextprotocol.io/specification).

**Q: How does MCP relate to RAG?**  
A: RAG is about *how* you get context for an LLM. MCP is about *standardizing* how that context (and tools) are exposed. You can build an MCP server that exposes a RAG API as tools or resources.

---

## 📚 References

| Resource | Link |
|----------|------|
| MCP specification | [modelcontextprotocol.io/specification](https://modelcontextprotocol.io/specification) |
| MCP Python SDK | [github.com/modelcontextprotocol/python-sdk](https://github.com/modelcontextprotocol/python-sdk) |
| MCP Inspector | [github.com/modelcontextprotocol/inspector](https://github.com/modelcontextprotocol/inspector) |
| MCP docs | [modelcontextprotocol.io/docs](https://modelcontextprotocol.io/docs) |

---

<p align="center">
  <strong>Built for developers who want to master the Model Context Protocol</strong>
</p>
