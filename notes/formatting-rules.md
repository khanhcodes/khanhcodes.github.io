# Formatting Rules for Lecture Notes

Rigorous formatting rules for all lecture notes on khanhcodes.github.io/notes.
Every new book, article, and chapter must follow these rules, so the whole
site stays consistent. Source of truth: the Style guide section in the notes
site, authoritative v2, 2026-11-30.

## 1. Structure

- Three levels only: Library (`/notes/`) shows book cards only.
  Click a book to open its book page (`/notes/ai-for-drug-discovery/`),
  click a chapter to open its notes (`/notes/ai-for-drug-discovery/#chapter-2`).
- Book page: cover, title, subtitle, author / publisher / year only, tag,
  short natural intro, then the chapter list. Chapters not started are
  listed as "Not started". Never invent chapter titles.
- Chapter page: breadcrumb Library / Book / Chapter, chapter title, meta,
  "In this chapter" table of contents, then the notes, then Key takeaways,
  then Glossary. A "Back to the chapter list" link returns to the book page.
- Show the artifact preview before pushing. Push only when the user says push.

## 2. Typography

- Headings and display serif: Newsreader.
- Body text: IBM Plex Sans. All body text uses this one font.
- Labels, nav, dates, kickers, table headers, tags: IBM Plex Mono.
- Sub-headings (2.1, 3.1, 3.2, 4.x, 5.x) use the body font, IBM Plex Sans.
  Their number is also sans, bold, rust red. No serif or mono sub-headings.
- Section numbers (1, 2, 3) are serif, rust red.
- Lead-ins and definition terms use the body sans font, bold, flowing
  straight into the sentence ("SMILES. ...", "Practical gotcha: ...").
- Code uses mono only inside code blocks or inline code. Never use mono
  for prose, lead-ins, quotes, or headings.
- One font per role, everywhere, in every chapter. Never mix three fonts
  in one section.

## 3. Headings

- Chapter title: Newsreader, black, widened to max 52rem (header block
  56rem), text-wrap balanced, at most 2 balanced lines on desktop, never
  leave a single orphan word on the last line. Never cap a title at 24ch.
- Section heading pattern: red number + black serif title + a thin black
  rule below.
- "The chapter in one sentence" and "What to get from this chapter" are
  grouped in one chapter overview box: mono rust-red uppercase label, a
  large summary sentence, objectives as a list with red dots, one idea per
  line, key terms bold black.

## 4. Colour

- Background is always white (#ffffff), forced even in dark mode.
- Ink: warm brown #2a211c. Body text black / near-black.
- Rust red, old theme only: accent #a63a24, deep accent #8c2f1d,
  blush tint #f9e8df. Use red sparingly and naturally: kickers, section
  numbers, sub-heading numbers, TOC active item, links, breadcrumb,
  progress bar, keylines.
- Never use the dark brick red #9a3a2b. Never use vibrant or saturated
  colours. Muted, academic, content first.
- Tables, code, and illustrations stay muted grey, never colourful.

## 5. Tags

- One tag format only: fully rounded pill, blush background #f9e8df,
  rust-red text #8c2f1d, IBM Plex Mono, medium weight.
- Applies to "ML x Bio" and to fact tags such as "Editor: Antonio
  Lavecchia", "Springer - 2026", "27 chapters".
- Never a filled dark-red box with white text.

## 6. Content style

- Lecture notes read like a real person writing study notes, like a
  technical blog, not a textbook. Short, natural, human sounding copy.
- Condense: key points, tables, and code patterns only. Objectives are
  5 short points. Each case study is 1-2 lines (data + trick).
  Takeaways and conclusions are one line per idea.
- Keep all facts, numbers, tables, code, and citations from the source.
  Never invent content.
- No em dashes anywhere. Use commas, colons, or periods instead.
  En dashes are allowed only in number ranges (pp. 21-72).
- No bylines, no fluff, no pills, shadows, or ornaments beyond the tag
  pill and the thin rules. No numbers or metrics sections on the
  landing page.

## 7. Spacing and layout

- Content wrap 58rem, lede 50rem, mobile side padding 1.25rem.
- Sections divided by horizontal rules. Flat layout, plain text nav
  over a hairline rule.
- Chapter overview box, tables, and code blocks have clear spacing and
  hierarchy so a section is scannable at a glance.

## 8. Before publishing checklist

- [ ] Fonts: body sans, headings serif, labels mono, sub-headings sans.
- [ ] Red only in the allowed places, old theme rust only.
- [ ] Tags are the blush pill format, nothing else.
- [ ] Zero em dashes in the whole page.
- [ ] Chapter title at most 2 balanced lines, no orphan word.
- [ ] Chapter list, breadcrumb, and Back link all work.
- [ ] Preview shown to the user first. Push only on her go-ahead.
