# Job Hunter

**n8n Workflow ID:** `ItBJA0QKadBzoleY`
**Status:** Inactive (must be activated before use)
**Nodes:** 12 + 1 sub-node
**Trigger:** n8n Form (manual, on demand)
**LLM:** GPT-4o-mini (OpenAI)
**External Services:** Apify (LinkedIn scraping), Gmail

---

## Overview

A human-in-the-loop job search automation that helps users land jobs faster. The user fills out a form with their job preferences, the workflow scrapes real LinkedIn job listings via Apify, emails the results for review, waits for the user to select their preferred jobs, finds the recruiter or HR contact at each company, and finally generates a personalized outreach email draft saved directly to Gmail Drafts.

### What it does
1. User fills a form: job title, location, industry, personal pitch, and email
2. Workflow scrapes LinkedIn jobs matching those criteria (via Apify)
3. Formats the results into a numbered HTML table
4. Emails the table to the user with a "Select Your Jobs" button
5. **Pauses** and waits for the user to click the button, view the jobs, and enter which ones to pursue
6. For each selected job, searches LinkedIn for a Recruiter or HR contact at the hiring company (via Apify)
7. Uses GPT-4o-mini to write a personalized, concise outreach email for each contact
8. Saves each email as a **Gmail Draft** — ready for review and send

---

## Human-in-the-Loop Flow

This workflow has **two manual interaction points**:

```
[User fills form] → [Apify scrapes jobs] → [Email sent to user with results]
                                                        ↓
                                          [USER REVIEWS JOBS IN EMAIL]
                                          [Clicks "Select Your Jobs" button]
                                                        ↓
                                      [User sees job table in form, enters numbers]
                                      [e.g., "1, 3, 5"]
                                                        ↓
                              [Apify finds recruiters for selected jobs]
                              [GPT writes personalized emails]
                              [Drafts saved to Gmail]
                                                        ↓
                                        [USER REVIEWS & SENDS DRAFTS]
```

---

## Architecture

```
[1. Form Trigger — Job Hunt Setup]
        ↓
[2. HTTP: Run Apify LinkedIn Jobs Scraper — waitForFinish=120s]
        ↓
[3. HTTP: Fetch Apify Dataset Results]
        ↓
[4. Code: Format Job Display — numbered HTML table]
        ↓
[5. Gmail: Email Job List — sends table + selection button to user]
        ↓
[6. Wait (form mode, 24h) — user clicks link, enters job numbers]
        ↓
[7. Code: Parse Selection — returns N items, one per job]
        ↓ (all nodes below run once per selected job)
[8. HTTP: Apify Recruiter Search — run-sync-get-dataset-items]
        ↓
[9. Code: Extract Manager + Build Context]
        ↓
[10. LLM Chain] ← [11. OpenAI Chat Model gpt-4o-mini]
        ↓
[12. Gmail: Create Draft]
```

---

## Apify Actors Used

| Purpose | Actor ID | Auth Required |
|---------|----------|--------------|
| LinkedIn Jobs Scraping | `bebity~linkedin-jobs-scraper` | Apify API token |
| LinkedIn Profile Search (Recruiters) | `harvestapi~linkedin-profile-search` | Apify API token |

Both actors are called via Apify's REST API.
**Apify free tier:** 5 USD/month in free compute credits. Each run of this workflow uses approximately 0.10–0.50 USD.

---

## Node Configurations

### 1. Form Trigger — Job Hunt Setup
| Property | Value |
|----------|-------|
| **Type** | `n8n-nodes-base.formTrigger` |
| **Version** | 2.5 |
| **Form Title** | Job Hunt Setup |
| **Response Mode** | `onReceived` (responds immediately, workflow continues in background) |
| **Completion Message** | "Your job search is processing! Check your email in a few minutes for the results." |

**Form Fields:**
| Field Label | Type | Required | Purpose |
|-------------|------|----------|---------|
| Email | email | ✅ | Where to send the job results |
| Job Title | text | ✅ | Used as Apify search keyword (e.g., "Senior Product Manager") |
| Location | text | ❌ | Location filter (e.g., "New York" or "Remote") |
| Industry | text | ❌ | Appended to keyword search (e.g., "Fintech") |
| Your Background & Pitch | textarea | ✅ | 2–3 sentences used by GPT to personalize outreach emails |

**How to access the form:**
- With the workflow **active**, click the `Form Trigger` node → **"Open form"** to get the public URL
- Share this URL with anyone you want to run the workflow for (including yourself)

