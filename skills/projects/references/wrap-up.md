# Wrapping up a session

Every session ends here, including short or exploratory ones, and it is the final step of every plan. The wrap-up is what makes the next session's resume instant, and the commit at the end is what makes the session's work real.

Order matters: records first, then the commit, then the closing summary.

A standing project wraps up the same way with three changes, set out in [standing.md](standing.md): log the cycle's unit in `units/YYYY-MM/<unit>/` instead of ticking milestones; replace `## Current status` in `next.md` instead of adding a session log row; write `cycle:` (the unit id) in the changelog frontmatter instead of `progress:`. It closes with the unit logged and when the next cycle is due, not a progress line.

## 1. Tick the milestones that were met

In the brief's `## Milestones`, change `- [ ]` to `- [x]` for each milestone this session met, with the human's confirmation if there is any doubt. This is the only place progress is written; everything else derives from it. Do not tick a milestone that is "mostly" met.

## 2. Update `next.md`

- `## Current status`: phase, the active plan and its state, last session date.
- `## Next session`: what was agreed as the next focus, the recommended option if there is one, and any blocker. If nothing was agreed, propose it and confirm with the human before writing it.
- `## Open questions`: what still needs the human.
- `## Session log`: add one row: session number, date, a link to the changelog you are about to write, and a one-line summary.

Do not paste a narrative of the session into `next.md`. That is what the changelog is for.

## 3. Write the changelog

Session number = number of existing files in `changelogs/` + 1, zero-padded to three digits (if that number is already taken by a concurrent session, take the next). File: `changelogs/NNN-slug.md`, slug three to five words. Shape per `assets/templates/changelog.md`: frontmatter `date`, `session`, `progress` (milestones met over the total as of now, `"3/7"`), `tags`, `summary`; body `## What was done`, `## Decisions made` ("No significant decisions this session." when true; never omit the heading), `## What is pending` (the plan's own work that did not land), `## New work identified, not implemented` (work the session discovered beyond its plan: each item with what it is, where it is filed, and a line on it; "None this session." when true).

Size to substance: a quick fix is 30 to 80 lines; a feature session 80 to 150; a milestone or a hard debugging session up to 250. Never more; if the session produced more than that, the excess belongs in `decisions/` or `learnings/`, not in the changelog.

State completeness honestly. When the project tracks coverage of a countable set (every endpoint, every module), derive what is covered from the authoritative list cross-checked against the changelogs, never from a running summary that accumulates session over session.

Continuation sessions on a completed project write their changelog as usual and say "continuation session on a completed project" in the summary.

## 4. Copy every plan created this session

This step is mandatory, not conditional. Every plan written during the session ends up in the project's `plans/` folder, numbered and with `status:` frontmatter:

- **Cursor** writes plan-mode plans to `~/.cursor/plans/*.plan.md`. Copy each plan from this session into `plans/NNN-slug.md`. Keep the body; add or normalize the frontmatter (`status`, `created`, `completed`).
- **Other hosts** keep plans in their own location; copy from there the same way.
- **No host plan mode:** the plan you wrote directly into `plans/` is already there; make sure its frontmatter is current.

When the plan was presented with a page ([presenting-a-plan.md](presenting-a-plan.md)), the page already sits in `plans/` as `NNN-slug.html`; the copied plan takes the same number and slug so the two sit side by side.

Then set every touched plan's `status:` to `in-progress`, `completed` (with `completed:` date), or `abandoned` (with one line on why, in the body). A session's plan is part of its record; a changelog that says "executed the plan" with no plan in `plans/` is a record that cannot be checked.

## 5. Run the knowledge check

Ask yourself what this session taught that clears the bar in [knowledge.md](knowledge.md), then propose, do not write:

- A lesson about the project (a pattern to follow, a premise that proved false, an approach that failed): `learnings/`.
- A choice at a fork with real alternatives: `decisions/`.
- A lesson about how you should work here (a verification step you kept forgetting, a communication preference the human stated): the owner file, `_projects/owners/<name>.md` or `owners/default.md`.
- Doctrine that must outlive the project (a repository rule, an organization law, a vocabulary decision): its durable home outside `_projects/`, this session, with the project keeping only a pointer. Doctrine that lives only in a project file is archived with the project.

Say what you propose and where, in one line each, and write only what the human approves. Routine work produces nothing here, and that is the common case.

## 6. Refresh the rules of engagement

```bash
python3 <skill>/scripts/projects.py refresh <folder>
```

This re-syncs the rules block in `next.md` with this skill's current template. It reports "already current" most of the time; that is fine.

## 7. Add the sitting to the clock, then commit

First the clock. `clock.md` gets one row for this sitting:

```bash
python3 <skill>/scripts/projects.py clock add <folder> --start "<the stamp clock start printed>" --changelog <NNN>
```

The end is now and the minutes are computed from the stamp. When the session sat idle (the human stepped away for an hour), add `--active <minutes actually worked>`, read from the gaps you can see in the conversation or the commits; a total counts Active when it is set. If the start stamp was lost (the conversation was compacted), take it from the first message's timestamp. A session that touched two projects adds its row to the one whose changelog it wrote. Two lanes on one project each add their own row; on a merge conflict keep both rows. Without a shell, write the row by hand in the same shape.

Then the commit. Commit the session's code changes together with its records: `next.md`, `clock.md`, the brief (if boxes were ticked), the changelog, the plans, and any knowledge entries. Follow the repository's own branching, pushing, and review conventions; do not push, branch, or merge on your own initiative if the repository does not already work that way.

The message is a conventional commit. The type is the nature of the work (`feat`, `fix`, `refactor`, `docs`, `chore`); the scope is the project slug; the body names the session and what landed:

```
feat(billing-api-migration): move the invoice endpoints to v2

Session 4. Invoice list, detail, and export now call v2 with the new
pagination contract; tests cover the cursor edge cases. Records: changelog
004, plan 003 completed, milestones 3 of 7 (43%).
```

Three gates, from hard experience:

- Stage the files you touched, by name. Never `git add -A` on a branch other sessions share.
- Before committing, confirm the staged set contains `next.md`, `clock.md`, the new changelog, and every plan from this session. A commit that carries the code but not the records leaves the project lying to the next session.
- After committing, read the commit back (`git show --stat`) against your own list of touched files. "Records written" does not mean "work persisted" until you have seen the hash.

Delete any session-scoped scratch file you created (a progress tracker, a scratch note) before committing; do not delete another session's.

## 8. Close

The closing summary is what the human reads to decide what happens next, often between other sessions. In this order:

1. **Completion first.** `Project completion: 57% (4 of 7 milestones), was 43%`, and which milestone moved it, or that none did and why. One sentence of calibration if the number flatters or undersells.
2. **What changed, for whom.** For each person the work serves, what they meet now that they did not before, in their terms. A session nobody would notice says so.
3. **What was verified, and how; what was not; what could break.** Name the check and what it printed, not "tests pass".
4. **The record:** the commit hash, the changelog, the sitting's minutes and the project's total from `clock`, and the hours you estimate are left.
5. **Next session, three options,** each opening with the completion it reaches, `A → 71% (+14%)`, then what it delivers and for whom; A recommended. Any hand-off the human owes, with exact steps.
6. **New work identified, but not implemented.** Always present, last. For each piece of work the session discovered and did not do: what it is, in a line; where it is filed, as a clickable link (an issue URL) or a path to the file (a local issue, another project's inbox note); and a short summary of why it matters and to whom. Work found but not filed anywhere is filed before closing, the way this repository files work. "None this session." when true.

Do not reorganize or polish project files during wrap-up; capture state, do not tidy it.
