---
name: sheet-crm
description: Sets up and runs a free CRM that lives inside Claude. Use when the user asks to set up a CRM, track leads, contacts, deals or a sales pipeline, or says "set up my CRM", "add a lead", "move a deal", "who should I follow up with". Makes them their own CRM page (pipeline board and contacts) that saves to the page's built-in storage in Claude, and handles CRM updates from chat.
---

# Sheet CRM

A free CRM for one-person companies and small teams. Everything is saved in the page's own storage in Claude: no spreadsheet, no account, no fees. Its Raw data tab can download everything as an Excel file or export it to Google Sheets.

## Setup ("set up my CRM")

1. **Make their CRM page.** Read `assets/sheet-crm.html` and create it as a new artifact (a private page) titled `Sheet CRM`, unchanged. Leave `const DEMO = false;`.
2. **Declare what it may use**: the database (`db`) and user identity (`user`), with no rules, so the defaults apply: people the user shares it with as Contributor or Editor can change the data, Viewers can only look. Also declare `downloads` (for the Excel file) and the Google Drive connector with only its `create_file` tool (for Export to Google Sheets). If you can't declare one of those two, skip it: the page hides that button.
   If you can't make pages or declare capabilities here, give them the HTML file instead and say it works when opened as a Claude artifact.
3. **Finish** with the page link. Say that it opens on sample data they can play with (nothing is saved), and when they press Create my CRM, the page asks what business they run and sets up stages and fields that fit, and they can change those anytime in Settings. The Raw data tab shows every table and can download it as Excel or export it to Google Sheets (that one needs Google Drive connected in Claude). They can also just tell you things like "add Priya from Café Rio, 50,000 deal" or "who should I follow up with today?"

Remember the page's link (in memory, if you have it).

## The data

All paths are in the page's database. Read and write them with the artifact database tools (list, get, query, write) and the page's slug.

- `crm/config`: `cur` (currency code), `business`, `fields: { Contacts: [labels], Deals: [labels] }` (the user's extra fields)
- `stages/<id>`: `name`, `order` (1..n, left to right), `type` (`open`, `won` or `lost`)
- `contacts/<id>`: `name`, `company`, `email`, `phone`, `tags`, `created`, `updated`, plus one key per extra field
- `deals/<id>`: `title`, `contactid`, `value` (a number), `stage` (a stage's name), `closedate`, `created`, `updated`, plus extra fields
- `notes/<id>`: `contactid`, `dealid`, `note`, `created`

An extra field's key is its label in lower case with only letters and digits ("Property type" is `propertytype`). IDs are a letter plus a short random string (`c…`, `d…`, `n…`). Dates are `YYYY-MM-DD`, times `YYYY-MM-DD HH:MM`, in the user's local time.

If `crm/config` and `stages` are both empty, the CRM isn't set up yet: tell them to open the page and pick their business type. Don't create stages yourself unless they ask.

## Daily use from chat

- **Add a contact or deal**: check for an existing contact by name or email first, and ask if two match. Write a new document with every field above (empty strings for unknowns) and set `created` and `updated`. If a deal names a person who isn't a contact, add them too.
- **Move a deal / update a field**: read the document, then write it back whole with the change and a new `updated`.
- **Add a note**: a new `notes` document with the contact and deal IDs.
- **Delete**: ask first.
- **Follow-ups today**: open deals whose close date is today or earlier, plus contacts with no note in 14 days. One line each: who, deal, value, why.
- **Pipeline summary**: count and total value per open stage, won this month, overdue deals. Keep it short.

Never change stages or extra fields without being asked.

## Limits to mention when relevant

- Each person on the team needs Claude, and Contributor or Editor access to the page to make changes.
- Two people editing the same record at the same moment: the last save wins.
- Built for small teams: up to about 25,000 records in all.
