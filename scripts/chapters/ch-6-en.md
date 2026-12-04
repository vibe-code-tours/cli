# Chapter 6 — Detailed Content

**Polish + Deployment**

**Chapter outcome**: Project deployed + polished via AI + demo-ready foundation + live URL shared + security audited via AI

**Pre-requisite**: Chapter 5 complete. Project functional with core features. Teams have working codebases with AI-built features. Claude Code fluency established.

> **Aside.** "It works on my machine" is a sentence; "it works in production" is a prayer. The chapter you're entering narrows the gap between the two -- mostly by admitting that the gap is environment variables, a missing favicon, and the one team member who said "we'll polish it later."

---

# SESSION 1 — Polish First

**Duration**: 2 hours (120 min)
**Energy goal**: Demo-ready feeling. Pride in craft. "My project looks professional now."

---

## Block A — Polish Philosophy + Claude Review (15 min)

**Tier**: C
**Outcome**: Students understand the polish-first-deploy-second philosophy and have seen Claude review their own project.

### Pre-block state

Teams have working projects from Chapters 3-5. Features work but the rough edges show — no loading states, inconsistent styling, sparse READMEs, no error handling in the UI. Students are eager to "ship it" but don't realize polish is what separates a demo from a prototype.

### Talking points

**Chapter 5 mid-point takeaways (3 min)**
- Quick recall: what did teams build? Where are projects now?
- Each team: one sentence on their project state. "Working but rough" is the expected answer.

**Polish philosophy (5 min)**
- "Polish first, deploy second." Say it explicitly.
- Why: a deployed rough prototype looks worse than an undeployed polished one. First impressions stick.
- What polish means in practice: loading states, error messages, empty states, mobile layout, consistent spacing, a real README.
- Reframe: "This session is an AI partner workshop. Claude does most of the implementation. You direct and validate."

**Claude review demo (7 min)**
- Open a team's project (volunteer or use a prepared example)
- In Claude Code:
  ```
  Review this project from a user's perspective. List the top 5
  things that would make it feel more polished and professional.
  Focus on UX, not features.
  ```
- Show Claude's response — it typically catches: missing loading states, no error handling, inconsistent styling, no favicon, poor mobile layout.
- "See? Claude just did in 30 seconds what a UX review meeting takes an hour for. Now — you direct which ones to fix."

### Transition

"Claude told us what to polish. Now let's actually do it — starting with UX."

> **Aside.** A code review from Claude is the only kind where the reviewer cannot get coffee, take offense, or schedule a follow-up meeting. Enjoy this while it lasts.

<!-- BURMESE-PROVERB-HOOK: a proverb about finishing what you start carefully, or about the difference between rough work and finished work -- fits the polish-first-deploy-second framing of Session 1 -->

---

## Block B — Claude-driven UX Polish (30 min)

**Tier**: C (paradigm shift block)
**Outcome**: Teams have implemented at least 2-3 UX improvements via Claude, with the instructor validating rather than directing.

### Pre-block state

Teams know their projects are rough. They've just seen Claude identify issues. They're ready to fix but may not know UX patterns. This is the paradigm shift: Claude proposes *and* implements, student validates.

### Talking points

**UX principles brief (5 min)**
- Four polish essentials — keep it short, Claude handles the implementation:
  - **Loading states**: users need feedback when something is happening
  - **Error handling**: what the user sees when something breaks
  - **Empty states**: what's shown when there's no data yet
  - **Mobile responsive**: most users will demo on phones first
- "You don't need to memorize CSS patterns. Claude knows them. You need to know *what to ask for*."

**Claude-driven workshop (20 min)**

This is the paradigm shift block. Instructor circulates, validates, but does NOT direct the implementation.

Teams work in Claude Code sessions. Suggested flow:

1. Start with loading states:
   ```
   Add loading states to all async operations in this project.
   Show a spinner or skeleton screen while data loads.
   ```
   Claude implements. Team reviews the diff, approves or adjusts.

2. Error handling:
   ```
   Add user-friendly error handling to this project. When an API
   call fails, show a helpful message instead of a blank screen
   or console error.
   ```

3. If using a frontend framework, trigger the `frontend-design` skill:
   ```
   /skill frontend-design
   Polish this project's visual design. Fix spacing inconsistencies,
   add hover states to buttons, ensure consistent typography.
   ```

