---
name: groom-issues
description: "Make GitHub issues ready to implement — for each issue awaiting triage (or the ones listed), investigate the root cause in the code, decide the open design forks the session model can own, write root cause + decision + implementation plan + test plan into the issue, and relabel it: `ready` (with the /fix-issue model), `fable` (a fork only a Fable session should decide), or `needs-design` (a question only a human can answer). Re-grooms issues whose human question has since been answered. Run it before /ship-issues. Usage: /groom-issues [<issue-number>...] [--label <name>] [--dry-run] [--parallel <n>]"
user_invocable: true
argument-hint: "[<issue-number>...] [--label <name>] [--dry-run] [--parallel <n>]"
---

## Live Context (loaded at invocation)

- **Repo**: !`gh repo view --json nameWithOwner,owner --jq '.nameWithOwner + " (owner: " + .owner.login + ")"' 2>/dev/null`
- **Awaiting triage**: !`gh issue list --state open --label needs-triage --limit 100 --json number,title,labels --jq '.[] | "#\(.number) [\(.labels|map(.name)|join(","))] \(.title)"' 2>/dev/null`
- **Waiting on a human**: !`gh issue list --state open --label needs-design --limit 50 --json number,title,updatedAt --jq '.[] | "#\(.number) (updated \(.updatedAt[:10])) \(.title)"' 2>/dev/null`
- **Labels**: !`gh label list --limit 100 --json name --jq 'map(.name) | join(", ")' 2>/dev/null`

---

# Groom Issues — From "needs triage" to "ready to implement"

`/triage-issue` gives a cheap verdict and edits nothing. This skill does the full grooming: find the
root cause, settle the design, write it all into the issue, and set the labels so `/ship-issues`
can implement the issue without asking anything. Output goes on GitHub: one triage comment and a
label change per issue. **No code changes and no PRs.**

## Arguments

- `<issue-number>...`: groom exactly these issues, whatever their labels.
- *(none)*: work through the queue (Phase 0).
- `--label <name>`: restrict the queue to open issues with this label (e.g. `--label fable` in a
  Fable session to decide the forks an earlier Opus run deferred).
- `--dry-run`: write each issue's comment and label plan to the scratchpad and post nothing.
- `--parallel <n>`: how many issues to investigate at once (default 3).

## The outcomes, and the labels each one leaves

| Outcome | When | Labels after |
|---|---|---|
| **ready** | Root cause known, every fork decided, plan written | `+ready` `−needs-triage −fable −needs-design −question` (+`blocked` if gated on another open issue) |
| **deferred-fable** | Session is not Fable and a fork needs Fable-level judgement (see *Who decides*) | `+needs-triage +fable` |
| **needs-human** | A should-question or a fact only the owner has | `+needs-triage +needs-design −fable` |
| **rejected** | `/triage-issue` would say `rejected-by-design` | `+needs-triage +wontfix`; **do not close** it. Tell the user to close it |
| **skipped** | Open PR or in-flight branch, closed, umbrella/epic, or a human question still unanswered | unchanged |

Create any of these labels that are missing (`gh label create <name> ... 2>/dev/null || true`).
Add `area:*` / `kind:*` labels when one obviously applies and is already in the label list; never
invent new ones.

## Who decides what

Hand each fork to the cheapest decider that can own it. **Do not hand back a fork you can decide.**
An issue groomed into "here are three options" has not been groomed.

- **The session model decides** technical forks whose trade-off can be settled from the repo:
  where a fix goes, which of two internal approaches to use, test strategy, naming, internal types.
  Decide, state the alternative you rejected, and say why in one line.
- **Fable decides** (an Opus/Sonnet session defers these; a Fable session decides them itself) a fork
  that is technical but has lasting reach *and* no clear winner after analysis:
  - the shape of a new **public API** or a change to a binary/source-compat contract;
  - core semantics: the concurrency model, lifecycle/state-machine invariants, or anything that
    has a formal model or spec-conformance tests;
  - a cross-cutting change across several modules where the approaches really are close.

  If you would pick one option with confidence and can say why, it is **not** a Fable fork. Decide it.
