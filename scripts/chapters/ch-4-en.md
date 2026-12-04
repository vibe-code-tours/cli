# Chapter 4 — Detailed Content

**Context Expansion Ecosystem**

**Chapter outcome**: Context problem understood + solutions ecosystem mental map + galleries discovered + custom MCP concept introduced

**Pre-requisite**: Chapter 3 complete. Teams formed, roles assigned, project scaffolded. Students have experienced context limits during Chapter 2 Claude Code sessions.

> **Aside.** The AI doesn't forget because it's careless -- it forgets because it has the memory of a goldfish with a deadline. Today we hand it a notebook.

---

# SESSION 1 — Context Problem & Solutions Tour

**Duration**: 2 hours (120 min)
**Energy goal**: Recognition > frustration. Students should see their own pain reflected, then see the solution landscape open up.

---

## Block A — Problem Statement (20 min)

**Tier**: C (problem framing through AI)
**Outcome**: Students can name the context problem, recognize its symptoms, and see the four-category solution map.

### Pre-block state

Students have been building with Claude Code for two chapters. They've hit context limits — hallucinated APIs, repeated explanations, lost decisions, conversations that "forget" what happened 30 minutes ago. They feel the problem but haven't named it.

### Talking points

**Chapter 2 portfolio open share (5 min)**
- "Before we solve anything — let's name the problem. Show me your pain."
- Ask 2-3 students to share a moment from their Chapter 2/3 work where Claude forgot something, hallucinated, or made them repeat context.
- Common patterns that surface:
  - "I told it to use FastAPI, but it kept suggesting Express"
  - "It forgot the database schema from earlier in the conversation"
  - "It confidently used the wrong API for the library I'm using"
  - "I had to re-explain our project decisions every new session"

**The four symptoms (5 min)**
- Name them clearly:
  1. **Context overflow** — the conversation gets too long, early context drops out
  2. **Repetition** — re-explaining project decisions every session
  3. **Hallucination** — using plausible-but-wrong library APIs
  4. **Decision forgetting** — team choices lost between sessions
- "These are all the *same* root problem: the AI's context window is finite. Remember Chapter 1 — the desk analogy? Papers fall off."

**Multi-language context overflow demo (5 min)**
- Node.js example: "You're building an Express API with Prisma ORM. By the time you've discussed routes, middleware, and schema, Claude starts suggesting Sequelize instead of Prisma — it lost the early context."
- Python example: "You're building a FastAPI app with SQLAlchemy. After discussing models, routes, and auth, Claude starts writing Flask-style code — it forgot FastAPI."
- "Same problem, any language. Context overflow doesn't care what you code in."

> **Aside.** A confident AI citing an API that doesn't exist is the digital equivalent of a tour guide pointing at the wrong building with full conviction. The fix isn't a quieter guide -- it's a current map.

**The solution map (5 min)**
- Four categories of solutions — draw the mental map:
  1. **Live documentation servers** — MCP tools that fetch fresh docs on demand (Context7)
  2. **Memory systems** — tools that persist context across sessions (claude-mem)
  3. **Knowledge patterns** — manual methods for maintaining context (LLM Wiki)
  4. **Discovery ecosystems** — finding and connecting tools (MCP Galleries)
- "Today we tour all four. Session 2, you build with them."

### Transition

"The solution to all four symptoms is: get the right context to the AI at the right time. MCP is the plumbing that makes that possible. Let's understand it."

---

## Block B — MCP Basics + Install Methods (25 min)

**Tier**: B (concept) + C (install demos)
**Outcome**: Students understand MCP architecture and can install MCP servers through both available methods.

### Pre-block state

Students have heard "MCP" mentioned but don't know what it is. Some may have seen MCP servers in Claude Code's output. They need the mental model before the tools make sense.

### Talking points

**MCP mental model (5 min)**
- MCP = Model Context Protocol
- Analogy: "MCP is AI's USB port. Your computer doesn't know how to talk to every printer, camera, or keyboard — USB is the universal connector. MCP is the universal connector between AI and external tools."
- Before MCP: every tool needed a custom integration. After MCP: one standard protocol, any tool can plug in.
- "Just like USB gave us plug-and-play for hardware, MCP gives us plug-and-play for AI tools."

