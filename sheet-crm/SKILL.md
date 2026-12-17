---
name: sheet-crm
description: Sets up and runs a free CRM whose database is the user's own Google Sheet. Use when the user asks to set up a CRM, track leads, contacts, deals or a sales pipeline, or says "set up my CRM", "add a lead", "move a deal", "who should I follow up with". Asks what business they run, creates a Google Sheet with stages and columns that fit, makes them a CRM page (pipeline board and contacts) that reads and writes that sheet, and handles CRM updates from chat.
---

# Sheet CRM

A free CRM for one-person companies and small teams. The Google Sheet is the database, so the user owns their data, can open it anytime, and pays nothing.

Needs: Google Drive and Google Sheets connected in Claude. If either is missing, say so in one line and ask them to connect it in Settings, Connectors. Stop there.

## The sheet

Four tabs. Row 1 holds headers. Every row has an ID. Columns are matched by header name, so the user can add their own columns anywhere.

- **Contacts**: ID, Name, Company, Email, Phone, Tags, Created, Updated, then the business's extra columns
- **Deals**: ID, Title, Contact ID, Value, Stage, Close date, Created, Updated, then extra columns
- **Stages**: Name, Order, Type (`open`, `won` or `lost`)
- **Notes**: ID, Contact ID, Deal ID, Note, Created

IDs: a letter and a short random string, like `c7k2m9q` for a contact, `d...` for a deal, `n...` for a note. Dates are `YYYY-MM-DD`, times `YYYY-MM-DD HH:MM`, in the user's local time.

## Setup ("set up my CRM")

1. **Ask one question**: what kind of business do they run? Offer the presets below as short options, plus "Something else". If they pick something else, ask for one line about it and design stages and 2 to 4 extra columns that fit, in the same style.
2. **Show a preview** in a few lines: sheet name, stages in order, extra columns, currency (guess from their location, let them change it). Ask "Should I create it?" Creating a file in their Drive waits for their yes.
3. **Create the sheet** with Google Drive `create_file`: title `Sheet CRM - <business>`, mimeType `application/vnd.google-apps.spreadsheet`. Keep the spreadsheet ID it returns.
4. **Add the tabs** with Google Sheets:
   - `get_spreadsheet` to find the first tab's sheetId.
   - `update_spreadsheet`: rename the first tab to `Contacts`, `addSheet` for `Deals`, `Stages`, `Notes`; freeze row 1 on all four (`gridProperties.frozenRowCount: 1`).
   - `update_values`: write each tab's header row, and the stages into `Stages!A2` (name, order 1..n, type).
5. **Make their CRM page.** Read `assets/sheet-crm.html`. Change only the config lines at the top of the script:
   - `const PRESET_SHEET = "<spreadsheet ID>";`
   - `const SKILL_URL = "https://github.com/devamish/sheet-crm";` (already set)
   - leave `const DEMO = false;`
   Then create it as an artifact (a private page). If you can declare what a page may use, give it the Google Sheets connector with these tools: `get_spreadsheet`, `get_values`, `update_values`, `append_values`, `update_spreadsheet`, plus per-user storage and user identity. If you can't make pages here, give them the HTML file instead and say it works when opened as a Claude artifact.
6. **Finish** with two links: the sheet and the page. Say they can also just tell you things like "add Priya from Café Rio, 50,000 deal" or "who should I follow up with today?"

Remember the spreadsheet ID (in memory, if you have it). If you lose it later, search Drive for a file named `Sheet CRM`.

## Presets

| Business | Stages (open... then won, lost) | Extra Contacts columns | Extra Deals columns |
|---|---|---|---|
| Agency or freelancer | Lead, Discovery call, Proposal sent, Negotiation, Won, Lost | Source | Service |
| Real estate | New enquiry, Site visit, Shortlisted, Negotiation, Closed, Lost | Budget, Location, Property type | Property |
| Coaching or education | Enquiry, Demo class, Fee discussion, Enrolled, Not joined | Course, Batch, Parent name | Fee plan |
| Clinic, salon or local service | New lead, Consultation booked, Plan shared, Paid, Lost | Service, Last visit | Treatment |
| Software or SaaS | Lead, Demo, Trial, Proposal, Won, Lost | Role, Company size | Plan |
| Shop, wholesale or e-commerce | Enquiry, Quote sent, Order confirmed, Delivered, Lost | City | Products, Quantity |

The last two stages are `won` then `lost` (for Enrolled/Not joined, Closed/Lost, Delivered/Lost and so on). Everything before them is `open`.

## Daily use from chat

Read the header row first so you write to the right columns. Always set `Updated` when you change a row.

- **Add a contact or deal**: `append_values` to `Contacts!A1` or `Deals!A1`. If a deal names a person who isn't in Contacts, add them too. Check for an existing contact by name or email first, and ask if two match.
- **Move a deal / update a field**: find the row by ID (read the ID column), then `update_values` on that row.
- **Add a note**: append to Notes with the contact and deal IDs.
- **Delete**: ask first, then remove the row with `update_spreadsheet` `deleteDimension`.
- **Follow-ups today**: open deals whose close date is today or earlier, plus contacts with no note in 14 days. Give one line each: who, deal, value, why.
- **Pipeline summary**: count and total value per open stage, won this month, overdue deals. Keep it short.

Never change the Stages tab or rename tabs without being asked. Never delete the user's own extra columns.

## Limits to mention when relevant

- Each person on the team needs Claude with Google Sheets connected and edit access to the sheet.
- Two people editing the same row at the same moment: the last save wins.
- Built for small teams. Thousands of rows are fine; tens of thousands get slow.
