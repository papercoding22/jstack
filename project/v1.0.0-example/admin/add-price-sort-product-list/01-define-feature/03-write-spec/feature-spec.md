---
featureId: "add-price-sort-product-list"
name: "Price Sorting on Product List"
affectedScreens: ["Product list"]
status: "approved"
approvedBy: "Trung"
approvedAt: "2026-12-06"
---

# Price Sorting on Product List

> Purpose: define what the price sorting feature must do.
>
> Owner: Trung | Last reviewed: 2026-12-06

## Table of Contents

- [TL;DR](#tldr)
- [Background Context](#background-context)
- [Goal](#goal)
- [Scope](#scope)
- [User flows](#user-flows)
- [Business rules](#business-rules)
- [UI states and screens](#ui-states-and-screens)
- [Data and API needs](#data-and-api-needs)
- [Non-functional needs](#non-functional-needs)
- [Acceptance criteria](#acceptance-criteria)
- [Open questions](#open-questions)

## TL;DR

Admins click the Price header to sort all products low to high, high to low, or back to newest first. The sort survives a reload.

## Background Context

The only source is a one-line idea. The behavior comes from proposals Trung approved. The current app and API were not inspected.

## Goal

Admins can order the product list by price. (Source: SRC-1)

## Scope

**In scope**

- Price sorting on the admin product list. (Source: SRC-1)

**Out of scope**

- Keeping the sort after logout. (Source: Q-5)
- Analytics tracking. (Source: Q-11)

## User flows

### UF-1: Sort by price

1. The admin opens the list, newest first.
2. A click on the Price header sorts low to high, from page 1.
3. A second click sorts high to low.
4. A third click returns to newest first.

**Error path:** a failed load behaves as it does today.

Source: Q-1 to Q-4, Q-7

## Business rules

| ID | Rule | Source |
|---|---|---|
| BR-1 | Sorting covers all matching products | Q-3 |
| BR-2 | Changing the sort returns to page 1 | Q-3 |
| BR-3 | Search and filters stay applied | Q-3 |
| BR-4 | Products without a price are last in both directions | Q-6 |
| BR-5 | Equal prices are ordered newest first | Q-6 |
| BR-6 | The sort is kept after reload, not after logout | Q-5 |
| BR-7 | Anyone who can view the list can sort it | Q-8 |

## UI states and screens

| Screen | State | What the user sees | Source |
|---|---|---|---|
| Product list | default | Newest first; Price header clickable | Q-2, Q-4 |
| Product list | sorted | Header shows the direction | Proposed |
| Product list | loading, empty, error | Existing behavior | Q-7 |

## Data and API needs

| ID | Need | Exists today | Source |
|---|---|---|---|
| API-1 | Server sorting by price across pages | unknown | BR-1, Q-12 |
| API-2 | A price per product, may be missing | unknown | Q-6 |

## Non-functional needs

| Area | Requirement | Source |
|---|---|---|
| Performance | No new target; loads like the current list | Q-10 |
| Accessibility | Keyboard support; direction announced | Q-9 |
| Languages | Existing app languages | Q-9 |
| Analytics | Not applicable: not required | Q-11 |

## Acceptance criteria

### AC-1: Sort low to high

- **Given** prices 300, 100 and 200
- **When** the admin clicks the Price header once
- **Then** they show as 100, 200, 300

Source: UF-1

### AC-2: Sort high to low

- **Given** the list is sorted low to high
- **When** the admin clicks the header
- **Then** prices run highest to lowest

Source: UF-1

### AC-3: Return to default

- **Given** the list is sorted high to low
- **When** the admin clicks the header
- **Then** the list is newest first

Source: UF-1

### AC-4: Sort across pages

- **Given** the admin is on page 3
- **When** the admin sorts low to high
- **Then** page 1 shows the cheapest matches overall

Source: BR-1, BR-2

### AC-5: Keep filters

- **Given** a search or filter is applied
- **When** the admin sorts
- **Then** only matches show, in price order

Source: BR-3

### AC-6: Missing price

- **Given** one product has no price
- **When** the admin sorts either way
- **Then** it is last

Source: BR-4

### AC-7: Equal prices

- **Given** two products share a price
- **When** the admin sorts
- **Then** the newer one is first

Source: BR-5

### AC-8: Keep after reload

- **Given** the list is sorted
- **When** the admin reloads
- **Then** the sort is unchanged

Source: BR-6

### AC-9: Reset after logout

- **Given** the list is sorted
- **When** the admin logs out and in
- **Then** the list is newest first

Source: BR-6

### AC-10: Access unchanged

- **Given** an admin who can view the list
- **When** they open it
- **Then** sorting is available

Source: BR-7

### AC-11: Existing states

- **Given** a sorted list is loading, empty or failing
- **When** the state shows
- **Then** it behaves as today

Source: Q-7

### AC-12: Keyboard and screen reader

- **Given** a keyboard and screen reader user
- **When** they change the sort
- **Then** it changes and the direction is announced

Source: Q-9

### AC-13: Languages

- **Given** any supported language
- **When** new text shows
- **Then** it is in that language

Source: Q-9

### AC-14: Load speed

- **Given** the same data and conditions
- **When** sorted and unsorted pages load
- **Then** the sorted one loads like the unsorted one

Source: Q-10

## Open questions

Blocking means the answer could change scope, behavior or acceptance criteria.

| ID | Question | Blocking | Who answers | Answer |
|---|---|---|---|---|
| Q-12 | Can the API already sort by price? | no (deferred by Trung) | Planning | open |