---

### 2. HTTP: Run Apify LinkedIn Jobs
| Property | Value |
|----------|-------|
| **Type** | `n8n-nodes-base.httpRequest` |
| **Version** | 4.4 |
| **Method** | POST |
| **URL** | `https://api.apify.com/v2/acts/bebity~linkedin-jobs-scraper/runs?waitForFinish=120` |
| **Auth Header** | `Authorization: Bearer YOUR_APIFY_TOKEN` |
| **Max Wait** | 120 seconds |
| **Max Items** | 10 jobs |

**Request Body:**
```json
{
  "keywords": "{{ Job Title }} {{ Industry }}",
  "location": "{{ Location }}",
  "maxItems": 10
}
```

**Response:** Contains `data.defaultDatasetId` — the Apify dataset where results are stored.

**Notes:**
- `waitForFinish=120` makes this a synchronous call — n8n waits up to 120 seconds for the scraper to finish before proceeding
- If the scraper takes longer than 120s, the call returns a "RUNNING" status and you'd need polling logic (see Customization section)
- Replace `YOUR_APIFY_TOKEN` with your actual token (Settings → Integrations → API in Apify dashboard)

---

### 3. HTTP: Fetch Job Results
| Property | Value |
|----------|-------|
| **Type** | `n8n-nodes-base.httpRequest` |
| **Version** | 4.4 |
| **Method** | GET |
| **URL** | `https://api.apify.com/v2/datasets/{{ data.defaultDatasetId }}/items?limit=10` |
| **Auth Header** | `Authorization: Bearer YOUR_APIFY_TOKEN` |

**Response:** A JSON array of job objects. Common fields:
```json
[
  {
    "title": "Senior Product Manager",
    "companyName": "Google",
    "location": "New York, NY",
    "jobUrl": "https://linkedin.com/jobs/view/...",
    "description": "We are looking for...",
    "jobType": "Full-time"
  }
]
```

---

### 4. Code: Format Job Display
**Type:** `n8n-nodes-base.code` v2
**Mode:** `runOnceForAllItems`

Takes the raw Apify job array and produces:
1. `jobsHtml` — a numbered HTML table (dark header, alternating row colors) with clickable job titles
2. `jobsArray` — a clean array of job objects with normalized field names

**Field normalization** (handles different Apify actor output schemas):
```
title: j.title || j.positionName || j.jobTitle
company: j.companyName || j.company
jobUrl: j.jobUrl || j.url || j.jobDetailUrl
description: (j.description || j.jobDescription).substring(0, 500)
```

---

### 5. Gmail: Email Job List
| Property | Value |
|----------|-------|
| **Type** | `n8n-nodes-base.gmail` |
| **Version** | 2.2 |
| **Resource** | `message` |
| **Operation** | `send` |
| **To** | `={{ $('Form Trigger').first().json['Email'] }}` |
| **Subject** | Your LinkedIn Job Results — Please Select Which to Pursue |
| **Email Type** | `html` |

**Email contains:**
- Heading: "Your LinkedIn Job Results"
- The HTML job table from the previous node
- A prominent **"Select Your Jobs →"** button that links to `$execution.resumeFormUrl`
- Expiry notice: "This link expires in 24 hours"

**How the selection link works:**
The link is constructed as:
```
http://localhost:5678/webhook-waiting/{$execution.id}/form
```
> ⚠️ **Important:** Update `http://localhost:5678` to your actual n8n URL before activating (see Setup Instructions).

---

### 6. Wait — Job Selection Form
| Property | Value |
|----------|-------|
| **Type** | `n8n-nodes-base.wait` |
| **Version** | 1.1 |
| **Resume Mode** | `form` |
| **Form Title** | Select Your Jobs |
| **Form Description** | `={{ $('Format Job Display').first().json.jobsHtml }}` (dynamic HTML table) |
| **Timeout** | 24 hours |
| **Response Mode** | `onReceived` |

**Form Field:**
| Label | Type | Required | Placeholder |
|-------|------|----------|-------------|
| Job Numbers | text | ✅ | e.g. 1, 3, 5 |

**Notes:**
- The form shows the job table again (fetched from the earlier node) so the user doesn't need to reference the email
- If the user doesn't respond within 24 hours, the execution times out and is marked as failed
- The form URL is automatically generated per execution — it's unique and single-use

---

### 7. Code: Parse Selection
**Type:** `n8n-nodes-base.code` v2
**Mode:** `runOnceForAllItems`