4. Chrome DevTools MCP integration (if available):
   ```
   Inspect the current page using Chrome DevTools. Identify layout
   issues on mobile viewport and fix them.
   ```
   Show how Claude can read the live page state and fix CSS issues directly.

**Discussion (5 min)**
- "Where did Claude help most? Where did you override it?"
- Expected: Claude nails loading states and error handling. Sometimes over-designs or adds unnecessary animations. Teams learn to say "simpler" or "revert that."

### Common pitfalls (watch for)

- Teams accepting every Claude suggestion without reviewing — remind them to read diffs
- Claude over-polishing — adding animations or effects that don't match the project's tone
- One team member driving while others watch — rotate who's at the keyboard

### Transition

"Your UX is tighter. Now — the first thing anyone sees isn't your app, it's your README."

---

## Block C — Claude-driven README (25 min)

**Tier**: C (poster child use case)
**Outcome**: Every team has a comprehensive, professional README.

### Pre-block state

Teams have either a bare-bones README from Chapter 1 or none at all. They know markdown basics. Claude writing documentation is one of its strongest capabilities — this block showcases that.

### Talking points

**README purpose + first impression recap (3 min)**
- The README is your project's front door. On GitHub, it's the first thing anyone reads.
- For Demo Day: judges, mentors, and visitors will see the README before the live demo.
- A good README answers: What is this? How do I run it? What does it look like?

**Good vs bad README examples (7 min)**
- Show two examples side by side:
  - Bad: "My project. Made with React." — no screenshots, no setup, no context.
  - Good: clear title, one-liner description, screenshot, tech stack, setup instructions, team info.
- Point out structure: title, badges (optional), description, screenshot, getting started, tech stack, team, license.
- Myanmar context example: a README for a local business app, with Burmese/English bilingual description.

**Claude-driven workshop (12 min)**

Teams in Claude Code sessions:

1. Generate the README:
   ```
   Read this entire codebase and draft a comprehensive README.md.
   Include: project title, one-line description, screenshot placeholder,
   features list, tech stack, getting started instructions (with actual
   commands from our package.json/requirements.txt), team members,
   and license.
   ```

2. Claude generates a full draft. Team reviews:
   - Is the description accurate?
   - Are the setup instructions actually correct? (Test them!)
   - Does the features list match what's built, not what's planned?

3. Team refines — this is where Chapter 1 markdown skills apply:
   - Fix wording Claude got wrong
   - Add personality — Claude writes generic, team adds voice
   - Add screenshots manually (take them, drop them in)

**Share-out (3 min)**
- 1-2 teams share their README on screen. Quick feedback.

### Common pitfalls (watch for)

- Claude listing features that don't exist yet — students must verify against actual code
- README setup instructions that are wrong — test `npm install && npm start` or `pip install -r requirements.txt && python app.py` before committing
- Missing screenshots — remind teams to take actual screenshots, not leave placeholders

### Transition

"README done. Now — how do you know if anyone actually uses what you deploy? Analytics."

> **Aside.** Without analytics, "we have users" is faith; with analytics, it is two users, both of them you, one on mobile.

---

## Block D — Analytics (15 min)

**Tier**: C (Claude handles setup)
**Outcome**: Teams understand analytics basics and have a tracking setup ready for post-deploy.

### Pre-block state

Students have likely never added analytics to a project. This is a quick, practical block — not a deep dive into data science.

### Talking points

**Analytics concept + options (5 min)**
- Why: "You deployed. Someone visits. How do you know? Analytics."
- Options tour (awareness, not mastery):
  - **Vercel Analytics** — built into Vercel deploys, zero-config
  - **Plausible** — privacy-friendly, open source
  - **Google Analytics** — industry standard, more complex
  - **PostHog** — product analytics, open source
- For the Tour: Vercel Analytics is the path of least resistance if deploying to Vercel. Otherwise, Plausible or a simple hit counter.

**Claude-driven setup (10 min)**

Node.js example:
```
Add Vercel Analytics to this Next.js project. Follow the official
setup: install the package, add the Analytics component.
```

Python example:
```
Add a simple page view counter to this Flask app. Store counts
in a JSON file. Show the count on an admin route /stats.
```

- Team verifies the setup works locally
- "Analytics goes live when you deploy. We'll check it in Session 2."

### Transition

"Project polished, README sharp, analytics ready. One more thing before deploy — your demo script."

---

## Block E — Claude-driven Demo Prep (20 min)

**Tier**: C
**Outcome**: Every team has a 5-minute demo script draft, structured and practiced once.

### Pre-block state

