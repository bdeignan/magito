---
name: handoff
description: Closes the session by writing one short entry to the project's session journal, so a fresh agent, or the user later, can pick the work up. Use only when the session is wrapping up. Do not use it mid-session or as a running status update: an entry written early misses what still happens, and one per task turns the journal into noise. Do not use it in a worker session, which builds one ticket in its own worktree: its record is its pull request.
argument-hint: "what the next session will focus on"
---

# Handoff

Close out the session by writing **one new file** to the project's session journal.

This skill runs in a planner session only. A worker session, one that builds a ticket in its
own worktree, writes no entry: its record is its pull request.

Compose the filename yourself: `.magito/journal/YYYY-MM-DD-HHMMSS-<slug>-<hex>.md` in the
repo root, where the timestamp is the current date and time and `<hex>` is six hex digits
you pick to keep the name unique. Create that file directly with your file-writing tool.
No shell call and no approval.

On a tool with no file-writing tool, fall back to `~/.magito/bin/journal name
"<short-topic-slug>"`, which prints this same filename format, then write there some
other way.

Pick the slug from what the session was *about* (`journal-replaces-ledger`,
`fix-heredoc-parsing`), not from a random name. The filename is the first thing the next
session sees.

## The entry

```markdown
# 2026-07-28 · journal replaces the ledger

**Landed:** ...
**Next:** ...
**Gotcha:** ...

**Tally:** work PRs merged: 2 · magito PRs merged: 0 · spend: $4.10
```

Every entry ends with the tally line. Each of its three values counts the whole day so far:
work-repo pull requests merged, magito pull requests merged, and the day's total spend. Count
what you can check yourself, such as this repo's pull requests merged today. Take the rest
from the user, with spend from the same place as their weekly figure. When the user has only
the `/usage` figure for this session, write it as `spend: $1.20 (planner session only)`,
because worker sessions are missing from it. Write `unknown` for any value nobody gave you.
Never guess.

**Track, optional.** When the session clearly belonged to one line of work, start the entry
with YAML frontmatter that names it:

```markdown
---
track: journal
---
```

Use a list (`track: [journal, tracker]`) when the session spanned two tracks. Before you name
a track, read the `track:` values in past entries and reuse an existing name rather than
inventing a near-duplicate. When no track clearly fits, write no frontmatter.

**Aim for 200 words; 300 is a hard ceiling.**

**Spend the budget on the gotcha.** Landed and Next are a sentence or two each. The
gotcha is the part with durable value, and gotchas are specific: "worker reports cannot be
trusted" is nearly worthless next to "the worker claimed a prior DONE report that never
existed, so judge the diff yourself." Vague is not the same as brief.

Past 300 words you are writing a transcript. If a detail needs that much room it belongs
in an issue, an ADR, or a commit message — link it instead.

If the session landed nothing worth keeping, say exactly that and stop:

```markdown
**Landed:** nothing — abandoned early.
```

## Before you write

- **Reconcile against live state.** An entry written from session memory drifts from
  reality. Check `git status`, `git log`, and the tracker — the **list open tickets**
  operation, performed the way `docs/agents/issue-tracker.md` defines it for this repo.
  Correct anything that disagrees; a ticket you think is still open may have merged.
- **Capture durable decisions first.** If terms or architectural decisions crystallized
  and are not written down yet, run `domain-modeling` to land them in
  `docs/agents/GLOSSARY.md` or an ADR **before** writing the entry. Skip the ADR when the
  repo's `CLAUDE.md` says it writes no new ones. Those belong in the
  repo, not in a journal entry.
- **Do not duplicate artifacts.** Issues, PRs, ADRs, and commits already exist. Reference
  them by number or path.
- **Redact secrets** — API keys, tokens, PII.
- If the user named a focus for the next session, work it into **Next**.

Writing the file either works or it does not. If it fails, show the user the full entry
text along with the error, so the content is not lost.
