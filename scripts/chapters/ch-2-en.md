# Chapter 2 — Detailed Content

**Claude Code Deep Dive**

**Chapter outcome**: Claude Code core fluency + first real project + cost/token intuition + permission modes understood

**Pre-requisite**: Chapter 1 complete. Students have: Tour Repo PR merged, personal repo with markdown README, project ideas posted in channel.

> **Aside.** A programmer has two states: "my code doesn't work and I don't know why" and "my code works and I don't know why." Today's goal is to keep you in the first state long enough to actually learn something.

---

# SESSION 1 — Claude Code as Your Pair

**Duration**: 2 hours (122 min)
**Energy goal**: Competence over anxiety. Students go from "I've heard of Claude Code" to "I just used it."

---

## Block A — Recap + Install (20 min)

**Tier**: A (bootstrap -- AI not yet installed)
**Outcome**: Every student has `claude --version` working by end of block.

### Pre-block state

Students are returning from Chapter 1. They completed their Tour Repo PR, wrote a markdown README, and posted project ideas in the channel. They have their laptops open and terminals ready. None have Claude Code installed yet. Beginners may feel momentum from Chapter 1; experienced devs are ready to move faster. Both groups need the same install steps.

### Talking points

- Chapter 1 recap (2 min):
  - "Quick check -- hands up if your Tour Repo PR is merged." Count hands. If anyone is behind, note it and move on -- office hour will catch them up.
  - "Who submitted project ideas in the channel?" Brief acknowledgment. Ideas come back in Chapter 3 when teams form.
  - "Chapter 1 gave you the mental model -- what AI is, how it thinks, why it hallucinates. Today we go from theory to tool."
- Transition to install: "Today is the chapter we go deep. One tool, two sessions, real fluency. By the end of today, you'll have built something real with Claude Code."
- Install framing: "We're going to install Claude Code together right now. Follow along -- I'll go slowly. If you hit an error, tell your neighbor first, then raise your hand."

### Demo steps

**Step 1 -- Install Claude Code**

Every student types the command for their OS. Instructor shows on screen.

```bash
# macOS / Linux / WSL (Windows Subsystem for Linux) -- VERIFIED 2026-05-21
curl -fsSL https://claude.ai/install.sh | bash
```

```powershell
# Windows PowerShell (native, not WSL) -- VERIFIED 2026-05-21
irm https://claude.ai/install.ps1 | iex
```

> **Important -- Windows path decision:** WSL is the first-choice recommendation for Windows students. If WSL is already set up, use the `curl` command inside WSL. If WSL is not set up, use the PowerShell method above. Do NOT run the `curl` command in Windows native CMD or PowerShell without WSL -- it will not work.

**Step 2 -- Verify install**

```bash
claude --version
```

"Everyone should see a version number. If you see 'command not found,' close your terminal and reopen it -- the PATH needs to refresh."

**Step 3 -- Authentication**

Two paths exist. Explain both, then have students follow the one that applies:

- **Path A -- API key (Tour-provided credits):** "If you received an API key from me, you'll enter it when Claude Code prompts you. The key starts with `sk-ant-`. Keep it private -- treat it like a password."
- **Path B -- Claude Max/Pro subscription:** "If you have a personal Claude subscription (Max or Pro), Claude Code can use your subscription directly. It will open a browser window for you to log in."

"Most of you will use Path A -- the Tour API key. If you're on your own subscription, that works too. The experience is identical either way."

**Step 4 -- Quick smoke test**

```bash
mkdir test-install && cd test-install && claude
```

"Type 'hello' and press Enter. If Claude responds, you're good. Type `/exit` to leave. We'll come back properly in the next block."

### Common pitfalls (watch for)

- **Windows native + curl**: Student on Windows (not WSL) tries the `curl` command -- gets a cryptic error or `bash: command not found`. Redirect to the PowerShell method (`irm ... | iex`).
- **Auth confusion**: Students mix up subscription login and API key entry. If they paste an API key into the browser login, or try to log in when they should paste a key -- walk them through the correct path.
- **PATH not updated**: Install succeeds but `claude` command not found. Fix: close terminal completely, reopen, try again. On macOS/Linux, may need `source ~/.bashrc` or `source ~/.zshrc`.
- **WSL not installed**: Windows student chose WSL path but doesn't have WSL set up. Don't set up WSL mid-class -- redirect to PowerShell method. WSL setup is an office-hour task.
- **Slow internet**: Install downloads ~100 MB. On slow connections, have students pair up -- one installs while the other watches. Don't let the whole class wait for one slow download.

### Transition

"Everyone see a version number from `claude --version`? If not, your neighbor will help while I keep going. Let's look at what this thing actually is."

---

## Block B — Mental Model + Live Tool Exploration (15 min)

**Tier**: B (concept) + C (live tool)
**Outcome**: Students can name the four concepts (Session, Context, Permission, Cost) and have seen `/help`, `/usage`, `/clear` live.

### Pre-block state

Students have Claude Code installed and verified. They have never opened it for real work. They may have done the quick "hello" smoke test but that's it. The four concepts (Session, Context, Permission, Cost) are new vocabulary.

### Talking points

- Claude Code vs Claude Desktop distinction (2 min):
  - "In Chapter 1 we used Claude Desktop -- the chat interface. You type, it responds, you copy-paste code into files."
  - "Claude Code is different. It lives in your terminal, inside your project. It sees your files. It can create files, edit them, run commands -- all with your permission."
  - "Chat gives you text back. Claude Code gives you actions."
  - "From today on, Claude Code is our primary tool. We'll use it in every chapter."

- Four concepts (5 min) -- write these on screen or share slide:
  - **Session**: "A conversation with Claude Code. It starts when you type `claude`, ends when you `/exit` or close the terminal. Everything said in one session, Claude remembers. Between sessions, it starts fresh -- unless you give it memory (that's CLAUDE.md, Block E)."
  - **Context**: "What Claude can see right now. Your files, your conversation history, your project structure. The context window is limited -- when it fills up, early messages fade. Think of it as a desk: only so many papers fit."
  - **Permission**: "What Claude is allowed to do. By default, it asks before every file change and every command. You control how much freedom it gets. Block D covers the modes."
  - **Cost**: "Every message costs tokens. Input tokens (what you send) + output tokens (what Claude writes). You can check your running total anytime. We'll look at this in Block F."
  - "You don't need to memorize these now. They'll become obvious as we work."

