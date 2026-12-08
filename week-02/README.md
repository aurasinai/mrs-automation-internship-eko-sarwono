# Week 02 — AI Daily News Digest (Free Sources + Gemini)

MRS AI & Workflow Automation Internship · Task 02 · Built with **n8n**, **RSS**, **Hacker News API**, **Gemini**, **Telegram**, **Gmail**, **Google Sheets**

---

## 1. Explanation

### The problem
MRS posts about AI, so someone has to read AI news every day. That takes time, and the same story often shows up on several sites.

### The solution (5 lines)
1. Every morning at 07:00 (Asia/Karachi) a Schedule Trigger starts the workflow.
2. It reads 3 free RSS feeds (Hugging Face, Google AI, arXiv cs.AI) and the Hacker News search API at the same time.
3. It cleans every item into the same shape, keeps only the last 36 hours, removes duplicate links and keeps the newest 25.
4. Gemini picks the 5 most important stories and writes one simple sentence for each.
5. The digest goes to Telegram and Gmail, and one log row (`date`, `number of items`) is added to the **News Log** sheet. If there is no news, a short "no news today" message is sent instead.

### Flow diagram

![T02 AI News workflow in n8n](screenshots/flow.png)

*Left: collect (4 sources). Middle: clean and rank, then Gemini picks the top 5. Right: deliver to Gmail, Google Sheets and Telegram.*

---

## 2. Implementation

### Tools and accounts
| Tool | Used for |
|---|---|
| n8n (self-hosted) | Workflow `T02 AI News` |
| RSS feeds | Hugging Face Blog, Google AI Blog, arXiv cs.AI |
| Hacker News (Algolia API) | Latest AI stories, free, no API key |
| Google Gemini | Picks the top 5 stories and writes the summaries |
| Telegram Bot | Sends the digest to my chat |
| Gmail | Sends the same digest by email |
| Google Sheets | `News Log` sheet, one row per run |

Credentials used in n8n (stored inside n8n only — never in this repo): Google Gemini (PaLM) API, Telegram API, Gmail OAuth2, Google Sheets OAuth2.

### Each node and why it exists
| # | Node | Key settings | Why it is there |
|---|---|---|---|
| 1 | **Daily 07:00 (PKT)** (Schedule Trigger) | Every day at 07:00 · Workflow timezone `Asia/Karachi` | Starts the digest every morning. The workflow timezone decides what "07:00" means. |
| 2 | **RSS Hugging Face Blog / RSS Google AI Blog / RSS arXiv cs.AI** (RSS Read) | One node per feed URL · Settings → On Error: *Continue* | All three run in parallel from the trigger. *Continue* means one dead feed does not stop the whole run. |
| 3 | **Hacker News AI Search** (HTTP Request) | `GET https://hn.algolia.com/api/v1/search_by_date` · Query: `query=artificial intelligence`, `tags=story`, `hitsPerPage=15` · On Error: *Continue* | A fourth free source. The query parameters keep only AI stories (no comments, no other topics). |
| 4 | **Split HN Hits** (Split Out) | Field `hits` | The API returns one item with a `hits` list. This turns it into one item per story, like the RSS nodes. |
| 5 | **Merge All Sources** (Merge) | Mode: Append · 4 inputs | Joins all four branches into one list. |
| 6 | **Normalize and Keep Last 36h** (Code) | Creates `title`, `link`, `source`, `date` | Every source uses different field names. Source comes from `creator` or `author` (else `feed`); date from `isoDate`, `pubDate` or `created_at` (else now). Drops items with no title or link (this also removes error items from a broken feed) and keeps only the last 36 hours. If nothing is left, it returns one `{ empty: true }` marker so the "no news" path can still run. |
| 7 | **Remove Duplicate Links** (Remove Duplicates) | Compare field `link` | The same story can come from two sources; it should appear only once. |
| 8 | **Sort Newest First** (Sort) | `date`, descending | Fresh news first. |
| 9 | **Keep Top 25** (Limit) | Max 25 items | Keeps the prompt small: faster, cheaper, and Gemini stays focused. |
| 10 | **Aggregate Into One List** (Aggregate) | All item data → `data` | Gemini must see all stories at once to compare them. |
| 11 | **Any News Today?** (IF) | `{{ $json.data.filter(i => !i.empty).length }}` is greater than `0` | True → Gemini. False → "no news" message, so the workflow never fails silently. |
| 12 | **Gemini Pick Top 5** (Basic LLM Chain) + **Gemini Model** | Model `gemini-3-flash-preview` · Temperature `0.2` · Max tokens `8192` | One fixed step (read list → pick 5), so a simple LLM chain is enough; no agent or tools needed. Low temperature keeps it factual. |
| 13 | **Build Digest Message** / **No News Message** (Edit Fields) | `digest` = title line with today's date + text · `count` = number of items | Prepares one message for all channels and the count for the log. |
| 14 | **Send to Telegram** (Telegram › Send Message) | Parse mode off · Text cut at 4000 characters · On Error: *Continue* | Plain text so symbols in titles cannot break the message. Telegram's limit is 4096 characters. |
| 15 | **Send to Gmail** (Gmail › Send) | Email type: text · On Error: *Continue* | Same digest by email. |
| 16 | **Append to News Log** (Google Sheets › Append) | Sheet `News Log` · `date`, `number of items` · On Error: *Continue* | Shows that the workflow ran every day and how much news it found. |

