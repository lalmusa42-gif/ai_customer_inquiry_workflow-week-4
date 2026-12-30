# AI Customer Inquiry Workflow with Reviewer Notifications (n8n)

An n8n automation that receives customer inquiries from a web form, uses AI to **categorize** each inquiry and **draft a reply**, **stores** everything in a Google Sheet, **notifies a human reviewer** by email, and sends the reply to the customer **only after the reviewer approves it**.

> **Task:** Intermediate, *Add Notifications to Your Customer Inquiry Workflow* (Week 1-3 project, Codiora House).
> **Objective:** improve the existing inquiry workflow by notifying a reviewer when a new inquiry needs attention.
> All test data in this project is fictional.

---

## Table of contents

1. [Task requirements and how they are met](#task-requirements-and-how-they-are-met)
2. [What is new in this task](#what-is-new-in-this-task)
3. [Workflow diagram](#workflow-diagram)
4. [How data moves through the workflow](#how-data-moves-through-the-workflow)
5. [Tech stack](#tech-stack)
6. [Repository structure](#repository-structure)
7. [Google Sheet structure](#google-sheet-structure)
8. [Step-by-step: every node explained](#step-by-step-every-node-explained)
9. [Setup guide](#setup-guide)
10. [Testing](#testing)
11. [Human approval and safety](#human-approval-and-safety)
12. [Troubleshooting](#troubleshooting)
13. [Security notes](#security-notes)
14. [Known limitations and improvements](#known-limitations-and-improvements)
15. [Submission checklist](#submission-checklist)

---

## Task requirements and how they are met

| # | Task requirement | How this project meets it |
|---|---|---|
| 1 | Continue the existing inquiry automation | The same workflow is extended. Only one node is added. |
| 2 | Use fictional customer inquiries for testing | All test names, emails and messages are made up (see [Testing](#testing)). |
| 3 | Process each inquiry through the AI categorization and response step | **Classify Inquiry** and **Generate Reply** nodes (Google Gemini). |
| 4 | Store the inquiry and the suggested response in a spreadsheet | **Append row in sheet** saves everything in Google Sheets. |
| 5 | Add a notification step when a new inquiry is received | **Notify Reviewer** (new) emails the reviewer for every new inquiry. |
| 6 | Use a test email address or another safe notification method | The reviewer email is a test Gmail address, and the customer email in tests is the tester's own address. |
| 7 | Keep a human approval step before sending any response to a customer | **Human Review** pauses the workflow until the reviewer clicks *Approve and Send* or *Reject*. |

**Expected result:** an inquiry workflow that categorizes, stores, and notifies a reviewer.

---

## What is new in this task

The workflow from the earlier weeks already collected, classified, drafted, stored and approved inquiries. This task adds:

| Change | Where | Why |
|---|---|---|
| **New node: `Notify Reviewer`** (Gmail) | Between *Append row in sheet* and *Human Review* | The reviewer is told about every new inquiry right after it is saved, with its ID, name, category and message. |
| *Continue on error* on that node | Node settings | If the notification email fails, the approval step still runs. |
| Fixed prompt in `Generate Reply` | Prompt field | The AI now receives the customer's name, category and message, so replies match the inquiry. |

The notification is **informational only**. It does not send anything to the customer. The approval email that follows is the real decision point.

---

## Workflow diagram

```mermaid
flowchart TD
    A[On form submission<br/>Contact Us form] --> B[Classify Inquiry<br/>Gemini]
    B --> C[Generate Reply<br/>Gemini]
    C --> D[Append row in sheet<br/>Status: Pending Review]
    D --> E[Notify Reviewer<br/>Gmail - NEW]
    E --> F[Human Review<br/>Gmail Send and Wait]
    F --> G{If approved?}
    G -- Yes --> H[Send Reply to Customer<br/>Gmail]
    H --> I[Mark Approved<br/>Status: Approved and Sent]
    G -- No --> J[Mark Rejected<br/>Status: Rejected]
```

Two Google Gemini Chat Model nodes are attached to *Classify Inquiry* and *Generate Reply* as their AI models.

---

## How data moves through the workflow

| After this node | Key data available |
|---|---|
| On form submission | `Name`, `Email`, `Message`, `submittedAt` |
| Classify Inquiry | `text` = one word category |
| Generate Reply | `text` = the drafted reply |
| Append row in sheet | The saved row (Inquiry ID, Category, Status ...) |
| Notify Reviewer | Gmail `id`, `threadId`, `labelIds` (confirms the email was sent) |
| Human Review | `data.approved` = `true` or `false` |

Later nodes read earlier results by node name, for example `{{ $('On form submission').item.json.Name }}`. This is why node names must not be changed.

---

## Tech stack

- **n8n** (cloud or self-hosted), workflow automation
- **Google Gemini** (n8n Google Gemini Chat Model), categorization and reply drafting
- **Google Sheets**, inquiry storage and status tracking
- **Gmail**, reviewer notification, approval request and customer reply

---

## Repository structure

```
.
├── README.md
├── .gitignore
├── workflow/
│   └── Customer_Inquiry_Automation.json   # n8n export (credentials and personal data removed)
├── sample/
│   └── sample_spreadsheet.csv             # example sheet with fictional rows
└── screenshots/                           # add your own (see Submission checklist)
```

---

## Google Sheet structure

Create a sheet with these headers in **row 1**, spelled exactly like this:

| Column | Header | Filled by | Example |
|---|---|---|---|
| A | Inquiry ID | Append row | `110` |
| B | Timestamp | Append row | `2026-12-21T18:10:00+05:00` |
| C | Name | Append row | `Ali Test` |
| D | Email | Append row | `yourname+ali@gmail.com` |
| E | Message | Append row | `What is the price of your monthly plan?` |
| F | Category | Append row | `Pricing` |
| G | AI Response | Append row | The drafted reply |
| H | Status | Append row, then Mark nodes | `Pending Review`, `Approved and Sent` or `Rejected` |
| I | Reviewed At | Mark nodes only | `2026 Dec 21, 18:15` |

Rules that matter:

- **Header names are matched exactly.** An extra space or a different capital letter makes n8n skip that column silently.
- **Reviewed At is empty when a row is created.** It is filled only when the reviewer decides.
- **Inquiry ID is the key.** The Mark nodes find the row to update by this value.

---

## Step-by-step: every node explained

For each node: what it is for, how it is configured, and what it outputs.

### 1. On form submission

- **Type:** Form Trigger
- **Purpose:** starts the workflow when a customer submits the contact form.
- **Settings**

| Field | Value |
|---|---|
| Form Title | `Contact Us` |
| Form Description | `Have a question? Send us a message and our team will get back to you shortly.` |
| Field 1 | Label `Name`, text, required |
| Field 2 | Label `Email`, type *Email*, required |
| Field 3 | Label `Message`, type *Textarea*, required |
| Form Submitted Text | `Thank you! We have received your message and will reply to you soon.` |

- **Output:** `Name`, `Email`, `Message`, `submittedAt`, `formMode`.
- **Note:** the *Email* field type makes the browser reject invalid addresses before the workflow starts.

### 2. Classify Inquiry (with Google Gemini Chat Model)

- **Type:** Basic LLM Chain, with a Google Gemini Chat Model attached
- **Purpose:** decides which category the inquiry belongs to.
- **Settings:** *Source for Prompt* = Define below.

Prompt:

```
You are a customer inquiry classifier for a business.
Read the customer message and reply with ONLY ONE word from this list: Pricing, Services, Support, General.

Pricing = questions about prices, cost, quotes, discounts or payment plans.
Services = questions about what we offer, features, how a service works, or the difference between plans.
Support = problems, complaints, or help with an existing order, booking, account or payment.
General = everything else, like greetings, thank you messages, feedback, office timings or location.

Customer message: {{ $('On form submission').item.json.Message }}

Reply with one word only.
```

- **Output:** `text` = one word, such as `Pricing`.
- **Why a fixed list:** only four allowed answers keep the category predictable, so later steps and the sheet stay clean. The category is trimmed with `.trim()` where it is used, in case the model adds a space or line break.

### 3. Generate Reply (with Google Gemini Chat Model)

- **Type:** Basic LLM Chain, with a Google Gemini Chat Model attached
- **Purpose:** writes a polite draft reply for the reviewer to approve.
- **Settings:** *Source for Prompt* = Define below.

Prompt:

```
Rules:
1. Greet the customer by name.
2. If the category is Pricing, thank them and say our team will send exact pricing or a quote shortly.
3. If the category is Services, briefly explain that we will share full service details and invite them to ask anything else.
4. If the category is Support, apologise for the trouble and say our support team will contact them within 24 hours.
5. If the category is General, answer helpfully and politely.
6. Never invent prices, dates or policies.
7. End with: Best regards, Customer Care Team

Customer name: {{ $('On form submission').item.json.Name }}
Category: {{ $('Classify Inquiry').item.json.text.trim() }}
Customer message: {{ $('On form submission').item.json.Message }}

Write only the email reply.
```

- **Output:** `text` = the drafted email.
- **Important:** the last four lines pass the customer data into the prompt. Without them the AI replies "please provide the customer's name...". Rule 6 stops the AI from making up prices or policies.

### 4. Append row in sheet

- **Type:** Google Sheets, operation *Append Row*
- **Purpose:** stores the inquiry, category and suggested response.
- **Settings:** Document = your sheet, Sheet = `Sheet1`, Mapping Column Mode = *Map Each Column Manually*.

| Column | Value |
|---|---|
| Timestamp | `{{ $now }}` |
| Name | `{{ $('On form submission').item.json.Name }}` |
| Email | `{{ $('On form submission').item.json.Email }}` |
| Message | `{{ $('On form submission').item.json.Message }}` |
| Category | `{{ $('Classify Inquiry').item.json.text.trim() }}` |
| AI Response | `{{ $json.text }}` |
| Inquiry ID | `{{ $execution.id }}` |
| Status | `Pending Review` (fixed text) |

- **Leave `Reviewed At` empty here.** It must only be filled after a review.
- **Why `{{ $json.text }}`:** this node comes right after *Generate Reply*, so `$json.text` is the drafted reply.
- **Why `$execution.id`:** it gives each run a unique ID, which the Mark nodes use to find the row later.

### 5. Notify Reviewer (NEW)

- **Type:** Gmail, operation *Send a message*
- **Purpose:** tells the reviewer that a new inquiry was received and saved.
- **Settings**

| Field | Value |
|---|---|
| To | Your test reviewer email |
| Subject | `New {{ $('Classify Inquiry').item.json.text.trim() }} inquiry #{{ $execution.id }}` |
| Email Type | Text |
| Append n8n Attribution | Off |
| Settings → On Error | **Continue** |

Message:

```
New inquiry received and saved.

Name: {{ $('On form submission').item.json.Name }}
Category: {{ $('Classify Inquiry').item.json.text.trim() }}
Message: {{ $('On form submission').item.json.Message }}

A separate approval email will follow.
```

- **Output:** Gmail confirmation (`id`, `threadId`, `labelIds: SENT`).
- **Why it sits after the sheet:** the category and the stored record already exist, so the notification can include them.
- **Why Continue on error:** a failed notification must never block the approval step.
- **Example email subject:** `New Pricing inquiry #47`.

### 6. Human Review

- **Type:** Gmail, operation *Send and Wait for Response*
- **Purpose:** sends the reviewer the inquiry and AI draft, then **pauses the workflow** until a button is clicked.
- **Settings**

| Field | Value |
|---|---|
| To | The same reviewer email as Notify Reviewer |
| Subject | `Review needed: {{ $('Classify Inquiry').item.json.text.trim() }} inquiry from {{ $('On form submission').item.json.Name }}` |
| Type of Approval | Approve and Disapprove |
| Approve Button Label | `Approve and Send` |
| Disapprove Button Label | `Reject` |

Message:

```
New customer inquiry needs your review.

Name: {{ $('On form submission').item.json.Name }}
Email: {{ $('On form submission').item.json.Email }}
Category: {{ $('Classify Inquiry').item.json.text.trim() }}

Customer message:
{{ $('On form submission').item.json.Message }}

AI draft reply:
{{ $('Generate Reply').item.json.text }}
```

- **Output:** `data.approved` = `true` or `false`.
- **Behaviour:** while waiting, n8n shows the node as *Waiting for input*. This is normal, not an error.
- **Do not confuse it with a normal "Send a message":** only *Send and Wait* stops the flow. A normal send would let the workflow continue without approval.

### 7. If

- **Type:** If
- **Purpose:** reads the reviewer's decision.
- **Condition:** `{{ $json.data.approved }}` , type Boolean , *is true*
- **Outputs:** **true** goes to *Send Reply to Customer*, **false** goes to *Mark Rejected*.

### 8. Send Reply to Customer

- **Type:** Gmail, operation *Send a message*
- **Purpose:** emails the approved reply to the customer. It runs **only** on the true branch.

| Field | Value |
|---|---|
| To | `{{ $('On form submission').item.json.Email }}` |
| Subject | `Re: Your inquiry` |
| Email Type | Text |
| Message | `{{ $('Generate Reply').item.json.text }}` |
| Append n8n Attribution | Off |

- **For testing:** use your own address as the customer email, for example `yourname+ali@gmail.com`. Gmail delivers it to your own inbox.

### 9. Mark Approved

- **Type:** Google Sheets, operation *Update Row*
- **Purpose:** records that the reply was approved and sent.

| Field | Value |
|---|---|
| Column to match on | `Inquiry ID` |
| Inquiry ID | `{{ $execution.id }}` |
| Status | `Approved and Sent` |
| Reviewed At | `{{ $now.format('yyyy LLL dd, HH:mm') }}` |

- Only these three columns are listed, so no other column is touched.
- Use the **same Google Sheets credential** as *Append row in sheet*.

### 10. Mark Rejected

- **Type:** Google Sheets, operation *Update Row*
- **Purpose:** records that the reviewer rejected the draft. Nothing is sent to the customer.

| Field | Value |
|---|---|
| Column to match on | `Inquiry ID` |
| Inquiry ID | `{{ $execution.id }}` |
| Status | `Rejected` |
| Reviewed At | `{{ $now.format('yyyy LLL dd, HH:mm') }}` |

---

## Setup guide

### Prerequisites

- An n8n instance (cloud or self-hosted)
- A Google account for Sheets and Gmail
- A Google Gemini API key from Google AI Studio

### Steps

1. **Create the Google Sheet** with the headers from [Google Sheet structure](#google-sheet-structure). Keep the tab name `Sheet1`.
2. **Import the workflow:** in n8n create a new workflow, open the menu (three dots), choose **Import from File**, and select `workflow/Customer_Inquiry_Automation.json`.
3. **Connect credentials.** The export contains none, so add them yourself:

| Nodes | Credential |
|---|---|
| Both **Google Gemini Chat Model** nodes | Google Gemini (PaLM) API key |
| **Append row in sheet**, **Mark Approved**, **Mark Rejected** | Google Sheets OAuth2, the **same** credential in all three |
| **Notify Reviewer**, **Human Review**, **Send Reply to Customer** | Gmail OAuth2 |

4. **Replace the placeholders**

| Where | Replace | With |
|---|---|---|
| The three Google Sheets nodes: **Document** | `YOUR_GOOGLE_SHEET_ID` | Pick your sheet from the list |
| Notify Reviewer and Human Review: **To** | `reviewer@example.com` | Your test reviewer email |
| Both Gemini nodes: **Model** | model name | A model currently available to you |

5. In **Mark Approved** and **Mark Rejected**, confirm **Column to match on** is `Inquiry ID`.
6. **Test first, publish later:** click **Execute workflow**, open the form's test URL and submit an inquiry. When everything works, **Save** and **Publish** the workflow to get the production form URL.

---

## Testing

Use only fictional inquiries. For the customer email use your own test address with Gmail's plus trick, for example `yourname+ali@gmail.com`.

| # | Name | Message | Expected category | Reviewer action | Result (fill in) |
|---|---|---|---|---|---|
| 1 | Ali Test | What is the price of your monthly plan? | Pricing | Approve | |
| 2 | Sara Test | What is the difference between your plans? | Services | Approve | |
| 3 | Hamza Test | I paid but my booking is not showing. | Support | Approve | |
| 4 | Ayesha Test | What are your office timings? | General | Reject | |

For each test, confirm:

- [ ] the form shows the thank-you message
- [ ] the sheet gets a new row with `Pending Review` and an empty `Reviewed At`
- [ ] the **notification** email (`New ... inquiry #...`) arrives
- [ ] the **approval** email (`Review needed: ...`) arrives with the AI draft
- [ ] after **Approve and Send**, the reply reaches the customer test inbox and the sheet shows `Approved and Sent` with `Reviewed At` filled
- [ ] after **Reject**, no customer email is sent and the sheet shows `Rejected`

**Expected result of the whole run:** the inquiry is categorized, stored, the reviewer is notified, and nothing reaches the customer without approval.

---

## Human approval and safety

- No customer email is sent before the reviewer clicks **Approve and Send**.
- The AI is told never to invent prices, dates or policies.
- Notifications go to a test address while developing.
- All test inquiries and customer emails are fictional or belong to the tester.
- Rejected drafts are never sent and are only marked in the sheet.

---

## Troubleshooting

| Problem | Reason | Fix |
|---|---|---|
| `404 ... models/gemini-2.5-flash is no longer available` | The Gemini model was retired | Choose a current model in both Gemini nodes |
| AI reply says "please provide the customer's name, category or message" | The Generate Reply prompt has no customer data | End the prompt with the name, category and message lines shown above |
| Workflow looks stuck on **Human Review** | It is waiting for the reviewer's decision | Open the approval email (check spam and the **To** address) and click a button |
| Only the notification arrives | That is expected. The approval email is separate | Look for the `Review needed: ...` email |
| `Forbidden - perhaps check your credentials?` | The Google account has no edit access, or different Sheets nodes use different credentials | Use the same credential in all Sheets nodes, reconnect it, and make the account an Editor of the sheet |
| `The 'Column to Match On' parameter is required` | The update node has no match column | Set **Column to match on** to `Inquiry ID` |
| Some sheet columns stay empty | A header in the sheet differs from the node's column name | Fix the spelling, remove extra spaces, refresh the columns in the node |
| Status stays `Pending Review` after approval | An update node failed or found no matching row | Check the execution for a red node and verify the Inquiry ID matches |
| `Reviewed At` is filled when the row is created | A value was mapped in the Append node | Leave `Reviewed At` empty in Append row |

---

## Security notes

- The workflow JSON in this repository contains **no credentials, webhook IDs, personal emails or real sheet IDs**.
- Never commit API keys, OAuth tokens or real customer data.
- Do not publish a real Google Sheet link or ID.

---

## Known limitations and improvements

- **Inquiry ID uses the n8n execution number**, so it is unique but not sequential (for example 63, 68, 74, 80). A sequential ID such as `INQ-0001` can be built by reading the sheet and adding one to the highest number.
- The notification is an email only. Slack or Telegram could be added as a second channel.
- If two reviewers exist, a shared mailbox or a distribution address can be used as the reviewer email.
- An error workflow could report failed executions automatically.

---

## Submission checklist

- [ ] Workflow screenshot of the full canvas, or the exported JSON
- [ ] Sample spreadsheet (screenshot or CSV) with the test rows
- [ ] Test results: screenshots of the notification email, the approval email, the customer reply and the sheet after Approve and after Reject
- [ ] The completed **Result** column in the testing table
- [ ] Your name added below

---

## Author

Muhammad Musa, Codiora House Internship
