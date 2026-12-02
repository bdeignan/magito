# Publish once, and rerun safely

Every published ticket body carries one line that names the draft it came from:

```
Publication-ID: <NNNN>-<slug>/<draft-filename>
```

For example, `Publication-ID: 0003-to-issues/01-local-dates.md`. The line is the same on
every run of the same intent, so a rerun can find what an earlier run already published.
There is no other record to keep.

## Publish in dependency order

For each draft, blockers first:

1. **Look first.** Run the tracker's **find a published ticket** operation with the draft's
   `Publication-ID`.
   - One match: that ticket is already published. Use its identifier and go to step 3.
   - No match: go to step 2.
   - Several matches, or the lookup itself fails: stop and escalate. Never publish when you
     cannot tell whether the ticket exists.
2. **Publish.** Build the body from the draft. The text after `# ` on the first line is the
   title; remove that line from the body. Replace each draft file name under "Depends on"
   with the identifier of the published blocker. Add the `Spec review:` line from step 6 of
   `SKILL.md` and the `Publication-ID:` line at the end. Run **publish a ticket**. If the call
   fails, or you cannot tell whether it succeeded, return to step 1 for this draft before
   trying again.
3. **Link blockers.** Read the ticket's existing blockers, add only the missing ones with
   **blocking edges**, and read them back.

## Replace forward references

A draft can name a later draft anywhere in its body, for example under "Out of scope." That
later draft has no identifier until it is published, so step 2 cannot replace it. After every
draft this run publishes has its blockers linked, fetch each published ticket. Replace
every remaining draft file name in the body, such as `04-integrated-pr.md`, with the
identifier of the ticket published from that draft, then update the ticket. This pass never
changes the `Publication-ID:` line, which holds a draft file name on purpose and lets a rerun
find the ticket.

Once every ticket, blocker, and forward reference is confirmed, delete the drafts of the
published tickets and `review-brief.md`. Keep each held draft (`SKILL.md`, step 7). Delete the
`drafts/` folder only when it is empty. A published ticket that names a held draft keeps that file name
until a later run publishes the held draft and this pass replaces it.

## After an interruption

Run `to-issues` on the same intent again. If `drafts/` still holds numbered drafts, an
earlier run stopped partway: keep those drafts, skip drafting, and resume at the spec review.
Step 1 above then skips every ticket that already exists, so nothing is published twice.