> **Aside.** Every "universal" standard in software starts as one of fifteen competing ones. MCP won because it actually shipped while the other fourteen were still arguing about the spec.

**Architecture — what you need to know (5 min)**
- Three concepts:
  - **Server** — a program that provides capabilities (tools, resources, prompts)
  - **Client** — the AI tool that connects to servers (Claude Code, Claude Desktop)
  - **Protocol** — the standard language they speak (you don't write this, it's built in)
- A server can provide:
  - **Tools** — actions the AI can take ("search documentation", "read a file", "query a database")
  - **Resources** — data the AI can read ("project context", "schema definitions")
- "You don't build the protocol. You install servers, connect them to your client, and the AI gains new abilities."

**Install methods (15 min)** — two demos, show both methods.

**Method 1: Plugin-style (7 min)**
- Claude Code has a built-in registry. Show the flow:
  1. In Claude Code: `/mcp` to see the MCP management interface
  2. Browse available servers
  3. Install one: demonstrate with the filesystem MCP server
  4. Show it appearing in the available tools
- "This is the easiest path — browse, install, done."

**Method 2: CLI-style (8 min)**
- For servers not in the registry, or for more control:
  1. `claude mcp add` command
  2. Demo: add the GitHub MCP server via CLI
     ```bash
     claude mcp add github -- npx -y @modelcontextprotocol/server-github
     ```
  3. Show the config that gets written
  4. Restart Claude Code, show the new tools available
- "CLI gives you more control — any server, any source."

**Language ecosystem note**
- MCP servers can be written in any language. The ecosystem is mostly:
  - Node.js/TypeScript — the largest ecosystem, official SDK
  - Python — growing fast, official SDK
- "Your team's language works. We'll see both in Block B Session 2."
- "Config file lives in your project or home directory — Chapter 5 Structure block covers where and why."

### Transition

"MCP is the plumbing. Now let's see the first tool it powers — one that kills hallucinated library APIs."

---

## Block C — Context7 Demo (15 min)

**Tier**: C
**Outcome**: Students have seen Context7 solve the hallucination problem for library documentation in real time.

### Pre-block state

Students just learned MCP. They know hallucinated APIs are a problem (Block A). They're ready to see a solution.

### Demo steps

**Problem demo (3 min)**
1. Open Claude Code without Context7
2. Ask: "Show me how to create a middleware in Next.js App Router that redirects unauthenticated users"
3. Watch Claude produce plausible-but-possibly-outdated code — it may reference old patterns or deprecated APIs
4. "See? It looks right. But is it current? With fast-moving frameworks, you can't be sure."

**Solution demo (5 min)**
1. Install Context7 (if not already): `claude mcp add context7 -- npx -y @upstash/context7-mcp@latest`
2. Ask the same question, but add: "use context7 to check the current Next.js documentation"
3. Show Claude now fetching live documentation through Context7
4. Compare: the response references actual current API, not training-data patterns
5. "Same question. Now it's grounded in real, current documentation."

**Multi-language examples (4 min)**
- Next.js example (just did it)
- FastAPI example: "Show me how to add dependency injection for database sessions in FastAPI — use context7"
- "Any library, any framework. If Context7 has it indexed, you get current docs."

**When useful (2 min)**
- Fast-moving frameworks: Next.js, React, FastAPI, anything with frequent releases
- Recently released libraries: anything your training data might not cover
- Version-specific behavior: "How does this work in v14 specifically?"
- "Not useful for stable, well-known patterns. You don't need Context7 for basic Python — Claude knows that cold."

**Setup note (1 min)**
- NPM-based, easy install
- Works with Claude Code and Claude Desktop
- "You'll have time to try this in Block F."

### Transition

"Context7 fixes the 'wrong API' problem. But what about the 'forgot our conversation' problem? That's memory."

<!-- BURMESE-PROVERB-HOOK: a proverb about asking the right person or checking the source before acting -- fits the Context7 "read live docs, don't guess" lesson before moving into memory -->

---

## Block D — claude-mem Demo (15 min)

