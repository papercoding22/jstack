---
featureId: "{{feature-folder-name}}"
status: draft                       # draft | sent (set when the person says every message was sent)
---

<!--
How to fill this in:
- One section for each owner with at least one open question. Blocking questions first.
- Each message is plain text in a code block, so it can be copied into a Confluence comment or a Slack message as it is.
- Each question has its ID, whether it is blocking, where the source says it with a short quote, the question and a proposed answer.
- Ask the reader to reply with the question ID, so each answer maps back to its question.
- The agent never sends a message. The person sends it.
- Do not change a message after it was sent. For new questions, add a new section with the date.
-->

# {{Feature Name}} Questions to Send

> Purpose: hold the open questions about {{Feature Name}}, grouped by who answers them, ready to send.
>
> Owner: {{name}} | Last reviewed: {{YYYY-MM-DD}}

## Table of Contents

- [TL;DR](#tldr)
- [Background Context](#background-context)
- [For {{owner}}](#for-owner)

## TL;DR

{{How many questions go to whom, and how many of them are blocking, in 1-3 sentences.}}

## Background Context

{{The feature in one line. Where each answer should be given, such as in the comment thread of the spec page.}}

## For {{owner}}

Send as: {{a comment on SRC-ID, or a Slack message}} | Date: {{YYYY-MM-DD}}

```text
Hi {{name}}, I have {{number}} questions about {{feature}}. {{number}} of them block the work. Please reply with the question ID, for example "Q-3: yes".

Q-3 (blocking). The spec says "{{short quote}}" ({{location}}). {{question}} Proposed: {{answer}}, because {{reason}}. Is that right?

Q-7. {{question}} Proposed: {{answer}}. Is that right?
```
