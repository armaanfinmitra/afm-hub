# Reverse-engineer the best, then copy

Added: 2027-01-01 by Sarvam agent, on Saikat's order. Applies to every party, every chat, every project.

**Law 6.** Before any work starts, find the best existing example of that exact work that is free to use, take it apart, and copy its proven structure onto our case. Never start from a blank page.

Applies to every kind of work: a post, a reel script, a video, a web page, an email, a report, a spreadsheet, an Apps Script, a skill, a design, a rulebook.

## The six steps

1. **Name the work in one line.** "What is this thing, exactly" - e.g. "a 30-second reel script on term insurance for a Hindi audience". This line sits at the top of the teardown note.
2. **Search for the best, free only.** Two or three queries. Look for things that actually exist and run, in this order:
   - GitHub - repo and code search, sorted by stars; open source
   - the live web - the best page, product, channel or brand doing this exact thing
   - our own past work - afm-hub, afm-public, afm-ops, afm-brand, the site
   **Cost test:** can Saikat use it today for zero rupees, with no card and no login? If no, it is not a candidate. If the best is paid, write that down and use the best free one.
3. **Pick one, two at most.** Score on: exists and works (live link or runnable code), proven (stars, views, years in use), fits our rules (free, Indian market, IRDAI / RBI / DPDP), fits our voice. Write the winner plus one line on why the runner-up lost.
4. **Take it apart - the teardown.** The note must hold:
   - source link, who made it, the date
   - the skeleton: the parts in order (hook, three points, CTA; or the exact file and folder layout)
   - the numbers: lengths, timings, counts, sizes
   - the exact wording, or the code, of the parts that carry the quality
   - the look: colour, type, layout, motion
   - what we drop and why (paid part, non-Indian, non-compliant, off-brand)
   No source link, no teardown, no start.
5. **Copy and adapt.** Keep the proven structure. Swap only the subject: our name, our numbers, our language, our disclaimer. Do not redesign the structure on the first pass. Never copy client data, a paid asset, a logo, a trademark or a photo we have no right to. Put the ARN and disclaimer line on anything published.
6. **Check against the source.** The checker (never the owner) opens the source and our output side by side and asks one question: "is ours at least as good as the best we found?" Verdict `passed`, or `disputed` with one line of reason.

## The teardown note

One file per task: `process/teardowns/YYYY-MM-DD-<task>.md`, with these fields:

```
Task:        one line
Best source: link + who made it + date
Why this one: one line; and why the runner-up lost
Teardown:    skeleton / numbers / wording or code / look
Dropped:     what and why
Copied into: path or link of the output
Checker:     name + passed or disputed
```

## The ledger

`process/teardown-ledger.md` - one row per task: Date | Task | Best source | Copied into | Checker | Verdict.

A row of `handoff/inbox.md` cannot go to `done` without its ledger row. No row, no close.

## Who does what

- **Sarvam agent** - searches, writes the teardown note, copies, adds the ledger row.
- **Claude** - challenges the choice ("is this really the best free one?") and checks the copy against the source.
- **GitHub** - stores the note and the ledger; the commit is the proof.
- **Saikat** - the final yes on anything that goes public.

## What fails the gate

- Starting from a blank page and calling it original.
- Copying the look but not the part that actually works.
- A source that is paid, login-walled, dead, or invented.
- Copying a competitor's name, logo or client data.
- A `done` with no teardown note.
