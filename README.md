# Ask your website data in Google Sheets: GA4 + Search Console AI agent for n8n

Type a question in a Google Sheet. A minute or two later, the answer appears beside it, with the numbers it came from.

*"Which source lost the most traffic last week?"*
*"What is our Google ranking for our brand name?"*
*"Why are there no leads?"*

## Two jobs, one workflow

| When | What starts it | What you get |
|---|---|---|
| Any time | A new question in the Sheet | The answer beside your question |
| Every Monday, 10 AM | The clock | A full weekly report from GA4 **and** Search Console, saved in the Sheet and emailed to you |

Both use the same GA4, Search Console and AI steps.

## What it does

| Part | Job |
|---|---|
| 1. Question in | Checks the sheet every minute and picks up new questions |
| 2. GA4 website traffic | Gets last week and the week before, without team and test visits |
| 3. Google Search Console | Gets clicks, impressions, keywords, pages and rankings |
| 4. AI answer | Turns the data into numbered facts, then Gemini writes the answer from those facts only |
| 5. Answer out | Writes the answer beside your question. On Mondays, saves and emails the report |

Every figure in an answer should carry a fact number such as `[E12]`. When the data can't answer a question, the agent is told to say so instead of guessing.

## What you need

- n8n, running on your computer or a server
- A GA4 property and a Search Console property you can open
- A Google Cloud project with these APIs switched on: Google Analytics Data API, Google Search Console API, Google Sheets API, Gmail API
- A Gemini API key from Google AI Studio
- A Google Sheet

## Set it up

### Step 1. Make the sheet

1. Create a Google Sheet with two tabs named exactly **Questions** and **Summary**.
2. Import `questions-tab.csv` into **Questions** and `summary-tab.csv` into **Summary**. They only hold the column headings.

Keep the tab names and headings as they are. The workflow looks for them by name.

### Step 2. Put your own details in the file

Open `ga4-gsc-ai-agent-n8n.json` in a text editor and use Find and Replace on each of these:

| Find | Replace with |
|---|---|
| `YOUR_GA4_PROPERTY_ID` | The number in GA4 under Admin > Property details |
| `YOUR_SEARCH_CONSOLE_SITE` | Your property, written for a web address. `https://www.yoursite.com/` becomes `https%3A%2F%2Fwww.yoursite.com%2F`. A domain property becomes `sc-domain%3Ayoursite.com` |
| `www.example.com` | Your live website's hostname, exactly as GA4 shows it |
| `YOUR_GOOGLE_SHEET_ID` | The long code in your sheet's link, between `/d/` and `/edit` |
| `YOUR_EMAIL` | Where the Monday report should go |
| `YOUR_BRAND` | Your brand name in small letters, so brand searches are counted separately |

Save the file on your computer. **Don't upload your filled-in copy anywhere public.**

### Step 3. Import it into n8n

1. Create a new workflow.
2. Open the menu at the top right and choose **Import from File**.
3. Pick your edited file. If n8n asks "Importing this from an AI tool?", click **Skip**.
4. **Set the timezone.** Open the menu at the top right, choose **Settings**, pick your timezone and save. n8n doesn't carry it over when you import. If you miss this, Monday's report runs at the wrong hour and the week can start on the wrong day.

### Step 4. Connect your accounts

Boxes with a red triangle still need an account. Open each one and choose or create the credential.

| Nodes | Credential in n8n |
|---|---|
| The three GA4 nodes | Google Analytics OAuth2 |
| The four GSC nodes | Google OAuth2 API, with the scope `https://www.googleapis.com/auth/webmasters.readonly` |
| The four Google Sheets nodes | Google Service Account. Share your sheet with the service account's email as Editor |
| Gemini main and Gemini backup | Google Gemini API key |
| Email weekly report | Gmail OAuth2 |

If the Gemini model names in the file are no longer offered, pick a current one in both Gemini nodes.

### Step 5. Test it before you publish

1. Type a question in column A of the **Questions** tab and press Enter.
2. In n8n, click the arrow beside **Execute** and choose **Every minute**. Choosing **Every Monday** saves and emails a real report.
3. Column B shows *Thinking...* and then the answer.
4. Compare the numbers with GA4 and Search Console yourself.

Publish the workflow once the answers match. If you only want questions and answers, deactivate **Every Monday** first.

## Good to know

- **Weeks only.** It compares the last full week, Monday to Sunday, with the week before. It can't answer about today or a whole month.
- **Ask again.** Clear the answer in column B and it answers again. Do the same if it stays on *Thinking...* for more than five minutes.
- **Three at a time.** It takes up to three questions per run, and up to 500 characters per question.
- **Search Console is late.** Its data can take two or three days to arrive, so Sunday may be missing on a Monday morning.
- **Team visits.** It removes visits from Office files and localhost, and campaigns with "test" or "validation" in the name. Campaigns named "AB test" stay in. Staff who type your address directly still count as visitors. Change the rules in **List visits to remove**.
- **Don't rename nodes on their own.** The code finds other nodes by name. If you rename one, change it in the code too.
- **It has to be running.** If n8n is on your laptop, nothing happens while the laptop is off.
- **AI makes mistakes.** Check important numbers before you share them.

## Your data

Your questions and a summary of your GA4 and Search Console data are sent to Google's Gemini API. On the free tier, Google may use that content to improve its products. Read the current Gemini API terms, and get your company's approval before you use it with company data.

This repository holds no passwords, API keys, account IDs or real website data.
