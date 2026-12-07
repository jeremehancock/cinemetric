---
name: "Shipit"
description: Carry a Cinemetric change from written to merged (checks, docs, version, archive, branch, push, PR, tidy up) without skipping a step
allowed-tools: Bash(git:*), Bash(gh:*), Bash(openspec:*), Bash(python3:*), Bash(claude plugin test:*), Bash(curl:*), Bash(sha256sum:*), Read, Edit, Grep, Glob, AskUserQuestion
category: Workflow
tags: [workflow, release, git, openspec]
---

Carry a change the rest of the way: check it, make sure the docs and version
are right, archive its OpenSpec change, put it on its own branch, push it,
open a pull request into `main`, and tidy up after the owner merges it.

This exists so the steps after `/openspec-apply-change` (or after a small fix)
don't have to be remembered. Run `/shipit` at any point: it works out where
things stand and does the next right thing. Run it again later and it picks up
where it left off.

**Don't follow these as a fixed sequence.** Find out the current state first,
then act. A change can arrive half-done (tasks left, committed but not
archived, a PR already merged) and starting from the top every time would
redo work or skip what matters.

Write everything for the owner in plain English, with no em dashes (see the
user's CLAUDE.md). The `openspec` command needs Node 22 or newer; if `node
--version` says older, put `~/.nvm/versions/node/v22*/bin` first on `PATH` for
those commands.

## How Cinemetric is released

- **There is no `dev` branch.** Each change gets its own short-lived branch
  from `main` (named for the change, such as `title-lookup-track-lists`) and
  one pull request straight into `main`. The owner merges it on GitHub.
- **Never stack one branch on another.** On 2026-10-07 PR #42 was opened on
  top of #41's branch; when #41 merged, GitHub didn't move #42 over to `main`,
  so #42 merged into the old branch and never reached `main` (PR #43 had to
  fix that). Every PR's base is `main`, and every branch starts from an
  up-to-date `origin/main`.
- **`main` is protected** by the "Require tests on main" rule: a pull request
  can't be merged until the **All tests passed** check is green. That check
  comes from `.github/workflows/tests.yml`, the only workflow: the Python tests
  on Python 3.10 and the newest Python, plus the mods' tests in a pinned
  Claude Code.
- **There's no build to publish and no GitHub Release.** People install the
  plugin from this repo's marketplace (`.claude-plugin/marketplace.json`), so
  what's on `main` is what they get. Claude Code decides whether an installed
  copy needs updating by the version number, so a change under
  `plugins/cinemetric/` only reaches people who already installed Cinemetric
  when the version goes up.
- **The version** lives in three kinds of places that must all match: every
  script's `VERSION = "..."` line, `plugins/cinemetric/.claude-plugin/plugin.json`
  and `.claude-plugin/marketplace.json`. `tests/test_shared_helpers.py` fails
  if they don't. `openspec/config.yaml` asks for a version bump task in every
  user-visible change.
- **The website** (`website/`, served at https://cinemetric.dev) is plain
  files with no build step. The host redeploys it from `main` by itself
  within a minute or two of a merge.

## Step 1: Find out where things stand

Run these together and read the answers before doing anything:

```bash
git branch --show-current
git status --porcelain                                  # uncommitted work
git fetch origin --prune
git log --oneline origin/main..HEAD                     # on this branch, not yet in main
git log --oneline @{upstream}..HEAD 2>/dev/null         # committed, not pushed (no upstream = never pushed)
git log --oneline HEAD..origin/main                     # main moved on since the branch started
openspec list --json                                    # active OpenSpec changes and their progress
gh pr list --state all --head "$(git branch --show-current)" --json number,state,baseRefName,url,mergeCommit
python3 -c "import json; print(json.load(open('plugins/cinemetric/.claude-plugin/plugin.json'))['version'])"
git show origin/main:plugins/cinemetric/.claude-plugin/plugin.json | python3 -c "import json,sys; print(json.load(sys.stdin)['version'])"
```

## Step 2: Do the next thing

| State | Do this |
| --- | --- |
| On `main` with uncommitted work | Don't commit here. Make the change's branch from `origin/main` (`git switch -c <name>`; the work comes along), then start again. Name it after the OpenSpec change if there is one, otherwise a few words for what it does. |
| On `main`, nothing uncommitted, `main` level with `origin/main` | Nothing to ship. Say so. |
| On a branch that carries another unmerged branch's commits (`git branch -r --contains <oldest commit in origin/main..HEAD>` lists another branch, or that commit is in another open PR) | Stop. Say which branch it sits on and ask the owner: wait for that PR to merge, or move this work onto `main`. |
| An active OpenSpec change has unticked tasks (other than a hand-check for the owner) | Stop. Tell the owner to run `/openspec-apply-change` first. `/shipit` doesn't write features. |
| Uncommitted changes | The checks gate, then the docs gate (both below), then commit to the branch. |
| `plugins/cinemetric/` changed and the version still matches `origin/main` | The version step (below). |
| Committed, the owner hasn't tried it | The hand check (below). Stop until the owner confirms. |
| Owner confirmed, OpenSpec change still active | `openspec archive <change> --yes`, trim the finished idea from the README Roadmap (and `openspec/ideas.md`) if it was there, run the checks gate, commit ("Archive <change>"). |
| Branch has commits not on GitHub | `git push -u origin <branch>`. |
| Pushed, no PR for this branch | The docs gate again over the whole branch, then create the PR (below). |
| PR open | Watch its checks (below), report the URL and the result, and stop. Merging is the owner's decision. |
| PR merged | After a merge (below). |
| PR closed without merging | Stop. Ask the owner what they want done with the branch. |

## The checks gate

Before any commit:

```bash
python3 -m unittest discover -s tests          # the same tests GitHub runs
python3 tools/shared_helpers.py                # every script's copy of a shared helper matches
claude plugin test plugins/cinemetric          # the mods' tests (only if plugins/cinemetric/hooks/ or its tests changed)
openspec validate --specs
openspec validate <change> --strict            # for each active change
```

Everything must pass. The specs are validated without `--strict` because
OpenSpec 2.0.0 warns about long requirement text in many existing specs, and
`--strict` turns those style warnings into failures. A new or changed
requirement should still avoid adding a warning: check the change itself with
`--strict`. Report failures and stop; never commit around one. GitHub
runs the tests on Python 3.10 too, so don't use anything newer than 3.10 can
run (see `openspec/specs/conventions/spec.md`). If `shared_helpers.py` says a
copy differs, fix the helper in one script and copy it to the rest with
`python3 tools/shared_helpers.py copy NAME --from SKILL`.

Nothing in the gate checks the website. If `website/` changed, open
`website/index.html` in a browser (or take a headless screenshot) and look at
the changed part at desktop and phone width before committing.

## The docs gate

Before committing, check whether the work leaves anything describing
Cinemetric out of date, and fix it in the **same** commit. Look at everything
that changed on the branch, not just the last edit:

```bash
git diff --stat origin/main...HEAD; git diff --stat
```

Each fact lives in one place (see `openspec/config.yaml`), so fix it there and
nowhere else:

| A change touching... | Re-read and fix... |
| --- | --- |
| What a script does (inputs, output, errors, safety) | Its spec in `openspec/specs/`, and its `SKILL.md` if the rule is one Claude is told there too |
| A new, renamed or removed skill, or what a skill is for | The README Skills list, the website's skills section (`website/index.html`), the marketplace and plugin descriptions |
| The mods (`plugins/cinemetric/hooks/`) | The README Mods section, the mods' specs, the website's Mods section |
| Installing, setup, Tautulli or the Python version | README Install and setup sections, `tests/README.md`, the website's Setup section |
| What Cinemetric reads, stores or sends | `openspec/specs/security/spec.md` and the summary in `SECURITY.md` |
| How a report or page looks (dashboard, year in review, export) | The website screenshots: retake with the matching `tools/*_screenshot.py` (see `tools/README.md`) |
| `website/` | `openspec/specs/website/spec.md`, and the share image check (below) |
| Tests, `tools/`, `.github/workflows/`, `.claude/commands/` | `tests/README.md`, `tools/README.md`, the testing spec, this file |
| Finished a Roadmap item | Remove it from the README Roadmap (it holds open items only) and its notes from `openspec/ideas.md` |

- If something is out of date, fix it now with a small, accurate edit.
- If the docs were updated as part of the work, confirm they cover the final
  state and move on.
- If nothing a user or developer reads changed, say so plainly ("docs gate:
  nothing user-facing changed"). Don't invent edits.

Run this gate again before creating the PR, over the whole
`origin/main...HEAD` difference.

### The share image

`website/og-image.png` is the picture chat and social apps show when someone
shares cinemetric.dev: a 1200 by 630 capture of the top of the page. It went
stale once (captured 2026-10-04, not retaken until 2026-12-07 after the logo
and menu had changed). When `website/` changes, list what changed since it was
last taken:

```bash
last=$(git log -1 --format=%H -- website/og-image.png)
git diff --stat "$last" HEAD -- website/
```

If anything in the top 630 pixels at 1200 wide could look different (the
header, logo, menu, the opening section, fonts or colors), take a fresh one to
the scratchpad and look at it next to the old one:

```bash
chromium --headless=new --disable-gpu --hide-scrollbars --window-size=1200,630 \
  --screenshot=<scratchpad>/og-image.png "file://$PWD/website/index.html"
```

If they differ, ask the owner with **AskUserQuestion**: replace it now (copy
the new one over `website/og-image.png` in this branch), or leave it. Never
replace it without asking. Changes further down the page don't need this.

## The version step

Only for changes under `plugins/cinemetric/`. Website, docs, tests, `tools/`,
`openspec/` and `.claude/` changes need no version: skip this step and say so.

Never pick the number on your own. Use **AskUserQuestion**, giving the current
version and what each answer would make it:

- **Patch** (0.33.1 to 0.33.2): a fix, or a small change to an existing skill
- **Minor** (0.33.1 to 0.34.0): a new skill, mod or feature
- **No bump**: the plugin change doesn't affect anyone (a comment, a test
  file). Installed copies won't update.

Recommend one. Before 1.0, nothing is a major. Then set the number in every
script's `VERSION`, `plugin.json` and `marketplace.json` together, run the
checks gate (the version test proves they match), and commit ("Bump to
<version>"). If the OpenSpec change has a version bump task, tick it.

## The hand check

Ask the owner to try the change before it's archived or pushed. Give them a
short, concrete list of what to try in plain words: the change's spec
scenarios and anything its tasks list says to hand-check.

- **A skill:** offer to run it against their own server now (every skill is
  read-only) and show the result, or let them ask Claude for it in their own
  words. They're testing the copy in this folder, so make sure the run uses it.
- **A mod:** the mods' tests cover a lot; anything that needs a real Claude
  Code session, list for them.
- **The website:** show them the changed part (a screenshot or the local
  file) at desktop and phone width.
- **Docs, tests or tooling only:** no hand check. Say so.

Stop and wait. Only carry on once the owner says it works. If they find a
problem, it goes back to `/openspec-apply-change` (or a fix) and through the
gates again. When they confirm, tick the hand-check task in the change's
`tasks.md` if it has one.

## Creating the PR

Never open a PR while an OpenSpec change for this work is still active: the
archive belongs in the same PR, or `main` gets the code while its specs
describe the old behaviour.

If `main` moved on since the branch started, bring it in first
(`git merge origin/main`), rerun the checks gate and push.

```bash
gh pr create --base main --head <branch> --title "<subject>" --body-file <file>
```

Always `--base main`, even if GitHub would guess otherwise. Write the body to
a file in the scratchpad. Cover: why (the problem, not the patch), what
changed, how it was checked (the checks gate, the owner's hand check), and
**what merging does**:

- the version went up: people who installed Cinemetric are offered
  `<version>` the next time their plugins update
- `plugins/cinemetric/` changed without a bump: say so and why
- `website/` changed: cinemetric.dev updates within a minute or two
- otherwise: nothing anyone outside the repo sees

End the body with the attribution lines from the session's system reminder.

## Watching the PR's checks

```bash
gh pr checks <number> --watch
```

If **All tests passed** fails, read the failing job
(`gh run view <id> --log-failed`), report it in plain words, fix it on the
branch through the gates, and push again. Report the PR as ready only once it
is green. Then stop: merging is the owner's.

## After a merge

**Make sure it really reached `main`.** A merged PR isn't proof (see PR #42):

```bash
gh pr view <number> --json state,baseRefName,mergeCommit
git fetch origin
git merge-base --is-ancestor <mergeCommit> origin/main && echo "in main"
```

If the base wasn't `main` or the commit isn't in `origin/main`, stop and tell
the owner exactly what happened; the work needs a new PR into `main`.

**Check `main`'s tests** (the merge runs them again):

```bash
gh run list --branch main --limit 1 --json databaseId,status,conclusion,url
gh run watch <id> --exit-status
```

**If `website/` changed, check the live site.** Give it up to 3 minutes,
then compare each changed file with `main` (any file, for example
`index.html` or `og-image.png`):

```bash
curl -fsS https://cinemetric.dev/<file> | sha256sum; git show origin/main:website/<file> | sha256sum
```

Matching numbers mean it's live. If they still differ after 3 minutes, tell
the owner; the redeploy happens on their host, outside this repo.

**Tidy up:**

```bash
git switch main && git merge --ff-only origin/main
git branch -d <branch>
git push origin --delete <branch>      # only if GitHub didn't already delete it
```

If `--ff-only` refuses, local `main` has commits `origin/main` doesn't (nothing
in this workflow commits to `main`, so something else did). Don't force
anything; say what you found.

## Guardrails

- **Never merge a PR.** Open it, report the URL, stop.
- **Never commit to `main`**, and never open a PR into anything but `main`.
- **Never stack a branch** on another unmerged branch.
- **Never commit with a failing check.**
- **Never archive or push work the owner hasn't tried**, unless it's docs,
  tests or tooling only.
- **Never pick a version on your own**, and never change one place's version
  without the rest.
- **Never commit a behaviour change with out-of-date docs.**
- **Never skip the archive** to get a PR out faster. Code and specs ship
  together.
- **Never replace the share image without asking**, and never leave it stale
  without asking either.
- **Never call a merge done** until `git merge-base --is-ancestor` says the
  commit is in `origin/main`.
- If the state is unclear, say what's unclear and ask.

## Finish

Report what was done, what's still outstanding, and the one thing the owner
needs to do next. If everything is lined up, show the final state: the branch
and PR, whether it reached `main`, the version on `main`, spec validation, and
for website changes whether cinemetric.dev matches.
