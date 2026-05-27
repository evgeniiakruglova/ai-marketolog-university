# AI-Marketolog (Universe / Knowledge Base)

A ready-to-use Zettelkasten knowledge base for Vlad Yasko's **AI-Marketolog** product. 136 files: primary sources, atomic notes, verifiable claims, syntheses, contradictions, templates.

This is not a link dump. It is a working base where every meaning is backed by a primary source and linked to others through a graph.

---

## How to install (3 options)

### Option 1. Easiest, the Download ZIP button
1. Click the green **`< > Code`** button at the top of the page, then **Download ZIP**
2. Unpack the archive
3. Rename the folder to `university/` and place it inside your project

### Option 2. One terminal command
```bash
curl -L https://github.com/evgeniiakruglova/ai-marketolog-university/archive/refs/heads/main.zip -o university.zip && unzip university.zip && mv ai-marketolog-university-main university && rm university.zip
```

### Option 3. Via git (if you want to pull updates)
```bash
git clone https://github.com/evgeniiakruglova/ai-marketolog-university.git university
```

---

## How to use

1. Open the project folder in Claude Code: run `claude` from the directory
2. Drop a new link or transcript to Claude. It will land in `queue/inbox.md` and run through the pipeline (`METHODOLOGY.md` §4: fetch, classify, score, conspect, atomize, recurse)
3. Ask "what do we have on topic X" and Claude will pull `syntheses/` and `claims/` and return an answer with citations

Detailed pipeline rules are in [METHODOLOGY.md](METHODOLOGY.md).
Topic map is in [TAXONOMY.md](TAXONOMY.md).
All materials are in [INDEX.md](INDEX.md).

---

## Structure

| Folder | What is inside |
|---|---|
| `sources/` | Primary sources as-is: HTML, PDF, transcripts. One source = one folder with `meta.yaml` plus `conspect.md` |
| `notes/` | Atomic notes (Zettelkasten): one idea, one file |
| `claims/` | Verifiable claims backed by evidence |
| `syntheses/` | Summary documents on taxonomy topics (up to 3000 words) |
| `contradictions/` | Recorded contradictions between sources |
| `verdicts/` | Final conclusions: what works, what does not |
| `experiments/` | Code and experiment results to validate claims |
| `graph/edges.jsonl` | Machine-readable graph of relationships |
| `queue/` | inbox, to-follow, escalation work queues |
| `_templates/` | Templates for new entries |

---

## What is already extracted

- **36** atomic notes
- **11** verifiable claims
- **3** syntheses (offer/positioning, funnel, methodology)
- **4** recorded contradictions (3 resolved)
- **16** seed sources plus 4 new ones

The core meanings of the product:
- core metaphor "Factory in your pocket" (1 person = 12)
- 27 AI employees, 63 neural networks, 16 formats
- 7 proprietary methodologies by Vlad, the main IP
- two-channel funnel: landing page plus Telegram

---

## Contacts

- Telegram: https://t.me/vlad_yasko_ai
- Product landing page: https://new.aimarketolog.site/

---

## Note on translation

This is an English translation of the original Russian repository by Vlad Yasko (`yasikvlad/ai-marketolog-university`). Content is translated; Zettelkasten IDs and internal file references are preserved for graph integrity.
