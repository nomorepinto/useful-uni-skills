# Useful Uni Skills

A collection of agent skills for producing formatted Word documents from university workflows (proposals, worksheets, answer sheets). Each skill lives in its own folder under [`skills/`](skills/) and follows the standard skill layout: a `SKILL.md` with frontmatter, optional `references/`, and deterministic `scripts/` that do the actual document generation.

## Skills

### [create-proposal](skills/create-proposal/SKILL.md)

Fills a copy of a Word proposal template through a guided interview — or an automated draft — using an optional example proposal only to decide what to ask and how specific each answer should be.

**How it works:**
1. **Locate the files** — a user-supplied `.docx` template plus an optional `.docx`/`.pdf` example (template-only runs are supported).
2. **Extract** — `scripts/extract_proposal.py` dumps both files to JSON with stable paths (`p:N` paragraphs, `t:N,r:R,c:C` table cells); only those paths may be filled.
3. **Choose how much to automate** — either an *automated draft* (ask only for concrete details like dates, times, venues, proponents, clarify ambiguities, draft the rest for approval) or a *full interview* (one section at a time, following `references/interview.md`).
4. **Write the file** — `scripts/fill_proposal.py` copies the template, applies an answers JSON (`set_text`, `replace_paragraphs`, `rebuild_rows`), and names the output after the example's filename pattern with the user's short name. The original template and example are never modified.

**Files:**

| Path | Purpose |
|------|---------|
| `SKILL.md` | Full workflow: file map, interview rules, answers-JSON schema |
| `references/interview.md` | Message shape for each interview question |
| `scripts/extract_proposal.py` | Extracts a `.docx`/`.pdf` to a path-indexed JSON |
| `scripts/fill_proposal.py` | Copies the template and applies the answers JSON |

**Dependencies:** Python 3; `pypdf` for PDF examples; `python-docx` for `.docx` handling.

### [worksheet-to-answer-docx](skills/worksheet-to-answer-docx/SKILL.md)

Turns a questions/worksheet file (homework, lab sheets, exams — `.txt`, `.docx`, or `.pdf`) into a complete answer sheet as a plain Word document: **Arial 12, no themes or colors, simple bordered tables only**.

**How it works:**
1. **Read and parse** the questions file, stating interpretations and flagging ambiguity where PDF text is mangled.
2. **Classify each item** as *objective* (facts/computations — answered directly) or *personal* (measurements, opinions, choices — never fabricated).
3. **Ask for personal inputs** in a single batched question call, with a "leave blank / use formulas" escape.
4. **Verify every numeric answer** with an exact-decimal Python script before writing (truncation/rounding handled explicitly).
5. **Build a JSON spec** (block schema in `SPEC.md`: headings, paragraphs, tables, spacers) and **generate the `.docx`** with `scripts/build_docx.py`, which enforces the plain formatting guarantees.
6. **Verify the output** (font, table count, sections) and clean up temp files; includes defined handling for files locked open in Word.

**Files:**

| Path | Purpose |
|------|---------|
| `SKILL.md` | 7-step workflow and rules for classifying/asking/verifying |
| `SPEC.md` | JSON spec schema and formatting guarantees |
| `examples.md` | A worked end-to-end example |
| `scripts/build_docx.py` | Renders a JSON spec to a plain Arial-12 `.docx` |

**Dependencies:** Python 3 and `python-docx` (`python -m pip install python-docx`).

## Common conventions

- **Scripts are the only writers** — the agent never edits `.docx` files directly; a deterministic Python script produces every output document.
- **Temp artifacts stay out of the skill folders** — answers/spec JSON files go to a temporary directory.
- **Source files are never overwritten** — templates, examples, and existing outputs get auto-numbered copies instead.
- **No invented answers** — personal facts (measured values, officers' names, opinions) are always asked for, never fabricated.

## Installation

Each skill follows the [Agent Skills](https://agentskills.io) specification and lives under [`skills/`](skills/), so the whole repo (or any single skill) installs with the [skills CLI](https://github.com/vercel-labs/skills) (`add-skill` was renamed to `skills`):

```bash
# list the skills this repo provides
npx skills add nomorepinto/useful-uni-skills --list

# install all skills into your detected coding agents
npx skills add nomorepinto/useful-uni-skills

# or install one skill non-interactively, globally, to a specific agent
npx skills add nomorepinto/useful-uni-skills --skill create-proposal -g -a claude-code -y
```

Alternatively, copy any skill folder (e.g. `skills/create-proposal/`) into an agent's skills directory (such as `~/.claude/skills/` or `.cursor/skills/`); each skill is self-contained.

## Usage

Invoke a skill by asking for what you want, e.g.:

- *"Create a new event proposal from this template"* (attach or point to a `.docx` template, optionally an example proposal) → `create-proposal`
- *"Answer this worksheet and give me a Word file"* (with a questions file attached) → `worksheet-to-answer-docx`