Students have never given a product demo. They'll present at Demo Day (Chapter 8). This block gives them structure early so they can refine over Chapters 7-8.

### Talking points

**Demo structure pattern brief (5 min)**

The 5-minute demo format:
- **Hook** (30s): What problem does this solve? Who has this problem?
- **Solution** (1 min): What did you build? One-sentence pitch.
- **Live demo** (3 min): Show it working. Real data, real flow. No slides during this part.
- **Tech** (30s): What's under the hood? Stack, AI tools used.
- **What I learned** (30s): One honest insight from the build process.
- **Q&A** (remaining time): Questions from the audience.

"This structure keeps you focused. Without it, demos ramble."

**Claude-driven prep (15 min)**

Teams in Claude Code:
```
Here's our project: [brief description]. Our tech stack is [stack].
The main user is [user type]. Write a 5-minute demo script following
this structure:
1. Hook (30 seconds) — the problem
2. Solution (1 minute) — what we built
3. Live demo (3 minutes) — step-by-step walkthrough
4. Tech (30 seconds) — stack and AI tools
5. What we learned (30 seconds) — one insight

Make it conversational, not formal. We're presenting to peers.
```

- Claude generates a script. Team reviews.
- Key principle: "Authenticity from the team, structure from Claude."
  - Claude provides the skeleton and transitions
  - Team replaces generic phrases with their actual experiences
  - The "what I learned" section must be genuinely theirs
- Quick practice: one team member reads through the script aloud. Time it. Adjust.

### Common pitfalls (watch for)

- Teams trying to show every feature — "Pick your 3 best. Kill the rest for the demo."
- Reading the script word-for-word — "It's a guide, not a teleprompter."
- No actual live demo planned — "If you don't show the app running, it's a slide deck, not a demo."

### Transition

"Demo script drafted. You'll refine it in Chapter 8. Now — let's wrap and prep for deploy."

---

## Block F — Wrap (15 min)

**Tier**: A
**Outcome**: Teams share progress, know pre-deploy homework, and have platform accounts ready.

### Talking points

**Team progress share (9 min, ~3 min each)**
- Each team: show one polish improvement and their README
- Quick peer feedback — one thing that looks good, one suggestion

**Session 2 preview (3 min)**
- "Next session: your project goes live on the internet. Real URL, real users can visit."
- "We also do a security audit — AI-augmented, three different approaches."

**Pre-deploy homework (3 min)**
- Critical: create accounts before Session 2
  - **Vercel**: vercel.com — sign up with GitHub
  - **Netlify**: netlify.com — sign up with GitHub (alternative)
  - **Railway**: railway.app — sign up with GitHub (if backend needed)
- Ensure project builds locally: `npm run build` or equivalent must pass
- Push all polish changes to GitHub

---

# SESSION 2 — Deployment + AI-augmented Security

**Duration**: 2 hours (120 min)
**Energy goal**: Achievement. "My project is live on the internet." Real, tangible pride.

> **Aside.** The three states of deployment are: "it builds," "it deploys," and "the URL actually loads." They are unrelated achievements. Bring snacks.

---

## Block A — Deploy Options + Claude Analysis (15 min)

**Tier**: B + C (Claude analyzes trade-offs)
**Outcome**: Each team has chosen a deployment platform with reasoning.

### Pre-block state

Teams have polished projects from Session 1. They've created platform accounts (homework). They know "deployment" means "putting it on the internet" but haven't done it. Some anxiety — deployment has a reputation for being painful.

### Talking points

**Deploy options tour (5 min)**

Walk through the landscape — awareness, not mastery:

| Platform | Best for | Free tier | Notes |
|----------|----------|-----------|-------|
| **Vercel** | Next.js, React, static sites | Generous | Zero-config for Next.js |
| **Netlify** | Static sites, JAMstack | Generous | Great for HTML/CSS/JS |
| **Railway** | Full-stack with backend/DB | Limited free | Good for Python/Node backends |
| **Render** | Full-stack, Docker | Limited free | More config, more control |
| **Fly.io** | Docker, edge deploy | Limited free | Advanced, skip for Tour |

"For most Tour projects: Vercel or Netlify for frontend, Railway for backend. Don't overthink it."

**Team + Claude trade-off analysis (10 min)**

Each team asks Claude:
```
Our project uses [stack — e.g., Next.js + Supabase / Flask + SQLite].
We want to deploy for free. Compare Vercel, Netlify, and Railway
for our specific stack. Which one fits best and why?
```