- **A human decides** only (a) a should-question per `/triage-issue` Step 2, or (b) a fact that is
  not in the repo: priorities, external constraints, what a downstream user needs. Write each one as
  a single sentence that can be answered yes/no or with one word.

## Phase 0 — Select the worklist

1. **Listed issues** → use those. **No args** → every open issue with `needs-triage`, plus every
   `needs-design` issue the owner has answered (step 3). With `--label` → open issues with that
   label. In a **non-Fable** session, leave issues already labelled `fable` out of the default
   queue: they are waiting for a Fable session. List them at the end with the relaunch command.
2. **Prune.** Other sessions may be working in parallel, so check live state for every candidate and
   skip any that is:
   - closed;
   - already linked to an open PR (`gh pr list --search "<N> in:body" --state open`), or has a
     remote branch named for it (`git ls-remote --heads origin | grep -E '[-/]<N>([-/]|$)'`);
   - already resolved on main: a merged PR whose body *closes* it (`Closes/Fixes/Resolves #<N>`)
     while the issue is still open (`gh pr list --state merged --search "<N>"`). Report it as
     *likely done, close?* and do not groom it. A merged PR that only `Refs` the issue did part of
     the work on purpose: read the owner's latest comment and apply the next rule;
   - parked on purpose until an event happens: the latest owner comment says it waits for something
     (e.g. "stays open for the next sighting", "until the upstream release"). Groom it only if
     that event has happened since: for a sighting, a failed CI run of the relevant workflow/spec
     after that comment (`gh run list --status failure`), or a link the user passed in. Otherwise
     skip it, and name in the summary the event it is waiting for. A PR that says `Refs #N` without
     closing the issue usually means this;
   - an umbrella/epic/tracking issue (label, or native sub-issues). Groom its children instead,
     if they are in scope.
3. **Answered questions.** For a `needs-design` issue, find the latest comment headed
   `## Triage`. If the repo owner (or another collaborator) has commented after it, treat the issue
   as answered: groom it again using that answer as settled input. If nobody has replied, skip it
   and list its open question in the summary.
4. Print the worklist (number, title, why it is included) before starting.

## Phase 1 — Investigate (one subagent per issue, `--parallel` at a time)

