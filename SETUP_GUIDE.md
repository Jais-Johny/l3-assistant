# SETUP_GUIDE.md: from zero to a working L3 Assistant workspace

Follow the parts in order. Parts A to D are about 60 to 90 minutes. Part E is the build itself.

Everything here uses synthetic data. Do not put real client tickets, account codes, amounts or job names into the repo or into Jira.

---

## Part A. Before you start

| Need | Check |
|---|---|
| VS Code | Installed |
| Python 3.10+ | `python --version` (on Windows try `py --version`) |
| Git | `git --version` |
| GitHub CLI (optional but handy) | `gh --version` |
| A Claude seat with Claude Code enabled | Your company admin invites you; you sign in through SSO |
| Where the repo will live | Ask your manager or IT whether a personal GitHub or Jira account is allowed for a workshop demo, or which company organization to use |
| Jira account for the demo | Same policy question; a free site is tied to the email you sign up with |

---

## Part B. Sign in to Claude Code with your SSO

1. Install Claude Code if you don't have it: the VS Code extension, or the command line tool. Follow the install page in the Claude Code docs for your system.
2. Open VS Code, open a terminal (Ctrl+backtick), and start Claude Code:
   ```bash
   claude
   ```
3. At the prompt type `/login`. Choose the **Claude account** option (the one for Teams or Enterprise). A browser opens at claude.ai.
4. Sign in with your company email. Your company identity provider (the SSO page) appears; complete it, then return to VS Code.
5. Check you are signed in to the right organization: run `/status`, or run `/login` again and confirm the account shown.
6. To switch accounts later: `/logout`, then `/login`.

If login fails or loops:

- If the environment variable `ANTHROPIC_API_KEY` (or `ANTHROPIC_AUTH_TOKEN`) is set, it takes priority over your subscription login. Unset it and restart VS Code.
- Your organization may restrict which organization can sign in. If the login is refused, ask your Claude admin to confirm your seat has Claude Code access.
- Corporate proxies can block the browser callback. Ask IT, or try the VS Code extension instead of the terminal.

---

## Part C. Create the workspace and push it to GitHub

### C1. Create the local project

```bash
mkdir l3-assistant
cd l3-assistant
git init -b main
git config user.name  "Your Name"
git config user.email "you@yourcompany.com"
python -m venv .venv
# Mac or Linux:  source .venv/bin/activate
# Windows:       .venv\Scripts\activate
```

Copy `BUILD_PROMPT.md` and `SETUP_GUIDE.md` into this folder, then:

```bash
git add BUILD_PROMPT.md SETUP_GUIDE.md
git commit -m "docs(repo): add build prompt and setup guide"
code .
```

### C2. Create the empty GitHub repository

On github.com: **New repository**.

- Name: `l3-assistant`
- Do not add a README, .gitignore or license (the local project already has its own).
- Visibility: all data is synthetic, so **public** is safe from a data point of view, and branch protection and CODEOWNERS work on the free plan only for public repositories. If your company does not allow public repositories, choose **private**; then CODEOWNERS and required reviews need a paid plan, so you will rely on a written review rule instead.
- If you create it under a company organization that uses SSO, you may need to authorize your token for that organization (GitHub shows a prompt).

Or with the CLI:

```bash
gh auth login
gh repo create l3-assistant --public --source=. --remote=origin
```

### C3. Connect and push (you do this, not Claude)

```bash
git remote add origin https://github.com/<owner>/l3-assistant.git   # skip if gh already added it
git branch -M main
git push -u origin main
```

After the seeded history exists (Phase 2), also push the tag:

```bash
git push origin --tags
```

Claude Code is configured to refuse `git push`; you push and open pull requests yourself.

### C4. Protect `main` (public repo, or a paid plan)

Settings → Branches → add a rule for `main`:

- Require a pull request before merging
- Require approvals: 1
- Require review from code owners
- Require status checks to pass (select the `tests` workflow once it has run)

### C5. Invite the team

Settings → Collaborators → add the other five members of Group 3.

### C6. Fix flow once the project exists

```bash
git push -u origin fix/<KEY>-<slug>
gh pr create --fill
```