- Claude provides a reasoned recommendation
- Team validates: does this match what they've heard? Any constraints (e.g., Railway's free tier limits)?
- Decision made. Move on. Don't agonize.

### Transition

"Platform chosen. Now Claude deploys it."

---

## Block B — Claude-driven Deploy (50 min)

**Tier**: C (paradigm shift — Claude as main support)
**Outcome**: Every team has a live URL.

### Pre-block state

Teams have chosen a platform. They have accounts. This is the paradigm shift in action: Claude handles the deployment process, teams validate each step, instructor rotates as a safety net.

### Talking points

**Pre-deploy checklist (5 min)**

Before deploying, verify:
- `.env.example` exists (template for environment variables, no secrets)
- `.gitignore` includes `.env`, `node_modules/`, `__pycache__/`, etc.
- Build passes locally: `npm run build` (Node) or equivalent
- README has setup instructions
- All changes committed and pushed to GitHub

Quick Claude check:
```
Check if this project is ready to deploy. Verify: .env.example exists,
.gitignore is correct, build passes, no hardcoded secrets in the code.
```

**Claude Code-driven deploy (40 min)**

This is the longest hands-on block. Instructor circulates, validates, does NOT lead.

**Vercel deploy flow** (most common for Tour projects):

Teams in Claude Code:
```
Deploy this project to Vercel. Walk me through each step.
Set up the project, configure build settings, and handle
environment variables.
```

Claude typically handles:
1. Install Vercel CLI: `npm i -g vercel` (or `npx vercel`)
2. Run `vercel` in the project directory
3. Follow prompts — link to GitHub, configure project settings
4. Set environment variables via `vercel env add`
5. Deploy: `vercel --prod`

**Netlify deploy flow** (alternative):
```
Deploy this project to Netlify using the CLI. Configure build
settings and environment variables.
```
- `npm i -g netlify-cli` → `netlify init` → `netlify deploy --prod`

**Railway deploy flow** (for backend projects):
```
Deploy this Python/Node backend to Railway. Set up the project,
configure environment variables, and get a public URL.
```
- `npm i -g @railway/cli` → `railway login` → `railway init` → `railway up`

**Instructor rotation pattern:**

As teams work, rotate between them. Your role is validator, not driver:
- "What did Claude just do?" — forces understanding
- "Did the error message make sense?" — builds debugging instinct
- "Read me the URL" — confirms deployment worked

Edge cases the instructor handles (Claude may struggle):
- Build failures from missing dependencies — check `package.json` / `requirements.txt`
- Environment variable mismatches between local and platform
- CORS issues when frontend and backend are on different domains
- Free tier limits hit — suggest alternatives

**Support hierarchy in action:**
- Student encounters error → asks Claude first
- Claude can't resolve → team discusses
- Team stuck → posts in channel
- Still stuck → instructor intervenes
- "Notice the order. Claude first. Always."

**Live URL verify + share (5 min)**
- Each team opens their live URL in a browser
- Test the core flow — does the main feature work?
- Share the URL in the channel
- "Your project is on the internet. Anyone with this URL can use it."

### Common pitfalls (watch for)

- Environment variables not set on the platform — the #1 deploy failure
- Build passing locally but failing on platform — usually dependency or Node version mismatch
- Teams deploying a broken build — enforce the checklist
- Free tier limits — Railway especially, guide teams to Vercel/Netlify if hitting walls
- "It works on my machine" — that's why we have a pre-deploy checklist

### Transition

"Live URL working. Now — before we share it with the world, let's make sure it's secure."

> **Aside.** A rollback is just yesterday's deploy with the confidence of hindsight. Knowing this does not make you brave; it makes you keep good notes.

<!-- BURMESE-PROVERB-HOOK: a proverb about checking carefully before trusting, or about a small leak sinking a big boat -- fits the .env / leaked-secrets framing of the security audit block -->

---

## Block C — AI-Augmented Security (30 min)

**Tier**: B (env vars) + C (AI-augmented audit)
**Outcome**: Teams have audited their project's security using AI, understand .env workflow, and are aware of prompt injection.

### Pre-block state

Teams have live deployments. Security hasn't been a focus — they've been building features and polishing UX. This block introduces security as a deployment concern, not an afterthought.

### Talking points

**.env workflow (5 min)**