Parses the user's text input (e.g., `"1, 3, 5"`) and returns one n8n item per selected job:

```js
// Input:  { "Job Numbers": "1, 3" }
// Output: [ { json: {job1 data} }, { json: {job3 data} } ]
```

**Validation:** Filters out invalid numbers (NaN, 0, numbers out of range). Falls back to a placeholder item if no valid selections are found.

After this node, all subsequent nodes run **once per selected job** (n8n's default item-based execution).

---

### 8. HTTP: Find Recruiter
| Property | Value |
|----------|-------|
| **Type** | `n8n-nodes-base.httpRequest` |
| **Version** | 4.4 |
| **Method** | POST |
| **URL** | `https://api.apify.com/v2/acts/harvestapi~linkedin-profile-search/run-sync-get-dataset-items?maxItems=3` |
| **Auth Header** | `Authorization: Bearer YOUR_APIFY_TOKEN` |

**Request Body (per job):**
```json
{
  "searchQuery": "Recruiter OR \"Talent Acquisition\" OR HR {{ company }}",
  "maxItems": 3
}
```

**Response:** JSON array of LinkedIn profiles. Common fields:
```json
[
  {
    "firstName": "Sarah",
    "lastName": "Johnson",
    "headline": "Senior Technical Recruiter at Google",
    "profileUrl": "https://linkedin.com/in/sarahjohnson",
    "location": "San Francisco, CA"
  }
]
```

**Notes:**
- `run-sync-get-dataset-items` runs the actor AND returns results in one API call
- Returns up to 3 candidate profiles — the Code node always takes the first result
- The `harvestapi` actor does not require LinkedIn cookies, making it more stable

---

### 9. Code: Extract Manager + Build Context
**Type:** `n8n-nodes-base.code` v2
**Mode:** `runOnceForEachItem` (processes each job separately)

Combines three data sources into a single context object for the LLM:

| Data Source | How Accessed | Fields Used |
|-------------|-------------|-------------|
| Apify profiles (current item) | `$json` | firstName, lastName, headline, profileUrl |
| Job data (from Parse Selection) | `$('Parse Selection').item.json` | title, company, jobUrl, description |
| Form submission | `$('Form Trigger').first().json` | Your Background & Pitch |

**Output per item:**
```json
{
  "jobTitle": "Senior Product Manager",
  "company": "Google",
  "jobUrl": "https://linkedin.com/jobs/...",
  "jobDescription": "We are looking for...",
  "managerName": "Sarah Johnson",
  "managerTitle": "Senior Technical Recruiter",
  "managerLinkedIn": "https://linkedin.com/in/sarahjohnson",
  "personalPitch": "I have 7 years of product experience..."
}
```

**Fallback values:** If no manager is found, `managerName` defaults to `"Hiring Manager"` and `managerTitle` to `"Recruiter"`.

---

### 10. LLM Chain
| Property | Value |
|----------|-------|
| **Type** | `@n8n/n8n-nodes-langchain.chainLlm` |
| **Version** | 1.9 |

**Prompt template** (assembled from `$json` fields):
```
You are an expert career coach writing a personalized cold outreach email.

Job: {jobTitle} at {company}
Job URL: {jobUrl}
Job Description (excerpt): {jobDescription}

Recipient: {managerName} ({managerTitle})
LinkedIn: {managerLinkedIn}

Candidate background: {personalPitch}

Write a short personalized outreach email (under 150 words).
Tone: professional but warm.
Reference the specific role and one thing about the company.
End with a clear CTA for a 15-minute call.
Output ONLY the email body text, no subject line, no explanation.
```

**Output field:** `text` — the generated email body

---

### 11. OpenAI Chat Model
| Property | Value |
|----------|-------|
| **Type** | `@n8n/n8n-nodes-langchain.lmChatOpenAi` |
| **Version** | 1.3 |
| **Model** | `gpt-4o-mini` |
| **Responses API** | `false` |
| **Connection** | `ai_languageModel` port on LLM Chain |

---

### 12. Gmail: Create Draft
| Property | Value |
|----------|-------|
| **Type** | `n8n-nodes-base.gmail` |
| **Version** | 2.2 |
| **Resource** | `draft` |
| **Operation** | `create` |
| **Subject** | `Reaching out — {jobTitle} at {company}` |
| **Email Type** | `text` |
| **Body** | `={{ $json.text }}` (LLM output) |

**Notes:**
- Drafts are saved to the Gmail account connected via OAuth2 credential
- Subject pulls data from the `Extract Manager + Build Context` node using: `$('Extract Manager + Build Context').item.json.jobTitle`
- The user can open the draft, add the recipient's email address, edit the body, and send

---

## Prerequisites

| Requirement | Details |
|-------------|---------|
| n8n instance | Self-hosted or cloud |
| Apify account | Free tier available at [apify.com](https://apify.com) |
| Apify API token | Apify Dashboard → Settings → Integrations → API Token |
| OpenAI API key | For GPT-4o-mini personalization |
| Gmail OAuth2 credential | For sending the job list email + saving drafts |

---

## Setup Instructions

### Step 1 — Add Apify API token
In all three HTTP Request nodes (`Run Apify LinkedIn Jobs`, `Fetch Job Results`, `Find Recruiter`), replace the `Authorization` header value:
```
Bearer YOUR_APIFY_TOKEN
```
with:
```
Bearer apify_api_xxxxxxxxxxxxxxxx
```

### Step 2 — Update n8n URL for the selection button
In the `Email Job List` (Gmail send) node, find the message body expression and update:
```
http://localhost:5678
```
to your actual n8n URL (e.g., `https://n8n.yourdomain.com`).

> If you're running locally and accessing n8n from the same machine, `http://localhost:5678` is fine.

### Step 3 — Add credentials
| Node | Credential Type |
|------|----------------|
| `Email Job List` | Gmail OAuth2 |
| `Create Gmail Draft` | Gmail OAuth2 (same credential) |
| `OpenAI Chat Model` | OpenAI API |

### Step 4 — Activate the workflow
Toggle to **Active**. The workflow starts when someone submits the form.

### Step 5 — Get the form URL
Click the `Form Trigger` node → **"Open form"** — share or bookmark this URL.

---

## Usage Walkthrough

### 1. Fill the form
Open the form URL and provide:
- **Email:** Where to receive the job results
- **Job Title:** e.g., "Senior Software Engineer" or "Marketing Manager"
- **Location:** e.g., "Remote" or "London"
- **Industry:** e.g., "E-commerce" (optional, but improves search relevance)
- **Your Background & Pitch:** e.g., "I'm a full-stack engineer with 6 years of experience in React and Node.js, with two successful SaaS products. I'm passionate about developer tooling and building impactful products."

### 2. Wait for the email (~2–3 minutes)
The form immediately shows "Your job search is processing!" while n8n:
- Runs the Apify LinkedIn scraper (~60–120 seconds)
- Formats the results
- Sends you the email

### 3. Review jobs and click the button
Open the email. You'll see a table of up to 10 LinkedIn job listings. Click **"Select Your Jobs →"** to open the selection form.

### 4. Enter your job numbers
In the selection form, you'll see the job table again. Type the numbers of the jobs you want to pursue, separated by commas:
```
1, 3, 7
```
Submit the form.

### 5. Wait for drafts (~2–4 minutes per job)
For each job you selected, n8n:
- Searches for a recruiter at that company
- Generates a personalized email
- Saves it as a Gmail Draft

### 6. Review and send your drafts
Open Gmail → **Drafts**. You'll find one draft per selected job:
- Subject: `Reaching out — {Job Title} at {Company}`
- Body: GPT-written personalized outreach email

**Before sending:**
1. Add the recruiter's email address in the **To** field (sourced from LinkedIn, not auto-filled)
2. Read and personalize the body further if needed
3. Send

---

## Finding Recruiter Email Addresses

The workflow finds the LinkedIn profile of the recruiter but **does not automatically extract email addresses** (LinkedIn doesn't publish these publicly). To find contact details:

1. Visit the recruiter's LinkedIn profile URL (included in the draft context)
2. Check if they have a contact info section with email
3. Use email finding tools like Hunter.io, Apollo.io, or LinkedIn Sales Navigator
4. Check the company's careers page for recruiter contact info

---

## Customization

### Target a different persona (e.g., hiring manager instead of recruiter)
In the `Find Recruiter` HTTP node, update the `searchQuery`:
```json
// Current: finds recruiters
"searchQuery": "Recruiter OR \"Talent Acquisition\" OR HR {{ company }}"

// Change to: finds the likely direct manager
"searchQuery": "VP Engineering OR Engineering Manager OR \"Head of Product\" {{ company }}"
```

### Change email tone or length
Update the LLM prompt in the `LLM Chain` node. Key phrases to adjust:
- `"under 150 words"` — change for longer/shorter emails
- `"professional but warm"` — change to "formal and concise" or "casual and direct"
- `"15-minute call"` — change to "30-minute intro call" or "coffee chat"

### Add your name to the prompt
In the Form Trigger, add a "Your Name" text field. Then update the LLM prompt to include:
```
Sign the email as: {{ $('Form Trigger').first().json['Your Name'] }}
```

### Search more jobs
In the `Run Apify LinkedIn Jobs` node, increase `maxItems` from `10` to `25` or `50`. Note: larger numbers take longer and cost more Apify compute credits.

### Add date/recency filter
In the Apify actor input, add a `publishedAt` or `postedAt` filter (check the bebity actor documentation for supported parameters):
```json
{
  "keywords": "...",
  "publishedAt": "r86400"  // Last 24 hours (actor-specific syntax)
}
```

### Use a different LLM
Replace the `OpenAI Chat Model` sub-node with:
- `lmChatAnthropic` (Claude) — often writes more natural-sounding emails
- `lmChatOllama` (local Llama/Mistral) — free, private, runs locally

---

## Cost Estimate

| Component | Per Workflow Run | Notes |
|-----------|-----------------|-------|
| Apify — LinkedIn Jobs | ~$0.05–0.15 | Depends on number of results and proxy usage |
| Apify — Recruiter Search | ~$0.05 × N jobs selected | N = number of selected jobs |
| OpenAI GPT-4o-mini | ~$0.001 × N jobs | ~500 tokens per email |
| Gmail API | Free | Included in Google account |

**Example:** If you select 5 jobs, expect approximately $0.50–$1.00 per workflow run.

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| No email received after form submission | Check Gmail credential; check spam folder; verify n8n is running |
| "Select Your Jobs" button returns 404 | Update `http://localhost:5678` in the email node to your actual n8n URL |
| Apify actor returns 0 jobs | Try a more generic job title; check that the Apify actor is still active at `apify.com/bebity/linkedin-jobs-scraper` |
| Apify actor times out (>120s) | Reduce `maxItems` to 5; or implement polling (see Advanced section below) |
| Recruiter not found | `harvestapi~linkedin-profile-search` returned no results for that company — the draft will use "Hiring Manager" as a placeholder |
| LLM Chain produces empty output | Check OpenAI credential; verify `$json.input` in the LLM Chain prompt is resolving correctly |
| Gmail Draft has no subject | The subject expression references `$('Extract Manager + Build Context').item.json` — check that node ran successfully |
| Selection form link expired | The Wait node has a 24-hour timeout. Re-run the workflow from the beginning |

---

## Advanced: Adding Polling for Slow Apify Runs

If Apify consistently times out (actors taking >120 seconds), replace nodes 2–3 with a polling loop:

```
[HTTP: Start Apify Run — no waitForFinish]
        ↓ (returns runId immediately)
[Wait: 30 seconds]
        ↓
[HTTP: Check Run Status — GET /runs/{runId}]
        ↓
[IF: status == "SUCCEEDED"]
    YES → [HTTP: Fetch Dataset]
    NO  → loop back to Wait node
```

This requires an `IF` node, a `Wait` node, and a loopback connection from IF's "false" output back to the Wait node. n8n supports this pattern natively.

---

## Security Considerations

- **Apify API token** — treat as a secret. Do not share the workflow JSON publicly with the token hardcoded. Use n8n's credential store for all API keys
- **LinkedIn scraping** — use of LinkedIn data via scrapers may be subject to LinkedIn's Terms of Service. Use responsibly and at low volumes
- **Gmail OAuth2** — the credential grants read/write access to your Gmail. Ensure your n8n instance is secured with authentication enabled
- **Form is public** — anyone with the form URL can trigger a run and incur Apify costs. Consider adding `authentication: basicAuth` to the Form Trigger if sharing widely

---

## Known Limitations

- **No email address auto-fill** — recruiters' email addresses are not available from public LinkedIn data; must be found manually
- **LinkedIn data availability** — some jobs or profiles may be behind LinkedIn login walls that the Apify actor cannot access
- **Apify actor dependency** — if `bebity~linkedin-jobs-scraper` or `harvestapi~linkedin-profile-search` are discontinued, the workflow breaks. Check Apify Store for alternatives
- **Single recruiter per job** — the workflow picks the first recruiter returned. There may be better contacts at the company
- **Apify free tier limits** — approximately 5 USD/month in free compute. Heavy usage requires a paid Apify plan