The pull request template, the tests workflow and the code owner review do the rest.

---

## Part D. Free Jira: workspace, project and tickets

### D1. Create the Jira site

1. Go to atlassian.com, choose Jira, and start the **Free** plan (up to 10 users, no card needed). Direct link: `https://www.atlassian.com/try/cloud/signup?bundle=jira-software&edition=free`
2. Sign up with the email you decided on in Part A.
3. Site name: something like `l3-assistant-demo`. Your Jira address becomes `https://l3-assistant-demo.atlassian.net`. Write it down.

### D2. Create the project

1. **Projects → Create project → Software development → Kanban.** Either team-managed or company-managed works; team-managed is simpler.
2. Name: `L3 Support Demo`.
3. Key: `JSM`. Set it now, while creating the project, because it is awkward to change later. Keys must be capital letters.
4. Statuses to use: **To Do, In Progress, Done**.
5. Issue type for incidents: **Bug** (or Task).

### D3. Add the team

Settings → User management (or **Invite people**) → add the other five members. The free plan allows up to 10 users.

### D4. Create the two demo tickets by hand

Jira gives the keys itself (the first ticket is `JSM-1`). Create these two **after** the seed script has run (D7) so the past tickets get the earlier numbers; or create them first and use whatever keys you get. Nothing depends on the numbers.

**Ticket 1 (main demo)**

- Type: Bug. Priority: High.
- Summary: `Grant confirmations failing: 500 from confirmation service`
- Description:
  > Since the afternoon release, grant confirmations return 500 for some grants. About 38% of today's grant confirmations have failed. Donors report no confirmation message and charities have not been notified. Contribution confirmations look normal.
- Comments (add each separately):
  1. `[L2 support | today 15:10] Confirmed in the logs: AttributeError on NoneType in the confirmation service. Started after the 14:05 release.`
  2. `[L2 support | today 15:25] Checking whether the charity registry is slow. Will update.`
  3. `[L2 support | today 15:40] Registry is fine. Ruling that out.`
  4. `[Product owner | today 15:50] Year-end volumes are high. Please prioritise.`

**Ticket 2 (stretch scenario)**

- Type: Bug. Priority: Medium.
- Summary: `Q4 statement: admin fee wrong for Fund A`
- Description:
  > The Q4 statement for Fund A shows an admin fee of 48,000.00 at 0.00%. The expected fee is 448,000.00 at 0.01%. We were told a new Template X was recently created for this account.
- Comments:
  1. `[L2 support | today 09:30] Asking L3 for an RCA to confirm whether Template X is the reason.`
  2. `[Business | today 09:45] Not urgent until the yearly statements next year, but please fix before then.`

These numbers and names are made up.

### D5. Create an API token

1. Open `https://id.atlassian.com/manage-profile/security/api-tokens`.
2. **Create API token**, name it `l3-assistant`, choose the shortest expiry that covers the workshop, and copy the token now (you cannot see it again).
3. In the repo create a file named `.env` (it is git-ignored):
   ```
   JIRA_URL=https://l3-assistant-demo.atlassian.net
   JIRA_EMAIL=you@yourcompany.com
   JIRA_TOKEN=paste-the-token-here
   ```
4. Never commit `.env` and never paste the token into a chat. The project's hooks block both.

### D6. Test the connection

Mac or Linux:

```bash
curl -s -u "$JIRA_EMAIL:$JIRA_TOKEN" "$JIRA_URL/rest/api/3/myself"
```

Windows PowerShell:

```powershell
curl.exe -s -u "you@yourcompany.com:YOUR_TOKEN" "https://l3-assistant-demo.atlassian.net/rest/api/3/myself"
```

You should get JSON with your name. A 401 means the email, token or URL is wrong.

### D7. Load the past tickets (after Phase 3 of the build)

```bash
python scripts/jira_seed.py
```

What it does:

- Creates the 8 resolved past tickets and the two open ones with their comments.
- Moves the resolved ones to Done and adds a `Resolution:` comment.
- Writes `tickets/jira_map.json` (local id to real Jira key).
- Prefixes each comment with `[author | date]`, because API-created comments carry your name and the current time.