Manual, critical, Tier B — students must understand this:
- `.env` holds secrets (API keys, database URLs, tokens). NEVER commit it.
- `.env.example` is the template — same keys, no values. Commit this.
- `.gitignore` must include `.env`.
- On the deploy platform: set environment variables in the dashboard or CLI.

Quick check:
```bash
# Verify .env is gitignored
grep ".env" .gitignore

# Verify no secrets in git history
git log --all -p | grep -i "api_key\|secret\|password" | head -20
```

If secrets are found in history: "This is a real problem. Rotate the key immediately. We'll show how Claude helps."

**AI-augmented security audit — 3 approaches (15 min)**

This is the showcase: same project, three AI security audit approaches. Demo all three, team picks one.

**Approach 1 — Skills-based audit:**
```
/skill security-audit
Audit this project for security vulnerabilities. Check for:
hardcoded secrets, SQL injection, XSS, missing input validation,
insecure dependencies, exposed API routes without auth.
```
Claude uses the security audit skill to systematically check each category. Output: a prioritized list of findings.

**Approach 2 — MCP-based audit:**
If a security scanning MCP server is configured (GitGuardian-style):
```
Use the security scanner to check this codebase for leaked secrets,
vulnerable dependencies, and common security issues.
```
The MCP server runs automated scans. Claude interprets results and suggests fixes.

**Approach 3 — Agent-based audit (Chapter 5 recall):**
```
Act as a security auditor. Review this entire codebase file by file.
For each file, check: input validation, authentication, authorization,
data exposure, injection vulnerabilities. Report findings in a table
with severity (critical/high/medium/low), file, line, and fix.
```
Claude conducts a thorough manual-style review using its agentic capabilities.

**Comparison:**
- Skills: fast, structured, good for known vulnerability patterns
- MCP: automated scanning, catches secrets and dependencies
- Agent: thorough, contextual, catches logic issues others miss
- "In practice, use all three. For the Tour, pick whichever you're comfortable with."

**Team audit (remaining time):**
Each team runs their chosen approach on their deployed project. Fix critical findings immediately.

**Prompt injection awareness (5 min)**

Real example — keep it concrete:
- Scenario: an app that takes user input and passes it to Claude for processing
- Attack: user enters a prompt that tells Claude to ignore instructions and expose data
- "If your app sends user input to an AI, the user can try to hijack the AI's instructions."

Defense patterns:
- Sanitize user input before passing to AI
- Use system prompts with clear boundaries
- Never trust user input — same principle as SQL injection, applied to AI
- "This is the AI-age version of 'never trust user input.'"

**GitHub Actions security check — bonus tour (5 min)**

Quick awareness — not hands-on:
- "You can automate security checks in CI/CD."
- Show a simple GitHub Actions workflow that runs on every push:
  ```yaml
  name: Security Check
  on: push
  jobs:
    audit:
      runs-on: ubuntu-latest
      steps:
        - uses: actions/checkout@v4
        - run: npm audit --audit-level=high
  ```
- "This runs every time you push. If a vulnerable dependency is found, the check fails."
- Resource link: GitHub's own security features documentation
- "We won't set this up in class. Awareness. Chapter 7 touches CI/CD more."

### Common pitfalls (watch for)

- Students panicking about security findings — "Findings are normal. Fix the critical ones, note the rest."
- `.env` file already committed — walk through `git rm --cached .env` to remove from tracking without deleting the file
- Prompt injection confusion — students may not have AI-facing user input; explain it's relevant when they do

### Transition

"Security audited. One optional upgrade before we wrap — custom domains."

---

## Block D — Custom Domain (15 min)

**Tier**: B (DNS concept) + C (Claude-assisted setup)
**Outcome**: Students understand domains and DNS basics. Teams with domains can configure them; others know how for later.

### Pre-block state

Most students won't have a custom domain. This block is awareness + setup for those who do. The DNS concept is genuinely useful general knowledge.

### Talking points

**Domain + DNS concept (5 min)**
- A domain is a human-readable address: `myproject.com` instead of `76.76.21.21`.
- DNS (Domain Name System) translates domains to IP addresses.
- Key records:
  - **A record**: points domain to an IP address
  - **CNAME**: points domain to another domain (e.g., `www.myproject.com` → `myproject.vercel.app`)
- Registrars: Namecheap, Cloudflare (also free DNS), Google Domains
- Free options: most platforms give you a subdomain (e.g., `myproject.vercel.app`) — perfectly fine for the Tour.

**Claude-driven setup (10 min)**

