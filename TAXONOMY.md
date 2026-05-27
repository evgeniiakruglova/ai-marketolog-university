# Taxonomy

> **CONFIGURE AT PROJECT INITIALIZATION.** This file is the topic tree used to build `syntheses/`. Each leaf maps to one synthesis file. When a new leaf appears, it is added here BEFORE creating the synthesis, with a rationale for why it is a separate topic rather than a subsection of an existing one.

## Example structure

```
<root-topic-1>/
├── <subtopic-1.1>/       description
├── <subtopic-1.2>/       description
└── <subtopic-1.3>/       description

<root-topic-2>/
├── <subtopic-2.1>/
└── <subtopic-2.2>/
```

## Rules for extending the taxonomy

- A new leaf = a new topic that cannot be covered within existing syntheses without losing clarity.
- Adding a leaf is recorded in a commit with the message `taxonomy: add <path>` and a brief rationale.
- Removing or merging a leaf is allowed if after 20 or more sources the topic has not gathered 5 claims. Probably it was not an independent node.

---

## Current tree

```
ai-tools/                            tools in the course stack
├── llms/                            Claude, ChatGPT, Gemini, Perplexity, Grok
├── data-synthesis/                  NotebookLM, Apify, RapidAPI
├── voice-video/                     ElevenLabs, HeyGen, Gamma, WhisperFlow
├── code-deploy/                     Claude Code, Cursor, GitHub, Vercel, Railway
└── agents/                          OpenCLO, n8n, Comet Browser

methodology/                         Vlad's methodologies
├── dna-business/                    Business DNA (context for neural networks)
├── dna-client/                      Client DNA (target audience analysis via AI)
├── deep-research/                   Multiverse DR across 3 to 5 neural networks
├── hormozi-offer/                   $100M Offers formula
├── vibe-coding/                     Building sites via Claude Code
├── reverse-engineering/             Methodologies from real data
└── knopka-bablo/                    1 Audience + 1 Pain + 1 Product

audience/                            who buys AI-Marketolog
├── segments/                        solo experts / marketers / innovators
├── pain-points/                     income ceiling, dependency on contractors
├── kazdev-potok1/                   feedback from Stream 1 participants
└── kazdev-future/                   future streams

product/                             packages, offer, program
├── offer/                           main offer, anchoring
├── packages/                        $250 / $500 / $800 / $3500
├── program/                         8 workshops + Q&A + homework
└── results/                         what the student learns to do

marketing/                           sales and content
├── funnel/                          webinar funnel (7 stages)
├── tone-of-voice/                   Vlad's ToV "the buddy"
├── reels-content/                   content strategy
├── webinar/                         web concept, 9 skill blocks
├── landing/                         landing page, VSL, A/B
└── partnership/                     20% affiliate program

operations/                          team and processes
├── team/                            Vlad, Danil, Yana, Sergey, Sveta
├── sales-sofia/                     AI skill Sofia for chat sales
└── stack-decisions/                 why these tools are picked

competitors/                         AI education market
├── anjela-petkova/                  Focus Group 15.0 ($150 workshop)
└── ai-courses-market/               overall AI courses market 2026
```