**Tier**: C
**Outcome**: Students understand how memory persistence works across sessions and have seen claude-mem in action.

### Pre-block state

Students have experienced context loss between sessions — re-explaining project structure, decisions, preferences every time. They want continuity.

### Talking points

**Problem demo (3 min)**
- "You finished a 2-hour Claude Code session. Great progress. Next day, you start a new session."
- Show starting a fresh Claude Code session — it knows nothing about your project beyond what's in the files.
- "Every session starts from zero. Your decisions, your preferences, your architecture choices — gone."

**claude-mem intro (4 min)**
- claude-mem is a memory system for Claude Code
- What it does:
  - **Auto-captures** important context during your session (decisions, preferences, patterns)
  - **Compresses** it into a persistent memory store
  - **Injects** relevant context into new sessions automatically
- "Think of it as notes that Claude takes for itself, so you don't have to repeat yourself."

> **Aside.** Explaining your stack to a fresh Claude session every morning is the developer version of telling your coffee order to a new barista every single day. claude-mem is the barista finally writing it down.

### Demo steps

**Live demo walkthrough (5 min)**
1. Show a session with claude-mem active
2. Make some decisions: "We're using PostgreSQL, not MySQL. Our API uses snake_case."
3. End the session
4. Start a new session in the same project
5. Show that Claude now remembers: ask it about the database choice — it knows
6. "No re-explanation. It remembered because claude-mem persisted that context."

**When useful (2 min)**
- Multi-day projects — context that spans sessions
- Team projects — shared decisions that everyone's Claude should know
- Context switching — jumping between multiple projects
- Long-running architecture discussions — decisions made in week 1 still matter in week 4

**Setup overview (1 min)**
- Plugin-based installation
- Slightly more setup than Context7 — involves configuration
- "Setup details in the commands reference. Try it in Block F or as homework."

### Transition

"Tools for live docs, tools for memory. But there's a simpler approach that costs nothing and needs no installation — the LLM Wiki."

---

## Block E — LLM Wiki Pattern (10 min)

**Tier**: C (methodology)
**Outcome**: Students understand the LLM Wiki pattern and can start one immediately with zero tooling.

### Pre-block state

Students have seen two MCP-based solutions. Some may feel overwhelmed by tools. The LLM Wiki is the antidote — it's just markdown files.

### Talking points

**Pattern intro (3 min)**
- Credit: Andrej Karpathy's approach (share the gist link)
- "This isn't a tool. It's a pattern. A methodology."
- The idea: maintain a folder of markdown files that capture your project's important context — then tell Claude to read them.

**What goes in the wiki (3 min)**
- Project decisions: "We chose PostgreSQL because X. We use snake_case for APIs."
- Learnings: "FastAPI dependency injection requires this pattern."
- Architecture: "The app has three layers: API, service, repository."
- Code patterns: "Our standard error response looks like this."
- Concepts: domain-specific knowledge that Claude needs to understand your project.
- "Anything you've had to explain to Claude more than once — put it in the wiki."

**How to use it (2 min)**
- Create a folder: `wiki/` or `knowledge/` or `docs/context/` in your project
- Write markdown files — one per topic
- Tell Claude: "Read the files in wiki/ for project context before answering."
- Or use CLAUDE.md to point at the wiki automatically
- "That's it. Folder of markdown + Claude Code = persistent context. Obsidian is nice but optional."

> **Aside.** The most advanced context management tool ever invented is still a folder of text files you actually wrote down. Everything fancier exists because people refused to write things down.

**When useful (2 min)**
- Every project, always. This is the simplest solution.
- Works alongside MCP tools — not either/or
- Especially good for: team onboarding ("read the wiki"), architecture decisions, domain knowledge
- "This is the one approach that works even if you install nothing. Start here."

### Transition

"You've seen four approaches. Tools fetch docs, tools remember sessions, patterns capture knowledge, and galleries help you discover more. Let's use the remaining time to explore what interests you."

---

## Block F — Try What's Interesting (15 min)

**Tier**: C
**Outcome**: Students have self-selected what to explore and optionally started trying something.

### Pre-block state

