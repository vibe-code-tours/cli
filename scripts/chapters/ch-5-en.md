# Chapter 5 — Detailed Content

**Workflow + Capability + Optimization**

**Chapter outcome**: Skills/Subagents/Multi-agent/Hooks awareness + Claude Code structure understood + permission templates ready-to-copy + capability awareness (browser + programmatic SDK) + mid-point team check

**Pre-requisite**: Chapter 4 complete. Teams have working projects with context management applied. Students comfortable with CLAUDE.md, MCP servers, and the prompt-plan-build workflow. Role rotation done at least once.

> **Aside.** Every developer's editor has the same shape: 47 extensions installed, 6 actually used, 2 they remember the name of. Today we pile Skills, Subagents, and Hooks on top — with a rule: install only what you'd defend in a code review.

---

# SESSION 1 — Skills, Subagents, Methodology

**Duration**: 2 hours (120 min)
**Energy goal**: Expansion. "There's a whole ecosystem here." Students move from using Claude Code as a single tool to seeing it as an extensible platform.

---

## Block A — Recap + Skills Intro + Install (25 min)

**Tier**: C
**Outcome**: Students understand what Skills are, how they differ from MCP, and have installed at least one Skill from the gallery.

### Pre-block state

Students have finished Chapter 4's context management deep dive. They know CLAUDE.md, `.mcp.json`, and MCP servers. They've been building in teams for two chapters. They're comfortable but may not realize how much more Claude Code can do beyond what they've seen.

### Talking points

**Chapter 4 recap (5 min)**
- Quick recall: context management strategies, `/compact`, CLAUDE.md layering
- Role rotation check: "Who rotated last chapter? How did it feel?"
- Any lingering blockers from Chapter 4 homework? Quick triage.

**Skills introduction concept (5 min)**
- "Skills = packaged instructions that Claude triggers automatically."
- A Skill is a markdown file with YAML frontmatter that tells Claude *how* to do a specific task — writing docs, generating tests, designing frontends, etc.
- Skills vs MCP: **Skills are file-based instructions** (Claude reads and follows them). **MCP servers are runtime tools** (Claude calls them as functions). Different mechanisms.
- YAML frontmatter connection: "Remember markdown from Chapter 1? The `---` block at the top of a markdown file? That's YAML frontmatter — metadata. Skills use it to declare when and how they activate."
- "Think of Skills as teaching Claude a new specialty. MCP gives Claude new tools. Both extend capability, different mechanisms."

**Live demo — existing Skills trigger (5 min)**
1. Show a project with a documentation skill installed
2. Ask Claude Code: "Write documentation for this module"
3. Point out: "Claude is following the Skill's instructions — tone, format, structure. Without the Skill, it would guess."
4. Show a frontend-design skill: "Design a login form" — Claude follows the Skill's component patterns
5. "The Skill shapes *how* Claude works, not just *what* it can access."

**Skills install demo (8 min)**
1. Show the Anthropic Skills marketplace: `claude skill search`
2. Browse available Skills — filter by category
3. Install a Python skill: `claude skill add python-patterns`
4. Install a JavaScript skill: `claude skill add javascript-patterns`
5. Show both installed: `claude skill list`
6. Quick test: ask Claude a Python question, then a JavaScript question — observe the Skill influencing output
7. "Multi-language is real — install what matches your stack."

**Language freedom message (2 min)**
- "Build in your familiar language. Python, JavaScript, whatever you know. The Tour doesn't prescribe a language — it prescribes a *workflow*."
- "Skills make Claude better at *your* language, not a specific one."

### Transition

"You've installed Skills others built. Now let's look inside one — understand the anatomy."

---

## Block B — Skills in Practice (20 min)

**Tier**: C
**Outcome**: Students understand Skill anatomy (SKILL.md + YAML frontmatter + resources), know when to build custom Skills, and have installed one from a gallery.

### Pre-block state

Students have just installed their first Skills. They know what Skills do but not how they're structured inside.

### Talking points

**Anatomy: SKILL.md structure (5 min)**
- Every Skill is a directory with at minimum a `SKILL.md` file
- YAML frontmatter declares:
  - `name` — human-readable name
  - `description` — what the Skill does
  - `triggers` — when Claude should activate it (file patterns, keywords, commands)
  - `version` — for updates
- Below the frontmatter: the actual instructions in markdown
- Optional: a `resources/` folder with templates, examples, reference files the Skill can reference
- "It's just markdown with metadata. You already know both pieces."

