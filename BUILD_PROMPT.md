# BUILD_PROMPT.md (v2): L3 Assistant, an AI-assisted L3 incident resolution tool

Put this file in the repo root, open the repo in VS Code, start Claude Code (signed in through your company SSO), and use the kick-off prompt from SETUP_GUIDE.md. Claude Code reads this file and builds the project in phases.

If you rename the project, change the names in section 1 only.

---

## 0. Rules (these go into CLAUDE.md first)

- All data is synthetic. No real client names, account codes, amounts, job names or personal data. Never commit secrets; commit `.env.example` only.
- Python 3.10+. Keep dependencies minimal: FastAPI, uvicorn, requests, pytest, pytest-cov, pydantic, PyYAML, pandas, openpyxl, tree-sitter (+ python grammar), sentence-transformers, faiss-cpu, rank-bm25.
- Context building is local and deterministic: no LLM calls and no network at run time.
- Every claim in a generated report cites a source: log line, `file:line`, commit hash, or ticket plus comment id.
- The fix step edits only files listed in `mapped_files` in the incident report. If it needs more, stop and ask.
- Never merge, push, or deploy. Create local branches and a diff file. I push and open pull requests myself.
- A solution found in a ticket comment is `proposed` until a later comment confirms it. Mark it `stale` if a later comment contradicts it or it is older than the threshold in `config/kit.yaml`.
- Work in phases. After each phase: run the tests, show a short summary, commit locally, and wait for me to say "next".

## 1. Names

- Product: **L3 Assistant**
- Repo folder and GitHub repo: `l3-assistant`
- Python package for the kit: `l3kit` (under `.assistant/`)
- Sample app: **GrantFlow**, a fictional donor-advised fund backend (contributions, grants, confirmations)
- Jira project key: `JSM`. Jira assigns issue keys itself (JSM-1, JSM-2, ...); see section 5.

## 2. Claude Code project setup (do this first, Phase 0)

Create all of the following. If a file format below has changed, follow the current Claude Code docs.

### 2.1 `CLAUDE.md` (repo root)

Short and specific. Include: what the project is; the rules from section 0; the folder map; the commands to run tests and the kit (`python -m pytest -q`, `python -m l3kit <command>`); the definition of `mapped_files`; and the phase workflow ("stop after each phase and wait for next"). Keep it under about 150 lines; move procedures into skills.

### 2.2 `.claude/settings.json` (committed, shared by the team)

- `permissions.allow`: `pytest`, `python -m pytest`, `python -m l3kit`, `git status`, `git diff`, `git log`, `git add`, `git commit`, `git checkout -b`, `ls`, `cat` on non-secret files.
- `permissions.deny`: reading `.env` and `.env.*`; `git push`, `git merge`, `git rebase`, `gh pr merge`, `rm -rf`.
- Use the current permission-rule syntax from the docs, then confirm the result with `/permissions`.
- `hooks` block exactly as follows (scripts are in 2.3):

```json
{
  "hooks": {
    "SessionStart": [
      { "hooks": [ { "type": "command", "command": "python \"$CLAUDE_PROJECT_DIR/.claude/hooks/session_start.py\"" } ] }
    ],
    "PreToolUse": [
      { "matcher": "Bash",
        "hooks": [ { "type": "command", "command": "python \"$CLAUDE_PROJECT_DIR/.claude/hooks/bash_guard.py\"" } ] },
      { "matcher": "Edit|Write",
        "hooks": [ { "type": "command", "command": "python \"$CLAUDE_PROJECT_DIR/.claude/hooks/edit_guard.py\"" } ] }
    ],
    "PostToolUse": [
      { "matcher": "Edit|Write",
        "hooks": [ { "type": "command", "command": "python \"$CLAUDE_PROJECT_DIR/.claude/hooks/post_edit_tests.py\"" } ] },
      { "matcher": "",
        "hooks": [ { "type": "command", "command": "python \"$CLAUDE_PROJECT_DIR/.claude/hooks/audit_log.py\"" } ] }
    ]
  }
}
```

Also add `.claude/settings.local.json` to `.gitignore` (personal overrides stay local).

### 2.3 Hook scripts (`.claude/hooks/`, Python, read the event JSON from stdin, exit code 2 blocks the action and prints the reason to stderr)

