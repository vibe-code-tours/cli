# Chapter 7 — Detailed Content

**Tool Landscape + Build Sprint**

**Chapter outcome**: AI ecosystem map complete + demo-ready state + discovery skill internalized

**Pre-requisite**: Chapter 6 complete. Projects deployed live. Teams have working URLs and are preparing for Demo Day (Chapter 8).

> **Aside.** The AI tool landscape changes faster than JavaScript web frameworks. The tool that didn't exist six months ago now has a Series B, a podcast, and four competitors with names that are all one vowel apart. Today's goal isn't to learn every tool -- it's to stop panicking when a new one launches on Tuesday.

---

# SESSION 1 — Third-party Tools Landscape

**Duration**: 2 hours (120 min)
**Energy goal**: Expansion. "Claude Code is one option, the ecosystem is bigger — and I know how to navigate it."

---

## Block A — Recap + Landscape Framing (15 min)

**Tier**: B (awareness shift)
**Outcome**: Students understand why this chapter breaks from the Claude Code focus, and feel excited rather than overwhelmed.

### Pre-block state

Students have spent six chapters deep in Claude Code. They're comfortable with it. They may assume it's the only serious AI coding tool, or they may be curious about alternatives they've seen mentioned. Projects are deployed — energy is high but Demo Day pressure is starting.

### Talking points

**Chapter 6 deploy gallery (5 min)**
- Quick round: each team shares their live URL. 30 seconds per team.
- Celebrate it: "You have live software. Built with AI. That's real."
- Role rotation check — confirm final rotation is in place.

**The landscape pivot (10 min)**
- "Chapters 1-6 were Claude Code-centric. That was intentional — depth over breadth."
- "But here's the honest truth: Claude Code isn't always the right tool."
- "Today we zoom out. The AI coding landscape is wide, changing fast, and you need a map."
- Frame the session: "By the end of today, you'll have a comparison framework and a discovery skill that outlasts any specific tool."
- "This is awareness, not switching. You don't need to learn all these tools — you need to know they exist and when they matter."

### Transition

"Let's start with the tool closest to what you know — but built into an IDE instead of a terminal."

> **Aside.** Some developers think in terminals. Some think in tabs. The terminal people will tell you the GUI people aren't serious; the GUI people will quietly out-ship them while clicking. Neither camp is right, which is the entire point of today.

---

## Block B — Cursor vs Claude Code (20 min)

**Tier**: B (awareness) + C (live demo)
**Outcome**: Students understand the IDE-first vs CLI-first distinction and can articulate when each approach fits.

### Pre-block state

Students know Claude Code deeply. They may have heard of Cursor but haven't used it. The comparison against their known tool makes new information stick.

### Talking points

**Cursor concept + history (7 min)**
- Cursor is a fork of VS Code with AI deeply integrated — not an extension, the editor itself.
- It's IDE-first: inline completions, chat panel, multi-file editing, all inside a visual editor.
- Founded 2022, grew fast because many developers think visually and prefer GUI workflows.
- Key difference from Claude Code: Cursor keeps you in the editor. Claude Code keeps you in the terminal.
- Neither is "better" — they're different workflows for different people and situations.

**Live comparison demo (8 min)**

Same task, two tools. Use something concrete — e.g., "add a /health endpoint to an Express server."

Demo A — Claude Code (3 min):
1. Open terminal, navigate to project
2. `claude` — "Add a /health endpoint to this Express server that returns { status: 'ok', timestamp: Date.now() }"
3. Show Claude Code reading the project, finding the right file, making the edit
4. "Notice: terminal-first, I describe what I want, it reads and edits"

Demo B — Cursor (5 min):
1. Open the same project in Cursor
2. Select the route file, hit Cmd+K (inline edit)
3. Type the same instruction
4. Show the inline diff — green/red showing proposed changes
5. Accept the change
6. Show Tab completion working as you type nearby code
7. "Notice: visual, inline, I see the diff before accepting"