**Example walkthrough — 1 skill in depth (5 min)**
1. Open a real Skill directory (e.g., `python-patterns`)
2. Read the SKILL.md frontmatter together — name, triggers, description
3. Read the instruction body — "See how it tells Claude: use this naming convention, follow this pattern, include these imports"
4. Show the resources folder if present — templates, examples
5. "This is how someone packaged their expertise into instructions Claude follows."

**"When to build custom" guidance (3 min)**
- Build custom when: your team has a repeated pattern Claude keeps getting wrong, your project has unique conventions, you want consistent output across team members
- Don't build custom when: a gallery Skill already covers it, the instruction is a one-off (just put it in the prompt), it's more about data access (that's MCP territory)
- "Custom Skills = team knowledge capture. Very valuable once you have patterns."

> **Aside.** A custom Skill is basically a sticky note for Claude that doesn't fall off the monitor. The team that writes one is the team that stops repeating the same correction in every pull request.

**Skill galleries (2 min)**
- Anthropic curated gallery — official, vetted
- awesome-claude-code lists on GitHub — community-maintained
- "Browse. Try. Uninstall what doesn't fit. Low commitment."

**Install one from gallery — live (5 min)**
1. Browse a gallery together
2. Let students vote on one to try (make it interactive)
3. Install it: `claude skill add [chosen-skill]`
4. Quick test to see it working
5. "Homework: browse the galleries yourself. Install 2-3 that interest you."

### Transition

"Skills teach Claude *how* to work. But what if you want Claude to delegate — hand off part of the work to a specialist? That's subagents."

---

## Block C — Subagents (15 min)

**Tier**: C
**Outcome**: Students understand the subagent concept, can distinguish Skills from subagents, and have seen one in action.

### Pre-block state

Students understand Skills as instruction packages. Now they need to understand delegation — Claude spawning specialized assistants for specific subtasks.

### Talking points

**Subagent concept (5 min)**
- A subagent is a specialized assistant that Claude Code can delegate to
- Think of it as: Claude is the project lead, subagents are specialists on the team
- Each subagent has its own instructions, its own focus, its own "personality"
- Use cases:
  - **Code reviewer subagent**: reviews your code for issues, style, security
  - **Research subagent**: investigates a library, API, or approach
  - **Testing subagent**: writes and runs tests for your code
  - **Documentation subagent**: writes docs following your team's style
- "Claude is good at everything. Subagents make it *great* at specific things by focusing."

**Skills vs Subagents distinction**
- Skills = instructions Claude follows *itself* ("how to write Python")
- Subagents = separate assistants Claude *delegates to* ("have the reviewer check this")
- Analogy: Skills are like a textbook Claude reads. Subagents are like colleagues Claude asks.

<!-- BURMESE-PROVERB-HOOK: a proverb about asking the right specialist for the right task -- fits the Skills-vs-Subagents distinction where the right tool beats general effort -->

**Live demo — simple subagent in action (5 min)**
1. Show a code-reviewer subagent configuration
2. Write some intentionally imperfect code
3. Invoke: "Review this code for issues"
4. Watch the subagent analyze and report
5. "The subagent has focused instructions — it catches things the general Claude might skip."

**Install demo + Subagent galleries (5 min)**
1. Show where subagents live: `~/.claude/agents/` or project-level `.claude/agents/`
2. Install a subagent from a gallery
3. Show the subagent's configuration — it's a markdown file with specialized instructions
4. Quick test
5. "Same ecosystem pattern — install, try, keep what works."

### Transition

"One subagent is useful. Multiple subagents working together? That's orchestration — and it's where the industry is heading."

---

## Block D — Multi-agent Orchestration (10 min)

**Tier**: C (awareness only)
**Outcome**: Students are aware that multi-agent orchestration exists, understand the concept, and know where to explore further. Not expected to implement.

### Pre-block state

Students understand individual subagents. They're ready for the conceptual leap to coordinated teams of agents.

### Talking points

**Concept (3 min)**
- "Multiple subagents working as an orchestrated team."
- Example: code reviewer + test engineer + security auditor — all analyzing the same PR
- The orchestrator (Claude Code, or a custom script) coordinates: assigns tasks, collects results, synthesizes
- "This is how AI-native development teams will work — human leads, AI specialists execute."

> **Aside.** Three AIs reviewing the same pull request sounds like the start of a joke, and sometimes the punchline is they all agreed the bug was elsewhere. The orchestrator's real job is being the adult in the room.

**Demo: same problem, 3 agents parallel (4 min)**
1. Show a piece of code
2. Launch three analyses: review, test generation, security check
3. Show results arriving in parallel
4. "Three perspectives in seconds. That's the power."

**Awareness framing (3 min)**
- "This is industry-advanced. Companies are building this now."
- "You don't need to implement this in the Tour project. But you should *know* it exists."
- Where to explore: Anthropic's multi-agent documentation, Claude Code agent orchestration patterns
- "The skills and subagents you learned today are the building blocks. Multi-agent is where they compose."

### Transition

"Individual tools are powerful. But tools become *more* powerful inside structured workflows. Let's tour three methodologies that wrap Claude Code into complete development systems."

---

## Block E — Workflow Methodology Tour (40 min)

**Tier**: C
**Outcome**: Students are aware of three structured workflow methodologies, have seen each demoed, and can choose one to explore further.

### Pre-block state

Students know individual Claude Code features (Skills, subagents, context management). They haven't seen how these compose into end-to-end development workflows.

### Talking points

**"Tools become more powerful in structured workflows" (5 min)**
- "You've learned features one by one. Methodologies combine them into repeatable workflows."
- "Think of it as: Claude Code is the instrument, methodology is the sheet music."
- These are opinionated — each has a philosophy. Awareness of all three, adopt what fits.

<!-- BURMESE-PROVERB-HOOK: a proverb about choosing one path and walking it fully versus dabbling in many -- fits the "pick one methodology and actually use it" closing message -->

**Methodology 1: Superpowers / obra (11 min)**

Concept (4 min):
- Created by obra (GitHub community)
- Philosophy: brainstorm -> plan -> implement, with strong TDD
- Workflow: describe your goal -> Claude creates a structured plan -> implement step-by-step with tests first
- Emphasis on test-driven development — red/green/refactor with Claude
- "The structured thinker's approach. Plan heavy, execute clean."

Demo (5 min):
1. Show the Superpowers workflow: describe a feature
2. Claude generates a plan with phases
3. Show the TDD cycle: test first, implement, refactor
4. "Notice the structure — it's not freeform vibe coding, it's *disciplined* vibe coding."

Install/setup (2 min):
- Show where to get it, how to install
- "Try it on your team project this week."

**Methodology 2: GSD — Get Stuff Done (11 min)**

Concept (4 min):
- Philosophy: structured planning -> phased execution -> automated verification
- Workflow: requirements -> PLAN.md files -> executor runs tasks -> SUMMARY.md captures results
- Strong on multi-file project management and state tracking
- "The project manager's approach. Plan, execute, track."

Demo (5 min):
1. Show GSD workflow: create a plan
2. Watch the executor work through tasks
3. Show state tracking and summary generation
4. "Notice — it tracks what's done, what's pending, what deviated from plan."

Install/setup (2 min):
- Where to get it, configuration
- "Good for larger project phases where tracking matters."

**Methodology 3: PAL MCP — Multi-model Orchestration (11 min)**

Concept (4 min):
- Philosophy: different AI models have different strengths — use the right one for each task
- Workflow: Claude Code as primary, with Gemini and GPT accessible via MCP for specific tasks
- Use cases: Claude for code generation, Gemini for research/context, GPT for specific formats
- "The multi-model thinker's approach. Best tool for each job."

Demo (5 min):
1. Show PAL MCP setup: multiple models configured
2. Ask a question that routes to different models
3. Compare outputs — "Same question, different strengths"
4. "This requires accounts on multiple platforms — awareness now, experiment later."

Install/setup (2 min):
- Requirements: API keys for multiple models
- Setup overview
- "Homework option — if you have accounts on other platforms."

**Instructor's opinionated highlight (2 min)**
- Be honest about which methodology you actually use and why
- "I use [X] because [reason]. But I started with [Y]. Try all three, adopt what fits your brain."
- "The best methodology is the one you actually use consistently."

> **Aside.** Methodology adoption follows the gym membership curve: heroic week one, sheepish week three, quietly forgotten by week six. The one you keep using is the one whose first step takes less effort than skipping it.

### Transition

"That's Session 1 — Skills, subagents, orchestration, and workflow methodologies. Session 2 we go structural: how Claude Code itself is organized, browser capabilities, the SDK, and your mid-point team check."

---

## Block F — Wrap (5 min)

**Tier**: A
**Outcome**: Students know what's coming in Session 2 and have homework direction.

### Talking points

- Quick recap: Skills (instruction packages), Subagents (delegated specialists), Multi-agent (orchestrated teams), Methodologies (structured workflows)
- Session 2 preview: "We look under the hood — Claude Code's file structure, permissions in depth, browser automation, the SDK, and your team mid-point check."
- "This week: browse Skills and Subagent galleries. Install 2-3 that interest you. Try one methodology on your project."

---

# SESSION 2 — Structure + Capability + Optimization + Mid-point

**Duration**: 2 hours (120 min)
**Energy goal**: Mastery deepening + team accountability. Students go from using Claude Code to understanding its internals, then face their team's mid-point reality check.

---

## Block A — Claude Code Structure (30 min)

**Tier**: A/B (foundational)
**Outcome**: Students understand the Claude Code file hierarchy, know where every configuration lives, and can navigate settings confidently.

### Pre-block state

Students have been using Claude Code for 4 chapters. They've edited CLAUDE.md, installed MCP servers, added Skills. But they may not have a mental map of how it all fits together structurally.

### Talking points

**Folder hierarchy walkthrough (10 min)**

Draw this on screen or whiteboard — the complete map:

```
~/.claude/                          # Global config (applies everywhere)
├── settings.json                   # Global settings
├── CLAUDE.md                       # Global instructions
├── skills/                         # Global Skills
├── agents/                         # Global Subagents
├── commands/                       # Custom slash commands
├── plugins/                        # Plugins
├── hooks/                          # Global hooks
└── mcp.json                        # Global MCP servers

<project>/
├── .claude/                        # Project-level config
│   ├── settings.json               # Project settings
│   ├── settings.local.json         # Local overrides (gitignored)
│   └── CLAUDE.md                   # Project instructions
├── CLAUDE.md                       # Root project instructions
└── .mcp.json                       # Project MCP servers
```

Key points:
- **Global** (`~/.claude/`): applies to every project. Your personal preferences.
- **Project** (`.claude/` + root): applies to this project only. Shared with team via git.
- **Local** (`settings.local.json`): your overrides, gitignored. API keys, personal paths.
- **Precedence**: project > local > global. Project-level wins when there's a conflict.
- "This is why CLAUDE.md in your project overrides your global one — intentional."

**Settings.json structure (10 min)**

Walk through a real `settings.json`:
```json
{
  "permissions": {
    "allow": ["Read", "WebFetch"],
    "deny": ["Bash(rm -rf *)"],
    "ask": ["Write", "Bash"]
  },
  "model": "claude-sonnet-4-5-20250929",
  "maxTokens": 16000,
  "env": {
    "CUSTOM_VAR": "value"
  }
}
```

- Permissions section: allow/deny/ask — the three lists
- Model selection: which Claude model to use
- Environment variables: inject into Claude's context
- Where each installed tool lives:
  - Skills: `~/.claude/skills/` or `.claude/skills/`
  - MCP servers: `~/.claude/mcp.json` or `.mcp.json`
  - Hooks: `~/.claude/hooks/` or `.claude/hooks/`
- Common edits students will make: adding permissions, changing model, adding env vars

**Custom Permission Templates (10 min)**

Four modes recap from Chapter 2:
1. **`default`** — asks for everything (reads-only auto-runs)
2. **`acceptEdits`** — auto-approves file edits, still asks for shell commands
3. **`plan`** — reads only, proposes a plan first; nothing executes until you approve the whole plan
4. **`bypassPermissions`** — everything auto-runs, no checks (containers/isolated only — "YOLO")

Custom templates — fine-grained control:
```json
{
  "permissions": {
    "allow": [
      "Read",
      "Write(*.md)",
      "Bash(npm test)",
      "Bash(npm run lint)",
      "WebFetch"
    ],
    "deny": [
      "Bash(rm *)",
      "Bash(sudo *)",
      "Write(.env*)"
    ],
    "ask": [
      "Write(*.ts)",
      "Write(*.py)",
      "Bash"
    ]
  }
}
```

Ready-to-copy template gallery — present 3-4 use cases:

**Template 1: Read-only Contributor**
```json
{
  "permissions": {
    "allow": ["Read", "WebFetch"],
    "deny": ["Write", "Bash"],
    "ask": []
  }
}
```
Use case: code review, learning codebases, auditing.

**Template 2: Rapid Prototyping with Safety Rails**
```json
{
  "permissions": {
    "allow": ["Read", "Write", "WebFetch", "Bash(npm *)"],
    "deny": ["Bash(rm *)", "Bash(sudo *)", "Write(.env*)"],
    "ask": ["Bash"]
  }
}
```
Use case: hackathons, explorations, when you want speed with guardrails.

**Template 3: Team Project (recommended for Tour teams)**
```json
{
  "permissions": {
    "allow": ["Read", "Write(src/**)", "Write(*.md)", "Bash(npm test)", "Bash(npm run *)"],
    "deny": ["Write(.env*)", "Bash(sudo *)", "Bash(rm -rf *)"],
    "ask": ["Write(*.json)", "Bash"]
  }
}
```
Use case: the Tour team project — productive but safe.

> **Aside.** `Bash(rm -rf *)` is in the deny list because somewhere in software history, every senior engineer has a quiet story they don't tell at parties. Permission templates exist so the next story doesn't have your name on it.

### Hands-on instructions

Each student picks a template (or customizes one):
1. Open project-level `settings.json` (or create it)
2. Paste the chosen permission template
3. Test it: try an allowed action, try a denied action, try an "ask" action
4. "You now have fine-grained control over what Claude can do in your project."

### Transition

"You understand the structure. Now — Claude Code isn't the only surface. Let's see what else Claude can do."

---

## Block B — Capability Tour: Browser + Programmatic (15 min)

**Tier**: B (awareness only) + C (SDK demo)
**Outcome**: Students know Claude can control browsers (Playwright MCP), know the Claude API/SDK exists for programmatic access, and understand the "many surfaces" framing.

### Pre-block state

Students think of Claude as "the thing in my terminal." They haven't considered browser automation or programmatic API access.

### Talking points

**Playwright MCP demo (5 min)**
1. Show Playwright MCP configuration in `.mcp.json`
2. Ask Claude: "Open the Anthropic docs page and find the API reference"
3. Watch Claude control a browser — navigate, click, extract
4. Use cases: automated testing, web scraping, form filling, screenshot verification
5. "Claude can see and interact with web pages. This is Playwright MCP — browser automation."

**Chrome DevTools MCP mention (2 min)**
- "Similar capability — real Chrome control instead of headless Playwright"
- Better for debugging, inspecting live pages
- "Homework optional — set it up, try it."
- Don't demo — just mention. Keep time tight.

**Claude API + SDK awareness (5 min)**

This is awareness-only. Students aren't expected to build with the SDK in class.

- "Claude isn't only interactive — you can call it from your own code."
- "Same model, programmable."

Python SDK demo (2 min):
```python
import anthropic

client = anthropic.Anthropic()

message = client.messages.create(
    model="claude-sonnet-4-5-20250929",
    max_tokens=1024,
    messages=[
        {"role": "user", "content": "Explain recursion in one sentence."}
    ]
)
print(message.content[0].text)
```
- "5 lines. One API call. Same Claude."
- Install: `pip install anthropic`

Node.js SDK demo (2 min):
```javascript
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

const message = await client.messages.create({
  model: "claude-sonnet-4-5-20250929",
  max_tokens: 1024,
  messages: [
    { role: "user", content: "Explain recursion in one sentence." }
  ],
});
console.log(message.content[0].text);
```
- "Same call, same model, different language."
- Install: `npm install @anthropic-ai/sdk`

Use cases: custom scripts, automations, AI features in your own apps, batch processing, chatbots.

- "This is the door from 'using AI tools' to 'building AI-powered things.' Awareness now — explore later."

**"AI's many surfaces" framing (3 min)**
- Claude Code = interactive CLI (what you've been using)
- Claude API/SDK = programmatic (code calls Claude)
- Claude Desktop/web = chat (quick questions)
- "Same model underneath. Different surfaces for different tasks. Pick the right one."
- Connect back: "In the Tour, Claude Code is our primary surface. But knowing the others exist expands what you can imagine building."

### Transition

"We've looked at Claude's surfaces. Now let's go deeper on one feature that makes Claude Code truly customizable — hooks."

---

## Block C — Hooks Proper Coverage (15 min)

**Tier**: C
**Outcome**: Students understand hooks as lifecycle events, have seen a working hook, and know common use cases.

### Pre-block state

Students may have heard "hooks" mentioned in earlier chapters. Now they get the proper explanation — what they are, how they work, what they're for.

### Talking points

**Hooks concept (5 min)**
- Hooks are scripts that run at specific lifecycle events in Claude Code
- Six lifecycle events:
  - **PreToolUse** — before Claude executes a tool (validate, block, modify)
  - **PostToolUse** — after a tool executes (format, check, log)
  - **SessionStart** — when a session begins (load context, run checks)
  - **UserPromptSubmit** — when user sends a prompt (validate, augment)
  - **Notification** — when Claude sends a notification
  - **Stop** — when the session ends (final checks, cleanup)
- "Hooks let you inject your own logic into Claude's workflow. Automation *around* the AI."
- Configuration lives in `~/.claude/hooks/` (global) or `.claude/hooks/` (project)

**Live demo — simple PreToolUse hook (5 min)**

Show a hook that logs every Bash command Claude runs:

Hook configuration (`.claude/settings.json`):
```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "echo \"[$(date)] Claude running: $TOOL_INPUT\" >> .claude/command-log.txt"
          }
        ]
      }
    ]
  }
}
```

1. Show the hook configuration
2. Start a Claude session
3. Ask Claude to run a few commands
4. Show the log file being populated
5. "Every Bash command logged. You could block commands, validate inputs, trigger notifications — anything."

**Use cases discussion (5 min)**
- **Security hooks**: block editing `.env` files, prevent `rm -rf`, flag `sudo` usage
- **Quality hooks**: auto-lint after file edits, run tests before commit
- **Workflow hooks**: load project context on session start, notify team on completion
- **Logging hooks**: track what Claude does for auditing

Multi-language hooks — hooks can be written in any language:
- Bash: simplest, inline commands
- Python: `python3 my_hook.py` — for complex logic
- Node.js: `node my_hook.js` — for JavaScript teams

Hooks gallery mention:
- Community hooks exist — browse, adapt, don't reinvent
- "Homework stretch: write a custom hook for your team project."

### Transition

"Hooks automate *around* Claude. Now — let's talk about making Claude itself more efficient. Token optimization."

---

## Block D — Token Optimization (10 min)

**Tier**: C
**Outcome**: Students understand token costs matter, know `/compact` and at least one optimization tool, and will experiment in homework.

### Pre-block state

Students have been using Claude Code for several chapters. Some may have hit context limits. They understand tokens conceptually (Chapter 1) but haven't thought about optimization.

### Talking points

**Token optimization concept (3 min)**
- Tokens cost money and fill context windows
- Two optimization angles: **use fewer tokens** (compact output) and **manage context** (what's in the window)
- Chapter 4 covered context management strategies. This block covers token *efficiency* tools.
- "Think of it as: Chapter 4 was *what* goes in the context. This is *how efficiently* it goes in."

**One tool demo — Caveman or RTK (4 min)**

Pick one to demo live (instructor choice):

Option A — Caveman:
- Concept: compresses Claude's output to use fewer tokens
- Show before/after: same question, regular vs Caveman-compressed response
- "Fewer tokens = longer context = more work per session."

Option B — RTK (Rust Token Killer):
- Concept: CLI proxy that filters unnecessary output from development commands
- Show before/after: `git status` output, regular vs RTK-filtered
- "60-90% token savings on common dev operations."

**Other approach mention + gallery link (3 min)**
- If demoed Caveman, mention RTK (and vice versa)
- Other optimization patterns:
  - `/compact` — Claude's built-in context compression (they know this from Chapter 4)
  - Selective file reading — don't dump entire files when you need one function
  - Clear prompts — less clarification back-and-forth = fewer tokens
- "Both tools in homework. Try each, measure the impact on your workflow."

### Transition

"Optimization keeps your sessions long and your costs low. Now — the moment of truth. Team mid-point check."

---

## Block E — Mid-point Review (35 min)

**Tier**: B (critical checkpoint)
**Outcome**: Every team has demoed current progress, received feedback, and has a clear path for the remaining chapters.

### Pre-block state

Teams have been building for two chapters (3 and 4). Some are ahead, some are struggling. This is the accountability checkpoint — honest about where things are, supportive about what comes next.

### Talking points

**Setup (2 min)**
- "This is the mid-point. Half the Tour is done. Let's see where your projects are — honestly."
- Format: each team gets ~8 minutes to demo + discuss. Then group feedback.

**Team progress share-out (25 min — 3 teams x 8 min each)**

Each team presents:
1. **Demo current state** — show the project running, use Claude Code live during the demo
2. **What's working** — features complete, what they're proud of
3. **Top blockers** — what's stuck, what they need help with
4. **Confidence for completion** — honest assessment: will this ship by Chapter 8?

Instructor notes during each demo. Watch for:
- Teams that are behind — they need scope adjustment, not pressure
- Teams with one person doing all the work — role rotation isn't working
- Teams that are overscoped — help them cut features
- Teams that are underscoped — suggest stretch features

**Instructor + peer feedback round (10 min)**
- Each team gets 2-3 minutes of feedback
- Peers first — what impressed you? What suggestions?
- Instructor: technical suggestions, scope advice, encouragement where genuine
- "Be honest. Honest feedback now prevents Chapter 8 panic."

**Scope adjustment guidance (3 min)**
- "If you're behind — cut scope. What's the smallest version that's still useful?"
- "If you're ahead — add polish, not features. Deploy, test with a real user."
- Remind: "The project is a vehicle, not the outcome. A 60% complete project with deep learning beats a 100% project built by one person."

### Transition

"You have a clear picture. Let's wrap with homework and Chapter 6 preview."

---

## Block F — Wrap (5 min)

**Tier**: A
**Outcome**: Students know homework, Chapter 6 preview, and role rotation plan.

### Talking points

- Quick recap: Claude Code structure, permissions, browser/SDK capabilities, hooks, optimization, and the mid-point reality check
- Role rotation: announce who rotates which role for Chapter 6. Make it explicit.
- Preview: "Chapter 6 — Polish + Deployment. Your project gets demo-ready and goes live. Polish-first philosophy, Claude-driven UX polish, deploy to a real URL, security audit via AI."
- Homework: see homework section below
- "Channel open all week. Questions about anything from today — Skills, hooks, permissions, anything."

---

# Chapter 5 Homework

## Mandatory (before Chapter 6)

- Team project features "mostly working" — polish prep ready
- Role rotation announced and agreed
- Permission template applied to team project
- At least one Skill installed and tested

## Optional Exploration

- Galleries browse: Skills, Agents, MCPs — pick one from each category
- Methodology adoption: try Superpowers OR GSD on a project task
- PAL multi-model setup (if you have accounts on other AI platforms)
- Chrome DevTools MCP self-setup + try
- Caveman OR RTK install + measure token impact
- Custom Permission Template create (beyond the provided templates)

## Optional Stretch

- Custom Skill scaffold — Hello World (SKILL.md + basic instructions)
- Custom Subagent scaffold — Hello World (agent config + test)
- Custom Hook example — log or validate something in your project

---

# Chapter 5 Materials Checklist

**Instructor prep before Chapter 5**:

- Skills demo project with at least 2 Skills installed (Python + JavaScript)
- Subagent demo ready — code reviewer subagent configured and tested
- Multi-agent orchestration demo prepared (can be pre-recorded if live setup is complex)
- Three methodology demos ready: Superpowers, GSD, PAL (pre-recorded backups for each)
- Claude Code directory structure diagram (whiteboard or slide)
- Permission template gallery printed or on shared doc
- Playwright MCP configured and tested
- SDK demo files ready — both Python and Node.js, tested with current API
- Hook demo configured and tested
- Token optimization tool installed (Caveman or RTK, instructor choice)
- Mid-point review rubric: questions to ask each team, feedback framework
- Recording backup for all live demos

**Student deliverables**:

- Session 1 end: at least one Skill installed, methodology awareness
- Session 2 end: permission template applied, mid-point demo completed
- Chapter end: project features "mostly working"

---

# Timing Summary

**Session 1** (120 min):
- A: 25 / B: 20 / C: 15 / D: 10 / E: 40 / F: 5
- Buffer: 5 min (compress E methodology demos if needed)

**Session 2** (120 min):
- A: 30 / B: 15 / C: 15 / D: 10 / E: 35 / F: 5
- Buffer: 10 min (compress D optimization if mid-point needs more time)

Session 2 risk: Mid-point review (Block E) can overrun if teams have many blockers. If running long: compress Block D to 5 min (concept + link, skip live demo), give the time to Block E. The mid-point check matters more than optimization demos — optimization is homework-friendly.