- Live tool exploration (7 min) -- instructor demo, students follow along:
  1. Open a terminal, navigate to any project folder (use the test-install folder from Block A or any small project).
  2. Run `claude` to start a session.
  3. Run `/help`: "This is the full menu. Commands, shortcuts, everything Claude Code can do. Bookmark this mentally -- when you're lost, `/help` is your map."
  4. Run `/usage`: "This shows token usage for this session. How many tokens in, how many out, estimated cost. Older tutorials and curriculum docs say `/cost` -- that command is now `/usage`. If you see `/cost` in a tutorial, use `/usage` instead."
  5. Run `/clear`: "This clears conversation history. Your files are untouched -- only the chat resets. Useful when Claude gets confused. We'll talk about when to use this in Session 2."

### Common pitfalls (watch for)

- **Students try to type into Claude Code before it's ready**: If Claude Code is still loading or indexing the project, input may not register. Wait for the prompt indicator.
- **`/cost` generates an error**: Students who read ahead or found older tutorials will try `/cost`. Redirect: "It's `/usage` now. The docs were updated."
- **Students skip `/help`**: They want to jump to building. Encourage a 30-second scan of `/help` output -- it builds confidence that they know where to find things.

### Transition

"You've seen the controls. Now let's actually build something."

<!-- BURMESE-PROVERB-HOOK: a proverb about watching/observing carefully before acting -- fits the "watch first, then build" rhythm of Block C -->

---

## Block C — First Real Session (27 min)

**Tier**: C (whole point of class)
**Outcome**: Students have watched a complete Claude Code session -- file creation, edit approval/rejection/undo, running commands.

### Pre-block state

Students know Claude Code exists and have the four concepts named. No one has done a real task with it yet. They saw `/help`, `/usage`, `/clear` but haven't built anything. Anticipation is building -- they want to see it work for real.

### Talking points

- "You watch first. Then you try. This is the exact workflow you'll use for homework."
- "I'm going to build a simple personal profile page. You'll see every decision Claude makes -- and every decision I make about Claude's suggestions."
- "Pay attention to the approval prompts. That's where the human stays in the loop."

### Demo steps

Instructor demonstrates on screen. Students watch -- do not build in parallel yet.

1. Open terminal, navigate to a new empty folder:
   ```bash
   mkdir hello-profile && cd hello-profile && claude
   ```

2. First message to Claude: "Build a simple HTML profile page for Mg Aung. Include name, a one-line bio saying 'Developer from Yangon', and a GitHub link. Keep it clean -- no frameworks, just HTML and CSS in one file."

3. **Show the file creation approval prompt.** Pause here. Say: "Claude is asking if it can create `index.html`. This is the permission model in action. Nothing happens until I say yes."

4. Approve it. Show the file appears in the project directory. Open the file in a browser to show the rendered profile page.

5. Ask for a change: "Change the background color to `#1a1a2e` and the text color to white."

6. **Show the edit approval prompt.** Say: "Claude is showing me the diff -- what it wants to change. I can read the changes before approving." Approve it. Refresh the browser to show the updated page.

7. Ask for another change: "Add a photo placeholder with a grey circle and the text 'Photo' centered in it."

8. **This time, reject it.** Say: "Claude proposed something I don't want -- maybe the implementation isn't what I had in mind. I reject it. Watch: the file is unchanged. Rejecting is free. Do it whenever Claude's suggestion isn't right."

9. Run a command that needs approval: "Initialize this as an npm project with a serve script so I can run a local dev server."
   - Show the command approval prompt -- Claude wants to run `npm init -y` and `npm install serve`.
   - Say: "Claude wants to run shell commands. This is different from file edits -- shell commands can do anything. That's why it asks separately."
   - Approve it. Show the `package.json` created.
   - Node.js reference: "The `npm` commands you see here are Node.js package management. In a Python project, you'd see `pip install` instead. Same pattern -- Claude adapts to your project's language."

10. If time permits: demonstrate **undo** of the last accepted edit. Say: "Changed your mind after approving? You can undo. The file reverts to its previous state."

### Important instructor notes

- **Recording backup mandatory.** Network failure, API rate limit, or account issues will happen eventually. Have this exact sequence pre-recorded as a screen capture. If the live demo fails after 30 seconds of troubleshooting, switch to the recording immediately. Say: "Live demo hit a snag -- switching to the recording. Same content."
- **Pace slowly.** Students are building mental models. Every approval prompt is worth 10 seconds of narration. Don't rush through approvals -- they are the lesson.
- **Dual-language note**: The `npm` commands shown here are Node.js. When demoing in a Python project context later, `pip install` would appear instead. Both are valid -- Claude Code adapts to whatever language the project uses.

### Common pitfalls (watch for)

- **API rate limit during demo**: If Claude returns a rate limit error, switch to recording. Don't wait or retry live -- it kills momentum.
- **Student starts building alongside the demo**: Redirect: "Watch first. You'll build in the hands-on block. Right now, absorb the workflow."
- **Fast students want to skip approvals**: Redirect: "The approvals are the lesson. In 10 minutes you'll learn how to skip them safely. For now, every approval is teaching you what Claude does."
- **File doesn't render in browser**: The HTML file may need to be opened directly (`open index.html` on macOS, `xdg-open index.html` on Linux, or drag to browser). This is not a Claude Code issue -- it's a "how do I open an HTML file" issue.

### Transition

"That's the core workflow: ask, review, approve or reject, repeat. Now let's understand the controls -- how you tell Claude how much authority it has."

---

## Block D — Permission Modes + Planning Mode (25 min)

**Tier**: B (foundational understanding)
**Outcome**: Students understand the 4 primary permission modes, can switch between them, and know when to use each.

### Pre-block state

Students saw file creation and edit approvals in Block C. They have intuition about "Claude asking permission" but don't know there are formal modes. They've experienced `default` mode without knowing its name.

### Talking points

- "The approval prompts you saw in the demo? That's Claude operating in `default` mode -- it asks before every action."
- "There are four modes we'll use in class. Each is a tradeoff: speed vs safety. More autonomy for Claude means faster iteration but less human review."

**Permission modes table** -- show on screen:

| Official Name | Teaching Alias | What Auto-Runs Without Asking | Best For |
|---------------|----------------|-------------------------------|----------|
| `default` | Default | Reads only | Learning, sensitive work |
| `acceptEdits` | Auto-Accept | Reads + file edits | Iterating on code you're reviewing |
| `plan` | Plan Mode | Reads only (proposes plan first, no execution until you approve) | Exploring before changing |
| `bypassPermissions` | YOLO | Everything (no checks) | Isolated containers only |

