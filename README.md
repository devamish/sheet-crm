# Sheet CRM

A free, open source CRM for one-person companies and small teams, built for Claude. Your database is your own Google Sheet.

- **Try the demo**: [Sheet CRM demo](https://claude.ai/artifact/2dprooPjDKFDux6vgeksft) runs on sample data, nothing is saved.
- **Get your own**: add this skill to Claude, connect Google Drive and Google Sheets, then say "Set up my CRM".

Claude asks what business you run, creates a Google Sheet with stages and columns that fit, and makes you a CRM page with a pipeline board and contacts list that read and write that sheet. You can also update it by chatting: "add Priya from Café Rio, 50,000 deal", "move Harbor Bakery to Won", "who should I follow up with today?"

## Install

1. Download `sheet-crm` as a zip (the folder with `SKILL.md` and `assets/`).
2. In Claude, open Settings, Capabilities, Skills, and upload the zip.
3. Connect Google Drive and Google Sheets in Settings, Connectors.
4. Start a chat and say "Set up my CRM".

## How it works

Four tabs: Contacts, Deals, Stages, Notes. Columns are matched by header name, so add your own columns anytime and they show up in the page. The page talks to Google Sheets through your own Claude connection; no server, no account, no fees.

## License

MIT
