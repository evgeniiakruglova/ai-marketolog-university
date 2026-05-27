# Methodology for working with sources

These are the rules. If a rule gets in the way, change the rule, do not bypass it. Any deviation must be recorded in a comment on the relevant file.

---

## 1. Mission

Collect and systematize the knowledge needed to **develop and scale the AI-Marketolog product by Vlad Yasko (formerly AI-Kovcheg), a flagship educational program on AI tools for marketing, sales, and content, where one person replaces a department of 12 ("Factory in your pocket")**.

"Grounded" means every product or marketing decision in the course can be tied to a claim based on customer development, stream experience, and lecture materials.

The knowledge base does not replace the landing page, the course, or the content. It **justifies and validates** them.

### 1.1 Existing internal project knowledge (seed)

Before the Universe was created, the project already had a structured context library. All these documents are **primary internal sources, relevance = 5**:

- `README.md` product index, links to landing page, GitHub, stream status
- `00_overview.md` general AI-Marketolog context (formerly AI-Kovcheg)
- `product/01_offer_packages.md` main offer, packages $250 to $3500, anchoring, guarantees
- `product/02_program_structure.md` course program, methodologies, tools
- `content/01_funnel_v2.md` webinar funnel v2, 7 stages, competitor Anjela Petkova
- `content/02_tone_of_voice.md` full ToV of Vlad, "the buddy who hacked the system"
- `landing/01_landing_concept.md` web concept, 9 skill blocks
- `research/01_workshops_potok1.md` 8 workshops of Stream 1 (historical data)
- `research/02_qa_sessions.md` Q&A sessions of Stream 1, tool stack
- `research/03_stratsessions_cases.md` 6 strategy sessions with Stream 1 participants (Viktoria Kova, Anna Shimko, Jenya Kruglova, Stas Shevchuk, Katerina Degtyar, Sofia Drobinina)
- `team/01_team_and_processes.md` team: Vlad, Danil, Yana, Sergey, Sveta, plus Sofia skill
- `resources/01_potok2_launch_links.md` Stream 2: prices, WayForPay, landing page, GitHub

**Rule:** any proposal from the Universe that contradicts the content of these files is formalized as a `contradiction` against the corresponding internal source. Never silently ignored.

---

## 2. Scope (relevance filter)

See also `TAXONOMY.md` for the topic tree used to build syntheses. This section describes the **accept/reject triggers** for sources.

### In-scope (any trigger means we process)

**AI tools for marketing and sales:**
- Claude (Code, Projects, API), ChatGPT, Gemini, Perplexity, Grok: reviews, benchmarks, new features
- NotebookLM, Apify, RapidAPI: data and synthesis
- ElevenLabs, HeyGen, Gamma App, Nano Banana Pro: visuals and content
- OpenCLO, n8n, agents: automation

**Vlad's marketing methodologies:**
- Business DNA, Client DNA, Deep Research, Hormozi offer, Ben Hunt Ladder
- Vibe-coding (Claude Code into Vercel/Railway)
- Funnels, landing pages, warm-ups, converters

**Product audience (3 segments):**
- Solo experts, marketers/producers, innovators
- Cases from Stream 1 participants, feedback, customer development

**Competitors and market:**
- Anjela Petkova, AI courses, infogypsy launches, CIS education market
- AI education trends 2026

**Content and platforms:**
- Instagram/TikTok/Threads/Telegram for warm-ups
- VSL, landing pages, funnels
- Affiliate program

### Out-of-scope (reject immediately)

- Helping professions specifics (psychology, NLP, coaching). That belongs to the `struchaev-yasko/` project
- Investments, crypto, real estate
- Technical AI tutorials with no marketing application
- Geek news about models with no practical value

### Borderline

If unsure, the source goes into `sources/_borderline/` with a note explaining the reason. Inclusion is escalated to the user.

---

## 3. Source quality (0 to 10 points)

Scored by checklist:

| Signal | Points |
| --- | --- |
| Primary source (whitepaper, peer-reviewed paper, official protocol docs, raw dataset) | +2 |
| Author identifiable with track record (researcher, protocol team, academic affiliation) | +1 |
| Has formulas or proofs | +1 |
| Has empirical data: backtests, on-chain analysis with described methodology | +2 |
| Code and data publicly reproducible | +1 |
| Freshness within 24 months (DeFi mutates fast; CPMM math from 2020 is a separate case, not penalized) | +1 |
| Cited by other authoritative sources | +1 |
| No empty "this is not financial advice" disclaimers | +1 |

Flags (do not affect the score, but recorded in `meta.yaml`):

- `bias.protocol_sponsored: true` material sponsored by a protocol, needs independent verification
- `bias.marketing: true` sales tone, low on substance

### Action thresholds