**Discussion (5 min)**
- IDE-first (Cursor, Windsurf): see diffs visually, work across files in tabs, mouse-friendly
- CLI-first (Claude Code, Aider, OpenCode): keyboard-driven, scriptable, ssh-friendly, lighter
- Cost: Cursor has a subscription model. Claude Code uses API credits. Different economics.
- Multi-language demo note: show a Python Flask equivalent if time allows, or mention it — "Same pattern works in Python, just different framework."
- "For this Tour, we went deep on CLI-first. Many professional developers use both."

### Transition

"Cursor and Claude Code build on existing code. But what if you want to generate a whole UI from a description? That's a different category."

> **Aside.** UI generators will confidently invent components, props, and entire design systems that do not exist. The output looks gorgeous, compiles cleanly, and quietly imports a library nobody has ever published. Trust nothing the AI is too proud of -- especially the imports.

---

## Block C — UI-First Generation Tour (20 min)

**Tier**: B (awareness) + C (live demo)
**Outcome**: Students know what UI-first generation tools are, when they're useful, and how they complement Claude Code.

### Pre-block state

Students build features iteratively with Claude Code. The idea of "describe a UI, get a working page" may feel like magic or like cheating. Ground it practically.

### Talking points

**Category intro (5 min)**
- UI-first generation tools: you describe a UI, the tool generates a working frontend.
- Three major players: v0 (Vercel), Lovable, Bolt.
- They don't replace Claude Code — they're for a specific use case: rapid UI prototyping.
- Think of them as "sketch to code" tools.

**Live demos (15 min, 5 min each)**

Use the same prompt for all three to make comparison fair. Example prompt: "A dashboard showing 3 stat cards (users, revenue, orders) with a line chart below."

Demo 1 — v0 (Vercel):
1. Go to v0.dev
2. Paste the prompt
3. Show the generated UI — usually React + Tailwind
4. "v0 generates React components. Clean code, good defaults. Best if you're already in the Vercel/Next.js ecosystem."

Demo 2 — Lovable:
1. Go to lovable.dev
2. Same prompt
3. Show the output
4. "Lovable generates full apps — not just UI. It handles routing, state, even basic backends. More ambitious scope."

Demo 3 — Bolt:
1. Go to bolt.new
2. Same prompt
3. Show the output
4. "Bolt runs in the browser — no local setup. Good for quick prototypes and sharing."

**Compare outputs side-by-side (2 min within the above)**
- Quality varies. Speed varies. Ecosystem lock-in varies.
- "The prompt was identical. The outputs are different. This is why you need judgment."

**When UI-first is right**:
- Prototype fast — show a stakeholder something visual in minutes
- Designer + AI collaboration — visual output is the shared language
- No complex backend logic — these tools are frontend-focused

**Combining with Claude Code**:
- Common pattern: v0 or Lovable for UI scaffold, then Claude Code for backend logic, API wiring, database
- "Generate the look, build the brains" — a real workflow

### Transition

"Those tools generate. But there's another category — tools that assist while *you* type. Inline completion."

---

## Block D — GitHub Copilot (10 min)

**Tier**: B (awareness)
**Outcome**: Students understand inline completion as a category and how Copilot fits alongside Claude Code.

### Pre-block state

Some students have heard of Copilot — it was the first mainstream AI coding tool. They may think it's the same as Claude Code. Clarify the category.

### Talking points

**Inline completion category (3 min)**
- Copilot doesn't generate on command — it suggests as you type.
- Like autocomplete on your phone, but for code. It reads context and predicts the next few lines.
- Tab to accept, keep typing to ignore.

**Copilot vs Claude Code workflow (3 min)**
- Claude Code: you ask for something, it builds it. Conversational. Project-wide.
- Copilot: you start typing, it finishes your thought. Line-by-line. File-scoped.
- "They're not competing — they're different granularities."
- You can run Copilot in VS Code while using Claude Code in the terminal. They coexist.

**Brief demo (2 min)**
- Show a short clip or screenshot of Copilot suggesting a function body as you type the signature.
- If live: open VS Code with Copilot, type a function signature, show the ghost text suggestion.

