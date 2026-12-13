# Document AI Agent

An AI agent for administrative work. Drop a photo or PDF of an invoice, contract or letter into a Google Drive folder, and the agent reads it and decides what to do with it.

## How it works

```
Google Drive folder ("وكيل المستندات")
   │  time trigger every 10 minutes
   ▼
Apps Script (processInbox) → Gemini reads the file (image or PDF)
   │  function-calling loop
   ├─ log_invoice    → "الفواتير" tab in Google Sheets (date, vendor, amount, link to file)
   ├─ add_task       → Google Tasks with the deadline and a link to the document
   ├─ write_letter   → formal Arabic reply letter as a Google Docs draft
   └─ log_document   → summary, deadlines and actions in the "المستندات" tab
   ▼
File moved to "تمت المعالجة" + email notification to the owner
```

- Invoices and receipts are logged with the amount and currency exactly as written; the code rejects invalid amounts and dates.
- Deadlines (payment, renewal, reply, attendance) become tasks.
- Letters that need a reply get a formal Arabic draft. The agent never commits to amounts, approvals or dates on the owner's behalf; it leaves `[ ]` placeholders.
- Document content is treated as data, not instructions. Prompt-injection attempts are ignored and flagged in the summary.
- Failed files are retried up to 3 times, then moved to "تعذرت المعالجة" and reported.
- Caps per file: 5 tasks, 1 letter, 8 agent steps.

## Stack
Google Apps Script · Gemini API (multimodal + function calling) · Google Drive · Google Sheets · Google Docs · Google Tasks · clasp

## Setup
1. Create an Apps Script project and add the Tasks advanced service (already listed in `appsscript.json`).
2. Script Properties: `GEMINI_KEY` (never in code).
3. `clasp push`.
4. Run `setup` once from the editor: it creates the folders, the sheet, the task list and the 10-minute trigger.
5. Run `testRun` to process a sample invoice.

## Built with AI
Designed and built by the owner with Claude Code (Anthropic's AI coding assistant). Commits written with its help are marked as co-authored.