Students have seen Context7, claude-mem, and the LLM Wiki pattern. They're at the "now what?" moment. Some are excited to try something; others are processing.

### Talking points

**Quick recap (3 min)**
- Flash the four-category map:
  1. Context7 — live docs, kills hallucinated APIs
  2. claude-mem — memory persistence across sessions
  3. LLM Wiki — markdown knowledge folder, zero tools needed
  4. MCP Galleries — discovery (Session 2 deep dive)
- "You don't need all of these. Pick what solves *your* current problem."

**Informal discussion (5 min)**
- "What resonated? What do you want to try first?"
- Let students discuss freely — in chat or voice
- Watch for patterns: beginners often drawn to LLM Wiki (simplest), experienced devs to Context7 (most powerful)

**Optional try (7 min)**
- Students can start installing/setting up one tool
- No forced commitment — this is exploration
- Instructor circulates, helps with setup questions
- "Don't stress about getting it working perfectly. The homework is to try in your own time. Right now, just start."

### Transition

"That's Session 1. You've mapped the context expansion ecosystem. Session 2 — we tour the MCP galleries, look at custom MCPs, and you build with your team."

---

# SESSION 2 — Team Build + Custom MCP + Galleries

**Duration**: 2 hours (120 min)
**Energy goal**: Discovery + building. Students should feel the ecosystem is large and navigable, then spend focused time building.

---

## Block A — Recap + Galleries Tour (20 min)

**Tier**: B (discovery skill)
**Outcome**: Students can navigate MCP galleries and use Claude to discover tools.

### Pre-block state

Students explored tools from Session 1 during the week. Some installed something; some didn't. They're ready for the broader ecosystem view.

### Talking points

**Session 1 tool exploration update (5 min)**
- Quick round: "Who tried something? What happened?"
- 2-3 volunteers share — what they tried, what worked, what didn't
- Normalize: "If you didn't get to it, that's fine. You'll have time today."

**MCP Galleries & Collectors intro (10 min)**
- "MCP has an ecosystem — hundreds of servers for different purposes. Here's how to find them."
- The galleries:
  - **Anthropic MCP Registry** — official, curated, highest trust
    - Also: AWS, GCP, GitHub, Postgres, MongoDB, Supabase official servers
  - **awesome-mcp-servers** — community GitHub repo, massive list, categorized
  - **Smithery** — web-based gallery with install buttons and reviews
  - **PulseMCP** — tracks what's new, trending, recently updated
- "Four places to look. Official first for trust, community for breadth."
- Navigation pattern: "Don't browse randomly. Start with your need — 'I need database tools' — then search."
- Preview: "This pattern extends beyond MCP servers. Skills, Agents, Prompts — all have galleries. We'll see those in Chapter 5."

**AI-augmented discovery demo (5 min)**
1. In Claude Code with GitHub MCP or web access:
2. Ask: "Browse awesome-mcp-servers on GitHub. What MCP servers are available for web scraping?"
3. Show Claude fetching the repo, reading categories, summarizing options
4. Claude recommends 2-3 options with reasoning
5. "This is the discovery workflow: tell Claude what you need, let it search, you evaluate."

### Transition

"You can find tools. Now — what if no tool exists for what you need? Let's look at building one."

---

## Block B — Custom MCP Concept (20 min)

**Tier**: C (concept tour, no live coding)
**Outcome**: Students understand MCP server structure and see that building one is within reach.

### Pre-block state

Students have used MCP servers. They don't know what's inside one. Some may think it's complex. The goal is demystification — "you could build this."

### Talking points

**MCP server structure overview (5 min)**
- A server is a program that:
  1. Declares what tools/resources it provides
  2. Handles requests from the AI client
  3. Returns results
- "That's it. Declare, handle, return. The protocol handles the rest."
- Architecture diagram: Client (Claude Code) ↔ Protocol ↔ Server (your code) ↔ External Service

**Example walkthrough — "Myanmar Calendar" MCP (10 min)**

"Let's walk through a real example. Imagine you want Claude to know Myanmar calendar dates — what year it is in the Myanmar calendar, what day is Thingyan, what moon phase it is."

