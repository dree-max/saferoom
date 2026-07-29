# SafeRoom Landing Page Blueprint
*A safe playground for AI coding agents before they touch production*

---

## 1. PAGE STRUCTURE & WIREFRAME

### Above the Fold (Hero Section)

**Layout**: Centered headline stack over a dark terminal-style background. Left side: headline, subheadline, CTA, trust line. Right side (or below on mobile): animated/static visual of a diff view — file changes, red/green line changes, a green "Approved" stamp overlay.

**Primary Headline**:
> Let your AI agent break things — just not your production.

**Subheadline**:
> SafeRoom clones your app, strips your real credentials, and gives your coding agent a sandbox to run wild in. You review the diff. You approve what ships. Nothing touches prod without your sign-off.

**Hero Visual**: A stylized "before/after" split — left panel shows a chaotic terminal with a red "DROP TABLE" flash and a cracked database icon; right panel shows the same action happening inside a clean sandboxed container labeled "SafeRoom," with a calm audit log scrolling beside it.

**Primary CTA Button**: `Start Your First Sandbox — Free` (bright green/lime on dark background, rounded, slightly oversized)

**Social Proof Element**: Small line beneath CTA — "Built for founders shipping with Cursor & Claude Code" with tiny logos of Cursor and Claude Code.

---

### Trust Indicators Strip

**Customer Logos**: Placeholder row for "As seen in / used alongside" — Cursor, Claude Code, Replit, GitHub (tool logos, not customer logos, since this is pre-launch/early traction)

**Testimonial Quote** (short):
> "I stopped holding my breath every time I let an agent touch my repo."
> — Early beta user, solo SaaS founder

**Stats/Numbers**:
- "10 founders already sandboxing their agents"
- "0 production incidents since switching"
- "100% of agent actions logged, every time"

---

## 2. PROBLEM/PAIN SECTION

**Section Headline**:
> AI agents move fast. That's exactly the problem.

**Pain Points**:
- **One bad prompt, one dead database.** Your agent misreads an instruction and drops a production table — no undo button.
- **Credentials leak by accident.** Agents with real API keys and DB access are one hallucination away from a breach.
- **You can't watch every keystroke.** Agents refactor entire backends in minutes — far faster than any human can review in real time.
- **Existing staging tools weren't built for this.** Generic staging environments don't log agent-specific actions, screenshot UI state, or make instant rollback obvious.

**Visual Element**: Simple 3-icon strip — cracked database, leaking key, broken route — each with a one-line caption under it ("Data loss," "Credential leaks," "Breaking changes").

---

## 3. SOLUTION OVERVIEW

**Section Headline**:
> Give your agent a room to work in — not the keys to the house.

**Value Proposition**:
SafeRoom spins up an isolated, containerized clone of your app in seconds. Your agent gets a realistic environment to work in — fake credentials, real file structure — while your actual production system stays completely untouched. Every action is logged. Every change is reviewable. Nothing reaches production without your explicit approval.

**Key Benefits**:
- **Work at full AI speed, without the fear.** Let your agent refactor, build, and experiment freely inside the sandbox.
- **Never expose real credentials again.** Environment variables are swapped for safe stand-ins automatically.
- **See exactly what happened.** Full audit trail — file diffs, commands run, DB mutations, API calls, and UI screenshots.
- **Approve, don't guess.** Review a clean diff and sign off before anything ships to production.

**Demo/Preview**: Screenshot mockup of the SafeRoom dashboard — a diff viewer on the left, an activity log (timestamped commands/API calls) on the right, and an "Approve" / "Reject" button pair at the bottom.

---

## 4. HOW IT WORKS

**Section Headline**:
> From risky to reviewed, in three steps.

**Steps**:
1. **Spin up a sandbox** — Run one CLI command. SafeRoom clones your repo and app environment into an isolated container with dummy credentials.
2. **Let your agent run free** — Point Cursor, Claude Code, or your agent of choice at the sandbox. It codes, tests, and iterates without any risk to your real system.
3. **Review, then ship** — SafeRoom hands you a full audit trail and clean diff. Approve what works, discard what doesn't, and push only the good stuff to production.

**Visual Treatment**: Horizontal 3-step flow with numbered icons (terminal → robot/gear → checkmark), connected by a dotted line.

---

## 5. FEATURES SECTION

**Section Headline**:
> Built specifically for AI agents — not generic staging

**Feature Blocks**:

- **App Cloning**
  - Description: Instantly clone your real repo and environment structure into a fully isolated container — no manual setup.
  - Icon: layered boxes / container icon

- **Credential Isolation**
  - Description: Real API keys and database credentials are swapped for dummy equivalents automatically, so your agent never touches the real thing.
  - Icon: shield with a key

- **Full Action Logging**
  - Description: Every file change, command run, and database mutation is captured and timestamped — nothing happens in the dark.
  - Icon: scrolling log / list icon

- **Visual Diff & Screenshots**
  - Description: See exactly what changed with clean Git diffs, plus headless-browser screenshots of the resulting UI.
  - Icon: side-by-side comparison icon

- **One-Click Approval Gate**
  - Description: Nothing reaches production until you review and approve — sign-off is the gate, not an afterthought.
  - Icon: checkmark stamp

