# Invoice Chaser (n8n)

An n8n workflow that follows up on unpaid invoices for you. Every morning it checks a Google Sheet of invoices. Any invoice that's due a reminder gets a polite email, and the reminders get a little firmer each week, up to six. It records what it sent, so it never sends the same reminder twice. If a day is missed, it catches up the next time it runs.

![Workflow canvas](images/1-workflow-canvas.png)

## The problem

Unpaid invoices tie up cash, especially for small agencies, suppliers and service businesses. Chasing them by hand is awkward and easy to put off. Every week someone has to check who hasn't paid, work out how long it's been, find the right wording and write the email. Invoices slip through, and the money arrives weeks late, or never.

## What it does

| Reminder | Sent when | Tone |
| --- | --- | --- |
| 1 | 7+ days after the invoice was sent | Friendly reminder |
| 2 | 14+ days | Following up, asks when payment is planned |
| 3 | 21+ days | Checking in, offers a PO number or a copy |
| 4 | 28+ days | Apologetic but persistent |
| 5 | 35+ days | Action needed this week |
| 6 | 42+ days | Final reminder, mentions a phone follow-up |

- Only invoices marked `overdue` are chased. Marking an invoice `paid` stops it straight away.
- **The wording lives in the sheet, not the workflow.** A "Templates" tab holds the subject and body for each reminder, with placeholders like `{client_name}`, `{invoice_no}` and `{amount}`. The business owner can change the wording without opening n8n.

![Templates tab](images/3-templates-tab.png)

## How it works

1. **Every day 09:00** (Africa/Lagos), plus a **Manual Trigger** for testing.
2. **Get overdue invoices** (Google Sheets): reads every row where `status = overdue`.
3. **Get templates** (Google Sheets): reads the six reminder templates once.
4. **Pick reminders due** (Code): for each invoice, works out the days since it was sent. The reminder stage is the number of full weeks, capped at 6. A reminder goes out only when that stage is higher than `last_stage_sent`. It then fills in the template, formatting the amount with commas (85,000) and the date as "7 Nov 2026".
5. **Send reminder** (Gmail): sends the email as plain text, with no n8n footer.
6. **Log reminder** (Google Sheets): writes the new `last_stage_sent` and `last_reminder_at` back to the invoice row.

![Code node output](images/4-code-node-output-run1.png)

*n8n's table view shows line breaks as `\n`. The emails themselves have real line breaks (see below).*

### Why it tracks the last reminder sent

A simple version sends a reminder only when an invoice is exactly 7, 14, 21… days old. If the workflow is down on that day, the reminder is skipped for good. This version compares the current stage with the last stage actually sent:
- A missed day is caught up on the next run. An invoice found at 15 days still gets its day-14 reminder.
- Running it twice in one day sends nothing the second time.

No AI is involved. The emails are written once, so every client gets the same predictable, professional message.

## Test results

Eight test invoices covered every case. All reminders went to test addresses I control.

![Invoices before the test](images/2-invoices-before-run1.png)

| Invoice | Days since sent | Last stage sent | Expected | Result |
| --- | --- | --- | --- | --- |
| INV-1001 | 7 | 0 | Reminder 1 | Sent: "Friendly reminder: invoice INV-1001" |
| INV-1002 | 15 | 1 | Reminder 2 (catch-up, not exactly day 14) | Sent: "Following up: invoice INV-1002" |
| INV-1003 | 22 | 3 | Nothing (stage 3 already sent) | Not sent |
| INV-1004 | 30 | 2 | Reminder 4 | Sent: "Invoice INV-1004: 30 days outstanding" |
| INV-1005 | 10 | 0 (status paid) | Nothing (paid) | Not sent |
| INV-1006 | 5 | 0 | Nothing (under 7 days) | Not sent |
| INV-1007 | 50 | 6 | Nothing (all 6 sent) | Not sent |
| INV-1008 | 45 | 5 | Reminder 6 | Sent: "Final reminder: invoice INV-1008" |

- **Run 1:** exactly 4 emails. Rows 1001, 1002, 1004 and 1008 were updated to stages 1, 2, 4 and 6, with a timestamp. Every other row was unchanged. All four emails had the right name, invoice number, amount with commas, readable date and real line breaks.
- **Run 2 (straight after):** 0 reminders and no sheet changes. Nothing is sent twice.
- **Run 3:** INV-1006 was moved to 14 days old. It received reminder 2, skipping reminder 1 as designed, and only its row changed.

![A reminder email](images/5-email-inv1008-final-reminder.png)
![Invoices after run 1](images/6-invoices-after-run1.png)
![Run 2: nothing sent twice](images/7-run2-no-double-send.png)
![Executions](images/8-executions-list.png)

## Set it up yourself

1. Create a Google Sheet with two tabs:
   - **Invoices:** `invoice_no | client_name | client_email | amount | currency | date_sent | status | last_stage_sent | last_reminder_at` (dates as `YYYY-MM-DD`, `last_stage_sent` starting at `0`)
   - **Templates:** `stage | subject | body` with stages 1–6. Write `\n` where you want a line break. Placeholders: `{client_name}`, `{invoice_no}`, `{currency}`, `{amount}`, `{date_sent}`, `{days_overdue}`.
2. In n8n, choose **Workflows → Import from File** and select `workflow.json`.
3. Connect your own **Google Sheets** and **Gmail** credentials. In the three Google Sheets nodes, pick your sheet and the right tab. That replaces the `REPLACE_WITH_...` placeholders.
4. Set the workflow timezone and the schedule time to suit you.
5. Test with the Manual Trigger, using invoice rows that point at your own email address, then activate.

## Built with

n8n Cloud · Google Sheets · Gmail · JavaScript (Code node, Luxon dates)
