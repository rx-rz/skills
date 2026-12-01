---
name: tech-spec
description: Write a tech spec plus step-by-step implementation plan for an incoming task, as a single HTML page grounded in the real code, then publish it. Part 1 is a short spec scoped strictly to the ticket, told in plain prose with one marked-up code block and a diagram per step. Part 2 tells the task as a story: the problem walked through with real cases, then the solution falling into place piece by piece, with a picture for every flow, race and before/after. Use when the user asks for a "tech spec", "spec", "design doc", "implementation plan", "RFC" or "plan for this ticket", or wants code steps to review before coding. Same look and voice as explainer-html: prose over tables, funny and plain, every claim tied to a line of code.
---

# Tech spec

A single-file HTML page that gets a task from "ticket" to "ready to code and review". It is the `explainer-html` skill pointed at one ticket: same fonts, same palette, same voice, same habit of drawing instead of describing. The difference is scope and length. An explainer teaches a whole system; a spec teaches exactly the change the ticket asks for, and stops.

Part 1 is the spec a reviewer reads in five minutes. Part 2 is the same plan explained properly, for the person doing the work. Start from `template.html` in this folder. It uses the same Formtune look as `explainer-html`'s default template: the same stylesheet, fonts, engraved hero, theme toggle, chapters rail and bottom bar, copy buttons, schematic figure classes and every component, plus the few spec-only pieces in section 9.

If `explainer-html` is available, read its sections 3 to 5 (how to teach, diagrams, voice) before writing. This file repeats what matters for specs and adds what's specific to them.

## 1. Research before writing

- Read the code the ticket touches, plus every caller of anything you plan to change. For broad tasks, fan out to subagents (one per area) and ask for file:line refs and short verbatim excerpts.
- Map the blast radius: every place that reads or writes the thing you're changing. Use it to decide scope. Whatever the ticket doesn't ask for goes in "Left out on purpose".
- Check each claim in the ticket against the code. The verdicts go into the prose ("the ticket says the job retries forever; it retries three times, `jobs/sync.ts:88`").
- Find existing helpers before proposing new ones, and name them where the plan uses them.
- Anything you can't confirm goes under "Questions to settle before coding", with the file:line that raised the doubt. Never present a guess as fact.
- Make a figure list while you plan: one picture per step at minimum (section 4).

## 2. Voice and teaching

Same rules as `explainer-html`. The ones that bite hardest in specs:

- Prose carries the page. Paragraphs, short and varied, talking to "you". A reviewer should be able to read Part 1 top to bottom like a short letter, not scan a grid.
- Know the thing, then the name. "the code that takes money out of a wallet (`debitUserWallet`, `wallet/debit.ts:41`)", never the name alone.
- Name every actor concretely. Never "the worker", "the consumer", "the job" on its own. The first time an actor appears in a section, say what it physically is: the process (pm2 app name, container), the file and function, and what sets it off (queue, cron schedule, route, webhook). When two actors clash, say they're separate programs that only share the database row.
- Point at the line for every claim about what code does. Re-check line numbers just before publishing.
- Start from ordinary life. Pick one or two anchor pictures in the overview (a hotel card hold for a lien, two cashiers paying the same cheque for a race) and reuse them; say where the analogy breaks.
- Ask the reviewer's question before they do ("why not just lock the row?") and answer it right there. This replaces the old alternatives table.
- Reduce the plan to one sentence or formula and say it early: "free = total minus frozen"; "set it to X, but only if it's still Y".
- Funny means dry and observational, and never costs accuracy. No em or en dashes, no bold in prose, no emoji, no "let's dive in", no rule-of-three habit, no "not X, but Y", no puffed-up words. Run the `humanizer` skill's audit pass at the end if it's available.

## 3. Tables: almost never

The old spec was a stack of tables. Don't do that.

- Testing becomes a `.checklist` of observable results, plus a sentence on which ones fail today.
- Open questions, follow-ups and rejected alternatives become short prose or a short list, each item with its file:line.
- Monitoring and rollback is a paragraph.
- A table is allowed only when the content really is rows and columns and prose would be worse: a verdict per ticket claim when there are five or more, or a race strip (time | actor A | actor B | row state) for a timing bug, and even then pair the race strip with a figure. Most specs should have zero or one table.

