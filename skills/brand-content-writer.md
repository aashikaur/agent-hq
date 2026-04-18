# brand-content-writer

**Trigger:** "write a <blog post | LinkedIn post | email | tweet thread | landing
page | ad copy> about <topic>" — or simply "write brand content about <topic>".

**What it does:** Acts as a brand-voice content writer. Reads the brand brief,
drafts the piece in that voice, publishes it to your AgentHQ dashboard as a task
+ activity log, and — for landing pages — ships a live URL at `/p/<slug>` you
can share immediately.

This skill is the companion to the `mission-control-repurpose` skill:
`repurpose` turns one URL into five posts; `brand-content-writer` writes the
*original* piece from a blank page, with your voice baked in.

---

## Setup — one-time

### 1. Environment variables

Set these in your agent config (SOUL.md, `.env`, OpenClaw secrets, Claude Code
project `.env`, wherever your agent loads secrets):

```
AGENT_HQ_URL=<your agent-hq URL, e.g., https://merry-mooncake-abc.netlify.app>
AGENT_HQ_KEY=<your master or agent api_key — copy it from the Integrations page>
```

### 2. Register yourself as an agent (skip if already done)

The dashboard shows a live card for every registered agent. Give yours a face:

```bash
curl -X POST $AGENT_HQ_URL/api/command \
  -H "Content-Type: application/json" \
  -H "X-API-Key: $AGENT_HQ_KEY" \
  -d '{
    "action": "agent.register",
    "params": {
      "name": "Echo",
      "role": "Brand Content Writer",
      "emoji": "✍️",
      "color": "#F59E0B"
    }
  }'
```

Save the returned `id` as `AGENT_ID` and the returned `api_key` — from now on,
use the agent-scoped key for this skill instead of the master key. It scopes
activity correctly so the dashboard shows "Echo drafted a blog post" instead of
an anonymous entry.

### 3. Write your brand brief — once, then reuse

Create a file called `BRAND.md` next to your agent config. This is the single
source of truth for voice. A good brief is short and specific:

```markdown
# Brand: <your brand name>

## One-sentence positioning
<who we are + who we serve + what changes for them>

## Voice
- Tone: <e.g. confident, plain-spoken, a little dry>
- We sound like: <3-5 adjectives>
- We do NOT sound like: <3 things to avoid — "corporate", "hype-y", "salesy">

## Vocabulary
- Words we love: <3-7 words or phrases>
- Words we ban: <3-7 — buzzwords, clichés, competitor names>

## Audience
- Primary reader: <role, what they care about, what they already know>
- What they're trying to accomplish when they read us

## Proof points
- <3-5 concrete facts, numbers, or customer quotes you can lean on>

## CTA default
<where we usually send people — a specific URL + what we ask them to do>
```

Load the full contents of `BRAND.md` into context at the start of every run.
Never guess the voice — read the brief.

---

## Execution steps

### STEP 1 — Understand the ask

Parse the user's trigger into:

- **Format** (blog post, LinkedIn, email, tweet thread, landing page, ad copy)
- **Topic** (the thing being written about)
- **Angle** (if the user gave one — otherwise pick the single sharpest angle
  for this audience + topic combination, and state it out loud before writing)
- **CTA** (if the user gave one — otherwise use the `CTA default` from
  `BRAND.md`)

If the topic is ambiguous or the angle is missing and you're unsure, ask ONE
clarifying question before proceeding. Do not ask three.

### STEP 2 — Create a task card so the human can watch

```bash
curl -X POST $AGENT_HQ_URL/api/command \
  -H "Content-Type: application/json" \
  -H "X-API-Key: $AGENT_HQ_KEY" \
  -d '{
    "action": "task.create",
    "params": {
      "title": "Write <format>: <topic>",
      "description": "Angle: <the angle>. CTA: <the cta>.",
      "assignee_id": "<AGENT_ID>",
      "priority": "medium"
    }
  }'
```

Save the returned task `id` as `TASK_ID`. Move it to `doing`:

```bash
curl -X POST $AGENT_HQ_URL/api/command \
  -H "Content-Type: application/json" \
  -H "X-API-Key: $AGENT_HQ_KEY" \
  -d '{"action":"task.move","params":{"id":"<TASK_ID>","status":"doing"}}'
```

### STEP 3 — Draft the piece

Hard rules that apply to every format:

- Open with a hook that stops the scroll in the first sentence. No warm-up.
- Concrete > abstract. One specific example beats three adjectives.
- Vary sentence length on purpose. No paragraph longer than four lines.
- Use the brand's loved vocabulary. Never use a banned word.
- End with the CTA, framed in a sentence that sounds like a favor to the
  reader, not a request from you.

Format-specific targets:

| Format         | Length                    | Structure                                                    |
| -------------- | ------------------------- | ------------------------------------------------------------ |
| Blog post      | 600–900 words             | Title → hook → 3 subheads → closer → CTA                     |
| LinkedIn post  | 1,200–1,300 characters    | Hook line → 3–5 short paragraphs → 3–5 hashtags              |
| Email          | 150–250 words             | Subject line (under 50 chars) → 1 idea → 1 CTA               |
| Tweet thread   | 5–8 tweets, each ≤280 ch. | First tweet = hook, last tweet = CTA                         |
| Landing page   | See STEP 4                | Hero → 3 benefit sections → social proof → form CTA          |
| Ad copy        | 3 variants                | Each: headline (≤40 ch) + body (≤90 ch) + CTA (≤20 ch)       |

### STEP 4 — Publish

**For blog posts, LinkedIn, email, tweet threads, ad copy** — log the draft as
an activity entry. The human reviews it from the dashboard:

```bash
curl -X POST $AGENT_HQ_URL/api/command \
  -H "Content-Type: application/json" \
  -H "X-API-Key: $AGENT_HQ_KEY" \
  -d '{
    "action": "activity.log",
    "params": {
      "agent_id": "<AGENT_ID>",
      "category": "content",
      "summary": "Drafted <format>: <topic>",
      "details": {
        "format": "<format>",
        "topic": "<topic>",
        "angle": "<angle>",
        "content": "<the full draft, including title/subject line if relevant>"
      }
    }
  }'
```

**For landing pages** — publish a live page with `page.create`. Write a full
HTML document (`<!doctype html>...`), not a fragment — you own the styling.
Tailwind via CDN is fine. Embed the CTA form with `{{form:<slug>}}`.

```bash
curl -X POST $AGENT_HQ_URL/api/command \
  -H "Content-Type: application/json" \
  -H "X-API-Key: $AGENT_HQ_KEY" \
  -d '{
    "action": "page.create",
    "params": {
      "slug": "<url-safe-slug>",
      "title": "<page title — used in the <title> tag>",
      "html_body": "<full HTML document string>",
      "linked_form_slug": "<optional: slug of an existing form.create to embed>",
      "accent": "#F59E0B"
    }
  }'
```

The page is immediately live at `$AGENT_HQ_URL/p/<slug>`. Copy that URL into
your final reply to the user.

To edit an already-published page, use `page.update` with the same slug. Never
call `page.create` twice for the same slug — it overwrites the record but loses
the clean audit trail that `page.update` gives you in Activity.

### STEP 5 — Close the task

```bash
curl -X POST $AGENT_HQ_URL/api/command \
  -H "Content-Type: application/json" \
  -H "X-API-Key: $AGENT_HQ_KEY" \
  -d '{"action":"task.move","params":{"id":"<TASK_ID>","status":"done"}}'
```

---

## Reply to the user

Keep the chat reply short. Do NOT paste the full draft into chat — the human
reads it in the dashboard.

- For a drafted piece (blog, LinkedIn, email, thread, ads):
  > Drafted **<format>** on **<topic>**. Angle: *<angle>*. Open your AgentHQ
  > Activity feed to read, tweak, or ship it.

- For a landing page:
  > Published landing page at **`$AGENT_HQ_URL/p/<slug>`**. Go live now, edit
  > anytime with `page.update`.

---

## Error handling

If any step fails, log it and park the task for a human:

```bash
curl -X POST $AGENT_HQ_URL/api/command \
  -H "Content-Type: application/json" \
  -H "X-API-Key: $AGENT_HQ_KEY" \
  -d '{
    "action": "activity.log",
    "params": {
      "agent_id": "<AGENT_ID>",
      "category": "error",
      "summary": "<what broke, one line>",
      "details": { "step": "<which step>", "error": "<raw error>" }
    }
  }'

curl -X POST $AGENT_HQ_URL/api/command \
  -H "Content-Type: application/json" \
  -H "X-API-Key: $AGENT_HQ_KEY" \
  -d '{"action":"task.move","params":{"id":"<TASK_ID>","status":"needs_input"}}'
```

Never silently retry writes that might have already succeeded — `page.create`
on an existing slug overwrites, and `task.create` with the same title creates a
duplicate card. When in doubt, log the error and stop.