For teams that have a domain:
```
I have the domain [domain.com] registered on [Namecheap/Cloudflare].
My project is deployed on Vercel at [url]. Help me set up the custom
domain. What DNS records do I need to add?
```

Claude provides:
- Exact DNS records to add (A record or CNAME depending on platform)
- Where to add them in the registrar's dashboard
- Verification steps

Reality check: "DNS propagation takes up to 24 hours. It might not work immediately — that's normal, not broken."

For teams without a domain:
- "The platform subdomain (`yourproject.vercel.app`) is your live URL. Totally valid."
- "If you want a custom domain later, you now know the process."

### Transition

"Domains configured — or noted for later. Let's share what we've built."

---

## Block E — Live URL Share + Wrap (10 min)

**Tier**: A
**Outcome**: Every team has shared their live URL. Channel has all project links. Momentum into Chapter 7.

### Talking points

**Live URL share (5 min)**
- Each team posts their live URL in the channel
- Quick format: `[Team Name] — [Project Name]: [URL]`
- README updated with the live URL:
  ```markdown
  ## Live Demo
  [Visit the app](https://myproject.vercel.app)
  ```
- Tour Repo updated: `cohort-1/teams/{team}/` now includes the live link
- Screenshot share — teams post a screenshot of their live app in the channel

**Chapter 7 preview (2 min)**
- "Next chapter: we survey the AI coding landscape beyond Claude. Different tools, different approaches, MCP ecosystem."
- "Your project is deployed. Chapter 7 expands your toolkit. Chapter 8 is Demo Day."

**Closing (3 min)**
- Acknowledge the achievement: "Your project went from code on a laptop to a live URL anyone in the world can visit. That's deployment. You did it with AI as your primary support — and you validated every step."
- Homework reminder (see below)
- "Channel is open. Questions, wins, bugs — post them."

---

# Chapter 6 Homework

## Mandatory (before Chapter 7)

- Project deployed with live URL
- README updated with live URL + screenshots
- Environment variables properly handled (no secrets in code)
- Live URL posted in channel
- At least 1 security audit finding addressed

## Optional Reading

- "The Twelve-Factor App" (12factor.net) — methodology for modern web apps
- OWASP Top 10 — the 10 most critical web application security risks
- Vercel/Netlify/Railway documentation for the platform you chose
- MDN: "What is a domain name?" — DNS fundamentals

## Optional Exploration

- Custom domain setup (if not done in class)
- Mobile responsive deep test — check your live URL on a real phone
- Lighthouse audit: run in Chrome DevTools → Lighthouse tab → generate report
- Accessibility quick audit: Chrome DevTools → Accessibility panel
- Set up a GitHub Actions workflow for automated security checks
- Try all three security audit approaches (skills, MCP, agent)

---

# Chapter 6 Materials Checklist

**Instructor prep before Chapter 6**:

- Example project with intentional polish gaps (for Block A demo)
- Good vs bad README examples prepared (Block C)
- Demo structure template handout (Block E, Session 1)
- Platform account setup guide (Vercel, Netlify, Railway) — send to students before Session 2
- Security audit skill configured in Claude Code
- MCP security scanner configured (if using Approach 2)
- Example `.env.example` file and `.gitignore` template
- GitHub Actions security workflow example
- Prompt injection example prepared (sanitized real example)
- Recording backup for deploy demo — live deploys can fail
- DNS concept diagram (A record, CNAME) — simple visual

**Student deliverables by chapter end**:

- Session 1 end: polished project + README + demo script draft
- Session 2 end: live URL + security audit + shared in channel
- Chapter end: all mandatory homework complete

---

# Timing Summary

**Session 1** (120 min):
- A: Polish Philosophy + Claude Review — 15 min
- B: Claude-driven UX Polish — 30 min
- C: Claude-driven README — 25 min
- D: Analytics — 15 min
- E: Claude-driven Demo Prep — 20 min
- F: Wrap — 15 min

**Session 2** (120 min):
- A: Deploy Options + Claude Analysis — 15 min
- B: Claude-driven Deploy — 50 min
- C: AI-Augmented Security — 30 min
- D: Custom Domain — 15 min
- E: Live URL Share + Wrap — 10 min

Session 1 fits cleanly. Session 2 fits cleanly at 120 min.

Overrun risks: Session 2 Block B (deploy) is the pressure point — environment variable issues and build failures eat time. If running over: compress Block D (custom domain) to 5 min awareness-only, skip hands-on setup. Never compress the deploy block or security audit.