| Score | Action |
| --- | --- |
| 7 to 10 | Canonical: full conspect plus 5 to 15 atomic notes plus claims |
| 4 to 6 | Supporting: conspect plus 2 to 5 notes |
| 1 to 3 | Mention: one note with link, source archived |
| 0 | Reject, reason in `sources/_rejected/<id>/reason.md`. The raw source is still saved; rejections can be reviewed later. |

---

## 4. Pipeline for processing one link

```
URL
 ├─ 1. Fetch        → sources/<id>/original.<ext> + meta.yaml (url, fetched_at, title, author, date, type)
 ├─ 2. Relevance    → score against §2 (0 to 5). If 0 → _rejected/
 ├─ 3. Quality      → score §3 (0 to 10). Log in meta.yaml.
 ├─ 4. Conspect     → sources/<id>/conspect.md (structured exposition, see §6)
 ├─ 5. Atomize      → notes/n-<slug>.md × N (see §7)
 ├─ 6. Claims       → claims/c-<NNNN>.md × M (see §8)
 ├─ 7. Link extract → all outbound URLs → queue/to-follow.md with parent_id and anchor_text
 ├─ 8. Synthesis    → update syntheses/<topic>.md if the picture changed (see §9)
 ├─ 9. Graph        → graph/edges.jsonl: one line per edge (source→note, note→claim, note→note, note→source, etc.)
 └─10. Index        → add or update row in INDEX.md
```

Idempotency: re-running on the same URL does not create duplicates. Checked by canonical URL in `meta.yaml` of all existing sources.

---

## 5. Depth and recursion

- **BFS** from the user's root link, down to **depth 3**.
- At each depth, a link is fetched only if predicted relevance is at least 2.
- **Hard cap**: 50 new sources per root per session. The rest goes to `queue/to-follow.md` for later.
- Deduplication by canonical URL (strip utm_*, fbclid, ref=, and other tracking).
- Cycles are caught via `graph/edges.jsonl`.
- YouTube: pull the transcript (official preferred, otherwise Whisper), save to `transcript.txt`, treat as text. Cite key timestamps in `conspect.md`.
- PDF: convert to text, keep the original alongside.
- Paywall or JS-rendered: if text cannot be pulled, go to `_borderline/` flagged `fetch_failed`, escalate to the user.

---

## 6. Conspect format (`conspect.md`)

Required sections:

```markdown
# <title> conspect

**Source**: <url>
**Author(s)**: ...
**Published**: YYYY-MM-DD
**Quality**: X/10
**Relevance**: Y/5
**Fetched**: YYYY-MM-DD

## TL;DR

3 to 5 sentences. What the source says and why it matters for us.

## Thesis

The author's main claim. In one sentence.

## Key points

- Fact/thesis 1: brief explanation
- ...

## Methods / evidence

How does the author argue? Math model, backtest, empirics, expert opinion?

## Relevance to project

Specifically: which of our hypotheses this supports, refutes, or refines.

## Extracted artefacts

- Notes: [n-slug-1], [n-slug-2]
- Claims: [c-0001]
- Contradictions: [contradiction-007]

## Outbound links (tracked)

- [URL] anchor text, predicted relevance X/5, (queued | ignored: reason)

## Verbatim quotes (if critical)

> "..." with section or timestamp citation
```

---

## 7. Atomic notes (Zettelkasten-style)

Rules:

1. **One idea = one file.** If a note turns out to contain two ideas, split it.
2. **Title is a statement.** "Impermanent loss grows quadratically with price divergence" yes. "About IL" no.
3. **Body 3 to 10 sentences.** Anything longer goes to synthesis, not the note.
4. **Required frontmatter** (YAML):
   ```yaml
   ---
   id: n-il-grows-quadratically
   title: Impermanent loss grows quadratically with price divergence in CPMM
   tags: [impermanent-loss, cpmm, math]
   sources: [src-20260420-uniswap-v2-core]
   confidence: H | M | L
   created: 2026-04-20
   supersedes: [] # ids of other notes this replaces
   superseded_by: null
   ---
   ```
5. **Required Links section** at the bottom: backlinks and related notes with link type:
   - `supports: [n-...]` confirms
   - `refines: [n-...]` clarifies
   - `contradicts: [n-...]` contradicts
   - `generalizes: [n-...]` generalizes
6. **Every link is bidirectional.** If A links to B, then B must have a back-link.
7. **Language** Russian or English, whichever fits the idea. Frontmatter is always English.

---

## 8. Claim format (`claims/`)

A claim is a **verifiable** statement about the project's domain, with a direct implication for code, strategy, or decision.