**Python example** — show code structure (read-through, not live coding):
```python
# myanmar_calendar_mcp/server.py
from mcp.server import Server
from mcp.types import Tool, TextContent

server = Server("myanmar-calendar")

@server.list_tools()
async def list_tools():
    return [
        Tool(
            name="get_myanmar_date",
            description="Convert a Gregorian date to Myanmar calendar date",
            inputSchema={
                "type": "object",
                "properties": {
                    "date": {"type": "string", "description": "Date in YYYY-MM-DD format"}
                },
                "required": ["date"]
            }
        )
    ]

@server.call_tool()
async def call_tool(name: str, arguments: dict):
    if name == "get_myanmar_date":
        # Conversion logic here
        result = convert_to_myanmar(arguments["date"])
        return [TextContent(type="text", text=result)]
```

**TypeScript example** — same server, different language:
```typescript
// myanmar-calendar-mcp/src/index.ts
import { Server } from "@modelcontextprotocol/sdk/server/index.js";
import { ListToolsRequestSchema, CallToolRequestSchema } from "@modelcontextprotocol/sdk/types.js";

const server = new Server({ name: "myanmar-calendar", version: "1.0.0" }, {
  capabilities: { tools: {} }
});

server.setRequestHandler(ListToolsRequestSchema, async () => ({
  tools: [{
    name: "get_myanmar_date",
    description: "Convert a Gregorian date to Myanmar calendar date",
    inputSchema: {
      type: "object",
      properties: {
        date: { type: "string", description: "Date in YYYY-MM-DD format" }
      },
      required: ["date"]
    }
  }]
}));

server.setRequestHandler(CallToolRequestSchema, async (request) => {
  if (request.params.name === "get_myanmar_date") {
    const result = convertToMyanmar(request.params.arguments.date);
    return { content: [{ type: "text", text: result }] };
  }
});
```