**Subscription model (2 min)**
- Copilot: monthly subscription (individual or business tier).
- Free tier available for students, open source maintainers.
- Claude Code: pay-per-use API credits.
- "Different pricing models for different usage patterns."

### Transition

"We've seen CLI tools, IDE tools, UI generators, inline completion. But what about plain chat — is it still relevant?"

---

## Block E — Chat — Still Relevant? (10 min)

**Tier**: B (awareness)
**Outcome**: Students can articulate when chat-based AI is the right tool instead of Claude Code.

### Pre-block state

Students might think chat (Claude.ai, ChatGPT) is obsolete now that they know Claude Code. Correct this — chat has a distinct role.

### Talking points

**"Is chat obsolete?" (2 min)**
- No. Chat and coding tools serve different needs.
- Chat is conversation-first. Coding tools are project-first.

**Still-relevant use cases (5 min)**
- **Brainstorming**: "I have a vague idea, help me think through it." Chat's open-ended nature is the strength.
- **Architecture discussions**: "Here's my system — what are the tradeoffs?" Long-form reasoning, no file access needed.
- **Concept questions**: "Explain event-driven architecture to me." Learning, not building.
- **Quick code snippet**: "Write a regex for Myanmar phone numbers." One-off, no project context needed.
- **Debugging logic**: Paste a function, "What's wrong with this?" When the bug is in the logic, not the project.

**When Claude Code is overkill (3 min)**
- You don't need project context — use chat
- You want to think out loud — use chat
- You need a quick reference — use chat
- You're on your phone — use chat
- "Claude Code is a power tool. Chat is a pocket knife. Both belong in the kit."

### Transition

"You've seen six categories of tools now. Let's make sense of it all — and learn the skill that matters more than any one tool."

---

## Block F — Comparison Matrix + Discovery Skill (35 min)

**Tier**: C (AI-augmented exercise)
**Outcome**: Students have a comparison framework they built themselves, and a repeatable method for discovering new tools.

### Pre-block state

Students have seen many tools quickly. Information overload is possible. The exercise grounds it, and the discovery skill gives lasting value.

### Talking points

**Comparison matrix exercise (10 min)**

Teams build a collaborative matrix together. Provide the template:

| Task | Claude Code | Cursor | v0/Lovable | Copilot | Chat |
|------|-------------|--------|------------|---------|------|
| Build a feature from scratch | | | | | |
| Fix a bug in existing code | | | | | |
| Generate a UI prototype | | | | | |
| Write tests for a module | | | | | |
| Explain unfamiliar code | | | | | |

Instructions:
1. Each team fills this in — rate each cell: Best / Good / Okay / Wrong Tool
2. Use what you saw today + your Claude Code experience
3. Discuss disagreements — that's where learning happens
4. 7 min to fill, 3 min to compare across teams

**Discovery skill workshop (15 min)**

This is the block with lasting value beyond any specific tool.

- "Tools change weekly. The discovery skill is what lasts."
- The landscape moves fast: new tools launch monthly, existing tools add features weekly.
- You need a system for staying current without drowning.

Sources tour — where to watch:
- **GitHub Trending** (github.com/trending) — what developers are starring right now
- **Hacker News** (news.ycombinator.com) — tech community discussion, new launches
- **Reddit** (r/LocalLLaMA, r/ChatGPT, r/coding) — community experience reports
- **Twitter/X** — follow tool makers, AI researchers, developer advocates
- **Awesome lists** — curated GitHub repos (e.g., awesome-ai-coding-tools)
- **Newsletters** — TLDR AI, The Batch (Andrew Ng), AI Coding Weekly

Claude-augmented discovery exercise:
1. Open Claude (chat or Code)
2. Prompt: "What are the 3 most notable AI coding tools or updates released in the last month? For each, tell me what it does, who it's for, and whether it competes with or complements Claude Code."
3. Discuss the results — are they accurate? How would you verify?
4. "This is the meta-skill: use AI to track AI."

> **Aside.** Asking an AI which AI tools are hot this month is a great way to discover tools that don't exist, released by companies that were never founded, with pricing pages hosted in a parallel universe. Verify everything. The confidence is free; the accuracy is not.