- **CLI-First Workflow**
  - Description: Spin up and tear down sandboxes with a single command — fits into the workflow you already use.
  - Icon: terminal / command-line icon

---

## 6. SOCIAL PROOF SECTION

**Section Headline**:
> Founders are already sleeping better

**Testimonials**:

- **Testimonial 1**:
  > "The first time my agent tried to run a migration that would've wiped a table, I caught it in the sandbox diff before it ever got near prod. That alone paid for the subscription."
  — Solo founder, early beta cohort
  Photo: casual headshot, home-office background

- **Testimonial 2**:
  > "I finally let my agent work unsupervised overnight. Woke up to a clean diff and an audit log instead of a Slack alert about downtime."
  — Indie SaaS builder, beta user
  Photo: casual headshot, coffee shop background

**Alternative Social Proof**: "As featured in r/AI_Agents discussions on AI safety tooling" + small Reddit/community mention badges.

---

## 7. PRICING SECTION

**Section Headline**:
> Simple pricing. Pick your speed.

**Tiers**:

- **Starter — $49/month**
  - Features: App cloning, credential isolation, basic activity logging, 1 active sandbox
  - CTA: `Start Sandboxing`
  - Best for: Solo founders and indie hackers testing the waters

- **Pro — $199/month**
  - Features: Everything in Starter, plus detailed logging, UI screenshots, real-time updates, unlimited sandboxes
  - CTA: `Go Pro`
  - Best for: Founders shipping fast with multiple active projects

- **Enterprise — $500–$2,000/month**
  - Features: Custom integrations, compliance-ready logs, dedicated support, team seats
  - CTA: `Talk to Us`
  - Best for: Small tech teams and companies with compliance needs

*Note: Usage-based option (cents per agent run) available for teams with spiky usage — mention as a footnote under pricing table.*

---

## 8. FAQ SECTION

**Section Headline**:
> Questions, answered

1. **Q**: Do I need to change how I use Cursor or Claude Code?
   **A**: No. SafeRoom sits alongside your existing workflow — point your agent at the sandbox instead of your live repo, and everything else stays the same.

2. **Q**: How is this different from a normal staging environment?
   **A**: Staging environments weren't built for autonomous agents. SafeRoom logs every agent action specifically, swaps in fake credentials automatically, and gives you a review gate before anything ships.

3. **Q**: What happens to my real credentials?
   **A**: They're never exposed to the sandbox. SafeRoom auto-generates dummy equivalents through environment templating, so your agent works against realistic-but-fake data.

4. **Q**: How long does it take to set up?
   **A**: Minutes. Run one CLI command and SafeRoom clones your repo and environment into an isolated container automatically.

5. **Q**: What if I want to reject a change the agent made?
   **A**: Just discard it. Nothing the agent does inside the sandbox affects production until you explicitly approve the diff.

6. **Q**: Is there a free way to try it?
   **A**: Yes — grab our AI Safety Sandbox Guide (free PDF) to see how the workflow works, or start directly on the Starter plan.

7. **Q**: What agents and tools does SafeRoom support?
   **A**: SafeRoom is built to work with Cursor, Claude Code, and other coding agents that operate on a local or remote repo.

---

## 9. FINAL CTA SECTION

**Headline**:
> Your next agent run doesn't have to be a gamble.

**Supporting Text**:
Join the founders who sandbox first and ship with confidence. Set up your first SafeRoom in minutes — no production risk required.

**CTA Button**: `Start Your First Sandbox — Free`

**Risk Reversal**: "No credit card required to start. Cancel anytime."

**Secondary CTA**: `Download the Free AI Safety Guide` (links to lead magnet PDF)

---

## 10. FOOTER

**Company Info**: SafeRoom — [contact email] — [address/legal placeholder]

**Links**: Product · Pricing · FAQ · Blog · Docs · Privacy Policy · Terms of Service

**Social Media**: Twitter/X · GitHub · LinkedIn

---

## COPY GUIDELINES

- **Tone**: Direct, technically credible, calm confidence — speaks developer-to-developer, not corporate-to-customer. Avoid hype language; let the "production database wipe" fear speak for itself.
- **Reading Level**: Keep sentences short and technical terms precise (this audience is developers — don't dumb down the tech, but keep sentence structure simple).
- **Keywords**: "AI coding agent," "sandbox," "production safety," "AI agent security," "Claude Code," "Cursor," "code review gate"
- **Scannability**: Heavy use of bold lead-ins on bullets, short paragraphs (2-3 lines max), clear section headers every 300-400 words of scroll.

---

## TECHNICAL NOTES

- **Mobile-first**: Hero visual should collapse to a single stacked diff-view graphic on mobile; trust strip logos wrap to 2 rows.
- **Loading Speed**: Keep hero visual as SVG/lightweight image, not video, for fast first paint. Lazy-load testimonial photos and pricing icons.
- **A/B Testing candidates**:
  - Hero headline: fear-based ("Let your AI agent break things — just not your production") vs. benefit-based ("Ship AI-generated code with total confidence")
  - Primary CTA copy: "Start Your First Sandbox — Free" vs. "Try SafeRoom Free"
  - Pricing anchor: leading with Starter vs. leading with Pro tier
