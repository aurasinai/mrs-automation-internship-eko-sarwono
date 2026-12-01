# Week 01 — Application Intake: Form → Sheet → Confirmation Email

MRS AI & Workflow Automation Internship · Task 01 · Built with **n8n**, **Google Forms/Sheets**, **Gmail**

---

## 1. Explanation

### The problem
MRS receives many internship applications. Today a person reads each new row and replies by hand, so applicants wait hours or days for a first answer, and nobody can see at a glance which applications were already answered.

### The solution (5 lines)
1. An applicant fills in the Google Form; the answer lands as a new row in the linked Google Sheet.
2. n8n checks the sheet every minute and picks up only **new** rows.
3. It cleans the email (lowercase, no spaces) and takes the first name for a personal greeting.
4. A regex check decides: valid email → send a confirmation via Gmail; invalid email → no email.
5. The row's **Status** column is updated to `Confirmed`, `Invalid email` or `Email failed`, so the team can track every application.

### Flow diagram

```mermaid
flowchart LR
    A[Google Form answer] --> B[(Google Sheet row)]
    B --> T[Google Sheets Trigger<br/>Row Added, every minute]
    T --> S[Edit Fields<br/>email + firstName]
    S --> I{IF: email matches regex?}
    I -- true --> G[Gmail: Send confirmation]
    I -- false --> U2[Update Row<br/>Status = Invalid email]
    G -- success --> U1[Update Row<br/>Status = Confirmed]
    G -- error output --> U3[Update Row<br/>Status = Email failed]
```

---

## 2. Implementation

### Tools and accounts
| Tool | Used for |
|---|---|
| Google Forms | Test application form *MRS Internship Application (Test)* |
| Google Sheets | Form responses + `Status` column |
| n8n (self-hosted) | Workflow `T01 Application Intake` |
| Gmail | Sending the confirmation email |

Credentials used in n8n (OAuth2, stored inside n8n only — never in this repo): Google Sheets Trigger OAuth2, Google Sheets OAuth2, Gmail OAuth2.

### Each node and why it exists
| # | Node | Key settings | Why it is there |
|---|---|---|---|
| 1 | **New Application Row** (Google Sheets Trigger) | Event: `Row Added` · Poll: every minute · Value render: `FORMATTED_VALUE` | Starts the workflow only for new applications, so old rows never get a second email. `FORMATTED_VALUE` makes the Timestamp arrive as text (`01/12/2026 21:33:28`), exactly as it looks in the cell, so the Update Row nodes can match it. |
| 2 | **Clean Email and Name** (Edit Fields) | `email = {{ $json['Email'].toLowerCase().trim() }}` · `firstName = {{ $json['Full Name'].trim().split(' ')[0] }}` · Include other input fields: on | People type emails with capitals or spaces; cleaning first makes the check and the send reliable. `firstName` makes the greeting personal. |
| 3 | **Is Email Valid?** (IF) | `{{ $json.email }}` · String · matches regex `^[^@\s]+@[^@\s]+\.[^@\s]+$` | Stops obviously broken addresses (e.g. `nadia@putri`) before we try to email them. |
| 4 | **Send Confirmation Email** (Gmail) | To `{{ $json.email }}` · Subject `We received your application, {{ $json.firstName }}` · Email type: HTML (branded card with greeting, application summary and next steps) · Settings → On Error: *Continue (using error output)* | Sends the first reply within about a minute. The HTML version greets the applicant by name and repeats what they submitted, so they can spot a typo. The error output means one failed email does not crash the whole run. |
| 5 | **Status = Confirmed** (Sheets Update Row) | Match column `Timestamp` · `Status = Confirmed` | Records that this applicant was answered. |
| 6 | **Status = Invalid email** (Sheets Update Row) | Match `Timestamp` · `Status = Invalid email` | Flags rows a human should check manually. |
| 7 | **Status = Email failed** (Sheets Update Row, on Gmail error output) | Match `Timestamp` · `Status = Email failed` | Makes delivery problems visible instead of silent. |

**Why match on `Timestamp`?** Google Forms writes a unique timestamp for every answer, so it works as the row's ID. The update nodes read it with `$('New Application Row').item.json.Timestamp`, because after the Gmail node `$json` only contains Gmail's response, not the sheet row.

### AI prompt
This workflow has no LLM node, so there is no runtime AI prompt.

---

## 3. Documentation

### How to import and run
1. In n8n: **Workflows → Import from File** → choose [`workflow/T01_Application_Intake.json`](workflow/T01_Application_Intake.json).
2. Connect your own credentials on the trigger, the Gmail node and the three Update Row nodes.
3. In the trigger and the three Update Row nodes, select your responses spreadsheet and the `Form Responses 1` tab.
4. Make sure the sheet has a `Status` column header.
5. Click **Fetch Test Event** on the trigger, then **Execute workflow**.
6. **Publish** the workflow and submit a new form answer; watch it in **Executions**.

### Test results
Test data: [`test-data/test-data.csv`](test-data/test-data.csv) (fake data only).

Live test on 1 Dec 2026: five answers submitted through the published Google Form, using temporary email addresses (fake data only).

| # | Applicant | Email entered | Expected | Result |
|---|---|---|---|---|
| 1 | Aisha Rahman | `jaceji7262@aluminico.com` | Email arrives, `Confirmed` | ✅ HTML email received ("Hi Aisha"), `Confirmed` |
| 2 | omar farooq | `Menato8851@dcodesign.com` (capital letter) | Email lowercased, `Confirmed` | ✅ `Confirmed` |
| 3 | Yusuf Hakim | ` wiyaji1214@jobkeeping.com` (space at the start) | Space removed by Edit Fields, `Confirmed` | ✅ `Confirmed` |
| 4 | Nadia Putri | `nadia@putri` (no dot after @) | No email, `Invalid email` | ✅ `Invalid email` |
| 5 | Usman Putra | `usmanputra@live.com,x` (extra characters after .com) | Passes regex, Gmail rejects it, `Email failed`, workflow keeps running | ✅ `Email failed`, run finished as success |

### Error I fixed
**The email was sent, but the Status stayed empty.** In my first live test the applicant received the confirmation, but the Status column was blank and the execution failed with `columns.matchingColumns is required for the Update Row operation`.

- **Cause:** I had not set `Timestamp` as the *Column to match on* in the three Update Row nodes (`Status = Confirmed`, `Status = Email failed`, `Status = Invalid email`), so n8n did not know which row to update.
- **Fix:** in each of the three nodes I set *Column to match on* = `Timestamp`, then dragged `Timestamp` from the **New Application Row** node (input panel on the left) into the Timestamp field. This creates the expression `{{ $('New Application Row').item.json.Timestamp }}`. I published the workflow again.
- **Result:** every test answer after the fix got the correct Status.

### Limits
- Polling runs every minute, so the reply is near-instant but not real-time.
- The regex only checks the email's shape; it cannot tell if the mailbox really exists.
- Form answers (name, city) are inserted into the HTML email as typed. For a real public form they should be HTML-escaped first.
- If two answers share the exact same second-level timestamp, the update could hit the wrong row (very unlikely for a form).
- Google OAuth apps in *Testing* mode expire tokens after 7 days; the credential must be reconnected or the app published.

---

## 4. Links
- LinkedIn post: _to be added_
- Demo video: _to be added_
- Submitted on the portal: no

---

**Security:** this folder contains no API keys, tokens or passwords. Credentials live only inside n8n.