<!-- BURMESE-PROVERB-HOOK: a proverb about a map or guide outlasting the journey -- fits the "tools change, the discovery skill lasts" thread before the team share-out -->

**Team share-out + reflection (10 min)**
- Each team shares one insight from their matrix
- One tool they'd try next and why
- Reflection: "What surprised you today?"

### Transition

"That's the landscape. Tomorrow — heads down. Build sprint, buddy showcase, and getting demo-ready."

---

## Block G — Wrap (10 min)

**Tier**: A
**Outcome**: Students know what to prepare for Session 2 and feel energized, not overwhelmed.

### Talking points

- "Today was wide. Tomorrow is deep — focused build time with me rotating through teams."
- Session 2 preview:
  - Build sprint with 1:1 instructor consultations
  - Buddy team showcase — practice your demo with another team
  - Bonus quick tour (time-permitting): remote tools, headless Claude Code
- Homework brief (see homework section)
- "Don't try to learn all these tools this week. You have a map now. The map lasts."

---

# SESSION 2 — Build Sprint + Buddy Showcase

**Duration**: 2 hours (120 min)
**Energy goal**: Focus and momentum. "Let's get demo-ready." Calm productivity, not panic.

---

## Block A — Recap + Sprint Brief (10 min)

**Tier**: A (coordination)
**Outcome**: Teams know their sprint priorities and the session structure.

### Pre-block state

Students saw the tool landscape yesterday. Today is about their project. Demo Day is Chapter 8 — one week away. Some teams are confident, some are anxious about scope.

### Talking points

**Quick Session 1 recap (3 min)**
- "Yesterday: landscape. Today: your project."
- One question to the room: "Did anyone try a new tool since yesterday?" (Quick show of hands, 30 seconds of stories if yes.)

**Sprint goals (4 min)**
- "Demo Day = 1 week away. Today's sprint is about getting demo-ready, not feature-complete."
- Sprint priorities framework:
  1. **Core flow works**: The main user journey completes end-to-end
  2. **No broken states**: Handle errors gracefully, not perfectly
  3. **Demo path clear**: Know exactly what you'll show in 5 minutes
  4. **Polish last**: Colors, spacing, copy — only after 1-3 are solid

**Structure (3 min)**
- Build sprint: 50 min of focused work with instructor rotation
- Buddy showcase: 40 min of paired team demos
- Bonus tour: 15 min (time-permitting)
- Wrap: 5 min

### Transition

"Start building. I'll come to each team. Focus on what matters for Demo Day."

---

## Block B — Build Sprint Block 1 (50 min)

**Tier**: C (AI-powered building)
**Outcome**: Each team has made meaningful progress toward demo-readiness, with instructor guidance.

### Pre-block state

Teams have deployed projects from Chapter 6. They need to prioritize ruthlessly — Demo Day is close. Some teams want to add features; they should be steered toward polish and reliability.

### Hands-on instructions

**Team focused build with Claude (45 min active + 5 min buffer)**

Teams work independently on their projects. Claude Code is the primary tool, but teams may experiment with tools from Session 1 if useful.

**Instructor 1:1 rotation: ~15 min per team**

Visit each team for a focused consultation. Structure each visit:

1. **Demo readiness assessment (3 min)**
   - "Show me your demo path. What will you walk through in 5 minutes?"
   - Look for: clear start, clear flow, clear end.
   - Flag: dead ends, broken features, confusing navigation.

2. **Top blockers (5 min)**
   - "What's the one thing that, if fixed, makes the biggest difference?"
   - Help unblock it live — pair with Claude Code.
   - Common blockers at this stage: deployment issues, data not loading, auth edge cases.

3. **Scope reality check (3 min)**
   - "Is this achievable in the next week?"
   - If not: help cut. "What can you remove and still have a complete demo?"
   - Remind: "60% complete with insight > 100% complete without."

4. **Polish priorities (4 min)**
   - After core works: error messages, loading states, mobile responsiveness
   - "What will the audience notice in the first 10 seconds?"

