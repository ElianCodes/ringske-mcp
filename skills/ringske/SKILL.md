---
name: ringske
description: Read and manage a couple's wedding plan in Ringske (guest list, RSVPs, budget, tasks, vendors, run of the day, seating plan, ideas, thank-you cards). Use when the user asks about their wedding planning in Ringske.
---

# Ringske

Ringske is a wedding planner for couples. Through the Ringske MCP server you work on the wedding of the signed-in user only.

## Start here

1. For a broad question ("how are we doing?"), call `get-wedding-overview` first.
2. For guests and RSVPs, use `list-moments` to get moment ids, then `search-guests` or `get-rsvp-summary`.
3. For tasks, use `list-tasks`; for money, `get-budget`; for vendors, `list-vendors`.
4. For "did my partner already do X?", use `get-logbook`.

## Before changing anything

- Tell the user what you are about to change, then make the change.
- Every `delete-*` tool asks you to confirm with the user first. Several deletes cannot be undone.
- To finish a task, use `update-task` with `status: done` instead of deleting it. To drop a vendor, prefer `update-vendor` with `status: rejected`.
- Update tools only change the fields you pass. Read the current state first when you are unsure.

## Limits

- You cannot send mail to guests, change the wedding site, or change login or access settings.
- Adding, changing, ticking off and deleting through an AI assistant requires the Ringske Complete plan. If a write is refused for that reason, tell the user and point to https://ringske.be/en/pricing.

## Language

Answer in the language the user writes in (usually Dutch or English). Keep names of guests, vendors and moments as they are stored.
