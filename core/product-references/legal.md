# StreamHub — Legal & Regulatory Reference

> **Template note:** This maps the legal/regulatory framework that applies to your product and translates each obligation into product-level requirements. The original was India-specific; replace with the regimes that actually govern you. Keep the "obligation → product requirement" translation pattern — that is what makes this useful to AI agents and PMs.

**Last Updated:** `[FILL: date]`
**Owner:** Product Lead (maintained in consultation with Legal)
**Next Review:** `[FILL: date]`

---

## Purpose

This document maps the legal and regulatory framework applicable to StreamHub as a **content aggregator and distribution platform**. It identifies obligations, translates them into product-level requirements, and flags where legal interpretation is required before product decisions can be made.

**Foundational assumption:** StreamHub does not create, produce, or own content. All content is owned by broadcasters and on-demand partners. StreamHub's role is aggregation, distribution, and platform operation. `[FILL: confirm or change this assumption for your product — it shapes every obligation below.]`

**This document does not constitute legal advice.** All obligations marked ⚠️ require confirmation from Legal before product or engineering decisions are taken.

---

## 1. Regulatory Landscape Summary

`[FILL: list the regulations that apply to you. Example structure:]`

| Regulation | Governing Body | Your Role Under It | Status |
|---|---|---|---|
| `[FILL: data protection law]` | `[FILL]` | Data Fiduciary / Controller | `[FILL]` |
| `[FILL: content / intermediary law]` | `[FILL]` | Intermediary / Publisher | `[FILL]` |
| `[FILL: broadcasting/distribution regulation]` | `[FILL]` | Distribution Platform | `[FILL]` |
| `[FILL: accessibility regulation]` | `[FILL]` | Platform | `[FILL]` |

---

## 2. Obligation → Product Requirement Map

For each obligation, state what the product must actually do. Example:

| Obligation | Source | Product Requirement | Owner |
|---|---|---|---|
| Lawful basis + consent for data processing | `[FILL: data protection law]` | Granular consent management; purpose-bound retention | Product + Legal |
| Content classification & age-gating | `[FILL]` | All content carries classification metadata; unclassified content does not surface | Product |
| Grievance redressal | `[FILL]` | In-app reporting; published SLA for response | Product + Legal |
| Takedown compliance | `[FILL]` | Mechanism to remove content on valid order within mandated time | Engineering + Legal |

---

## 3. Open Legal Questions ⚠️

`[FILL: list ambiguous areas where Legal must weigh in before product decisions proceed.]`
