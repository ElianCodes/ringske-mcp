# Ringske

Connect your AI assistant to [Ringske](https://ringske.be), the Flemish wedding planner for couples in Belgium: guest list, RSVPs, budget, tasks, vendors, run of the day, seating plan, ideas and thank-you cards.

This plugin packages the **official Ringske MCP server** (`https://ringske.be/mcp`), so your AI assistant can read and manage your own wedding plan in plain words, in Dutch or English.

## Included

- `mcp.json`: the Ringske remote MCP server
- `skills/ringske/`: a skill that tells the assistant how to use the Ringske tools well
- `assets/logo.svg`: the Ringske logo

## Install

1. Install the **Ringske** plugin from the marketplace, or add this repository as a plugin.
2. When the Ringske MCP server asks you to connect, sign in with your Ringske account and allow access.
3. Ask your first question, for example: *"Give me an overview of our wedding."*

You can also add the server directly as a custom MCP server with this address:

```
https://ringske.be/mcp
```

## Sign-in and account

- **Authentication:** OAuth 2.0 authorization code flow with PKCE (S256). The server supports Dynamic Client Registration (`https://ringske.be/oauth/register`) and the scope `mcp:use`. You sign in on ringske.be itself and approve access there; the plugin stores no keys or passwords. You can revoke access at any time in the Ringske dashboard under **Claude & ChatGPT**.
- **Account:** you need a Ringske account. Creating one is free at [ringske.be/admin/register](https://ringske.be/admin/register).
- **What is free:** connecting the server and reading or asking questions works on every plan, including the free plan. Adding, changing, ticking off and deleting through an AI assistant is part of **Complete** (a one-off €99 per wedding, or €50 if you already have Plus). See [pricing](https://ringske.be/en/pricing).

### For reviewers

1. Create a free account at [ringske.be/admin/register](https://ringske.be/admin/register) and set up a wedding (date, partners).
2. Install the plugin and connect the Ringske MCP server; sign in with that account and allow access.
3. Try a read-only prompt such as *"Give me an overview of our wedding"* or *"Who still has to answer?"*. Read-only use works on the free plan.

## Tools

The server exposes 46 tools.

**Overview and logbook**

| Tool | What it does |
| --- | --- |
| `get-wedding-overview` | The big picture: date and days to go, moments with RSVP counts, guests, open and overdue tasks, budget and vendors. A good first call. |
| `get-logbook` | Who did what, newest first, including changes your AI made in your name. |

**Guests, moments and RSVPs**

| Tool | What it does |
| --- | --- |
| `search-guests` | Search the guest list, e.g. who said yes for the dinner or who hasn't answered yet. |
| `get-guest` | Everything about one invitation: size, contact details, answers per moment, dietary notes, messages. |
| `add-guest` | Add an invitation to the guest list. |
| `update-guest` | Change an invitation or write down answers per moment. |
| `delete-guest` | Remove an invitation (cannot be undone). |
| `list-moments` | List the moments of the day (ceremony, reception, dinner, party) with RSVP counts. |
| `add-moment` | Add a moment guests can be invited to. |
| `update-moment` | Change a moment. |
| `delete-moment` | Delete a moment with its invitations and answers (cannot be undone). |
| `get-rsvp-summary` | Where the RSVPs stand: counts per moment, dietary list, guest messages, RSVP questions. |

**Tasks**

| Tool | What it does |
| --- | --- |
| `list-tasks` | List tasks with deadline, status and phase; filter on status, phase or words. |
| `add-task` | Add a task with a fixed date or a deadline relative to the wedding date. |
| `update-task` | Change a task or tick it off (`status: done`). |
| `delete-task` | Delete a task. |

**Budget**

| Tool | What it does |
| --- | --- |
| `get-budget` | Total budget, committed, paid and left, per category and per payer, upcoming payments, every expense. |
| `update-budget` | Set the total budget. |
| `add-budget-category` | Add a budget category. |
| `update-budget-category` | Rename a category or set its planned amount. |
| `delete-budget-category` | Delete a category (its expenses stay). |
| `add-expense` | Add an expense. |
| `update-expense` | Change an expense. |
| `delete-expense` | Delete an expense with its payments and receipts (cannot be undone). |
| `add-payer` | Add someone who pays part of the wedding. |
| `mark-payment-paid` | Mark an open payment (e.g. a deposit) as paid. |

**Vendors**

| Tool | What it does |
| --- | --- |
| `list-vendors` | List vendors being compared or booked, with status, quote, rating and follow-up date. |
| `add-vendor` | Add a vendor to compare. |
| `update-vendor` | Move a vendor along (contacted, quoted, booked, rejected) or record a quote. |
| `delete-vendor` | Delete a vendor with its ratings and documents (cannot be undone). |

**Run of the day**

| Tool | What it does |
| --- | --- |
| `get-schedule` | The run of the day (draaiboek) with times, places, responsibilities and the contact list. |
| `add-schedule-item` | Add an item to the run of the day. |
| `update-schedule-item` | Change an item, e.g. move it in time. |
| `delete-schedule-item` | Delete an item. |

**Seating plan**

| Tool | What it does |
| --- | --- |
| `get-seating` | The seating plan of a moment with fixed seats, with who still needs a seat. |
| `add-seating-table` | Add one or more tables. |
| `update-seating-table` | Rename a table or change its seats or shape. |
| `delete-seating-table` | Remove a table; seated guests go back to "still to seat". |
| `seat-guest` | Seat an invitation at a table. |
| `unseat-guest` | Take an invitation off a table. |

**Ideas and thank-you cards**

| Tool | What it does |
| --- | --- |
| `list-ideas` | The couple's shared ideas and notes. |
| `add-idea` | Add a note to the shared ideas. |
| `update-idea` | Change a note. |
| `delete-idea` | Delete a note (cannot be undone). |
| `list-thank-yous` | After the wedding: per invitation what they gave and whether the thank-you card went out. |
| `update-thank-you` | Note a gift or mark a thank-you card as sent. |

### What the connection cannot do

- Send mail to guests: invitations and reminders only go out from the dashboard.
- Change the wedding site, its design or its photos.
- Change your login, password, partner invitation or access code.
- See any wedding other than yours.

## Example prompts

- "Who has confirmed for the dinner?"
- "Who still has to answer? By category, please."
- "Add the Peeters family: four people, for the ceremony and the reception."
- "Make a list of dietary needs for the caterer."
- "How much have we spent, and what is still to be paid?"
- "Add the flowers: 650 euro."
- "What needs doing in the next two weeks?"
- "Compare the photographers on price and stars."
- "Move the speeches a quarter of an hour later."

## Privacy and terms

- [Privacy policy](https://ringske.be/en/privacy)
- [Terms of service](https://ringske.be/en/terms)
- More about the AI connection: [ringske.be/en/ai](https://ringske.be/en/ai)

Nothing goes to an AI until you connect and give permission yourself. Ringske trains no AI on your data.

## Support

Questions or problems with the connection: [hallo@ringske.be](mailto:hallo@ringske.be)

Ringske is a product of ElianCodes BV, Ghent, Belgium.

## License

MIT. See [LICENSE](LICENSE).