```markdown
---
id: c-0001
statement: '<verifiable one-sentence statement, e.g. "Metric X on events of type Y exceeds threshold Z over horizon H">'
domain: [<topic-1>, <topic-2>, ...]
confidence: M
evidence: [n-slot-1, n-slot-2]
contradictions: []
sources: [src-..., src-...]
testable: true
test_method: '<how to test: backtest / experiment / data>'
implication_for_project: "<what this means for project code or strategy>"
created: 2026-04-20
---

# <repeat the statement as the header>

Detailed exposition of 5 to 15 sentences: context, boundaries of applicability, tricky cases.
```

---

## 9. Syntheses (`syntheses/`)

One document per taxonomy leaf (see TAXONOMY.md). Maximum about 3000 words. Structure:

```markdown
# Synthesis: <topic>

_Last updated: YYYY-MM-DD based on N sources, M claims_

## Current understanding

Consolidated view.

## Evidence base

Table: claim, confidence, evidence count, key source.

## Open questions

What we still do not know that we need to find out.

## Contradictions

Unresolved conflicts. Links to `contradictions/`.

## Strategy implications

What this means for the bot right now.

## Changelog

- YYYY-MM-DD: added src-..., rewrote section X
```

Rule: **do not append, rewrite** on substantive changes. Previous versions live in git history.

---

## 10. Contradictions

When two sources or claims do not agree:

1. Create `contradictions/contr-<NNN>.md`.
2. Both notes get marked `confidence: M` (until resolved).
3. In `syntheses/<topic>.md` the Contradictions section links to the contradiction file.
4. Resolution = new claim plus updated confidence on both source notes (plus supersedes if one is found wrong).

---

## 11. IDs and naming

| Type | Format | Example |
| --- | --- | --- |
| Source | `src-YYYYMMDD-<slug>` | `src-20260420-uniswap-v3-whitepaper` |
| Note | `n-<slug>` (3 to 5 words kebab) | `n-fee-apr-vs-il-breakeven` |
| Claim | `c-<NNNN>` (zero-padded) | `c-0042` |
| Synthesis | `syn-<topic>` (taxonomy leaf) | `syn-impermanent-loss` |
| Contradiction | `contr-<NNN>` | `contr-007` |
| Verdict | `v-<slug>` | `v-narrow-range-in-high-vol-is-bad` |

Slug = lowercase, kebab-case, no stop words.

---

## 12. Relationship graph (`graph/edges.jsonl`)

One edge per line:

```json
{"from":"src-20260420-x","to":"n-fee-apr-breakeven","type":"produced","ts":"2026-04-20T12:34:56Z"}
{"from":"n-a","to":"n-b","type":"contradicts"}
{"from":"n-a","to":"c-0001","type":"supports"}
```

Edge types: `produced`, `supports`, `refines`, `contradicts`, `generalizes`, `supersedes`, `cited_by`.

The graph is there to quickly answer questions like "which sources support claim X", "what contradicts note Y", "which notes are orphaned".

---

## 13. Index (`INDEX.md`)

A flat table with sections: Sources, Notes, Claims, Syntheses, Contradictions, Verdicts. Updated at step 10 of the pipeline.

---

## 14. Bridge to product (when the user asks "what do we have on strategy/code/product")

This section explains how the Universe compares collected knowledge with the actual state of the project (code, strategy, documentation) and produces a gap report.

Procedure:

1. Read all `syntheses/*.md` and `claims/*.md` that have `implication_for_<...>` (a field in the claim frontmatter).
2. Read live strategy, code, and docs of the project:
   - `product/01_offer_packages.md` current offer and packages
   - `product/02_program_structure.md` course program
   - `content/01_funnel_v2.md` webinar funnel
   - `content/02_tone_of_voice.md` Vlad's ToV (for all texts)
   - `landing/01_landing_concept.md` web structure
   - `team/01_team_and_processes.md` team and process status
   - `resources/01_potok2_launch_links.md` active landing page, prices, WayForPay
   - **Active landing code:** https://github.com/yasikvlad/ai-marketolog (external repo)
3. Build a mapping table: `claim → expected behavior (doc+code) → actual behavior → gap`.
4. Produce a report like: "claim c-NNN says X, doc §Y declares Z, but code in `path/file.ts:42` does W. Mismatch, proposed fix attached."
5. **No automatic edits.** Code changes only happen after explicit user approval.

---

## 15. Boundaries (what we do NOT do)

- Do not summarize emptiness: if a source turns out to be water content, place it in `_rejected/` with a reason rather than writing a duty conspect.
- Do not restate what other notes already say. Link instead.
- Do not generate claims with no evidence base. No evidence, no claim.
- Do not apply knowledge to code without a user request.
- Do not edit other people's comments or data inside `sources/`. The original is immutable; all interpretation goes in `conspect.md`.

---

## 16. Escalation

If anything is unclear at any step, drop it into `queue/escalation.md` with a question to the user. Better to ask than to invent.