| Script | Event | Behaviour |
|---|---|---|
| `session_start.py` | SessionStart | Print to stdout: the rules summary, the current git branch, whether the context map is stale (stored HEAD vs current HEAD), and the active ticket if `.assistant/runs/ACTIVE.json` exists |
| `bash_guard.py` | PreToolUse (Bash) | Block `git push`, `git merge`, `git rebase`, `gh pr merge`, `rm -rf`, `cat .env` and similar secret reads, and `curl` or `wget` to any host other than the Jira site in `.env`. Allow `scripts/reset_to_bug.sh` |
| `edit_guard.py` | PreToolUse (Edit, Write) | (a) Block edits to `.env`, `.git/`, `.claude/settings.json` and `.claude/hooks/`; (b) block content that looks like a secret (Atlassian token, `ghp_`, `sk-`, private keys); (c) when `.assistant/runs/ACTIVE.json` exists, block edits to any file not in its `mapped_files` |
| `post_edit_tests.py` | PostToolUse (Edit, Write) | If a file under `services/<name>/` changed, run that service's tests quietly and print a short pass/fail line |
| `audit_log.py` | PostToolUse (all) | Append one JSON line per tool call (time, tool, file or command, ticket) to `.assistant/audit.log` for traceability |

Test each hook with a small script that feeds it sample JSON.

### 2.4 Skills (`.claude/skills/<name>/SKILL.md`)

Each has YAML frontmatter (`name`, `description`, `argument-hint` where needed, `allowed-tools`) and short instructions. Action skills set `disable-model-invocation: true` so they only run when I invoke them.

| Skill | Invoked as | Purpose |
|---|---|---|
| `build-context` | `/build-context` | Run the context build, report counts, stop if offline model is missing and say so |
| `mine-tickets` | `/mine-tickets` | Classify comments and build resolution cards |
| `triage-incident` | `/triage-incident <KEY>` | Run the slice builder, call the triage subagent, validate and save `incident.md`, post it only if I confirm |
| `propose-fix` | `/propose-fix <KEY>` | Write `ACTIVE.json` with `mapped_files`, call the fix subagent, save the diff, clear `ACTIVE.json` |
| `review-change` | `/review-change <KEY>` | Call the reviewer subagent with only the diff, report and test results |
| `evaluate-change` | `/evaluate-change <KEY>` | Run the evaluator and print the scorecard |
| `resolve` | `/resolve <KEY>` | Draft the resolution comment for me to edit and update the knowledge base |
| `citation-rules` | automatic reference | How to cite sources, how to mark proposed and stale claims |
| `incident-report-format` | automatic reference | The `incident.md` schema from section 7 |

### 2.5 Subagents (`.claude/agents/*.md`, YAML frontmatter with `name`, `description`, `tools`)

- `triage`: tools `Read, Grep, Glob`. Input is the prepared slice only. Output is `incident.md` in the format of section 7.
- `fix`: tools `Read, Grep, Glob, Edit, Write, Bash`. May edit only `mapped_files`; stops and asks if it needs more.
- `reviewer`: tools `Read, Grep, Glob, Bash`. No edit tools. Sees only the diff, `incident.md` and the test results. Output is `review.md`.

### 2.6 Other files

- `.gitignore`: `.env`, `.venv/`, `__pycache__/`, `.assistant/context/`, `.assistant/runs/`, `.assistant/audit.log`, `.claude/settings.local.json`, `*.pyc`.
- `.env.example`: `JIRA_URL=`, `JIRA_EMAIL=`, `JIRA_TOKEN=` (blank values).
- `README.md`: what it is, how to run it, the 10-minute demo script.

## 3. Sample app: GrantFlow (`services/`)

Four FastAPI services, in-memory data, synthetic IDs:

| Service | Port | Behaviour |
|---|---|---|
| `contribution` | 8001 | `POST /contributions {fund_id, amount, asset_type: cash or securities}` records it and calls `confirmation` |
| `grant` | 8002 | `POST /grants {fund_id, charity_id, amount, purpose (optional)}` checks balance, minimum amount and charity eligibility, approves, calls `confirmation`; `POST /grants/recurring` creates a schedule that runs on its dates |
| `charity-registry` | 8003 | `GET /charities/{id}` returns `{id, name, status: eligible or held}` |
| `confirmation` | 8004 | `POST /confirmations {type: contribution or grant, ...}` builds the donor message (and a charity notice for grants) from `config/templates.yaml` and writes it to an outbox file |

