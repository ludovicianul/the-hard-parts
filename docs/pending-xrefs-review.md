# Cross-reference review

> Read-only report from `scripts/find-xref-duplicates.mjs`. Two
> questions answered: which pending slugs plausibly re-route to
> an existing entry, and which pending slugs look like dupes of
> each other. Jaccard ≥ 0.5 or token-set containment on
> dash-split tokens, ≥2 shared tokens.

## 1 · Pending → Authored  (plausible re-routes)

A pending slug whose tokens overlap heavily with an already-
authored entry. Consider editing the referencing entries to
point at the authored slug instead of keeping the pending.

_No plausible re-routes found._

## 2 · Pending ↔ Pending  (plausible dupes)

Pairs of pending slugs that plausibly describe the same concept.
Consider picking one canonical slug and rewriting the other's
inbound references to use it.

### EP · Engineering Playbook  (1)

- **`make-contracts-explicit`** (1×) ↔ **`make-interruptions-explicit`** (1×) · jaccard 0.50

---

**Summary:** 0 possible re-routes, 1 possible pending dupes.
