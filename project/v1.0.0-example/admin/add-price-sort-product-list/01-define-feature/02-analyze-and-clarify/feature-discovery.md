---
featureId: "add-price-sort-product-list"
status: "complete"
---

# Price Sorting on Product List Discovery

> Purpose: record what was learned about the price sorting feature before writing its spec.
>
> Owner: Trung | Last reviewed: 2026-12-06

## Table of Contents

- [TL;DR](#tldr)
- [Background Context](#background-context)
- [Findings](#findings)
- [Screens and states](#screens-and-states)
- [Conflicts and gaps](#conflicts-and-gaps)
- [Questions and answers](#questions-and-answers)
- [Coverage](#coverage)

## TL;DR

Admins sort all products by price from the column header. No blocking question is open; backend support is deferred.

## Background Context

The only source is a one-line idea. Behavior comes from proposals Trung approved. The code was not read.

## Findings

| ID | Area | Finding | Source | From |
|---|---|---|---|---|
| D-1 | goal | Add price sorting to the product list | SRC-1 | analyze-requirement/F-1 |
| D-2 | scope | The change is for the admin app | SRC-1 | analyze-requirement/F-2 |

## Screens and states

| Screen | State | What the design shows | Components | Source |
|---|---|---|---|---|
| Product list | all | Missing from design | unknown | No design source; analyze-design was skipped |

## Conflicts and gaps

| ID | Conflict or gap | Between | Resolved by |
|---|---|---|---|
| G-1 | The idea does not describe behavior | SRC-1 | Q-1 to Q-11 |
| G-2 | Backend support unknown | SRC-1 | Q-12, deferred |

## Questions and answers

Blocking means the answer could change scope, behavior or acceptance criteria. If a person agrees to defer a question, mark it non-blocking and record who agreed.

| ID | Question | Blocking | Proposed answer and reason | Answer | Answered by and date | From |
|---|---|---|---|---|---|---|
| Q-1 | Which sort directions? | yes | Low to high, high to low, third click to default; common practice | Approved | Trung, 2026-12-06 | clarify-gaps/Q-1 |
| Q-2 | How is the sort chosen? | yes | Price column header; common practice | Approved | Trung, 2026-12-06 | clarify-gaps/Q-2 |
| Q-3 | What is sorted if paginated? | yes | All matching products, back to page 1, keep search and filters; common practice | Approved | Trung, 2026-12-06 | clarify-gaps/Q-3 |
| Q-4 | What is the default order? | yes | Newest first; common practice, code not read | Approved | Trung, 2026-12-06 | clarify-gaps/Q-4 |
| Q-5 | Is the sort remembered? | yes | After reload, not after logout; logout needs backend storage | Approved | Trung, 2026-12-06 | clarify-gaps/Q-5 |
| Q-6 | Missing or equal prices? | yes | No price last; equal prices newest first | Approved | Trung, 2026-12-06 | clarify-gaps/Q-6 |
| Q-7 | Loading, empty and error states? | yes | Existing behavior; sorting adds nothing | Approved | Trung, 2026-12-06 | clarify-gaps/Q-7 |
| Q-8 | Who can use sorting? | yes | Anyone who can view the list | Approved | Trung, 2026-12-06 | clarify-gaps/Q-8 |
| Q-9 | Accessibility and languages? | yes | Keyboard, direction announced; existing languages | Approved | Trung, 2026-12-06 | clarify-gaps/Q-9 |
| Q-10 | Speed target? | yes | No new target; load like current list | Approved | Trung, 2026-12-06 | clarify-gaps/Q-10 |
| Q-11 | Analytics? | yes | Not required; nothing asks for it | Approved | Trung, 2026-12-06 | clarify-gaps/Q-11 |
| Q-12 | Can the API already sort by price? | no | Defer to planning | Approved: deferred by Trung | Trung, 2026-12-06 | clarify-gaps/Q-12 |

## Coverage

| Source | Read fully | Not read and why |
|---|---|---|
| SRC-1 | yes | None. |