- "Always use the official name when configuring. The teaching alias is just for our conversations."
- **Note on other modes**: "`auto` and `dontAsk` also exist in the official docs. They require Claude Max, Team, or Enterprise plans. We won't demo them today -- the four above cover everything you need for class and homework."

**How to switch modes** (show on screen):

- During a session: `Shift+Tab` cycles through: `default` -> `acceptEdits` -> `plan`
- At startup: `claude --permission-mode acceptEdits`
- In settings: `{ "permissions": { "defaultMode": "acceptEdits" } }`

### Demo steps

Each mode gets 2-3 minutes. Use the same small project from Block C or a fresh folder.

1. **`default` mode demo**: Start Claude Code (it opens in `default` by default). Ask: "Add a `<footer>` with the text 'Built with Claude Code' to index.html." Show every approval prompt -- file read, file edit. Say: "Every action asks. This is what you saw in Block C."

2. **`acceptEdits` mode demo**: Switch mode with `Shift+Tab` (or restart with `claude --permission-mode acceptEdits`). Ask the same type of task: "Change the footer text to 'Built with AI assistance'." Show: no prompt for the file edit -- it just happens. Say: "File edits are automatic now. Shell commands still ask. This is the sweet spot for iterating fast while staying safe."

3. **`plan` mode demo**: Switch to plan mode. Ask: "Add a navigation bar with links to Home, About, and Contact pages." Show: Claude proposes a plan -- what files it will create, what changes it will make -- but nothing executes. Say: "This is plan mode. Claude shows you the plan. You read it. You approve or reject the whole thing before a single file changes. Use this when you want to see the full picture first."

4. **`bypassPermissions` mode** (describe only, do NOT demo live): "This mode is what the community calls 'YOLO mode.' No prompts, no approvals, Claude does everything. Fast, but dangerous. Only use this in isolated containers -- Docker, a throwaway environment. Never on your real project. We won't demo it because the risks are real."

### Hands-on instructions

5 minutes. Students try `plan` mode on their local project.

"Open Claude Code in your project directory. Switch to `plan` mode with `Shift+Tab` (cycle until you see 'plan' indicated). Ask Claude to add one thing -- anything. A new file, a change, whatever. Don't approve the plan yet. Just read it. See what Claude proposes."

After 3 minutes: "Now approve the plan if you like it, or reject it. Either is fine -- the exercise is about reading the plan, not about the result."

### Discussion (5 min)

"When do you use which mode?" Let students propose answers. Guide toward:

- `default` when learning or on sensitive projects -- you see everything before it happens
- `acceptEdits` when iterating fast on code you understand and are reviewing
- `plan` when you want to review the full approach before anything changes
- `bypassPermissions` only in isolated environments, never on production code

### Common pitfalls (watch for)

- **Confusing `plan` mode with the `/plan` prefix command**: They do similar things but are different mechanisms. `plan` mode is a persistent setting -- every prompt gets a plan first. `/plan` is a one-shot prefix for a single prompt. Clarify if anyone asks.
- **Students find `bypassPermissions` in the UI and try it**: Redirect immediately. "Not in class. Not on your laptop's real projects. Only in containers."
- **Students search for "Auto-Accept" in the UI**: The UI shows the official name `acceptEdits`, not the teaching alias. Help them find it.
- **Students forget how to switch**: Remind: `Shift+Tab` during a session. They don't need to exit and restart.

### Transition

"Now that Claude has the right permissions, let's make sure it knows your project. That's what CLAUDE.md is for."

> **Aside.** Briefing Claude with a CLAUDE.md is like onboarding a brilliant new contractor who forgets you exist between meetings. Write it once; thank yourself every session after.

---

## Block E — CLAUDE.md (25 min)

**Tier**: C (/init draft) + B (markdown refine) -- hybrid
**Outcome**: Students have a CLAUDE.md in their project generated by `/init` and edited with at least one meaningful addition.

### Pre-block state

Students have heard "CLAUDE.md" mentioned but don't know what it does or how to create it. They have markdown skills from Chapter 1. They understand permission modes and have used Claude Code for small tasks.

### Talking points

- "CLAUDE.md is the project's memory for Claude. Every time you start a Claude Code session, it reads CLAUDE.md first -- before you type anything."
- "Without CLAUDE.md: Claude has to rediscover your project every session. With it: Claude arrives already knowing your conventions, your build commands, your preferences."
- "Think of it as briefing a new contractor before they start work. The better the brief, the less time wasted re-explaining."
- "This connects to Chapter 1 markdown skills. CLAUDE.md is a markdown file -- you already know how to write it."

### Demo steps

**Good vs bad CLAUDE.md examples** (5 min -- show both on screen):

Bad CLAUDE.md -- too vague, Claude cannot act on this:

```markdown
# Project Guidelines
- Format code properly
- Test your changes
- Keep files organized
```

"What's wrong with this? 'Format code properly' -- how? 2 spaces? 4 spaces? Tabs? Claude doesn't know. 'Test your changes' -- with what command? `npm test`? `pytest`? Claude has to guess."

Good CLAUDE.md -- specific, verifiable, Claude knows exactly what to do:

```markdown
# Code Style
- Use 2-space indentation
- Maximum line length: 100 characters
- snake_case for variables, PascalCase for classes

# Build & Test
- Run `npm test` before committing
- Build command: `npm run build`
- Test files go in `tests/` directory

# Project Context
- This is a Myanmar township directory app
- Date formatting uses Myanmar locale (my-MM)
- All user-facing text should support Unicode (Myanmar script)
```

Teaching principle -- say aloud: "Make it verifiable. 'Use 2-space indentation' -- Claude can check that. 'Format code properly' -- Claude cannot check that. If Claude can't verify it, it can't follow it."

**`/init` demo** (numbered steps):

1. Navigate to the instructor's demo project (a small multi-file project, not the student's project yet).
2. Open Claude Code: `claude`
3. Run: `/init`
4. Show the output: Claude analyzes the codebase -- file structure, languages used, build tools detected -- and generates a CLAUDE.md draft.
5. Open the generated file in the editor. Read through it on screen.
6. "What's good about this? What's missing?" -- brief class discussion (2 min). Students call out things Claude got right and things it couldn't know.
7. Demo: add one specific entry. Say: "I want to add that this project uses Myanmar locale for date formatting. Claude couldn't know that from the code alone -- it's a business requirement." Add the line and save.
8. Note: "If CLAUDE.md already exists when you run `/init`, Claude suggests improvements instead of overwriting. Your existing content is safe."