- "Same pattern, both languages. Declare tools, handle calls, return results."
- "Use your familiar language — the pattern is the same." (Charlie's empowerment principle)

<!-- BURMESE-PROVERB-HOOK: a proverb about building your own tools, or about a craftsman shaping what they need -- fits the "if no MCP exists for your need, build one" thread -->

**When to build (3 min)**
- Existing MCP doesn't exist for your need
- Domain-specific — your organization's internal tools, local context
- Team workflow — custom tools that encode your team's patterns
- "Most of the time, you install existing MCPs. Building is for when the ecosystem doesn't have what you need."

**Resources (2 min)**
- Official quickstart: modelcontextprotocol.io/quickstart
- Official SDKs: Python (`mcp`), TypeScript (`@modelcontextprotocol/sdk`)
- "This is homework-optional, no score. Chapter 5 Structure + Bonus Chapter extend this if you want to build one for real."

### Transition

"You've seen the ecosystem — from using tools to building them. Time for the real work. Team build session."

---

## Block C — Team Build Session (60 min)

**Tier**: C (Claude pair work, instructor facilitates)
**Outcome**: Each team has integrated at least one context tool into their project workflow and made tangible build progress.

### Pre-block state

Teams are in their Chapter 3 formation. They have a scaffolded project. They know about context tools from Session 1. Now they build.

### Talking points (brief — then teams work)

**Setup (5 min)**
- "60 minutes of focused team build time."
- Today's focus: integrate context tools into your workflow while building
- Minimum: set up a wiki folder OR install Context7 OR configure claude-mem
- Beyond that: build whatever's next on your project
- "I'll rotate through teams — 20 minutes each."

### Hands-on instructions

**Team work pattern**
- Teams work with Claude Code as primary partner
- Instructor rotates: 20 minutes per team (3 teams)
- Pattern: **instructor = facilitator, Claude = advisor, team = decision maker**

**Instructor rotation approach**
- Arrive at team, observe for 2 minutes before speaking
- Question style (not directive):
  - "What did Claude suggest for this?"
  - "Did that context tool help? How?"
  - "What's your blocker? Did you ask Claude about it?"
  - "Show me your wiki / Context7 setup / memory config."
- Focus areas per team rotation:
  - **Minutes 0-20 (Team 1)**: Context tool integration — help set up, troubleshoot
  - **Minutes 20-40 (Team 2)**: Blockers + architecture validation — check their build direction
  - **Minutes 40-60 (Team 3)**: Context tool integration + catch-up — later teams benefit from earlier patterns

**What "good" looks like at the end**
- Wiki folder with at least 2-3 decision files
- OR Context7 installed and used for one real question
- OR claude-mem configured and tested
- Plus: tangible build progress (a route, a component, a model)

### Common pitfalls (watch for)

- Teams that spend 60 minutes on tool setup without building anything — redirect: "Install one tool, then build. The tool serves the building, not the other way around."
- Teams that skip context tools entirely — nudge: "Try the wiki at minimum. It's 5 minutes and zero installation."
- Claude Code session drift — long conversations losing context mid-build. Point it out: "This is the problem we just talked about. What tool from Session 1 would help right now?"

### Transition

"Stop where you are — save your work. Time to share what happened."

---

## Block D — Share-out + Reflection (15 min)

**Tier**: B (reflection)
**Outcome**: Teams learn from each other's experience with context tools and share progress.

### Talking points

**Team share-outs (10 min, ~3-4 min per team)**
- Each team covers:
  - **Wins**: what worked, what they built
  - **Context tool feel**: which tool they tried, first impressions
  - **Surprises**: anything unexpected — positive or negative
  - **Blockers**: what's stuck, what they need help with

**Peer feedback round (5 min)**
- After all teams share: "Any suggestions for another team? Did you solve a problem they're hitting?"
- Cross-pollination: team A's Context7 insight helps team B; team C's wiki approach inspires team A
- "This is the community value — you're not isolated. Different teams discover different things."

### Transition

"Quick wrap, then homework."

---

## Block E — Wrap + Homework (5 min)

**Tier**: A
**Outcome**: Students know what's due and what's next.

### Talking points

- Chapter 5 preview: "Next chapter — project structure and conventions. CLAUDE.md deep dive, code organization, and the structure that lets context tools work well."
- Role rotation reminder: "Check your team rotation. New roles next chapter."
- Homework brief (see homework section below)

---

# Chapter 4 Homework

## Mandatory (before Chapter 5)

- Team project in working state — builds and runs
- Role rotation announced for Chapter 5

## Optional Exploration

- Browse awesome-mcp-servers — find 2-3 servers relevant to your project
- Build a custom MCP scaffold — Hello World level (see modelcontextprotocol.io/quickstart)
- Try one more context tool you didn't try in class (Context7 / claude-mem / LLM Wiki)
- Community lurk: r/ClaudeAI, r/LocalLLaMA — read 10 posts, note what people discuss

## Optional Reading

- MCP specification: modelcontextprotocol.io
- Andrej Karpathy's LLM Wiki gist
- awesome-mcp-servers GitHub repo README

---

# Chapter 4 Materials Checklist

**Instructor prep before Chapter 4**:

- Slide deck for both sessions (see `chapter-4-slides.md`)
- Context7 pre-installed and tested — have a working demo ready
- claude-mem pre-installed and tested — have a working demo ready
- LLM Wiki example folder prepared — 3-4 sample markdown files
- Recording backup of all demos (Context7, claude-mem, MCP install)
- Myanmar Calendar MCP code examples printed/ready to display (Python + TypeScript)
- MCP gallery URLs bookmarked and tested
- Team project repos accessible — check you can see all three
- Fallback: if internet is down, have screenshots of gallery pages

**Student deliverables**:

- Session 1 end: at least one context tool identified to try
- Session 2 end: at least one context tool integrated, build progress made
- Chapter end: working project state, role rotation announced

---

# Timing Summary

**Session 1** (120 min):
- A: 20 / B: 25 / C: 15 / D: 15 / E: 10 / F: 15 = 100 min
- Remaining 20 min: breaks and transitions

**Session 2** (120 min):
- A: 20 / B: 20 / C: 60 / D: 15 / E: 5 = 120 min

Session 1 has built-in buffer. Session 2 is full — if Block C runs long (common), compress Block D share-outs to 2 min per team.
