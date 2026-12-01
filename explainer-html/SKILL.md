---
name: explainer-html
description: Write a long-form, Feynman-style explainer article as a single HTML page that teaches a codebase, a concept, an incoming task, a bug investigation or a fix plan, packed with diagrams, then publish it as an artifact. Use when the user asks for an "explainer", "explainer html", "primer", "explain this in an html page", a study/digest page, a long read about how something works, says a page is too dense or "technobabble", or wants to understand the surrounding concepts before starting a task. Free-flowing prose in plain simple English, built strictly bottom up from the smallest idea so it clicks on one read, funny and plain, grounded in the real code, with a diagram for nearly every idea so the reader never has to picture it alone. Opens with a contents list and closes with a practice quiz and a glossary.
---

# Explainer HTML

A long, free-flowing article that teaches the way Richard Feynman taught: start from something the reader already understands from ordinary life, build one small idea at a time, and only widen the scope once the smaller thing is solid. It reads like a magazine long read written by a friend who is enjoying explaining this, not like documentation. The goal of every page: the reader reads it once, top to bottom, and finishes with the feeling "wow, I really get it this time". Section 3a is how. It is grounded in the real code, and it is full of pictures: the reader should never have to imagine a shape, a sequence or a before/after that you could have drawn for them.

Start from `template-formtune.html` in this folder. It is the default for every page, Formtune or not (section 8a). Use the older engraved `template.html` (section 8) only when the user asks for it. Either template holds the stylesheet, the fonts, the engraved hero, the theme toggle, the chapters rail and bottom bar, every component (contents list, figure, code block with a Copy button in its top right (added by the template script, so write plain `<pre><code>` and nothing else), aside, table, tip, quiz, glossary, end note) and the quiz script.

Two pages show the target voice and diagram density: `docs/iconography.html` and `docs/nib-generator.html` in the Formtune repo ("Iconography, from scratch" and "How Nib draws"). When in doubt, read a stretch of the Nib one and match it. They predate the rest of this spec (17px headings, contents list, quiz, glossary), so follow the template for those.

## 1. What the page is (and is not)

- One article. Paragraphs carry it. Numbered `h2` movements (about 8 to 14), occasional `h3`.
- It opens with a contents list (grouped into parts that go from small to wide). There are no cheatsheet or summary boxes: the prose and the code carry everything. The wrap-up has senior engineer tips (only if they fit), a practice quiz and a glossary. Details in section 6.
- Tables go in when the content really is rows and columns: a side-by-side comparison, statuses with pills, a verdict per claim, a race strip of two actors over time. Never as a substitute for explaining in prose. Other lists stay rare and short.
- Length: no word target. The page is as long as it takes for the idea to click on one read, and no longer. Never skip a small step to keep it short, and never pad it to make it long.
- Senior engineer tips go in only when they meet all of this: a real practice tied to a real file in the code being explained, with when it applies, when it does not, and the trade-off. Weave them into the prose where they come up, or, if there are several, in one short closing section. If nothing genuinely fits, leave them out. Never invent tips to fill a slot.

## 2. Research before writing

- Read the actual code. For anything broad, fan out to subagents in parallel (one per topic). Collect file:line refs, real numbers and short verbatim excerpts you can quote.
- If the user gave an investigation, findings or claims, check each one against the code. The verdicts go into the prose ("this part is true, this part is not live yet, here is the line").
- Re-check anything surprising yourself (run it, read the line) before it goes on the page. If you find a confirmed bug, tell the user and offer to fix it before documenting; describe only unbuilt features as gaps.
- List the ideas the page needs and sort them by size: what must the reader understand first for the next thing to make sense? That order is the skeleton.
- Make a figure list at the same time as the skeleton (section 4). Every idea on the list gets at least one picture unless it truly cannot be drawn.

## 3. How to teach

Feynman's test: if you can't explain it simply, you don't understand it yet. Go back to the code until you can.