### Hands-on instructions

10 minutes. Students create their own CLAUDE.md.

"Open Claude Code in your own project directory -- the one from your homework, or the test folder from Block A. Run `/init`. Review what Claude generates. Then add one thing that's specific to your project -- something Claude couldn't know from the code alone."

Examples of what to add:
- A naming convention ("variables use camelCase")
- A build command ("run `python app.py` to start the server")
- A project context note ("this project tracks Myanmar phone number prefixes by township")

**Time-box explicitly**: "Add ONE thing. One. Done. CLAUDE.md iterates over time -- you'll add more entries as your project grows. Don't spend 15 minutes perfecting it now."

### Discussion (5 min)

"What did you add? What patterns work?" Ask 2-3 students to share. Reinforce:
- Specific beats vague
- Verifiable beats aspirational
- Short entries are fine -- one line per convention is enough

### Common pitfalls (watch for)

- **Students spend 15 minutes perfecting CLAUDE.md**: This is the most common pitfall. Enforce the time-box. "Add one thing. Done. Move on."
- **Students confuse CLAUDE.md with README.md**: "README tells humans about the project. CLAUDE.md tells Claude about the project. Different audiences, different content."
- **`/init` on an empty folder produces minimal output**: `/init` works best with at least a few files -- a package.json, some source files. If the folder is nearly empty, Claude doesn't have much to analyze. That's fine -- the student just adds more manually.
- **Students try to write CLAUDE.md from scratch without `/init`**: It works, but `/init` gives a better starting point. Encourage `/init` first, edit second.

### Transition

"You're using Claude Code, you understand permissions, you've given it memory. One last thing before break: what does this actually cost?"

---

## Block F — Cost & Token Awareness (10 min)

**Tier**: A (concept must be known)
**Outcome**: Students can check their session cost with `/usage` and have realistic expectations for small vs large projects.

### Pre-block state

Students have been using Claude Code for approximately 90 minutes across Blocks A-E. They've seen tokens mentioned in Block B but haven't checked actual costs. Some may be anxious about spending -- especially if using Tour-provided API credits with a limit.

### Talking points

- "Every message you send costs tokens. Input tokens (what you send to Claude) + output tokens (what Claude writes back) = total cost."
- "Let's see how much this session has cost so far."

- **Live demo**: run `/usage` in the current session. Show the output on screen. Walk through the numbers:
  - Input tokens: "This is everything you typed, plus all the files Claude read."
  - Output tokens: "This is everything Claude wrote -- code, explanations, all of it."
  - Estimated cost: "This is the dollar amount. For a session like ours today, it's usually pennies to a few dollars."

- **CRITICAL -- use `/usage` not `/cost`.** Say: "Older tutorials and some curriculum docs say `/cost`. That command was renamed to `/usage`. If you see `/cost` in a blog post or video, use `/usage` instead."

- Realistic cost numbers to share:
  - Small project session (50 exchanges, simple HTML/CSS): approximately $0.05--0.15
  - Medium session (100 exchanges, multi-file changes): approximately $0.15--0.50
  - Large session (complex refactor, 200+ exchanges): approximately $0.50--2.00
  - "The class API credits cover typical use. If you're approaching a limit, I'll let you know. It's not a disaster -- we manage it together."

- Anthropic console: "If you want to see your total usage across all sessions, the Anthropic console dashboard shows it. You don't need to check it now -- just know it exists."

- Cost management tips:
  - "Check `/usage` before long sessions. If you're already at high token counts, consider starting fresh."
  - "Use `/compact` when the conversation gets long. This summarizes your chat history to free up context space."
  - **`/compact` reassurance** -- say this explicitly: "When you run `/compact`, your FILES are not changed. Your code still exists. Only the conversation history gets summarized. The code is safe." This prevents the panic reaction where students think `/compact` deletes their work.

### Common pitfalls (watch for)

- **Students type `/cost`**: Error. Redirect to `/usage`. Say: "Old name, new name. `/usage` is the one."
- **Students think `/compact` deletes their code**: This fear is real and common. Repeat the reassurance: "Files untouched. Only chat history is summarized."
- **Cost anxiety**: Some students will worry about spending money, especially if they're on personal subscriptions. Normalize: "A few dollars per session is typical. That's the cost of a coffee. The value is in the learning."
- **Students forget to check `/usage`**: Make it a habit prompt: "Before you close Claude Code, run `/usage`. Make it a reflex."

### Transition

"Break time. Come back ready to write prompts. Session 2 is where the craft begins -- how you talk to Claude matters as much as what you ask it to do."

> **Aside.** Tokens are the only currency where the exchange rate is "how clearly did you think before typing." Cheap thoughts, expensive bills.

---

# SESSION 2 — Prompting + Workflow

**Duration**: 2 hours (118 min)
**Energy goal**: Flow state. Students feel like they're building, not learning.

---

## Block A — Recap + Common Issues (13 min)

**Tier**: C (problem-solving with AI)
**Outcome**: Students surface and resolve overnight issues; reconnect with session cost context.

### Pre-block state

Students return from break (or from a different day -- depending on schedule). Some have done the homework from Session 1. Some have tried Claude Code on their own and hit issues. Energy is reset -- they need a quick warm-up before diving into the craft of prompting.

### Talking points

- Session 1 recap (3 min) -- cold-call 2 students:
  - "What are the four permission modes we covered?" (Answer: `default`, `acceptEdits`, `plan`, `bypassPermissions`)
  - "What does `/init` do?" (Answer: generates a CLAUDE.md by analyzing your project)
  - "Which command shows your token usage?" (Answer: `/usage`)
  - Quick acknowledgment, correct gently if wrong. Don't re-teach -- just activate the memory.

- Common issues open share (7 min):
  - "Who ran into something between sessions? An error, a confusing behavior, something that didn't work?"
  - Collect 2-3 issues from volunteers. For each one:
    - Student describes the error or problem.
    - Instructor models the channel question pattern: "Here's how you'd ask this in the team channel -- restate the problem clearly, paste the error message, mention what you already tried."
    - "This exact pattern -- describe it clearly, include the error, try Claude first -- is what you'll use in your team from Chapter 3 on."
  - If no one volunteers: "That's fine. The patterns we'll cover today work regardless of whether you hit issues."