## 4. Diagrams

The reader should never have to picture a flow you could have drawn. Draw:

- the call chain for each step: trigger, then each function down to the one you edit, then who reads the result;
- before and after for each behaviour change, side by side, with real values;
- every race or ordering problem as two lanes over time, with the bad moment marked;
- the data shape when the change touches one (a document with the field you add, a queue message, a state machine with the new transition).

Aim for at least one figure per plan step, and one per beat of the Part 2 story. Draw every figure as a schematic, following `explainer-html` section 4a: one 1px ink line, square boxes (`.svg-tag`), arrows as `.svg-wire svg-to`, Geist Mono capital labels (`.svg-label`, `.svg-muted`) with real identifiers in `.svg-mono`, and the green "look here" frame (`.svg-pick`) on the function you edit or the moment it goes wrong. A fill is a legend entry, chosen once for the whole spec: the template uses rose for today's wrong result and mint for the fixed one, and that pairing should hold in every figure. The template has a before/after, a call-chain and a two-lane example to start from. Use the `.figure` / `.figcap` markup and colour only through the `.svg-*` classes so it works in both themes. Render-check figures by screenshotting the page (the arrow head lives in the page's `#fig-defs`, so a lone SVG won't show it) for clipped labels and overlap, in light and dark and at 375px wide. If drawing the real thing shows the prose overclaims, fix the prose.

## 5. Part 1 · The spec

Scope: only what the ticket asks for, and only the user's own part of it (for a backend engineer, no frontend steps or UI questions; the frontend's part appears once, as the API contract, under "Left out on purpose"). Every plan step must serve a line in the ticket. Anything else you find goes in "Left out on purpose" or "Questions to settle", never in the plan. When unsure, leave it out and say so in chat. A good spec is short; four plan steps is normal.

1. The short version. Two or three paragraphs: what the change does, the gap in today's code with the file:line that causes it, and the one-sentence formula. Then a figure of the whole change (before vs after). Goals follow as a short bulleted list straight from the ticket.
2. What changes in the data. One or two sentences: the change, or "nothing" plus the field that already exists (file:line). Say if API consumers will notice; flag anything breaking in an `.aside`.
3. The plan. Numbered `h3` steps, one per function you edit (split a step that edits two). Each step:
   - a short paragraph: the function, what triggers it (process plus cron/queue/route, file:line), what changes, and why in plain words;
   - a call-chain figure if the path to this function isn't obvious;
   - one code block of the real surrounding code with a `.codecap` of file:lines. Enough context to see where the edit sits, unrelated lines trimmed to `// …`, a `// new` comment on its own line directly above each changed or added line, or one `// new` above a whole block of new code (one function, one const, one if-branch, one import group). A new file gets a `// new` above each of its blocks, never a single marker at the top. Never a trailing `// new` at the end of a line. No separate before/after blocks;
   - an optional `.aside` for a real gotcha, and a `.fixes` line saying what it fixes.
4. How we'll know it works. A `.checklist` of observable results, a sentence on which fail today, and a one-line bug bash recipe.
5. Watching it and backing out. One paragraph: what to watch after release, how to roll back.
6. Questions to settle before coding. A short list, each with where (file:line) and who decides.
7. Left out on purpose. A short list of follow-ups outside the ticket, each with file:line, plus any "why not just…?" alternatives that didn't fit naturally into the steps.

## 6. Part 2 · The task, explained

Part 2 is one story in two halves, not a movement per step. The user rejected the "do one function here, do one there" layout: they want to see the problem happen, then watch the solution fall into place. Explainer voice, usually 2,000 to 5,000 words, a figure every few hundred words. Numbered `h2` sections continue Part 1's numbering; use `h3` for the beats inside each half.

