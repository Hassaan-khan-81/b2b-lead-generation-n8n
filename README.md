<div align="center">

# 🚀 B2B Lead Generation System

### Fully Automated Lead Prospecting with n8n + AI Scoring

[![n8n](https://img.shields.io/badge/n8n-Workflow-FF6D5A?style=for-the-badge&logo=n8n&logoColor=white)](https://n8n.io)
[![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4o-412991?style=for-the-badge&logo=openai&logoColor=white)](https://openai.com)
[![Apify](https://img.shields.io/badge/Apify-Scraping-00C896?style=for-the-badge)](https://apify.com)
[![Google Sheets](https://img.shields.io/badge/Google%20Sheets-Output-34A853?style=for-the-badge&logo=googlesheets&logoColor=white)](https://sheets.google.com)

**Generate 25–200 qualified B2B leads in under 10 minutes. Fully automated. AI-scored. 10x cheaper than traditional tools.**

[View Workflow JSON →](workflow/b2b-lead-generation-v2.json)

</div>

---

## 💡 The Problem: B2B Lead Generation Is Broken

Every B2B company faces the same brutal reality:

| Pain Point | Industry Stat |
|---|---|
| 🔍 **Finding quality leads** | 42–58% of marketers say it's their #1 struggle |
| 💸 **Cost per lead** | Average CPL is **$40–$300** per lead |
| 🏢 **In-house SDR teams** | Cost **$250K–$500K+/year** in salary + tools |
| ⏱️ **Manual prospecting** | Sales reps spend **65% of time NOT selling** |
| 📉 **Low conversion** | Up to **79% of leads never convert** to sales |
| 🐌 **Slow follow-up** | **41% of marketers** struggle with timely response |
| 🔄 **Tool fragmentation** | Need 5–8 separate tools just for prospecting |

### What companies typically spend:

```
Traditional Lead Gen Stack:
├── LinkedIn Sales Navigator    $99/mo
├── Apollo.io / ZoomInfo        $49–$499/mo
├── Hunter.io (email finder)    $49/mo
├── PhantomBuster (scraping)    $69/mo
├── Lead scoring tool           $99/mo
├── Google Sheets (manual)      Free but TIME is the cost
└── VA for data entry           $500–$2000/mo
────────────────────────────────
TOTAL: $865–$3,215/month + hours of manual work
```

---

## ⚡ Our Solution: One Workflow That Does It All

This n8n workflow replaces the entire stack above with **31 automated nodes** that run end-to-end:

```
Our Stack:
├── n8n (self-hosted)           Free
├── Apify (pay-per-use)         ~$5/run for 50 leads
├── OpenAI API (GPT-4o)         ~$0.50/run for scoring
└── Google Sheets               Free
────────────────────────────────
TOTAL: ~$5.50 per run (vs $865–$3,215/month)
```

### 🏆 What Makes This Different

| Feature | Traditional Tools | Our Workflow |
|---|---|---|
| **Cost** | $865–$3,215/mo | **~$5.50/run** |
| **Setup time** | Days/weeks | **Import & go** |
| **Data sources** | Single source | **Google Maps + Search + Website scraping** |
| **Contact enrichment** | Extra tool needed | **Built-in (emails, phones, socials)** |
| **AI lead scoring** | Separate tool ($99/mo) | **Built-in GPT-4o scoring** |
| **Deduplication** | Manual | **Automatic domain-based** |
| **Social profiles** | LinkedIn only | **LinkedIn + Twitter + Facebook + Instagram** |
| **Real-time alerts** | Basic | **Instant email for HOT leads** |
| **Ownership** | Vendor lock-in | **You own everything** |

---

## 🏗️ Architecture & Data Flow

```
┌─────────────────────────────────────────────────────────────────────┐
│                    B2B LEAD GENERATION SYSTEM v2                    │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌──────────┐    ┌───────────┐    ┌──────────────────┐             │
│  │  Web Form │───▶│ Set Search │───▶│ Google Maps      │──┐         │
│  │  Trigger  │    │ Variables │    │ Scraper (Apify)  │  │         │
│  └──────────┘    └───────────┘    └──────────────────┘  │         │
│                        │          ┌──────────────────┐  ├──▶ Merge │
│                        └─────────▶│ Google Search    │──┘         │
│                                   │ Scraper (Apify)  │             │
│                                   └──────────────────┘             │
│                                          │                         │
│                                          ▼                         │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐         │
│  │ Remove       │◀───│  Normalize   │◀───│ Merge All    │         │
│  │ Duplicates   │    │  Lead Data   │    │ Results      │         │
│  └──────┬───────┘    └──────────────┘    └──────────────┘         │
│         │                                                          │
│         ▼                                                          │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐         │
│  │ Process in   │───▶│ Build URLs   │───▶│ Start Contact│         │
│  │ Batches (15) │    │ (JavaScript) │    │ Scraper      │         │
│  └──────────────┘    └──────────────┘    └──────┬───────┘         │
│                                                  │                 │
│                                    ┌─────────────▼──────┐         │
│                                    │  Polling Loop       │         │
│                                    │  (Check Status →    │         │
│                                    │   Wait 10s → Retry) │         │
│                                    └─────────┬──────────┘         │
│                                              │                     │
│         ┌────────────────────────────────────▼──────┐             │
│         │              Contact Enrichment            │             │
│         │  ┌──────────────┐    ┌──────────────────┐ │             │
│         │  │ Get Contact  │───▶│ Merge Scraped    │ │             │
│         │  │ Results      │    │ Contacts         │ │             │
│         │  └──────────────┘    └────────┬─────────┘ │             │
│         └───────────────────────────────┼───────────┘             │
│                                         │                          │
│         ┌───────────────────────────────▼───────────┐             │
│         │              AI Lead Scoring               │             │
│         │  ┌──────────────┐    ┌──────────────────┐ │             │
│         │  │ GPT-4o Agent │───▶│ Parse AI         │ │             │
│         │  │ (Score 0-100)│    │ Response         │ │             │
│         │  └──────────────┘    └────────┬─────────┘ │             │
│         └───────────────────────────────┼───────────┘             │
│                                         │                          │
│         ┌───────────────────────────────▼───────────┐             │
│         │                 Output                     │             │
│         │  ┌──────────┐  ┌─────────┐  ┌──────────┐ │             │
│         │  │ Set Final │─▶│ Google  │─▶│Loop Back │ │             │
│         │  │ Fields    │  │ Sheets  │  │          │ │             │
│         │  └──────────┘  └────┬────┘  └──────────┘ │             │
│         │                     │                      │             │
│         │              ┌──────┴───────┐              │             │
│         │              ▼              ▼              │             │
│         │     ┌──────────────┐ ┌────────────┐       │             │
│         │     │ Filter HOT   │ │ Aggregate  │       │             │
│         │     │ → Email Alert│ │ → Summary  │       │             │
│         │     └──────────────┘ │ → Email    │       │             │
│         │                      └────────────┘       │             │
│         └───────────────────────────────────────────┘             │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 📋 All 31 Nodes — What Each One Does

### 🟢 Stage 1: Input & Configuration (2 nodes)

| # | Node Name | Type | Purpose |
|---|---|---|---|
| 1 | **Lead Search Form** | Form Trigger | Web form where user enters Industry, Location, Keywords, Max Leads (25/50/100/200), and their email for notifications |
| 2 | **Set Search Variables** | Set | Extracts form fields into clean variables: `searchQuery`, `location`, `industry`, `maxLeads`, `alertEmail` |

### 🔵 Stage 2: Multi-Source Scraping (6 nodes)

| # | Node Name | Type | Purpose |
|---|---|---|---|
| 3 | **Start Google Maps Scraper** | HTTP Request → Apify | Launches Apify's Google Places crawler with the search query. Scrapes business names, addresses, phones, emails, ratings, reviews. Gets `maxLeads/2` results |
| 4 | **Wait for Maps** | Wait | Pauses 60 seconds for the Maps scraper to complete |
| 5 | **Get Maps Results** | HTTP Request → Apify | Fetches the completed dataset from the Maps scraper run |
| 6 | **Start Google Search Scraper** | HTTP Request → Apify | Launches Apify's Google Search scraper in parallel. Searches for `{industry} companies in {location}`. Gets `maxLeads/2` results |
| 7 | **Wait for Search** | Wait | Pauses 45 seconds for the Search scraper to complete |
| 8 | **Get Search Results** | HTTP Request → Apify | Fetches the completed dataset from the Search scraper run |

### 🟡 Stage 3: Data Processing (3 nodes)

| # | Node Name | Type | Purpose |
|---|---|---|---|
| 9 | **Merge All Results** | Merge | Combines Google Maps + Google Search results into a single stream |
| 10 | **Normalize Lead Data** | Code (JS) | Standardizes data from both sources. Extracts emails (handles arrays/strings), phones (multiple formats), domains. Handles edge cases like missing fields |
| 11 | **Remove Duplicates** | Remove Duplicates | Deduplicates leads by domain name to prevent processing the same company twice |

### 🟣 Stage 4: Contact Enrichment (8 nodes)

| # | Node Name | Type | Purpose |
|---|---|---|---|
| 12 | **Process in Batches** | Split in Batches | Splits leads into batches of 15 to avoid overwhelming the scraper |
| 13 | **Code in JavaScript** | Code (JS) | Builds an array of `startUrls` from lead websites for the contact scraper |
| 14 | **Start Contact Scraper** | HTTP Request → Apify | Launches Apify Cheerio scraper that visits each website and extracts: LinkedIn, Facebook, Twitter/X, Instagram links, email addresses (mailto:), phone numbers (tel:) |
| 15 | **No Operation** | NoOp | Timing buffer node for the polling loop |
| 16 | **Check Apify Status** | HTTP Request → Apify | Polls the Apify actor run status (SUCCEEDED/FAILED/RUNNING) |
| 17 | **If** | Conditional | Routes flow: if done → get results, if still running → wait and retry |
| 18 | **Wait 10s** | Wait | Pauses 10 seconds before re-checking scraper status |
| 19 | **Get Contact Results** | HTTP Request → Apify | Fetches the enriched contact data once scraping is complete |

### 🔴 Stage 5: Data Merging & Scoring (3 nodes)

| # | Node Name | Type | Purpose |
|---|---|---|---|
| 20 | **Merge Scraped Contacts** | Code (JS) | The powerhouse node: matches scraped contacts to original leads by domain, merges emails/phones/socials, calculates a Data Completeness score (0-100%), filters spam emails while keeping valid B2B ones (`info@`, `contact@`, etc.) |
| 21 | **AI Lead Scoring** | AI Agent | Uses GPT-4o to analyze each lead's data quality, business signals (rating, reviews), and intent signals. Outputs a score (0-100) and priority (HOT/WARM/COLD) |
| 22 | **OpenAI GPT-4o** | LLM Model | The language model powering the AI Agent. Temperature set to 0.3 for consistent scoring, max 500 tokens |

### 🟠 Stage 6: Output & Notifications (9 nodes)

| # | Node Name | Type | Purpose |
|---|---|---|---|
| 23 | **Parse AI Response** | Code (JS) | Extracts structured JSON from GPT-4o's response. Handles markdown wrapping, malformed JSON, and fallback scoring |
| 24 | **Set Final Fields** | Set | Generates unique Lead IDs (`LEAD-20260212-0001`), formats dates, maps all 22 fields for Google Sheets |
| 25 | **Save to Google Sheets** | Google Sheets | Appends each lead with all 22 columns: Lead ID, Date, Source, Priority, Score, Company, Website, Email, All Emails, Phone, Other Phones, Address, Rating, Reviews, Category, LinkedIn, Twitter, Facebook, Instagram, Intent Signal, AI Reasoning, Data Completeness % |
| 26 | **Loop Back** | NoOp | Returns to Process in Batches for the next batch |
| 27 | **Filter HOT Leads** | Filter | Filters leads where priority = "HOT" |
| 28 | **Send email1** | Email (SMTP) | Sends instant email alert for each HOT lead with full details |
| 29 | **Aggregate All Leads** | Aggregate | Collects all processed leads for the summary report |
| 30 | **Generate Summary** | Code (JS) | Calculates totals (HOT/WARM/COLD counts), average score, email/phone coverage, top 5 leads |
| 31 | **Send email** | Email (SMTP) | Sends HTML summary report with complete stats to the user's email |

---

## 📊 Output: 22 Data Points Per Lead

Every lead captured in Google Sheets includes:

| Column | Description | Example |
|---|---|---|
| Lead ID | Unique identifier | `LEAD-20260212-0001` |
| Date Found | Discovery date | `2026-02-12` |
| Source | google_maps or google_search | `google_maps` |
| Priority | AI-assigned tier | `HOT` |
| Score | AI quality score | `85` |
| Company Name | Business name | `Acme Real Estate Ltd` |
| Website | Company URL | `https://acme-realestate.com` |
| Email | Primary email | `info@acme-realestate.com` |
| All Emails | All found emails | `info@, john@, sales@` |
| Phone | Primary phone | `+44 20 7946 0958` |
| Other Phones | Additional phones | `+44 7911 123456` |
| Address | Physical address | `123 High Street, London` |
| Rating | Google rating | `4.7` |
| Reviews | Review count | `142` |
| Category | Business category | `Real estate agency` |
| LinkedIn | Company LinkedIn | `linkedin.com/company/acme` |
| Twitter | Twitter/X profile | `twitter.com/acme_realestate` |
| Facebook | Facebook page | `facebook.com/acmerealestate` |
| Instagram | Instagram profile | `instagram.com/acme.realestate` |
| Intent Signal | AI buying signal | `Strong web presence, active reviews` |
| AI Reasoning | Scoring explanation | `Complete contact data, 4.7 rating...` |
| Data Completeness % | Data quality score | `85%` |

---

## 🚀 Quick Start

### Prerequisites

- **n8n** (self-hosted or cloud) — [Install Guide](https://docs.n8n.io/hosting/)
- **Apify Account** — [Sign up](https://apify.com) (free tier: $5/month credit)
- **OpenAI API Key** — [Get key](https://platform.openai.com/api-keys)
- **Google Sheets** — OAuth2 connection
- **SMTP Email** — Gmail App Password or any SMTP server

### Installation

1. **Download** the workflow file: [`workflow/b2b-lead-generation-v2.json`](workflow/b2b-lead-generation-v2.json)

2. **Import** into n8n:
   - Open n8n → Workflows → Import from File
   - Select `b2b-lead-generation-v2.json`

3. **Configure Credentials** (5 required):

   | Credential | Where to Set | Notes |
   |---|---|---|
   | Apify API Key | HTTP Header Auth → `Authorization: Bearer YOUR_KEY` | Used for all 5 Apify HTTP Request nodes |
   | OpenAI API Key | OpenAI GPT-4o node → Credentials | For AI lead scoring |
   | Google Sheets OAuth2 | Save to Google Sheets node → Credentials | Connect your Google account |
   | SMTP | Send email nodes → Credentials | Gmail: use App Passwords |

4. **Create Google Sheet** with these column headers:
   ```
   Lead ID | Date Found | Source | Priority | Score | Company Name | Website | 
   Email | All Emails | Phone | Other Phones | Address | Rating | Reviews | 
   Category | LinkedIn | Twitter | Facebook | Instagram | Intent Signal | 
   AI Reasoning | Data Completeness %
   ```

5. **Update** the Save to Google Sheets node with your Sheet ID

6. **Activate** the workflow and open the form URL to start generating leads!

### Example Run

```
Input:
  Industry: "real estate"
  Location: "Dubai"
  Max Leads: 25

Output (in ~8 minutes):
  ✅ 25 leads scraped from Google Maps + Search
  ✅ Contact info enriched (emails, phones, socials)
  ✅ Each lead scored by GPT-4o (0-100)
  ✅ 8 HOT leads → instant email alerts sent
  ✅ 12 WARM leads → saved for follow-up
  ✅ 5 COLD leads → saved for nurturing
  ✅ Summary report emailed
  ✅ All data in Google Sheets
```

---

## 💰 Cost Breakdown Per Run

| Service | Usage | Estimated Cost |
|---|---|---|
| Apify — Google Maps | ~25 places scraped | ~$1.50 |
| Apify — Google Search | ~3 pages scraped | ~$0.50 |
| Apify — Cheerio Scraper | ~25 websites visited | ~$2.50 |
| OpenAI GPT-4o | ~25 leads × 500 tokens | ~$0.50 |
| **Total per run** | | **~$5.00** |
| **Cost per lead** | | **~$0.20** |

> Compare: Industry average is **$40–$300 per lead**. This system delivers leads at **$0.20 each** — that's **200x to 1,500x cheaper**.

---

## ⚠️ Important Notes

- **Credentials are NOT included** in the workflow JSON — you must configure your own API keys
- **Google Sheets** requires OAuth2 re-authentication if the token expires
- **Apify free tier** gives $5/month — enough for ~1 full run
- **Rate limits**: The batch size of 15 and 10s polling intervals are tuned to avoid API throttling
- **GDPR / Privacy**: Ensure compliance with local regulations when scraping public business data

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

<div align="center">

**Built with ❤️ using [n8n](https://n8n.io) — the workflow automation platform**

⭐ Star this repo if you found it useful!

</div>
