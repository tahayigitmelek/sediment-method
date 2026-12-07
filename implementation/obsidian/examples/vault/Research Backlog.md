---
type: backlog
status: settled
origin: human_generated
aliases: [Research list, To research]
---

# Research Backlog

> The clean list of topics you want to research. Not a note, a to-do list. Every item is the **title** of a note that does not exist yet.
>
> Quick capture goes to [[Research Inbox]], not here. The `sediment-triage` skill fills this file.

## How to use

1. **Capture:** write a topic as one line in [[Research Inbox]], from your phone or computer. No title or format.
2. **Clean up:** when the inbox piles up, run `/sediment-triage`. The AI turns each line into a clean item under the right area heading here and removes the line from the inbox.
3. **Research:** click an item's link under **Now**. The note opens in `Inbox/` with its title ready. Write what you find there.
4. **Finish:** run settle. The AI places the note, ticks the item and moves it to **Done** with the date.
5. **Now:** keep at most 5 items. The rest wait under their area headings.

**Rules**
- Item format: `- [ ] [[Note title]] — why you are curious, one line`. Titles follow `STANDARDS.md`.
- One item, one note. Big topics are split into sub-items.
- A general concept and its technology-specific application are separate items. The application is indented one tab under the general concept.
- Area headings match the area names of the maps (`Backend MOC` → `## Backend`). Topics without an area go under `## Other`.
- The AI proposes adding leftover `> [!question]` callouts and `Open questions` items of maps here. They are added with your approval.
- Links here point to notes that do not exist yet, so Obsidian shows them faded. That is expected, not a broken link.

---

## Now

- [ ] [[How to use custom metrics with Kubernetes HPA]] — we scale the order consumer on CPU, should be queue length
- [ ] [[Idempotency]] — the double charge bug
	- [ ] [[How to make payment requests idempotent in Spring]]

---

## Backend

- [ ] [[Cache invalidation]] — linked from the stale cache note, never written
- [ ] [[How to find slow queries in Postgres]]

## Security

- [ ] [[How refresh token rotation works]]

## Other

---

## Done

- [x] [[When to use JWT vs session cookies]] — 2026-12-02
