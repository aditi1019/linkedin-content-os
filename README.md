# LinkedIn Content OS

A 29-file operating system for LinkedIn content, built to run inside Claude or Claude Code. It replaces "what should I post today" with a pipeline: find real signal, understand the buyer, write a post that earns attention, keep it in your voice, convert comments into pipeline, and feed performance data back into the next decision.

This is not a prompt library. It is a system. Each module takes a defined input, applies a defined process, and produces a defined output that the next module consumes. Treat each `.md` file as an executable unit — open it, copy the `# Prompt` block at the bottom, paste it into Claude with the requested inputs, and run it.

---

## Why this exists

Most creators fail at LinkedIn for one of three reasons:

1. **They guess what to write about.** No signal, no data, just vibes and competitor-watching. Output is generic because the input was generic.
2. **They write posts that don't convert.** Good hook, no architecture — the post entertains but creates no path to a DM, a lead magnet, or a sale.
3. **They have no feedback loop.** Every post is a one-off. Nothing learned from post 40 makes post 41 better.

This system closes all three gaps. Signal Intelligence and Buyer Intelligence solve (1). Hook Arsenal and Post Architecture Vault solve (2). Comment-to-Pipeline Engine and Iteration Intelligence solve (3). Voice/Slop Firewall sits across all of it as a quality gate, because none of the above matters if the output reads like it was written by an AI.

---

## How the system fits together

```
                    ┌────────────────────┐
                    │ SIGNAL INTELLIGENCE │  What is my ICP talking about right now?
                    └──────────┬──────────┘
                               │ ranked topic clusters + angles
                               ▼
                    ┌────────────────────┐
                    │ BUYER INTELLIGENCE  │  How do they talk about it? What do they fear/want?
                    └──────────┬──────────┘
                               │ vocabulary, pains, triggers
                               ▼
        ┌──────────────────────┴──────────────────────┐
        ▼                                              ▼
┌───────────────┐                          ┌─────────────────────────┐
│  HOOK ARSENAL  │ ───── hook + angle ────▶ │ POST ARCHITECTURE VAULT │
└───────────────┘                          └────────────┬────────────┘
                                                          │ draft post
                                                          ▼
                                            ┌───────────────────────┐
                                            │ VOICE / SLOP FIREWALL │  Does this sound like a human? Like ME?
                                            └────────────┬──────────┘
                                                          │ approved post
                                                          ▼
                                                     [ PUBLISH ]
                                                          │ comments roll in
                                                          ▼
                                   ┌─────────────────────────────────┐
                                   │ COMMENT-TO-PIPELINE ENGINE       │  Turn comments into qualified DMs
                                   └────────────────┬──────────────────┘
                                                     │ pipeline data
                                                     ▼
                                   ┌─────────────────────────────────┐
                                   │ ITERATION INTELLIGENCE           │  What worked? What's next?
                                   └────────────────┬──────────────────┘
                                                     │ next 5-10 angles
                                                     └──────────────► back to SIGNAL INTELLIGENCE
```

The loop is circular by design. Iteration Intelligence's `next-content.md` output is a direct input to Signal Intelligence's next run — performance data sharpens future topic selection instead of evaporating after each post.

---

## Module reference

### 1. `signal-intelligence/`
**Purpose:** Find what your ICP is actively talking about right now, across Reddit, X, Hacker News, Quora, YouTube comments, Google Trends, and Google Search. Filters noise, clusters recurring themes, ranks opportunities, and converts them into content angles.

| File | Role |
|---|---|
| `source-scraper.md` | Pulls raw, unfiltered signal from all 7 sources |
| `relevancy-gate.md` | Filters noise, scores each item for ICP relevance |
| `cluster-engine.md` | Groups surviving signal into themes, ranks by opportunity |
| `angle-generator.md` | Converts top clusters into concrete, postable content angles |

**Run order:** `source-scraper` → `relevancy-gate` → `cluster-engine` → `angle-generator`

### 2. `buyer-intelligence/`
**Purpose:** Build the language map of your ICP — their exact vocabulary, fears, desired outcomes, false beliefs, objections, and buying triggers — so content reads as buyer-native, not marketing-generic.

| File | Role |
|---|---|
| `icp-language-map.md` | Master map of how the ICP thinks and talks |
| `vocab-extractor.md` | Pulls raw vocabulary and phrases from real source text |
| `pain-point-mapper.md` | Maps pains, fears, desired outcomes, false beliefs |
| `trigger-phrases.md` | Buying triggers, objections, decision criteria, ready-to-use messaging |

**Run order:** `vocab-extractor` → `pain-point-mapper` → `trigger-phrases` → `icp-language-map` (synthesizes the other three)

### 3. `hook-arsenal/`
**Purpose:** Opening lines that stop the scroll. 15 documented hook patterns (Curiosity, Contrarian, Story, Data, Mistake, Framework, Prediction, Authority, Before/After, List, Case Study, Question, How-to, Opinion, Shock), each with a formula, template, examples, and explicit usage boundaries.