**Buffer (5 min)** — float between teams, answer quick questions.

### Vibe Engineering direction signals

During rotation, watch for and name these signals:

- **"The AI keeps suggesting X"** — Claude Code patterns are data. If the AI consistently suggests a certain architecture, that's a signal worth considering.
- **"This feels wrong but works"** — trust the feeling. Code that works but feels fragile usually is. Help them articulate why.
- **"We don't understand this part"** — red flag for Demo Day. They need to explain their project. Anything they can't explain needs simplifying or cutting.
- **"Should we try [new tool from Session 1]?"** — probably not this close to Demo Day. Acknowledge the impulse, redirect: "Note it. Try it after Demo Day. Right now, ship with what you know."

> **Aside.** The classic build-sprint loop: ask Claude to fix the bug, watch Claude rewrite three working functions, watch a new bug appear that the original code didn't have, ask Claude to fix that one. Two hours later you're debugging code you've never read. The fix: smaller steps, /clear often, and remember that "trust but verify" is a workflow, not a slogan.

### Transition

"Build sprint done. Time to see what everyone else has been working on. Buddy showcase."

<!-- BURMESE-PROVERB-HOOK: a proverb about seeing yourself through another's eyes, or about a stranger noticing what the household misses -- fits the buddy showcase rhythm where peer eyes catch what the builder cannot -->

---

## Block C — Buddy Team Showcase (40 min)

**Tier**: B (peer learning)
**Outcome**: Each team has presented their project to peers, received structured feedback, and rehearsed for Demo Day.

### Pre-block state

Teams have been head-down building. They haven't seen other teams' work recently. Fresh eyes catch things the builder misses. This is also Demo Day rehearsal.

### Hands-on instructions

**Pairing**: Assign buddy pairs. With 3 teams (A, B, C), use rotational format:

- Round 1 (8 min): Team A demos to Team B. B gives feedback.
- Round 2 (8 min): Team B demos to Team C. C gives feedback.
- Round 3 (8 min): Team C demos to Team A. A gives feedback.

If using breakout rooms (online), set up concurrent sessions. If in-person, use corners of the room.

**Demo format per round (8 min)**:
- 4 min: presenting team demos their project
- 4 min: buddy team gives structured feedback

**Feedback structure** (put on screen):
- 2 wins — "Two things that work well or impressed you"
- 1 critical question — "One thing that confused you or you'd want to know more about"
- 1 improvement suggestion — "One concrete thing to improve before Demo Day"

**Instructor role during showcase**:
- Float between rooms/groups, listen but don't intervene
- Note common patterns for the debrief
- "Peer perspective > instructor perspective" — say this at the start

**Post-showcase debrief (16 min)**:
- Gather everyone
- "What did you learn from watching another team?" (3-4 responses)
- "What feedback will you act on?" (each team: one thing)
- Reflection: "How did it feel to present? What do you want to improve for Demo Day?"
- This is the Demo Day rehearsal. Name it: "You just did a mini Demo Day. The real one will feel familiar now."

### Transition

"If we have time — a quick tour of some tools you might explore on your own."

---

## Block D — Bonus Quick Tour (15 min — time-permitting)

**Tier**: B (awareness)
**Outcome**: Students have awareness of advanced workflows for post-Tour exploration.

### Pre-block state

This block is a reward for good pacing. If the session is tight, cut it entirely — the build sprint and buddy showcase are more important.

### Talking points

**Remote tools (5 min)**
- AI doesn't have to run locally. Patterns for remote/async:
  - Telegram/Slack bots that talk to Claude API — automate team workflows
  - Example: a Slack bot that summarizes daily standups, a Telegram bot for quick code questions
  - "Build the bot with Claude Code, deploy it, and it works while you sleep."

**Headless Claude Code (5 min)**
- Claude Code can run without you watching:
  - `claude -p "Run the test suite and fix any failures"` — non-interactive mode
  - CI/CD integration: Claude Code in GitHub Actions, running on every push
  - SSH into a server, run Claude Code remotely
- "This is where it gets powerful — AI working on your codebase even when you're not at the keyboard."