- Cost check (3 min):
  - "Run `/usage` right now. What does everyone see?"
  - Brief round -- ask 2-3 students to share their numbers. Normalize the range: "Anywhere from a few cents to a couple dollars is completely normal for what we've done."
  - **CRITICAL -- use `/usage` not `/cost`.**

### Common pitfalls (watch for)

- **Issues share runs long**: Cap at 7 minutes strictly. If there are unresolved issues, say: "Great question -- let's handle that in office hour. I want to get everyone into the prompting block."
- **Students haven't done homework**: Don't dwell on it. Normalize: "The patterns we cover today work regardless. You'll catch up."
- **Cost anxiety resurfaces**: Some students may have been surprised by costs during homework. Reassure: "We have credits. Use them. The point is learning, not minimizing cost."

### Transition

"You've got your recap. Now the core skill of Session 2: how you ask Claude matters as much as what you ask it."

---

## Block B — Vague vs Specific Prompting (30 min)

**Tier**: C
**Outcome**: Students can write a specific prompt and articulate why specific prompts produce better results -- plus when vague is actually better.

### Pre-block state

Students have been prompting Claude somewhat randomly during Session 1 and homework. Some noticed inconsistent results but haven't analyzed why. They may think "AI is unpredictable" rather than "my prompts were vague."

### Talking points

- Setup framing: "The most common mistake with AI isn't the tool -- it's the prompt. Vague in, vague out."
- "Think of it this way: if you told a contractor 'make the room nice,' you'd get their taste, not yours. If you said 'paint the walls white, install the oak shelves from IKEA, and leave the ceiling as-is,' you'd get what you want."
- "Specific prompts are for execution. Vague prompts are for exploration. The skill is knowing which one you're doing."

**4 concrete before/after prompt pairs:**

**Pair 1 -- Feature request:**
- Vague: "Make a contact form"
- What Claude likely returns: a basic HTML form with name, email, and message fields. Functional but no validation, no styling, generic placeholder text. It works, but it's not what you'd ship.
- Specific: "Make a contact form with client-side validation for email format, required field checks, and Tailwind CSS styling. Show error messages inline below each field. No backend needed -- just the HTML and JavaScript."
- What Claude returns: a form with Tailwind classes, inline error messages, proper validation functions. Directly usable without modification.
- Teaching point: "Same task. The specific version eliminates ambiguity. Claude doesn't have to guess what 'contact form' means to you."

**Pair 2 -- Debug prompt:**
- Vague: "Fix this bug"
- What Claude likely returns: asks "which bug?" or guesses and makes unrelated changes to your code. You end up explaining anyway.
- Specific: "This function returns `undefined` when `user.id` is null. Fix the null check in the `getUser` function without changing the function signature."
- What Claude returns: a targeted fix to exactly that null case. No other changes.
- Teaching point: "For bugs, include: what's broken, where it is, what you expected. The more context, the faster the fix."

**Pair 3 -- Myanmar context (natural fit):**
- Vague: "Build a location lookup tool"
- What Claude likely returns: a generic US-focused zip code lookup, or asks for clarification about which country.
- Specific: "Build a Myanmar township search tool: dropdown for state/region (all 14 states/regions), returns matching townships with their phone code prefix. Node.js, no database, data hardcoded as a JSON array."
- What Claude returns: a working Node.js app with Myanmar-specific data structure -- states, regions, townships, phone prefixes.
- Teaching point: "Context matters. 'Location lookup' could be anywhere in the world. 'Myanmar township search with phone code prefix' is unambiguous."

**Pair 4 -- Explain prompt:**
- Vague: "What does this do?" (paste code)
- What Claude likely returns: a general summary that covers everything at the same level of detail.
- Specific: "Explain what this `reduce` call does, for someone who knows Python but not JavaScript. Use a Python equivalent as the comparison."
- What Claude returns: a targeted explanation connecting JavaScript `reduce` to Python's `functools.reduce`, with a side-by-side code example.
- Teaching point: "Tell Claude who the reader is. 'For someone who knows Python but not JavaScript' completely changes the explanation."

**When vague is better** -- this exception is important, don't skip it:
- When exploring an unfamiliar library: "What are some patterns for handling auth in Express?" -- vague is right here. You want Claude to propose approaches, not execute a specific one.
- When you want Claude to set the direction: early in a project, before you know what you want. "What's a good structure for a REST API in Flask?" -- let Claude suggest.
- When brainstorming: "What are 5 different ways to display this data?" -- vague prompts open possibilities.
- Rule of thumb: "Vague for discovery. Specific for execution."

### Hands-on instructions

10 minutes. Students practice the contrast.

"Pick one task from your portfolio project or any project you're working on. Write the vague version of the prompt -- type it into Claude Code. See what you get. Then write the specific version of the same task. Compare the results."

"You have 7 minutes. Then we'll share."

### Discussion (5 min)

Ask 2 students to share their vague and specific prompt pairs. After each:
- "What was different about the output?"
- "Which one would you actually use in your project?"

Reinforce: "Specificity is a skill that improves with practice. Your prompts will get better every session."

### Common pitfalls (watch for)

- **Over-specification**: Students make the "specific" prompt a paragraph of requirements -- that's not specific, that's a PRD. Show the line: enough context to eliminate ambiguity, not a full specification document.
- **"Specific always means longer"**: Not true. "Fix the null check in `getUser` on line 47" is specific and short. Specificity is about precision, not length.
- **Students only try the specific prompt**: They need to try both to feel the contrast. "Try the vague one first. See what Claude does. Then try the specific one."

### Transition

"Now you know how to talk to Claude. Next -- four patterns that cover 80% of real project work."

<!-- BURMESE-PROVERB-HOOK: a proverb about asking the right question, or about words shaping outcomes -- fits the prompting-is-craft thread leading into the four workflow patterns -->

---

## Block C — Workflow Patterns (30 min)

**Tier**: C
**Outcome**: Students have tried at least one workflow pattern (Build, Refactor, Explain, Fix) on a real codebase.

### Pre-block state

Students can write specific prompts. They don't have systematic patterns for common tasks yet. They've been using Claude Code ad-hoc -- asking for things without a consistent approach. This block gives them four reusable patterns they'll use for the rest of the Tour.

### Talking points

- "Four patterns. They chain. They work on any project, any language. Learn the pattern, Claude handles the syntax."
- "These work best in sequence: you Build something, Refactor it, Explain it, Fix it. That's the demo -- one mini-project, all four patterns."

### Demo steps

