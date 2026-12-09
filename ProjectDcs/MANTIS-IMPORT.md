# MANTIS-IMPORT — Imported Mantis items for ksf_FA_Wallet

**Repo:** `ksf_FA_Wallet`  
**Source:** Mantis — https://fhsws002.ksfraser.com/infra/software-devel/mantis/  
**Source project(s):** Frontaccounting  
**Imported:** 2026-12-08 by opencode  
**Items:** 1 total (1 active, 0 resolved historical) — Idea 1

> **Import log, not a spec.** Each entry preserves the original Mantis id for traceability (source of truth). Items may be stale and/or superseded by newer requirements or code — verify before implementing, then mint a formal `BR-/FR-/UT-` doc (see AGENTS_ARCH.md) and link it back here.

**Legend:** BR=Business Requirement · FR=Functional Requirement · IDEA=idea/proposal · BUG=defect · HOWTO=developer note · UT/FT/AT=tests · MOD=module/architecture.  
**Disposition:** *Active* = needs assessment · *Historical* = resolved in Mantis · *Already documented* = existing ProjectDcs file(s) cover it.

## Ideas / Proposals

### Mantis #0000031 — Petty Cash Balancing
- **Type:** Idea (IDEA)
- **Mantis status:** new / resolution: open
- **Source:** mantis #0000031 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=31
- **Source project:** Frontaccounting
- **Disposition:** Active — verify against current code (may be superseded)

> Similar to Reconcile/
> 
> Have a storage for date, and list of coins/bills in the box, by GL (multi-cash boxes).
> 
> SUM up the values
> 
> Have a report that shows last balancing totals and spots to fill in the new values for selected cashbox
> 
> Post GL entries to bring the selected cash box into balance
> 
> *Config setting of what is the counter GL?
> 
> *Config option to select which GL account(s) is/are the cash box(es).
> 
> Probably use Quick Entries in the back end to take care of journal entries?

## Promoted requirement docs (individual files)

Minted per AGENTS.md (one requirement per file). Each doc carries the
Mantis source link and points back to this import log.

| Mantis | Type | Doc |
|---|---|---|
| [#0000031](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=31) | UC | [`UC-WAL-001-petty-cash-balancing.md`](UC-WAL-001-petty-cash-balancing.md) |
