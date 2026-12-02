# Context Starter Kit: The Documentation Your AI Actually Needs

*By Veronica Marin Kramer ([linkedin.com/in/vekamarin](https://www.linkedin.com/in/vekamarin))*

> **Slide Decks (view in browser):**
> - **Short version (5 Practical Tips):** [View live slides](https://vekamarin.github.io/ai-documentation-starter-kit/presentation-short.html) · [`presentation-short.html`](./presentation-short.html)
> - **30-minute full talk (case study & research):** [View live slides](https://vekamarin.github.io/ai-documentation-starter-kit/) · [`presentation.html`](./presentation.html)

---

## 1. The 5 Practical Tips (Summary)

1. **Don't let AI guess your decisions.** Code shows what exists today, not your intent, boundaries, or rules. Without written context, AI doesn't stop and ask; it fills every blank on its own, and can pick differently from run to run.
2. **Use four focused doc types.** Most teams start with build commands in `AGENTS.md`, **How-to guides / skills**, and maybe **Architecture & data model**. The two that usually get missed and pay off most are **Short feature specs** (contracts and failure modes) and **ADRs** (key choices and *why*).
3. **Keep docs modular. Link, never copy.** Don't dump all four into one giant `AGENTS.md` or `CLAUDE.md`. Keep the root file short as an index pointing to small focused files, and link to decisions (`see docs/decisions/adr-035.md`) instead of copying rules across files. One single source of truth, without one giant file.
4. **Turn past mistakes into documented rules.** Don't only document how to do things right; also document what *not* to do whenever the same PR comments keep repeating. Concrete limits (file size, layer boundaries, error handling, dependency rules) let AI review its own diff and fix issues.
5. **You own the decisions; AI writes the first draft.** Don't start from a blank page. Record a voice note explaining a design as you would to a junior developer, paste meeting notes, or ask AI to audit your repo. Your job is to review, correct, and approve.

---

## 2. What Belongs in Your Repo Docs

If you have an existing repository, start with a **Repo Audit (Lessons Learned)** and **one ADR** for the decision you repeat most often in PR reviews.

| Document | Example Location | What It Answers | How AI Drafts the First Version |
|---|---|---|---|
| **Root Instructions** | `AGENTS.md` (or `CLAUDE.md`) | Build/test commands, core conventions, and pointers to `docs/` | Ask AI to scan the repo and draft a short index, then trim it down |
| **ADRs (Decisions)** | `docs/decisions/adr-001.md` | Key technical choices, alternatives considered, and *why* | Talk through a decision or paste meeting/PR notes; AI formats the ADR |
| **Architecture & Data Model** | `docs/architecture.md` | Package boundaries, core entities, data ownership, isolation rules | Point AI at your database schema and migrations, then verify |
| **Short Feature Specs** | `docs/specs/<feature>.md` | What a feature accepts, returns, edge cases, and how it fails | Give a 5-bullet outline; ask AI to list ambiguities first, then draft |
| **How-to Guides / Skills** | `docs/guides/*.md` (or `.claude/skills/*/SKILL.md`) | *How* your team handles migrations, testing, error handling, git | When you repeat an instruction in chat or PRs, turn it into a short guide |
| **Lessons Learned (Audit)** | `docs/forensics.md` | Recurring bad patterns in the repo and the concrete rule preventing each | Ask AI to audit large files, mocks, and duplication; you confirm the rules |

---

## 3. Example Repo Layout

Keep the root instructions file short so every session starts fast and focused, and let the AI open only the files relevant to the current task:

```text
my-service/
├── AGENTS.md                   # short index + build/test commands
├── cmd/
├── internal/
└── docs/
    ├── architecture.md         # boundaries & data model
    ├── decisions/
    │   └── adr-001.md          # why we chose it
    ├── specs/
    │   └── orders-api.md       # contract & edge cases
    └── guides/
        ├── migrations.md       # how we change DBs (links to ADRs)
        └── testing.md          # how we write tests
```

> **Single source of truth:** Never copy the same rule into two files. If a guide or spec depends on an architectural decision, link to it (`see docs/decisions/adr-001.md`). Copies drift apart.

---

## 4. Copy-Paste Starter Prompts

### Draft a short root `AGENTS.md`
```text
Scan this repository and draft a concise AGENTS.md (under 80 lines).
Include:
1. Build, test, and lint commands.
2. High-level folder layout and package responsibilities.
3. Links to any existing documentation in docs/ rather than copying their contents.
Keep it short and factual; flag anything unclear as a question for me.
```

### Audit an existing repo (Mistakes -> Documented Rules)
```text
Scan this repository and write a concise audit in docs/forensics.md.
Identify:
1. The 10 largest source files by line count and where responsibilities (handlers, logic, queries) are mixed.
2. Any hardcoded mock or fallback data in production paths.
3. Duplicated helpers, inconsistent error handling, or unreviewed patterns across packages.
For each finding, propose one concrete, checkable rule we can document going forward.
```

### Turn a discussion or voice note into an ADR
```text
Here are notes from a design discussion (or an explanation of how this works):
[paste notes or transcript]

Draft an Architecture Decision Record in docs/decisions/adr-XXX-<slug>.md with:
- Status: Draft (awaiting human review)
- Context & problem statement
- Options considered and trade-offs
- Decision and consequences (including the concrete rule developers and AI must follow)
Ask me clarifying questions before finalizing if any trade-off is ambiguous.
```

### Draft a short feature spec before coding
```text
We are planning a new feature: [brief description].
Before writing any code, read AGENTS.md, docs/architecture.md, and relevant ADRs in docs/decisions/.
1. List the hidden decisions or ambiguities you would otherwise have to guess (data source, access control, error handling, edge cases).
2. Ask me those questions first.
3. Once I answer, draft a short specification in docs/specs/<name>.md.
```