- Smallest thing first, then widen. Open with the tiniest piece that stands on its own. Each later section uses only what came before and says how the new thing is built out of the old. Never introduce a big picture the reader has no pieces for yet.
- Start every idea from something the reader already knows from ordinary life (a highlighter, a road sign, a rubber band, an undo button, squinting at a phone at 2am). Then show the real mechanism, and say where the analogy breaks. Use the analogy to get started, then switch to the real thing and stay with it.
- Know the thing, then the name. Describe what something does in plain words first and give the jargon afterwards: "a list of changes waiting to be sent to the server. The code calls it the sync queue."
- Ask the question the reader is about to ask ("why not just make the big icon smaller?") and answer it. Show the naive approach, show it failing with real numbers, then show the fix.
- Pick the best example for each point. Don't drag one running example through everything; switch when another case shows the point more clearly, and say so in a line. Running jokes and recurring examples are fine when they still help the explanation.
- Show it happening: walk through behaviour step by step with concrete values. One worked case beats a paragraph of description.
- Say what we don't know. Unfinished, unclear or unconfirmed things get said plainly, with the file:line that raised the doubt. Admit where something is a matter of taste.
- Fixes: a "Before · file:line" code block, an "After" block (say "sketch" in the codecap if it's not drop-in), and a plain sentence on what it fixes.
- Quote real code with a `<p class="codecap">path:line</p>` above the `<pre><code class="language-…">`. Trim with `...`, never invent code presented as existing, escape `< > &`. Explain every quoted line in the prose around it. Keep code sparse for concept pieces and moderate for code walkthroughs.

## 3a. Bottom up, in plain simple English: the "I really get it" test

The reader should never have to read a sentence twice, look something up, or hold a word in their head that hasn't been explained yet. If they do, the page failed, however correct it is.

- Start at the very bottom. Begin with the smallest, most concrete thing there is: one value, one row, one click, one function call with real inputs. Not the system, not the architecture, not the "why it matters". Build every later idea out of pieces the reader already holds. If a section needs an idea from later in the page, the order is wrong: move the idea up.
- One new idea at a time. Each paragraph adds at most one new thing. When a paragraph needs two, split it. Before a new idea, say in one line what the reader already has ("You now have a list of forms and a way to sort it. Here is the one missing piece.").
- Plain simple English. Short sentences, everyday words, one clause where one will do. Write the way you would explain it out loud to a smart friend who has never seen the code. Use a technical word only after the reader has seen what the thing does in plain words; give the name afterwards. If a plain word exists, use it ("list" over "collection", "send" over "dispatch", "check" over "validate" until the name is needed).
- No unexplained words, ever. Scan the draft for every term, acronym and library name. Each one is explained in plain words the first time it appears, or it comes out. "Obviously", "simply", "just", "trivially" and "as we know" come out too: they make a confused reader feel stupid.
- Concrete before abstract. Show the example with real values first, then state the rule it follows. Never the rule first and the example as an afterthought.
- Make the click happen on the page. Build up to each key idea so the last step is small and the reader takes it themselves a line before you say it. Then say it plainly in one sentence, and show it working once more on a fresh example so the reader proves to themselves they have it.
- Tie it back. When a big idea lands, connect it to the small pieces it came from ("That's all a cursor is: the last row you saw, written down."). The "wow" comes from seeing that a scary-sounding thing was a few small, obvious things all along.
- Read-once check. After drafting, reread the page as someone new to the topic. Mark every place you would pause, reread, or wonder "wait, what's that?". Fix each one: reorder, add the missing small step, swap the word, or add a picture. Repeat until there are none.

## 4. Diagrams: draw nearly every idea

The reader should never be left to visualize. If a sentence describes a shape, a path, a sequence, a size, a before/after, a comparison, a failure, a data flow or a process, draw it. Aim for roughly one figure every 250 to 400 words of prose. More is better than fewer, as long as each one shows something the text is saying right there.

- What to draw: every analogy (the highlighter and the mark it leaves), every mechanism step by step (stages side by side), every naive-vs-real comparison, every number that matters (a dial, a number line, a bar), every failure (the clipped, clogged, invisible, racing case) next to its fix, every process (pipelines, who calls whom, run order, timing between two actors), every data shape (a tree, a path traced point by point, a grid of pixels), every bug story (before/after with the real colours).
- Draw from real data whenever possible. Write a script (Python or Node) that imports or reruns the project's own code and emits the SVG, so geometry, sizes and numbers are the real ones, not sketches. Keep the script in the scratchpad, have it record which paragraph each figure goes after, and let an assembler insert them. Hand-drawn SVG is fine for simple concept diagrams.
- Markup: `<div class="figure"><svg viewBox="…" role="img" aria-label="…">…</svg></div>` followed by `<p class="figcap">…</p>`. Colour only through the `.svg-*` classes in the template so it works in both themes. Literal colours only when the figure is about literal colours (then use the real ones from the code).
- Draw every figure in the schematic style of section 4a: one thin ink line, square boxes, a few pastel fills that each mean one thing, small capital labels. No hatching inside figures or demos: it made them unreadable.
- Captions are one or two plain sentences saying what to look at. Keep labels short and clear of the strokes.
- Check every figure by rendering it, not by reading the SVG: screenshot the page (the arrow head and the actor icons live in the page's shared `#fig-defs` block, so a lone SVG run through `rsvg-convert` will not show them) and look for clipped labels, overlapping text, strokes overflowing the drawing and wrong scale. With no browser to hand on a Mac, `qlmanage -t -s 1400 -o <outdir> page.html` renders the page to a PNG with the real stylesheet (give the file a doctype and `data-theme="dark"` on `<html>` for the dark pass). Fix them, then check light and dark and a 375px-wide viewport.
- Honesty: if drawing the real geometry shows the text overclaims, fix the text and the caption. The picture wins.

## 4a. Diagram style: schematics

Every figure is drawn as a schematic, the way a careful textbook draws a protocol: thin black lines, square boxes, a few pastel fills and small capital labels on plain white paper. The five pictures in `refs/` are the target (`grid-check.png`, `sets.png`, `actors-channel.png`, `ring.png`, `formula-cells.png`). Look at them before drawing the first figure of a page and match them. Both templates open with the same two worked examples in this style, and both carry the same classes, so everything below holds whichever look the page uses.

The rules of the look:

- One line. Every outline, arrow and divider is the same 1px ink line. No second stroke colour, no thick borders, no shadows, no gradients, no rounded corners. Boxes are square. The only coloured stroke is the green "look here" frame (`.svg-pick`).
- No panels. The drawing sits straight on the paper with empty space around it. Do not put a card inside the figure and the diagram inside the card. Structure comes from the drawing: a zone is the space between two ink lines (`.svg-zone`) with its name in the top corner.
- A fill is a legend entry, never decoration. There are seven flat pastels: `.svg-f-peach`, `.svg-f-mint`, `.svg-f-sky`, `.svg-f-lilac`, `.svg-f-mint-soft`, and the two loud ones, `.svg-f-rose` and `.svg-f-sun`. Give one fill to one concept and keep it for the whole page: if mint is the modulus in figure 3, mint is the modulus in figure 9, and the reader starts recognising it before reading the label. Two or three fills in a figure is plenty; most boxes stay white. Keep rose and sun for the pair the story hinges on (public key and private key, the stale value and the fresh one). Write the fill-to-concept list into the brief before drawing anything.
- Labels are Geist Mono capitals. `.svg-label` (ink) and `.svg-muted` (grey) are uppercased and letter-spaced by the stylesheet, so type them normally. Real identifiers and values keep their case: `.svg-mono` for `updatedAt` or `userId 42`, `.svg-val` for the value inside a cell. Labels are 11px and values 13px, nothing bigger, nothing bold. A label is one to three words; the caption does the explaining.
- Things are boxes with their name inside. A message, a key, a row, a value: a `.svg-tag` rect with the text centred in it (`svg-mid`). A thing made of parts is a row of touching cells, each with its own fill (a public key is a peach cell and a mint cell side by side).
- Given versus worked out. What the reader was handed is in ink (`.svg-val`); what was filled in or derived is grey (`.svg-ghost`). The sudoku in `refs/grid-check.png` shows it: the clues are black, the solution is grey.
- Arrows are the ink line with a small solid head (`class="svg-wire svg-to"`, or `svg-from` for a head at the start). Route them straight or with right angles. A curve has a meaning of its own: a row of small arcs along an edge means "one step at a time", as on the sudoku.
- "Look here" is the green frame: a `.svg-pick` rect drawn over the row, column or box being checked right now. A pass is a small tick (`.svg-tick`, `d="M0 5l4 4 8-9"` moved into place). Wrong uses the page's red pen, sparingly.
- Actors get a small line icon with their name in capitals underneath: `<use href="#fig-computer" x="…" y="…" width="44" height="44"/>`. The page ships `fig-computer`, `fig-laptop`, `fig-server`, `fig-database` and `fig-person`. Draw a new one in the same way when the story needs it (32 by 32, `class="fig-ic"` on every shape, straight lines on half pixels).
- A legend, when the figure needs one, sits in a bottom corner: the coloured cells inside a dashed `.svg-keybox`, the name in capitals above or below.

Which drawing for which idea:

- Something travels between two parties: actors at the left and right edges, the network (or queue, or process boundary) as a zone between two vertical lines, the travelling thing as a tag at each end, a dashed two-rail pipe (`.svg-pipe`) across the zone with the arrow running through it. Whoever can see the traffic sits inside the zone. See `refs/actors-channel.png`.
- A calculation, or a value built from parts: cells in a row with the operators between them as plain text (`.svg-op`), the result in the last cell, the same fill on a part everywhere it appears. See `refs/formula-cells.png`.
- A check, a scan or a loop over rows: the real grid, ink for given values and grey for derived ones, the green frame on the row and column under test, ticks along the edge for what has passed. See `refs/grid-check.png`.
- One group inside another, or two views of the same set: big outlined circles with the two soft fills (`.svg-f-lilac`, `.svg-f-mint-soft`), the name at the top inside each, a one-line statement in capitals under each drawing. See `refs/sets.png`.
- Wrapping around, a cycle, a retry loop: a ring of cells with the values written along it and an arrow pointing at where you start. See `refs/ring.png`.
- Two versions of anything (naive and real, before and after): the same drawing twice at the same scale, side by side, with a short line under each saying what differs. No arrow between them unless one turns into the other.

Getting it crisp:

- Put box edges on half pixels (`x="40.5" y="30.5"`) with whole-number widths and heights. Every stroke in this family keeps its 1px width when the figure scales.
- A tag is 24 to 28 high. The text baseline sits 16 below the top of a 24-high tag, 19 below a 28-high one.
- Keep the viewBox at 640 wide when you can. A drawing that needs up to 720 gets `class="wide"` on the `<svg>`, so on a phone it scrolls sideways instead of shrinking the labels past reading.
- Leave at least 16 of empty space between unrelated things. When a figure feels crowded, split it into two figures; do not shrink the type.
- The older tint classes (`.svg-h-<ink>`, `.svg-o-<ink>`) still work. Keep them for charts and for figures about literal data (bars, pixels, the real colours of a bug). They are not for boxes and arrows.

## 5. Voice: funny, plain, human

Read and follow the `humanizer` skill in full before writing; its rules are part of this one. Hard constraints:

- No em dashes or en dashes anywhere. Scan for `—` and `–` before finishing.
- Straight quotes, sentence-case headings, no bold or `<strong>` in prose, no emoji.
- No "let's dive in" signposting, no rule-of-three habit, no "not X, but Y" formula, no staccato fragment runs for drama, no puffed-up words (crucial, pivotal, testament, landscape, delve, showcase, underscore, vibrant, intricate).
- Funny means dry and observational: self-deprecating asides, small absurd comparisons, mild exasperation at things everyone has suffered. No memes, no "lol", no exclamation spam. Humour never costs accuracy.
- Plain words over formal ones ("sends", not "dispatches"). Talk to the reader. Name every actor concretely the first time (what it is, which file and function, what sets it off).
- Say what you mean. No mannered prose: do not swap a direct statement for a metaphor or a flourish. Write "a parameter worth varying", not "a dial worth turning"; "this point still matters", not "this point earns its keep". Those phrases show off the writer instead of carrying the idea, they make the reader work harder, and they are imprecise, because a metaphor brings in connotations you did not choose and cannot control. When a literal phrase exists, use it. This is different from the teaching analogies in section 3: an analogy is announced, explained, and its limits stated. A flourish is slipped into a sentence in place of the plain word.
- Vary paragraph length a lot. Don't end every paragraph on a punchline.
- After drafting, do one audit pass asking "what makes this obviously AI-written?" and fix what you find.

When the user says they don't follow, answer in chat in two or three plain sentences with a different example, and offer to fold it into the page.

## 6. Page structure

All markup is in `template-formtune.html` (or `template.html` when the user asked for the engraved look).

1. The engraved hero (`svg.etch` with its own `data-seed`), then kicker (project · what this is about), `h1` name, dek (two or three sentences: what this is, who it's for, what they'll be able to explain afterwards), byline. Keep the theme toggle, the rail and the bottom bar markup from the template as they are.
2. Contents list (`nav.toc`), grouped into parts with `.tocpart`. The parts go from small to wide, for example "The smallest pieces" → "How the pieces fit" → "The whole system" → "What's next". Every `h2` gets an `id` and a `.secnum`.
3. The numbered movements. Each one starts from what the reader knows, shows the idea with the best example, the real code and its figures, asks the obvious "why not just…?" and answers it, and closes with how this piece feeds the next one.
4. For tasks and investigations, a part after the foundations: what exists today, where it falls short (walked through with values and figures), a status table with pills, a "checked against the code" verdict table where relevant, and "what the task asks for" with a `.checklist`, before → after fixes, and decisions flagged in an aside. Timing problems get a race strip (time | actor A | actor B | state, bad rows marked) as well as a figure.
5. Wrap-up:
   - "<Tools/libraries> worth knowing", only when the code uses something less common: what it does, where it's used, why it beats the obvious alternative.
   - Senior engineer tips, only when they fit (section 1), each in a `.tip` with the file it applies to.
   - Practice: 4–8 items grounded in the page's real code. Mix multiple choice (`data-answer` + `.why`) with "explain it back" or spot-the-problem items (`<details class="ans">`). Plain JS, no storage.
   - Glossary, grouped. One plain sentence per entry.
6. `<p class="end">` final note with links to companion pages.

Other components: `<blockquote>`, `<div class="aside"><p>…</p></div>` for a genuine tangent, `<p class="sep">· · ·</p>` for a scene break, `.tablewrap` tables (always closed and bordered).

## 7. How to produce a long page

1. Write a brief in the scratchpad: reader, voice rules (this file + humanizer), verified facts with file:line, the skeleton, the figure list, and which fill stands for which concept on this page (section 4a).
2. For long articles, split the writing across subagents (one per run of sections, each writing `partNN.html`) with the brief, then concatenate to `body.html`. Read the joins yourself and smooth them.
3. Generate figures with the script in the schematic style (section 4a), insert them with an assembler, render-check them (section 4).
4. Checks before publishing: zero `—`/`–`, balanced tags, every contents link resolves to an id, every quiz answer is right, every quoted path:line still true, the read-once check from section 3a, the humanizer audit pass, figures checked in both themes and at phone width. Also screenshot the page at 1360px and 390px in both themes: the rail should highlight the current chapter, the bottom bar should open to about 40% of the screen, the toggle should flip the theme, and the hero should show its sun and hills at both widths.

## 8a. The default look: the Formtune theme

Every page starts from `template-formtune.html`, whatever the topic. Use the engraved `template.html` (section 8) only when the user asks for it. The Formtune template's stylesheet is `formtune.css` (kept as a separate file so it can be edited, then rebuilt into the template by swapping the `<style>` block). It overrides section 8 as follows; everything else in this skill (structure, voice, figures, checks) still applies.

- Fonts: Newsreader 400 for h1/h2 and the dek (56/32px, tight tracking), Instrument Sans for body and h3, Geist Mono for code, codecaps, section numbers and figure labels (`--mono` and `--fig`), so the page and its diagrams share one mono. Loaded from Google Fonts in the template head.
- Colour: the app's tokens. White paper, ink #1d1e23, graphite #6e6f72, 0.75px hairlines drawn inside (`box-shadow: inset`), square corners everywhere (no border radius: cards, code, buttons, pills, rail marks). Dark mode is near-black (#0a0a0b page, #121214 code and soft surfaces, #232428 hairlines).
- Accents are fills with a job, never text on white: highlighter (lime) = current / understood (the current chapter, selection, the hero sun); saffron = review / tangent (aside strip, "partial" pills); tick = right; red pen = wrong. Lavender is for AI only; do not decorate with it.
- No hatching anywhere. Markers are flat fills. Figures are schematics (section 4a): the `.svg-tag`, `.svg-f-*`, `.svg-wire` family, with the pastel fills in the `--fig-*` tokens and darker versions of each for dark mode. For the older tint classes, `--c-blue` is the neutral ink (use it for "the thing itself"), and the other inks map onto the brand (green = tick, red = red pen, amber = saffron, violet = lavender ink, pink = highlighter olive). Extra classes: `.svg-hl`, `.svg-hl-soft` for a highlighter fill.
- Section numbers are plain graphite Geist Mono beside the h2, with no chip. Figures keep their 640 viewBox and scroll sideways inside their card below 600px (min-width 540px) instead of shrinking their labels.
- Buttons and pills are printed: flat fill plus a hairline, small radius, no gloss, no full pills.
- Hero: same etching, drawn in the auth-art colours (olive contour lines, a lime sun) inside a hairline frame.

## 8. Optional engraved look (template.html, only when asked)

The page should look like a fine-line etching printed on paper: hatched fills, contour lines, hairline frames, warm black ink on white (or cream ink on near-black). Colour comes from seven inks, and it lives in the drawings, never in the prose.

- Fonts: Instrument Sans 600 for headings, DM Sans for body, Geist Mono for code, paths, identifiers and figure labels. Load them from Google Fonts as the template does. No italics anywhere, including the dek and h3.
- Type sizes: h1 42px (34px on phones), h2 25px (21px on phones), h3 16.5px, body 15.5px with line-height about 1.75 in one column of about 68ch. Kickers and contents labels are small uppercase with wide tracking.
- Palette: light is white paper (#ffffff, #faf8f3 and #f2efe8 surfaces, #eeeae0 hairlines, #26241f ink, #8c8678 muted). Dark is #121110 with #1a1815 and #24221e surfaces, #2e2b26 hairlines, #edeae3 text, #948f84 muted. Both live in tokens, switched by `prefers-color-scheme` and `data-theme`.
- The seven inks: `--c-red`, `--c-orange`, `--c-amber`, `--c-green`, `--c-blue`, `--c-violet`, `--c-pink` (plus `--c-green-deep`). Old names (`--c-purple`, `--c-teal`) still resolve. Use one ink per meaning on a page and keep it consistent across figures.
- Hatching is an accent, used with restraint. It goes only on small markers: section-number squares, the aside strip, the rail marks, the `.sep` band, inline key squares, demo-title badges and the hero etching. Never on content: figures, demo surfaces, image placeholders, bars and charts use flat light tints so they stay readable.
  - Figures are schematics here too (section 4a): the engraved template carries the same `.svg-tag`, `.svg-f-*`, `.svg-wire` family, the `--fig-*` fills, the arrow head and the actor icons, with Geist Mono labels. The engraving stays in the hero and the small markers.
  - For a chart or a figure about literal data that still uses the ink classes, override `.svg-h-<ink>` (and `.svg-soft`, `.svg-afill`, `.svg-tfill`, `.svg-coin`) to flat tints in the page's second `<style>`: `color-mix(in oklab, var(--c-<ink>) 18%, var(--bg))`, 32% for `-dense`. Outline with the matching `.svg-o-<ink>`.
  - In HTML, use `<span class="square hatch ink-blue">` (or `hatch split`) as inline keys and markers.
  - Section numbers sit beside a small hatched square whose ink cycles through the seven automatically.
  - The aside carries a hatched strip down its left edge. The `.sep` divider is a short hatched band.
- Hero: every page opens with the engraved landscape `<svg class="etch" data-seed="N">` drawn by the template script (hatched sky, a sun, contour-lined hills, a small house). Change `data-seed` per page so each one gets different hills; `data-house="0"` hides the house.
- Chrome, all already wired in the template script:
  - A theme toggle (sun/moon button, top right) flips light and dark and remembers the choice. Never remove it.
  - The chapters rail is built automatically from every `article h2[id]`. On desktop (1100px and up) it is a sticky column on the left that highlights the current chapter. On phones it is a bar pinned to the bottom showing the current chapter; tapping it opens a sheet about 40% of the screen tall with every chapter. Just give every `h2` an `id` and a `.secnum`; do not hand-write the rail.
- highlight.js 11.9.0 from cdnjs, coloured through the CSS variables.
- Extra page-specific CSS (new `.svg-*` classes for figures) goes in a second `<style>` block that uses only the tokens and inks.

## 9. Save and publish

- Title: a 2–4 word name, never "X: explainer". The one-sentence summary goes in `<meta name="description">`.
- The template has no `<!doctype>`/`<html>`/`<head>`/`<body>` wrapper because artifact hosts add it. For a standalone local file, wrap it with doctype, charset and viewport meta.
- Save in the project's `docs/` if it exists; otherwise ask, or use the scratchpad.
- Publish with the Artifact tool when available (load its design skill first if it asks); otherwise give the file path.
- Record the path and URL wherever the project keeps notes (memory, AGENTS.md, a docs index).
- In the reply: the link, then a few short lines on what matters most, especially anything that corrects the user's assumptions or anything you couldn't verify (themes, phone width). Don't repeat the page.