Each issue needs a lot of reading. Give each one to an `Agent` (`subagent_type: general-purpose`,
`model` = **the session's own model**, spelled out because the default subagent model may differ)
so the code it reads stays out of your context. Paste in the brief below with the placeholders
filled. The agent **writes nothing to GitHub**; it returns a draft.

> **Brief: groom issue #<N> in <owner/repo> (working dir <repo path>).**
> Goal: write a triage comment that lets someone implement this issue without asking anything.
> Do not change code in the repo, open PRs, or post to GitHub. Return the result described at
> the end.
>
> 1. Read the issue with all its comments: `gh issue view <N> --comments`. Read the issues and
>    PRs it links to. A human answer in the comments is **settled input**: build on it, do not
>    reopen it.
> 2. Desirability: follow Step 2 of `~/.claude/skills/triage-issue/SKILL.md` (build /
>    question-design / rejected-by-design). If it is not `build`, stop at this step and return
>    the verdict with its should-question.
> 3. Root cause, with evidence. Locate the code involved and cite `path:line` for every claim.
>    Check `git log -S`/`git blame` on the key lines for the change that introduced the behaviour.
>    For a dependency or upstream behaviour, read the shipped source at the version the build
>    uses. Do not rely on PR descriptions or memory. **An issue's own diagnosis is a hypothesis,
>    including an earlier triage's.** Confirm or correct it.
>    - Bug: say whether you **reproduced** it. If one targeted test or command can show it in a
>      few minutes, write it in a throwaway worktree (`git worktree add <scratchpad>/groom-<N>
>      origin/main`), run only that test, record red/green, then remove the worktree. Otherwise
>      say `not reproduced` and give the exact probe that would show it.
>    - Feature/chore: say what is missing and where it belongs.
> 4. Forks: list each real design decision. Classify each one with the rules in *Who decides
>    what* (pasted below), then decide every fork that is yours. Your session model is
>    <model>.
> 5. Plan: files and functions to change, in order. Note any public-API or compat impact. List
>    the tests to write first: the red test that proves the bug or the behaviour, then edge cases
>    and error paths. Finish with the verification commands. Estimate scope (S/M/L) and any
>    dependency on other open issues.
> 6. Pick the `/fix-issue` model with the rubric in Step 3 of `triage-issue` (Sonnet / Opus /
>    Fable). Treat the forks you decided as closed: once its design is decided, an issue is
>    usually Opus.
>
> Return **only**: `outcome` (ready | deferred-fable | needs-human | rejected), `labels_add`,
> `labels_remove`, `blocked_by` (issue numbers or none), and `comment`, the full Markdown body
> for the triage comment in the template below.
>
> <paste *Who decides what* and *Comment template*>

Check each draft when it returns, before using it. Send it back (SendMessage to the same agent)
if it has any of these faults:
- a claim with no `path:line`;
- `ready` while a fork is still undecided;
- a Fable fork that the session (or the agent) actually could decide;
- a human question that is really a technical fork;
- a bug marked `ready` with neither a reproduction nor a probe.

## Phase 2 — Write to the issue (serial, in the main session)

For each checked draft, in worklist order:

1. Check the issue again (state, linked PRs) and skip it if another session picked it up meanwhile.
2. `--dry-run`: write `<scratchpad>/groom-<N>.md` (the comment plus the label plan) and go on to
   the next issue.
3. Post the comment with `gh issue comment <N> --body-file <file>`. If you are re-grooming,
   start the comment with `Supersedes the triage above.`
4. Apply the labels in one call: `gh issue edit <N> --add-label a,b --remove-label c,d`. Removing a
   label the issue doesn't have is harmless.
5. Leave the issue body alone. Only the comment holds the analysis, so the original report stays
   readable.

## Comment template

```markdown
## Triage

**Outcome:** <Ready | Deferred to Fable | Needs a human decision | Rejected by design> · **Implement on:** <Opus | Sonnet | Fable | —> · **Scope:** <S | M | L>

### Root cause
<What actually happens and why, citing path:line. For a bug, state whether it was reproduced:
"Reproduced: `<command>` fails with …", or "Not reproduced. Probe: …". If the issue's original
diagnosis was wrong, say so here.>

### Decision
<For each fork: **<question>**: chose <X> over <Y>, because <one line>. Decided by <model or
@owner in <comment link>>.
Deferred-to-Fable forks: give the options, their trade-offs, and your leaning. Leave them
explicitly undecided.>

### Implementation plan
1. <file / function: change>
2. …
Public API / compat: <none | describe>

### Tests (write first)
- <red test proving the bug / behaviour>
- <edge cases, error paths>
Verify with: `<commands>`

### Open questions
<needs-human only: one numbered sentence per question, each answerable yes/no or with one word.
Otherwise "None.">

<Blocked by #M, if any>
```

## Phase 3 — Report

Print one table: issue, title, outcome, implementation model, and the question for anything
waiting on someone. Follow it with the commands to run next:

- Ready, grouped by implementation model: `/ship-issues <N> <M> …` (run the Fable group in a Fable
  session).
- Deferred to Fable: in a Fable session, run `/groom-issues --label fable`, or `/groom-issues <N>…`.
- Needs a human: list each question with its issue link. After you answer in a comment,
  `/groom-issues` picks the issue up again.
- Rejected: recommend `gh issue close <N> --reason "not planned"`, and point out anything the repo
  still advertises for it (a stub, a doc promise).
- Skipped: one line each, with the reason.

## Rules

- Grooming changes only GitHub issue comments and labels. Never edit the repo outside a throwaway
  worktree, and never commit, push, or close issues.
- When the issue text, a code comment and the code disagree, believe the code, and say so in the
  comment.
- A human answer settles a fork for good. A previous model's triage is only a hypothesis; check it.
- Respect the repo's conventions from CLAUDE.md, such as no AI attribution and no issue numbers in
  code. A comment that references issues is fine.