**Mini-project: a simple greeting API** (Node.js with Express). Chosen because: small enough to build in 5 minutes, has functions to refactor, has logic to explain, easy to introduce a deliberate bug.

**Pattern 1 -- Build** (5 min):

1. Start in a new folder: `mkdir greeting-api && cd greeting-api && claude`
2. Prompt: "Create a Node.js Express app with one endpoint: `GET /greet?name=Aung` returns `{ greeting: 'Hello, Aung!' }`. Add a `lang` parameter: if `lang=my`, return `{ greeting: 'mingalarpar, Aung!' }` instead. Include a package.json with a start script."
3. Approve the file creations. Show Claude building `app.js` and `package.json`.
4. Run: `npm install && npm start`
5. Test in browser or curl: `curl "http://localhost:3000/greet?name=Aung"` -- show the JSON response.
6. Test the Myanmar greeting: `curl "http://localhost:3000/greet?name=Aung&lang=my"` -- show the localized response.
7. Python equivalent note: "In Python, you'd use Flask instead of Express. The prompt is identical -- just say 'use Flask.' Claude handles the rest. Start command would be `python app.py` instead of `npm start`."

**Pattern 2 -- Refactor** (5 min):

1. Prompt: "Refactor the greeting logic into a separate `getGreeting(name, lang)` function. Move it to a new file `greetings.js`. Keep the server file clean -- only routes in `app.js`."
2. Show the restructure. Before: one file with mixed logic. After: separation of concerns -- `greetings.js` has the logic, `app.js` has the routes.
3. Run the server again. Same behavior, cleaner code.
4. Teaching point: "Refactor is not rewrite. Claude moves and cleans; it doesn't change behavior. The API still works exactly the same."

**Pattern 3 -- Explain** (5 min):

1. Show the `getGreeting` function in `greetings.js`.
2. Prompt: "Explain what the `getGreeting` function does, step by step, as if the reader knows Python but not JavaScript. Focus on the ternary operator -- what's the Python equivalent?"
3. Show Claude's explanation. It should connect the JavaScript ternary (`condition ? a : b`) to Python's inline if (`a if condition else b`).
4. Teaching point: "Explain is your learning tool. Use it when Claude writes something you don't understand. Don't just accept code -- understand it. If you can't explain what a function does, you don't own it yet."

**Pattern 4 -- Fix** (5 min):

1. Introduce a deliberate bug: open `app.js` and change `req.query.name` to `req.query.username` (wrong parameter name).
2. Restart the server. Call the endpoint: `curl "http://localhost:3000/greet?name=Aung"` -- show the broken response: `{ greeting: 'Hello, undefined!' }`.
3. Prompt: "The `/greet` endpoint returns `Hello, undefined!` when I call `GET /greet?name=Aung`. Here's the route handler: [paste the relevant code]. Fix it."
4. Show Claude identifying the parameter name mismatch (`req.query.username` should be `req.query.name`) and correcting it.
5. Restart, test, confirm it works.
6. Teaching point: "Fix pattern: always include the error, the relevant code, and what you expected. The more context, the faster the fix."

### Hands-on instructions

10 minutes. Students try one pattern on their own project.

"Pick one pattern -- your choice. Build one small thing, or refactor something you already have, or explain a piece of code you don't fully understand, or fix a bug. You have 8 minutes."

"Finished early? Try a second pattern. Chain them: build something, then refactor it."

### Common pitfalls (watch for)

- **Students use Refactor to change behavior**: "Refactor cleans. Build adds features. They're different patterns. If you want new behavior, use Build."
- **Students paste entire files for Fix**: "Paste the specific function or section, not the whole app. Claude works better with focused context."
- **Students skip Explain**: "Explain feels less productive but it's the pattern that builds understanding. Use it on code you accepted but don't fully grok."
- **Students choose a task that's too large**: 8 minutes is short. Redirect to something small -- one function, one endpoint, one component.

### Transition

"You've got four patterns. Sometimes Claude doesn't follow them cleanly. Next block: how to recognize when Claude is struggling -- and what to do about it."

> **Aside.** Rubber duck debugging works because the duck doesn't argue back. Claude is a rubber duck that occasionally writes code -- and occasionally makes up libraries that don't exist with the confidence of a senior engineer.

---

## Block D — AI Struggle Signals + Session Management (25 min)

**Tier**: B (meta-skill -- recognizing AI limits)
**Outcome**: Students can identify the 4 struggle signals and apply the right response strategy (re-prompt, manual intervention, `/clear`, `/compact`).

### Pre-block state

Students have done multi-step sessions with Claude Code across Session 1 and the homework. Some have hit confusing behavior -- Claude repeating itself, creating files in wrong locations, adding things they didn't ask for -- but didn't have a framework for recognizing or responding to these patterns.

### Talking points

- "Claude isn't broken when this happens. It's like a pair partner who got lost. You don't fire the partner -- you reset the conversation and try again."
- "This reframe matters. When Claude struggles, it's not a failure of the tool or of you. It's a signal that the context needs adjusting."

**4 struggle signals with concrete examples:**

**Signal 1 -- Repetitive output:**
- What it looks like: "Claude proposes the same fix three times in a row. 'I'll add a null check' -- you say no, that's not the issue -- 'I'll add a null check' -- you explain why -- 'I'll add a null check.' It's stuck in a loop."
- Why it happens: Claude is solving based on context that no longer matches the actual state. The conversation has drifted, but Claude keeps returning to its original analysis.
- How to spot it: same suggestion appears after you've rejected or redirected more than once.

**Signal 2 -- Confused about file structure:**
- What it looks like: "Claude writes `import utils from './src/helpers/utils'` but your project has no `src/` folder. Or it creates a file at `components/Button.jsx` when all your components are in `ui/`."
- Why it happens: Early in the session, Claude built a mental model of your project structure. That model was wrong -- maybe it assumed a framework convention that doesn't match your actual layout -- and subsequent actions compound the error.
- How to spot it: import paths or file locations that don't match your actual project.

**Signal 3 -- Adding random complexity:**
- What it looks like: "You asked Claude to fix a typo in a function name. It also refactored three other functions, added a TypeScript interface you didn't ask for, and moved a file to a different directory. It's 'helping' by solving problems you didn't raise."
- Why it happens: Claude optimizes for being helpful. Without tight scope in your prompt, it interprets "fix" as "improve everything nearby."
- How to spot it: the diff is much larger than the change you requested.