| File | Role |
|---|---|
| `hook-patterns.md` | The full 15-pattern reference catalog |
| `hook-generator.md` | Generates new hooks from a topic/angle using the catalog |
| `hook-score.md` | Scores a candidate hook 0-100 against a weighted rubric |
| `rehook-writer.md` | Rewrites an underperforming hook using a different pattern |

**Run order:** `hook-generator` (or `rehook-writer` for existing posts) → `hook-score` to validate before drafting the full post

### 4. `post-architecture-vault/`
**Purpose:** Full post templates covering all 12 required post types (Authority, Lead Magnet, Story, Case Study, Framework, Carousel, Launch, Opinion, Educational, Personal, Proof, Behind the Scenes), each with a line-by-line skeleton and worked examples.

| File | Covers |
|---|---|
| `authority-builder.md` | Authority, Framework, Educational |
| `lead-magnet-drop.md` | Lead Magnet, Launch, Carousel |
| `myth-buster.md` | Opinion/Contrarian, Proof |
| `case-study-frame.md` | Case Study, Before/After |
| `engagement-driver.md` | Story, Personal, Behind the Scenes |

**Run order:** Pick the file matching your chosen post type from `angle-generator.md` output, feed it the angle + a hook from `hook-arsenal/`.

### 5. `voice-slop-firewall/`
**Purpose:** The quality gate. Detects AI-isms, fluff, clichés, generic advice, and repetition; scores readability, emotional impact, originality, and voice match; blocks publishing until the post passes.

| File | Role |
|---|---|
| `voice-memory.md` | Builds and maintains your persistent voice profile from real writing samples |
| `slop-check.md` | Scans a draft for AI-tells, fluff, clichés, generic advice, repetition |
| `voice-score.md` | Scores a draft 0-100 on readability, emotional impact, originality, voice match |
| `final-review.md` | Runs slop-check + voice-score together, pass/fail gate before publishing |

**Run order:** `voice-memory` (once, then update periodically) → every draft goes through `final-review.md` before it ships.

### 6. `comment-to-pipeline-engine/`
**Purpose:** Turns comments on your posts into qualified inbound pipeline — keyword-triggered detection, DM qualification, trust-building conversation scripts, objection handling, and timed offers, with CRM logging.

| File | Role |
|---|---|
| `keyword-trigger.md` | Scans comments for buying-intent keywords, triggers the right next action |
| `qualify-sequence.md` | Structured DM qualification sequence |
| `dm-framework.md` | DM openers, conversation flow, trust-building, objection-handling scripts |
| `offer-timing.md` | When/how to introduce the offer, plus CRM logging structure |

**Run order:** `keyword-trigger` (per comment) → `qualify-sequence` (per qualified lead) → `dm-framework` (run the conversation) → `offer-timing` (close or log)

### 7. `iteration-intelligence/`
**Purpose:** Closes the loop. Audits post performance, scores topics by composite signal strength, recommends the next batch of content, and attributes pipeline/revenue back to the post, topic, and hook pattern that produced it.

| File | Role |
|---|---|
| `post-audit.md` | Structured audit of what worked/didn't and why |
| `signal-score.md` | Composite 0-100 score per post/topic |
| `next-content.md` | Ranked recommendation of next 5-10 pieces of content |
| `pipeline-tracker.md` | Attributes pipeline/revenue back to post → topic → hook pattern |

**Run order:** `post-audit` → `signal-score` → `pipeline-tracker` → `next-content` (feeds back into `signal-intelligence/`)

---

## How to use this system

1. **Cold start:** Run `buyer-intelligence/vocab-extractor.md` and `pain-point-mapper.md` first — every other module assumes you know your ICP's language. Then run `voice-slop-firewall/voice-memory.md` once against 5-10 samples of your own writing.
2. **Weekly cycle:** `signal-intelligence/` (full pipeline) → pick 3-5 angles → `hook-arsenal/` + `post-architecture-vault/` per post → `voice-slop-firewall/final-review.md` before publishing.
3. **Per published post:** Run `comment-to-pipeline-engine/` modules as comments come in (don't batch — buying-intent windows close fast).
4. **Weekly or biweekly:** Run `iteration-intelligence/` end to end. Its `next-content.md` output becomes next week's starting angle list — skip a fresh `signal-intelligence/` pass if the prior week's recommendations are still unexploited.

## File format

Every module file follows the same nine-section structure: `Purpose`, `Inputs`, `System Role`, `Instructions`, `Rules`, `Workflow`, `Framework`, `Output Format`, `Examples`, `Prompt`. The `# Prompt` section at the bottom of each file is the copy-paste-ready Claude prompt — everything above it is documentation for the human operator.

## Conventions used throughout

- All worked examples across all 29 files use a single consistent example ICP (fractional CFOs serving venture-backed B2B SaaS startups) so modules can be read end-to-end as one coherent worked case, not 29 disconnected demos.
- No module fabricates data. Every prompt instructs the model to flag insufficient input rather than invent sources, quotes, or numbers.
- Every scoring module (`relevancy-gate`, `hook-score`, `voice-score`, `signal-score`) uses an explicit weighted rubric with banded interpretation — never an unexplained number.