Also create:

- `tests/` with happy paths and edge cases per service
- `contracts/` OpenAPI files; `grant-api.yaml` says `purpose` is a non-null string
- `runbooks/`: `confirmation-failures.md`, `grant-held.md`, `statement-fee-mismatch.md`
- `docs/business-rules.md` and `docs/business-rules.xlsx` (minimum grant, eligibility statuses, confirmation templates, fee rules), so citations can point to an exact row
- `config/templates.yaml` with statement templates, including `template-x` with a deliberately wrong fee-percent mapping and rounding (second scenario)
- `config/risk.yaml`, `config/scoring.yaml`, `config/kit.yaml`
- `scripts/run_all.py` to start all four services

## 4. Seeded git history (real local commits, in this order)

1. `chore(repo): initial structure [JSM-1]`
2. `feat(charity-registry): eligibility lookup [JSM-2]`
3. `feat(contribution): record contributions and confirm [JSM-3]`
4. `feat(grant): grant recommendations with recurring schedules [JSM-4]`
5. `feat(confirmation): contribution and grant confirmations [JSM-5]`
6. `docs(contracts): add API contracts and runbooks [JSM-6]`
7. `refactor(grant): return null for empty purpose [JSM-7]`  **(the bug)**

The bug: after commit 7 the grant service returns `purpose` as `null` instead of `""`. The confirmation service calls `.strip()` on it and returns 500. Grants are approved and paid, but donors get no confirmation and charities get no notice. Contribution confirmations are unaffected.

Also:

- Tag `v0.1.0` at commit 7.
- `scripts/reset_to_bug.sh` returns the repo to that state.
- `logs/app.log`: about 200 realistic lines with the error burst after commit 7 (about 38% of grant confirmations failing) and stack traces whose line numbers match the real code.

## 5. Synthetic tickets and Jira (`tickets/*.json`, `scripts/jira_seed.py`)

- 8 resolved past tickets (local ids `T-2001` to `T-2008`), each with fields and 3 to 8 comments (author, timestamp, text). Make the comments messy like real ones: hypotheses, status chatter, ETAs, and a clear cause or fix in some.
- Cover these themes: duplicate confirmation after a retry, charity held, recurring grant not triggered, confirmation amount rounding, a file-job encryption failure with a long coordination thread, and one ticket whose "fix by Thursday" was never confirmed (it must end up `proposed` or `stale`).
- Two open tickets: `T-2042` grant confirmations failing (main demo) and `T-2041` statement admin fee wrong for one fund after a new Template X (stretch). Do not write the cause into their comments.
- `scripts/jira_seed.py` creates the issues and comments in Jira Cloud Free through the REST API (v3, Atlassian Document Format for bodies) using `JIRA_URL`, `JIRA_EMAIL`, `JIRA_TOKEN` from `.env`.
  - Jira assigns the issue keys. The script writes `tickets/jira_map.json` mapping each local id to the real key (for example `T-2042` to `JSM-11`). All kit commands accept the real Jira key and fall back to the local file.
  - Every comment is created by the token owner with the current time, so the script prefixes each comment with `[author | original timestamp]` and the miner reads that prefix.
  - Resolved tickets are moved to Done through the transitions API and end with a comment that starts `Resolution:`.
  - `--local` mode reads only from `tickets/` and calls nothing.

## 6. The kit (`.assistant/l3kit`, CLI: `python -m l3kit <command>`)