**Signal 4 -- Wrong assumptions accumulating:**
- What it looks like: "You corrected Claude once: 'This is a Flask app, not Django.' Three messages later, Claude generates Django migration syntax. The correction didn't stick."
- Why it happens: Corrections fade in long conversations. The original assumption is still weighted heavily in Claude's context. Your one-line correction doesn't override the accumulated context.
- How to spot it: you've corrected the same misconception more than once.

**Myanmar context example** (natural fit for teaching): "Imagine Claude thinks your township lookup app is a US zip code tool -- it starts pulling in US postal data libraries, generating US-formatted addresses. That's Signal 4: wrong assumptions accumulating. The fix isn't explaining again -- it's `/clear` and restarting with a better opening prompt that says 'Myanmar township directory' in the first message."

**4 response strategies:**

**Strategy 1 -- Pause + re-prompt with clarity:**
- When: First sign of drift. One confusing response.
- How: Stop. State exactly what you want. "Only change the function name on line 12. Nothing else. Do not touch other functions. Do not refactor. Do not add types."
- Key: Be more restrictive, not more explanatory. Short, scoped prompts work better than long justifications.

**Strategy 2 -- Manual intervention:**
- When: Claude keeps adding scope you don't want, or is stuck on a wrong approach.
- How: Edit the file yourself in your editor. Then tell Claude what you changed: "I manually renamed the function on line 12. Continue from here."
- Key: Sometimes the fastest fix is human. Don't fight Claude for 10 messages when a 5-second manual edit solves it.

**Strategy 3 -- `/clear` + new session:**
- When: Confusion is deep. Multiple wrong assumptions. You've corrected the same thing twice.
- How: Type `/clear`. Start a fresh conversation with a tighter, more specific opening prompt.
- Emphasize: "Your files are not affected. `/clear` only resets the conversation history. Your code is exactly where you left it."

**Strategy 4 -- `/compact`:**
- When: The session is still useful but the context is very long. Claude is getting slow or slightly confused.
- How: Type `/compact` -- optionally with a focus hint: `/compact Focus on the file structure and the current task`.
- Emphasize: "This summarizes conversation history to free up context space. Your FILES are not changed. The code still exists. Only the chat summary gets shorter."

### Hands-on instructions

5 minutes -- observation, not a new task.

"Keep your current Claude Code session open. Think back over the last 30 minutes -- or your homework sessions. Can you identify one exchange where Claude may have shown a struggle signal? Which signal was it? What would you do differently now?"

"Share with your neighbor. 1 minute each."

### Discussion (5 min)

"When would you choose `/clear` over `/compact`?"

Guide toward: `/compact` when the session is worth saving -- you've built up useful context and just need to trim it. `/clear` when it's better to start completely fresh -- the accumulated context is more harmful than helpful.

"The rule of thumb: if you've corrected the same thing twice, `/clear` and start over. If the conversation is just getting long, `/compact` to trim."

### Common pitfalls (watch for)

- **Students think `/compact` deletes code**: Repeat once more: "Files unchanged. Only chat history is summarized." This comes up every single time.
- **Students blame themselves when AI struggles**: The pair partner framing normalizes it. "You didn't do anything wrong. The context drifted. Reset the pair."
- **Students wait too long to reset**: "If you've corrected the same thing twice, that's the signal. Don't wait for a third time. `/clear` and restart."
- **Students use `/clear` for every minor issue**: Overcorrection. "First try a tighter re-prompt. `/clear` is for deep confusion, not minor misunderstandings."

### Transition

"One more block before wrap -- you're going to try all of this with a partner."

---

## Block E — Buddy Pair Exercise (15 min)

**Tier**: C (paired AI work)
**Outcome**: Students have experienced prompting Claude Code collaboratively -- one typing, one directing -- and have a mini-feature to show.

### Pre-block state

Students have been working solo for both sessions. They haven't paired with another student yet. Chapter 3 is where official teams form -- this exercise is a preview of that team dynamic. Some students may be nervous about pairing; others will be excited.

### Talking points

- "This is a preview of how teams work with AI. Not one person per Claude session -- two humans, one Claude, one goal."
- "Driver types. Navigator directs. 'Say this to Claude...' 'Ask it to...' 'No, be more specific about...'"
- "2 humans + 1 Claude = 3-member team. That's the Chapter 3 formation."

### Hands-on instructions

**Random buddy pair assignment**: Instructor assigns pairs (not self-selected). Randomness is the point -- Chapter 3 teams will be assigned too.

**Mini-task** -- offer both options, pairs choose one:

**Option A (Myanmar context):** "Build a simple Node.js script that takes a Myanmar state/region name as a CLI argument and returns its capital city. Hardcode at least 3 states as data (e.g., Yangon Region -> Yangon, Mandalay Region -> Mandalay, Shan State -> Taunggyi). Run it from the command line."

```bash
# Expected usage:
node capitals.js "Shan State"
# Output: Capital of Shan State is Taunggyi
```

**Option B (neutral):** "Build a simple Express endpoint: `GET /hello?name=X` returns `{ message: 'Hello, X!' }`. Then refactor the greeting logic into a separate function in a new file."

**Structure:**

- 0-5 min: Person A is the driver (types in Claude Code). Person B is the navigator (directs the prompt). Person B says things like: "Ask Claude to create a new file called capitals.js" or "Be more specific -- tell it to use `process.argv` for the CLI argument."
- 5 min mark: **Swap roles.** Person B types, Person A directs. Continue building on what's already there -- add a feature, fix something, refactor.
- 10 min: **Brief share.** 2 pairs describe what they built, what the pairing felt like, what they'd do differently.

**Stretch task** (for pairs who finish early): "Add error handling for missing input. What happens if someone runs the script with no argument? Handle it with a helpful error message."

### Common pitfalls (watch for)

- **Both partners try to type simultaneously**: Establish clear roles before they start. "One keyboard. One person types. The other directs."
- **Pairs choose a task that's too large**: 15 minutes is short. If a pair starts scoping something complex, redirect: "Use one of the two provided tasks. There's no shame in small."
- **Faster pairs finish and go idle**: Have the stretch task ready. "Done? Add error handling. Still done? Add a second feature."
- **Shy students don't direct**: Prompt them: "Navigator, what should they ask Claude next?"

### Transition

"That's the preview of team flow. Chapter 3 -- you'll be in teams for the rest of the Tour. Same dynamic, bigger projects."

---

## Block F — Wrap (5 min)

**Tier**: A (human ceremony)
**Outcome**: Students know homework expectations, understand the idea submission deadline, and leave feeling capable.

### Pre-block state