Check it in Jira with this search (Filters → Advanced issue search):

```
project = JSM ORDER BY created DESC
```

Optional manual route for a few extra tickets: Jira can import a CSV (Settings → System → External system import → CSV), and a ticket can carry several comments if each comment is in its own column with the same header name. The script is more reliable.

### D8. Link GitHub and Jira (optional but nice for the demo)

In Jira open the Atlassian Marketplace (Apps), search for **GitHub for Atlassian** (a free app), install it, and connect your GitHub account or organization. After that, branches, commits and pull requests that contain a ticket key appear on the ticket.

### D9. Free-plan limits to remember

- Up to 10 users and 2 GB storage.
- Jira automation has a small monthly allowance and billing for extra use starts on 3 December 2026, so do not rely on automation rules; the scripts use the API.
- Approvals are not enforced in Jira on the free plan; the approver is enforced in GitHub review.

---

## Part E. Build the project with Claude Code

### E1. Open the project and start Claude Code

```bash
cd l3-assistant
source .venv/bin/activate        # Windows: .venv\Scripts\activate
code .
claude
```

Press Shift+Tab until plan mode is on.

### E2. Paste the kick-off prompt

```
Read BUILD_PROMPT.md completely. It is the full specification for the L3 Assistant demo project.
Do these in order:
1. Give me a plan: the files you will create in each phase, and up to 3 blocking questions.
2. After I answer, build Phase 0 only: CLAUDE.md, .claude/settings.json with permissions and hooks, the hook scripts with tests, skills and subagents as stubs, .gitignore, .env.example and the README stub.
3. Run the hook tests, show me a short summary, commit locally, and wait for me to say "next".
Never skip a phase. Never run git push, merge or deploy.
```

### E3. After Phase 0, check the Claude Code setup yourself

- Run `/hooks` (read-only) and `/permissions` and confirm they match section 2 of the build file.
- Ask Claude to run `git push` and confirm it is refused.
- Type `/` and check that the skills (`build-context`, `triage-incident`, and so on) are listed.

### E4. Continue phase by phase

After each phase, compare the result with the "Check" column in section 9 of `BUILD_PROMPT.md`, commit, then type `next`. Push to GitHub yourself at the end of each phase:

```bash
git push
```

### E5. Suggested pace for two days

| When | Phases |
|---|---|
| Day 1 morning | Parts A to D, then P0 and P1 |
| Day 1 afternoon | P2 and P3 (history, tickets, Jira seed) |
| Day 2 morning | P4 and P5 (context, triage) |
| Day 2 afternoon | P6 and P7 (fix, review, evaluate, demo script), time a manual baseline |
| Optional | P8 dashboard |

---

## Part F. Demo-day checklist

- [ ] `python -m pytest -q` passes
- [ ] `scripts/reset_to_bug.sh` returns the repo to the bug state
- [ ] Jira shows the two open tickets and the 8 past ones
- [ ] `.env` is present locally and not in Git (`git status` is clean of it)
- [ ] Embedding model downloaded once (otherwise the build falls back to keyword search)
- [ ] `/triage-incident <KEY>` produces a cited report in under a few minutes
- [ ] Offline fallback works: run with `--local`
- [ ] Manual baseline time recorded for the MTTR comparison
- [ ] You are signed in to Claude Code through SSO (`/status`)

## Troubleshooting

| Problem | Try |
|---|---|
| Hooks don't run | Run `/hooks` to see what loaded; check the path `$CLAUDE_PROJECT_DIR/.claude/hooks/...`; if `python` is not found, change the command to `py` or `python3` |
| A permission rule seems ignored | Run `/permissions`; the rule syntax may differ in your version, so check the current docs |
| Jira 401 | Wrong email, token or site URL; recreate the token |
| Jira 404 on the project | The project key is not `JSM`, or the user is not in the project |
| `git push` rejected | Branch protection on `main`; push a branch and open a pull request |
| Push asks for SAML authorization | Authorize your token or sign-in for the company organization in the GitHub prompt |
| Slow or failing model download | Download once on a normal network; the kit falls back to keyword search |
| Comments show the wrong author in Jira | Expected; the seed script writes the original author inside the comment text |
