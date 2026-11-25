---
name: pull
description: Work the owner's pull list one request at a time. Pick the next human_todo/ request, print a search card with exactly what the owner needs to find, wait while they fetch it, then take the downloaded file, check it is the right work, and fully use it on every page that was waiting on it, so the request is finished in this session. Use when the owner invokes /pull, or asks for the next item on the human todo / pull list.
---

`human_todo/` holds requests for specific works an agent knew existed but could not open (see CLAUDE.md,
"Bookkeeping"). The owner's time is the scarce resource here, so each `/pull` handles **one** request from start to
finish: search card → owner fetches → you consume the work completely → request deleted. Nothing is handed on to
`todo/`.

`$ARGUMENTS` (optional) changes what is picked:
- **A topic slug** (or several, comma-separated), e.g. `/pull purgatory` or `/pull filioque,trinity`. It counts as a
  topic when `docs/doctrines/<slug>.html` exists. Only requests that list at least one page under that topic
  (`docs/doctrines/<slug>.html` or `docs/doctrines/<slug>/…`) are eligible, ranked by how many of **that topic's**
  pages they unblock, then by total Pages waiting, then oldest first. When none are left for the topic, say so and
  offer the general next card instead of picking one silently. Show the topic on the card: `PULL <k> of <n> for
  <slug> · unblocks <m> <slug> page(s), <N> in all`.
- **A request filename, or a distinctive word from a request's title** (an author's surname, say): take that
  request.
- If an argument could be both (a slug that is also a title word), treat it as a topic and say so.

## 1. Pick the request

List `human_todo/*.md` (not `human_todo/unavailable/`), filtered and ranked as above when a topic was given.
Otherwise take the one with the highest `**Pages waiting:** N`
(count its distinct page paths if the line is missing); break ties by filename (oldest first). Requests carrying a
`**Skipped:**` line go after all unskipped ones, oldest skip first. Read the whole request.

Before printing, check quickly whether the work has become openly accessible (one or two searches: archive.org
full text or lending, Google Books preview, an open journal or publisher copy). If it has, say so, give the link,
and offer to do step 4 from that copy instead; the owner may still prefer to fetch a file.

## 2. Print the search card, then stop

Print exactly this shape, filled from the request, and then **end your turn** and wait:

```
PULL <k> of <total> · unblocks <N> page(s)
<Author>, <Title>, <ed./trans.> (<publisher or journal>, <year>)[, vol. <v>]
Need: <pages, chapter or passages>, and say "a chapter or page scan is enough" when it is
Search: "<author surname>" "<distinctive title words>" <year> · ISBN/DOI <if known>
Try: <the most promising legal routes for this item: archive.org lending, Google Books, publisher, JSTOR or other
     open repositories, a library or interlibrary loan>
Why: <one line: what it would verify or supply, and on which pages>
Reply with: a file path · skip · can't get · partial <pages you have>
```

Never invent an ISBN, DOI or page number; leave a field out when the request lacks it.

## 3. Handle the reply

- **skip:** add or update `**Skipped:** YYYY-MM-DD` in the request, then start again at step 1 for the next one
  (once per invocation; don't loop through the whole list unless asked).
- **can't get:** move the file to `human_todo/unavailable/` (create it if needed) with a line
  `**Unavailable:** YYYY-MM-DD, <owner's reason if given>`. Agents check that folder before requesting a work again.
  The pages keep their `⚠ unverified` markers. Log it and stop.
- **partial \<pages\>:** do steps 4–6 for what was supplied, then leave the request in place, reduced to the pages
  and passages still needed (recount Pages waiting).
- **a file path:** go on to step 4.

## 4. Take in the file and check it is the right work

1. Move the file (don't copy it) into `sources/` under a stable name: `<author-surname>-<short-title>-<year>.<ext>`,
   lowercase and hyphenated, e.g. `sources/bulgakov-orthodox-church-1988.pdf`. `sources/` is git-ignored: **never
   commit it, and never link to it from a page.**
2. Check that it is the work requested: title page, author, edition and translator, year. For a PDF, run
   `pdfinfo` and `pdftotext -f <p> -l <p>` on a few pages. Find the offset between PDF page index and printed page
   numbers before citing any page. A scanned PDF with no text layer can be read with the Read tool (`pages`, up to
   20 at a time). For EPUB, unzip it and read the XHTML.
3. Confirm the needed pages or passages are present. If it's the wrong edition, a different work, or the pages are
   missing, **tell the owner straight away** (what you found versus what's needed) and stop, so they can fetch the
   right one while the search is fresh. Don't consume a mismatched edition where the pages depend on its
   pagination.

## 5. Use the work fully, on every waiting page

For each page and passage listed in the request:
1. Open the page and find the claim, quote or holder that was waiting (usually marked `⚠ unverified`).
2. Compare it with the source. Then:
   - **It matches:** cite the work properly (author, title, edition or translator, publisher, year, page, and a
     stable catalogue, publisher or DOI link if one exists, never `sources/`), and remove the `⚠ unverified` marker
     and any "seen cited in …" scaffolding that is no longer needed (keep that note if the secondary source still
     adds something).
   - **It drifts or is wrong:** restore the quotation verbatim (ellipses for omissions), or correct the claim,
     locator or attribution, and add a line to `corrections.md`.
   - **The request asked for something to be supplied** (a holder's own statement of a reading, a missing passage):
     add it under the ledger rules in CLAUDE.md (neutral voice, attributed, a short quotation, readings kept
     balanced and within budget).
3. Fix the same thing on sibling pages (the topic's timeline, person page, index paragraph) where it appears.

Then search the whole site for other uses of this work, e.g. `grep -rl "<surname>" docs | xargs grep -l "unverified"`,
and treat any other `⚠ unverified` reliance on it the same way. Check `human_todo/` for any other request this same
work satisfies (another spelling or a duplicate) and finish that request too.

Quote only short passages, as the ledger already does; the work stays on the owner's disk.

## 6. Check, commit, close

1. Run `python3 -I scripts/ledger/lint.py <touched files>` and `python3 -I .claude/skills/footnote-check/check.py
   <touched files>`, and fix anything they report (0 errors each).
2. Commit only the files you touched (`git add -- <paths>`), with a message like
   `<topic>: verify against <Author>, <Short title> (<year>)`. No cost or attribution trailers. Don't push; the owner
   pushes.
3. Delete the request file (or reduce it, for partial). Append a `log.md` entry: the work, its `sources/` filename,
   each page changed and how, any corrections, and anything left unverified and why.
4. Report to the owner in a few lines (pages verified, corrections made, anything the work did not settle), then
   offer the next card: "Next: `/pull` (k+1 of total, <Author> <short title>, unblocks N)".