| Command | What it does | LLM? |
|---|---|---|
| `build-context` | tree-sitter call graph per service and between services (from HTTP calls); parse config and contracts; read Markdown and Excel docs with row references; runbooks; git history; tests-to-code map via pytest-cov. Embeddings with bge-small (`BAAI/bge-small-en-v1.5`) and FAISS; if the model is not cached, fall back to BM25 and print a warning. Store the git HEAD hash; later commands refuse to run on a stale map unless `--rebuild`. | No |
| `mine-tickets` | Classify each comment (symptom, hypothesis, root_cause, fix, workaround, status, chatter) with rules first (keywords and `RCA:`, `Fix:`, `Workaround:`, `Resolution:` prefixes). Build resolution cards `{ticket, symptom, cause, fix, status: confirmed or proposed or stale, evidence: [comment ids], entities}`. Extract entities (job names, account codes, template names, components, error strings) by regex and dictionary. | No |
| `triage <KEY>` | Read the ticket (Jira API, else `tickets/`). Run three searches: similar cards; call graph plus config diff plus recent commits on the failing path; docs and runbooks by meaning. Merge into a ranked slice. Validate the report afterwards (schema, citations). | Slice and validation: no. Writing `incident.md`: yes, through the `triage` subagent |
| `propose-fix <KEY>` | Create branch `fix/<KEY>-<slug>`, apply a patch limited to `mapped_files`, add or adjust a test, write `.assistant/runs/<KEY>/patch.diff`. Stop if scope is exceeded. | Writing the patch: yes, through the `fix` subagent |
| `review-change <KEY>` | Independent review of the diff, `incident.md` and test results; write `review.md` (blocking issues, concerns, questions). | Yes, through the `reviewer` subagent |
| `evaluate <KEY>` | Run pytest, check changed files are a subset of `mapped_files`, read the review result, check an approver was requested. Output PASS, ATTENTION or FAIL per `config/scoring.yaml`; append to `.assistant/scores.json` with time to diagnosis; produce the Jira comment text. | No |
| `resolve <KEY>` | Draft a `Resolution:` comment for me to edit, add it as a new confirmed card, and re-index only what changed. | Drafting: yes |

LLM-using steps run as Claude Code subagents and skills (section 2), not as direct API calls, so they use my signed-in Claude Code session. The Python code prepares the input and validates the output (schema, citations, scope).

## 7. `incident.md` format

Frontmatter: `ticket`, `severity`, `confidence`, `risk` (Low, Medium or High per `config/risk.yaml`), `approver`, `mapped_files[]`, `status`.

Sections: Summary; Ranked causes (each with confidence and citations); Blast radius; Similar tickets (each marked confirmed, proposed or stale); Recommended action; Open questions.

## 8. GitHub files

- `.github/CODEOWNERS`: owners per service folder (use placeholder handles I will replace).
- `.github/workflows/tests.yml`: on pull request and push, set up Python, install requirements, run `pytest -q`.
- `.github/pull_request_template.md`: ticket key, cause, change, risk level, files in scope, how tested, reviewer notes.
- Do not run `git push`. I push `main`, the tag and the fix branches myself.

## 9. Phases (stop after each one)

| Phase | Deliverable | Check |
|---|---|---|
| P0 | `CLAUDE.md`, `.claude/settings.json`, hooks with tests, skills and subagents as stubs, `.gitignore`, `.env.example`, README stub | `/hooks` and `/permissions` show the config; a test run of each hook blocks and allows as expected |
| P1 | GrantFlow services, tests, contracts, docs, config, GitHub files (no history yet) | `pytest -q` passes; happy-path requests return 200 |
| P2 | Seeded git history, logs, reset script | A grant without a purpose returns 500 from `confirmation`; reset script restores the bug |
| P3 | Synthetic tickets and `jira_seed.py` | `--local` loads 10 tickets; Jira load works with `.env` and writes `jira_map.json` |
| P4 | `build-context` and `mine-tickets` with tests | Graph shows grant → charity-registry and grant → confirmation; cards show one `proposed` or `stale` item |
| P5 | `triage` slice builder and `incident.md` validator, triage subagent | Report for the main ticket names commit 7, flags the charity notice and recurring grants, clears contribution confirmations |
| P6 | `propose-fix` scope guard, `review-change`, `evaluate`, `resolve` | Patch touches only mapped files; scorecard written; the edit guard blocks an out-of-scope edit |
| P7 | README with the 10-minute demo script and a manual-baseline timing sheet | `/triage-incident <KEY>` runs end to end |
| P8 (optional) | Streamlit dashboard: service map, report, scorecard, MTTR | Page opens locally |

## 10. First step

Start with a plan: list the files you will create in each phase and ask me up to 3 blocking questions. Then begin Phase 0 only.
