# Presenting a plan

A human who runs several sessions at once decides from the first screen of a plan. Two things decide whether that screen is enough: does it say where the project stands and how far this session moves it, and does it say whose problem this is, in their terms? This page fixes the shape of that first screen, and adds an optional page that shows the same plan visually.

It applies to every plan a session presents: a project's session plan, and in a repository that adopts it, any other plan too.

## The opening block

Right after the host's own header, if the repository sets one, every plan opens with these lines, in this order:

```
**Project:** <exact project slug>: <the project's objective in one sentence>   (or "no project: this stands alone")
**Session <N>:** <this session's title>
**Completion:** <now>% → <after>% (+<points>%)   (<met> of <total> milestones → <met'> of <total>)
**The problem:** <who it hurts, and what they meet today>
**The solution:** <the shape of the fix, as what each person sees afterwards>
**Your decisions:** <each with your recommendation, the alternative, and what happens if the human says nothing; or "nothing here needs your decision, you can approve">
**Page:** <the plan page's path>
```

- **Session N** is the number this session's changelog will take: the count of files in `changelogs/` plus one.
- **Completion** counts only milestones this plan actually meets. A plan that meets none says `43% → 43% (+0%)` and why in one clause. A standing project shows its measure instead: the last unit, and whether it is on time.
- The rest of the plan follows the block. The block is never a substitute for it.

## Told through personas

The problem and the solution are told through the people the work serves, before any mechanism.

- Name each person by their role and what they are trying to do: a platform engineer publishing a template, a developer pushing a fix, the founder deciding across many sessions, a reader of the newsletter. A product's repository names its personas; use those. Work done for one person names that person.
- For each, say what they meet today and what they meet after. The plan's body opens with a short section, **The people this serves**, holding that before and after for each person, and only then turns to the engineering.
- A change nobody sees says so plainly ("nothing changes for anyone; this removes a class of bug from the next release"). It never invents a user.

## The plan in the terminal is complete

Everything the plan holds is in the conversation (or the host's plan view), readable there. The human may decide from it alone. The page described below is an additional view: it never holds a fact, a decision or a step the plan lacks.

## The plan page

After the plan's last review pass, write the same plan as one HTML page and open it in the human's browser (`open <file>` on macOS, `xdg-open <file>` on Linux, `start <file>` on Windows). Writing it is part of presenting the plan, not executing it: it is the one file besides the plan itself that may be written while planning.

- **Before the approval prompt, every time.** The page is open before the plan asks for a yes, in every kind of session, whether or not a project is involved. It is never deferred to execution: a page that appears after approval did not help the human decide.
- **Inside a host's plan mode too.** A plan mode that allows writing only its plan file (Claude Code's says so, and says it supersedes other instructions) still allows this page: the human has made it part of the plan. Write it and open it, then exit plan mode.
- **A local file, never a hosted page.** Not a Claude artifact, a gist, a shared doc or any other published page, even where the host or a memory prefers publishing finished work: publishing is an outward action plan mode forbids, and the page is a view for this human, not a deliverable.

- **Where:** inside a project, beside the plan as `plans/NNN-<slug>.html`, with the number and slug the plan copy will take at wrap-up, so the two land side by side in one commit. Outside a project, a git-ignored scratch path, never a tracked file.
- **Top band, fixed order:** the project slug, the session number, a completion bar marking both now and after, and the problem in one sentence. Then whether anything needs the human.
- **Then:** the people the work serves, each with their before and after; the shape of the solution, drawn where a drawing helps (inline SVG); the decisions; the steps, each with how it is checked; what could break; what the review passes found, in short.
- **It ends with numbered answers.** 1 approves the plan as written; the next numbers are the alternatives to its decisions, each with the completion it reaches. The human may answer with a number in the session.
- **Style:** one self-contained file (inline CSS and SVG, no outside requests), the system font, cards with generous space, monospace for commands and paths, readable in light and dark from the system setting.
- Write each page from its plan; there is no template. The fixed band is what makes every page read alike, and a drawing made for the problem at hand is what makes the page worth opening.

The page is a view of the plan, never a second record. When the plan changes after review, rewrite the page from it.