Telegram, Gmail and Google Sheets each have *On Error = Continue*, so if one channel fails, the others still deliver.

### AI prompt (Gemini Pick Top 5)
```
You write a daily AI news digest for beginners.
From the JSON list below choose the 5 most important stories. For each give: number, title, one simple sentence, link.
Use ONLY items from the list. Do not invent links. If fewer than 5 items, use all.
Write plain text only (no Markdown, no bold, no asterisks). Keep the whole answer under 3000 characters.
Format each story like this:
1. Title
One simple sentence.
Link

List:
{{ JSON.stringify($json.data) }}
```

---

## 3. Documentation

### How to import and run
1. In n8n: **Workflows → Import from File** → choose [`workflow/T02_AI_News.json`](workflow/T02_AI_News.json).
2. Connect your own credentials: Google Gemini (PaLM) API, Telegram API, Gmail OAuth2, Google Sheets OAuth2.
3. In **Send to Telegram**, replace `YOUR_TELEGRAM_CHAT_ID` with your chat ID. In **Send to Gmail**, change the recipient to your own email.
4. Create a Google Sheet with a tab named `News Log` and headers `date` | `number of items`, then select it in **Append to News Log**.
5. Check **Workflow Settings → Timezone = Asia/Karachi**.
6. Click **Execute workflow** to test, then **Publish**.

### Test results
Test data: [`test-data/sample-items.json`](test-data/sample-items.json) (fake data only) and the expected message in [`test-data/expected-digest.txt`](test-data/expected-digest.txt).

| Test | How | Expected result | Result |
|---|---|---|---|
| Normal run | Execute workflow | Digest with 5 stories and working links in Telegram + Gmail, new row in News Log | ✅ Passed (08 Dec 2026) |
| One feed URL broken | Change one RSS URL to a wrong address, run | Error item is dropped by the Code node, digest still arrives | ✅ Passed (08 Dec 2026): Hugging Face feed returned 404, digest still arrived from the other sources |
| No new items | In the Code node change `36` to `0` hours, run, then change it back | Message says there is no new AI news today, no crash | ✅ Passed (08 Dec 2026): "There is no new AI news today" sent, log row with 0 items |
| Same story in two feeds | `test-data/sample-items.json` has the same link twice | Story appears once | ✅ Passed (sample data) |

### Issue I fixed
**The digest was cut off at story 5.**

- **Problem:** In my first test, the message stopped in the middle of story 5, and the last link was missing.
- **Cause:** Gemini 3 uses some tokens to "think" before it writes the answer. With a limit of 2048 tokens, there was not enough space left for the full digest.
- **Fix:** In the **Gemini Model** node, I changed *Maximum Number of Tokens* from 2048 to **8192**. The temperature stays at 0.2, so the answers stay factual.
- **Result:** The full digest now arrives in Telegram and Gmail, with all 5 stories and their links.

### Limits
- arXiv publishes many papers at once, so on some mornings most of the top 25 come from arXiv. A per-source limit would give a more balanced mix.
- Gemini's choice of "most important" is a judgment call; it can differ from what a human editor would pick.
- The digest is plain text; long titles make the message longer, and very long digests are cut at 4000 characters for Telegram.

---

## 4. Links
- LinkedIn post: https://lnkd.in/p/gHRepGSp
- Demo video: https://youtu.be/ZLeA7Dx59UM

---

**Security:** this folder contains no API keys, tokens or passwords. Credentials live only inside n8n, and the Telegram chat ID in the export is a placeholder.