1. The problem, walked through. Take the real thing the ticket is about (a merchant's October in NGN, a transfer racing a cron) and push a handful of concrete cases (three to five transactions, requests, rows) through today's code, hop by hop, with file:line for every hop. Say what comes out and why it's wrong for each one. Name every actor that touches it (process, file, function, trigger), and show where the same problem lives in more than one place, since the fix has to reach all of them. Close with the problem in one breath and a `.cheat`.
2. The solution, falling into place. Build the fix the way you'd explain it at a whiteboard: take the next problem from the walkthrough, introduce the piece that solves it ("I export this helper, which already does the split"; "I write `readsFromSide`, and now the conversion reads the right half"), then move to the next problem, reusing what you've just built. Pieces are introduced by the problem they solve, not by file order or Part 1's step order; mention which Part 1 step each piece is as you go ("step 3"). Once the core logic exists, show how it gets called: the switch, then each place it plugs in, with what's already in scope there. End by re-running the opening cases through the finished thing and showing each one come out right, then a `.cheat`.
3. How you'll know you're done, in plain words, matching Part 1's checklist.

Show the code in Part 2. Every beat of the solution that introduces or changes code gets its code block right after the paragraph that motivates it (`.codecap` with file:lines and the Part 1 step number, `// new` markers as in Part 1): the helper you export, each new function as it's introduced, then the finished function, then each call site as you plug it in. Prose and diagrams alone are not enough; the user said so. Repeating Part 1's code here is fine. Checking callers while writing the story often turns up holes in the plan; fix the step in Part 1 and say so in the story.

## 7. Wrap-up

- Tools worth knowing, only for less common things this task uses (`findOneAndUpdate` with a status filter, `bulkWrite`'s `matchedCount`, `SET NX EX`): what it does, where it's used, why it beats the obvious option. Prose, not a table.
- Senior engineer tips, only when a real one fits a real file. Leave the section out otherwise.
- Practice: 4 to 6 questions grounded in this task's code, mixing multiple choice and "explain it back".
- Glossary, one plain sentence per entry.

## 8. Answering follow-up questions about the spec

- When the user asks what something means, answer from the code (file:line) in two or three plain sentences, starting from an everyday picture, and offer to fold it into the page.
- If answering turns up something the spec gets wrong, say so and fix both Part 1's step and the matching beat in Part 2. Outside the ticket, it goes in "Left out on purpose".
- When asked to make the page plainer, follow the rewrite approach in `explainer-html`: back up first, rewrite prose only, keep facts, code and ids, and list doubts instead of silently fixing them.

## 9. Visual style (already in template.html)

The Formtune look from `explainer-html` section 8a. The stylesheet is a copy of `explainer-html/formtune.css` followed by a short "tech-spec additions" block; when `formtune.css` changes, paste it over the first part of the `<style>` and keep the additions.

- Newsreader 400 for h1, h2 and the dek (56/32px, tight tracking), Instrument Sans for body and h3, Geist Mono for code, codecaps, section numbers and figure labels. One ~68ch column.
- White paper, ink #1d1e23, 0.75px hairlines drawn inside, square corners everywhere. Dark mode is near-black. Light and dark follow the system and the sun/moon toggle (top right), which remembers the choice.
- Accents are fills with a job: highlighter (lime) = current or understood, saffron = review or tangent (the aside strip), tick = right, red pen = wrong. Lavender is for AI only.
- Every page opens with the engraved hero (`svg.etch`); change its `data-seed` per spec so each gets different hills.
- The chapters rail (desktop) and bottom bar (phones) are built from every `h2[id]` automatically, and every code block gets a Copy button. Write plain `<pre><code>` and give every `h2` an `id` and a `.secnum`.
- Spec-only pieces: `.part` is the Part 1 / Part 2 divider (small capitals behind a highlighter square); `.cheat` closes each half of the Part 2 story; a comment that starts with `// new` (or `# new`) gets a highlighter stroke automatically.
- highlight.js 11.9.0 from cdnjs. Page-specific figure CSS goes in a second `<style>` block using only the tokens.
- The previous dark X-style template is kept locally as `template.pre-formtune.html` for old specs.

## 10. Save and publish

- Title: a 2–4 word name ("Wallet Lien Spec"). The one-sentence summary goes in `<meta name="description">`.
- The template has no `<!doctype>`/`<html>`/`<head>`/`<body>` wrapper, because artifact hosts add it. For a standalone local file, add the wrapper.
- Save in the project's gitignored `docs/` if there is one; otherwise ask, or use the scratchpad. Publish with the Artifact tool when available, and republish to the same URL on every update. If it was published before, compare the live version with your local file first so edits made elsewhere aren't lost.
- Record the path and URL wherever the project keeps notes.
- In the reply: the link, then a few short lines on what matters most, especially breaking API changes and questions that block coding.