Node.js example — headless task runner:
```javascript
const { spawn } = require('child_process');
const child = spawn('claude', ['-p', 'List all TODO comments in this project'], {
  cwd: '/path/to/project'
});
child.stdout.on('data', (data) => console.log(data.toString()));
```

Python example — subprocess call:
```python
import subprocess
result = subprocess.run(
    ['claude', '-p', 'List all TODO comments in this project'],
    capture_output=True, text=True,
    cwd='/path/to/project'
)
print(result.stdout)
```

**Mobile AI workflow (3 min)**
- Claude.ai on mobile browser — chat interface works anywhere
- "Sketch an idea on the bus, refine it in Claude Code at your desk."
- Replit Mobile — code on a phone (awareness mention, not demo)

**"Ask Claude" meta-learning skill (2 min)**
- The skill that keeps giving after the Tour ends:
  - "Claude, I want to learn [technology]. What should I build to understand it?"
  - "Claude, explain the tradeoffs between [A] and [B] for my use case."
  - "Don't stop asking Claude just because the Tour ends. The Tour taught you *how* to ask."

### Transition

"Alright — final wrap. Demo Day is next."

---

## Block E — Wrap + Demo Day Brief (5 min)

**Tier**: A
**Outcome**: Students know exactly what to prepare for Demo Day and feel ready.

### Talking points

- "Chapter 8 is Demo Day. This is it."
- Final prep checklist:
  - 5-minute demo rehearsed (timed)
  - Recording backup recorded (screen record a practice run)
  - Demo path clear — no improvisation, know exactly what you'll show
  - Scope frozen: **no new features after today**. Polish only.
  - Minimal slides (optional — most demos don't need them)
- Role rotation: confirm final roles for Demo Day presentation
  - Who presents? Who drives the demo? Who handles Q&A?
- Homework (see section below)
- "You've gone from 'what is an LLM' to live software with a demo. That's the Tour."

---

# Chapter 7 Homework

## Mandatory (before Chapter 8)

- 5-minute team demo ready and rehearsed (timed)
- Recording backup recorded (screen record a practice run)
- Final scope frozen — no new features
- Demo path documented (who says what, who clicks what)
- Any feedback from buddy showcase addressed

## Optional

- Comparison matrix: try one more tool from Session 1 (Cursor, v0, Lovable, Bolt)
- Discovery skill: subscribe to one AI newsletter, follow 3 AI tool makers on Twitter/X
- Bonus content explore: try headless Claude Code or set up a simple Telegram bot
- Demo visuals — minimal slides if your team wants them

---

# Chapter 7 Materials Checklist

**Instructor prep before Chapter 7**:

- Cursor installed and configured with a sample project (for Demo B comparison)
- v0.dev, lovable.dev, bolt.new accounts logged in and ready
- Sample Express/Flask project for the Claude Code vs Cursor demo
- GitHub Copilot demo ready (or screenshot/recording if no subscription)
- Comparison matrix template (physical or shared doc)
- Buddy showcase feedback template on screen
- Sprint consultation notes template (one per team)
- Timer for buddy showcase rounds (8 min each)
- Recording backup of all demos (network-dependent tools are risky live)
- Chapter 6 deploy URLs collected for gallery

**Student deliverables**:

- Session 1 end: comparison matrix completed, one new discovery source identified
- Session 2 end: demo-ready project with buddy feedback incorporated
- Chapter end: 5-minute demo rehearsed and recorded

---

# Timing Summary

**Session 1** (120 min):
- A: 15 / B: 20 / C: 20 / D: 10 / E: 10 / F: 35 / G: 10

**Session 2** (120 min):
- A: 10 / B: 50 / C: 40 / D: 15 / E: 5

Session 1 is dense with demos — Block F (comparison + discovery) is the most compressible if running behind. Cut the newsletter walkthrough, keep the Claude-augmented discovery exercise. Session 2 Block D (bonus tour) is explicitly time-permitting — cut entirely if sprint or showcase runs long. Never cut the buddy showcase — it's Demo Day rehearsal.