Students have been building, prompting, pairing for two full sessions. Energy may be high (accomplished) or low (tired). The wrap needs to be quick, affirming, and clear about next steps.

### Talking points

- Acknowledge the journey: "Today you went from `claude --version` to building, refactoring, explaining, and fixing code with AI. That's fluency. Not perfection -- fluency. The skills you practiced today are the skills you'll use for the rest of the Tour."
- Homework brief (details below): "Three things before Chapter 3. A buddy pair portfolio website, your project ideas posted, and a cost report. Details are in the homework section."
- Idea submission reminder: "Your project ideas are due before Chapter 3. Post 1-3 ideas in the Tour Repo at `cohort-1/students/{username}/ideas.md`. Use the PR pattern from Chapter 1 -- same workflow."
- Preview Chapter 3: "Chapter 3 is team formation. We'll form 3 teams of 3. Each team picks one idea to build for the rest of the Tour. Your ideas are the raw material."
- Support hierarchy: "Remember the order -- Claude first, then your teammate, then the channel, then me. Use it."
- Close: "See you at Chapter 3. Go build something."

### Common pitfalls (watch for)

- **Students have questions about homework logistics**: Answer briefly. If complex, redirect to channel: "Post your question in the channel -- I'll answer there so everyone sees."
- **Students feel overwhelmed by homework scope**: Reassure: "The portfolio website is small. Three commits is three small changes. CLAUDE.md is one extra file. You've done harder things today."
- **Idea submission anxiety**: "Ideas don't need to be perfect. They need to exist. Post 1-3 rough ideas -- your team will refine them in Chapter 3."

### Transition

"Chapter 3 -- team formation. Bring your ideas. Bring your Claude Code skills. See you there."

---

# Chapter 2 Homework

## Mandatory (before Chapter 3)

- **Buddy pair portfolio website built with Claude Code:**
  - GitHub repo must be public
  - README.md included (use markdown skills from Chapter 1)
  - CLAUDE.md included (generate with `/init`, edit with at least one custom entry)
  - At least 3 commits showing build history -- not one giant commit
  - Use at least 2 of the 4 workflow patterns (Build + one other)

- **Idea submission:** Post 1-3 project ideas to `cohort-1/students/{username}/ideas.md` in the Tour Repo
  - PR format, same pattern as Chapter 1 intro PR
  - Each idea: one sentence description, why it interests you, what tech it might use
  - Ideas don't need to be perfect -- they're starting points for Chapter 3 team discussion

- **Cost report:** Run `/usage` at the end of your homework session. Screenshot or note the total. Post in the channel with the message: "My Chapter 2 homework cost: [amount]"
  - This normalizes cost awareness across the cohort
  - No judgment on high or low numbers -- it's data, not a grade

## Optional Exploration

- Anthropic Claude Code docs -- Quick Start guide (code.claude.com/docs/en/quickstart)
- "How I use Claude Code" community videos -- YouTube search for real-world workflows
- Custom slash command experiments -- type `/` in a Claude Code session to see all available commands
- Try the Refactor pattern on a real project from work or school -- something with actual code, not just homework
- Experiment with different permission modes on your portfolio project: try `acceptEdits` for speed, `plan` for review

---

# Chapter 2 Materials Checklist

**Instructor prep before Chapter 2 Session 1:**

- [ ] Slide decks for both sessions prepared (derive from `slides.md` once built in Phase 5)
- [ ] Demo project pre-built: a small multi-file Node.js project for Block C live demo, Block D permission modes demo, and Block E `/init` demo (use the same project for all three to reduce setup overhead)
- [ ] Recording backup of Block C demo sequence (file creation, edit approval, rejection, undo) -- mandatory, not optional
- [ ] API credits confirmed and distributed to all students (or subscription login instructions prepared for students with Claude Max/Pro plans)
- [ ] Myanmar context examples ready: Mg Aung name for Block C profile demo, township/state data snippet for Session 2 examples
- [ ] `/usage` command verified on instructor machine (not `/cost` -- test it before class)
- [ ] Session 2 demo project ready: the greeting API mini-project for Block C workflow patterns demo (Node.js + Express, or have a Flask version as backup)
- [ ] Buddy pair assignment list prepared (random pairs, not self-selected)
- [ ] Stretch tasks printed or ready to share for fast-finishing pairs

**Student deliverables by Chapter 2 end:**

- [ ] Session 1 end: Claude Code installed, `claude --version` verified
- [ ] Session 2 end: buddy pair portfolio website live on GitHub with CLAUDE.md
- [ ] Chapter end: `ideas.md` PR submitted to Tour Repo, cost report posted in channel

---

# Timing Summary

**Session 1 -- Claude Code as Your Pair (122 min):**

| Block | Name | Duration |
|-------|------|----------|
| A | Recap + Install | 20 min |
| B | Mental Model + Live Tool Exploration | 15 min |
| C | First Real Session | 27 min |
| D | Permission Modes + Planning Mode | 25 min |
| E | CLAUDE.md | 25 min |
| F | Cost & Token Awareness | 10 min |
| | **Total** | **122 min** |

**Session 2 -- Prompting + Workflow (118 min):**

| Block | Name | Duration |
|-------|------|----------|
| A | Recap + Common Issues | 13 min |
| B | Vague vs Specific Prompting | 30 min |
| C | Workflow Patterns | 30 min |
| D | AI Struggle Signals + Session Management | 25 min |
| E | Buddy Pair Exercise | 15 min |
| F | Wrap | 5 min |
| | **Total** | **118 min** |

**Timing notes:**

- Session 1 runs 2 min over the 120 min target -- acceptable per curriculum design. If tight, trim Block B tool exploration from 7 min to 5 min (drop the `/clear` demo -- it appears again in Session 2 Block D).
- Session 2 Block A was trimmed from 15 to 13 min (curriculum skeleton note: compensates for Session 1 overage).
- Block C (Session 1) is 27 min and demo-heavy. If live demo fails, recording backup must start immediately -- do not spend more than 30 seconds troubleshooting live.
- Session 2 Block D (Struggle Signals) runs 25 min -- the hands-on component is observation-only to stay in time. If the class has already experienced real struggle signals during their homework, pull examples from their sessions instead of the prepared examples. This adds 2-3 min but increases engagement significantly.
- Session 2 Block C (Workflow Patterns) is the most content-dense block. If running behind, the Explain pattern can be shortened to 3 min (just show the prompt and output, skip the detailed walkthrough). Build and Fix are non-negotiable.
