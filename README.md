# How to Scrape Naukrigulf: Gulf Job Postings with Salaries, Contract, Industry and Full Descriptions (Naukrigulf API)

> **Run it now, no code: [naukrigulf-jobs-scraper on the Apify Store](https://apify.com/bibian/naukrigulf-jobs-scraper)** &nbsp;|&nbsp; $0.0006 per job posting ($0.60 per 1,000) &nbsp;|&nbsp; no login, no proxy to set up

Naukrigulf scraper: job postings from the UAE, Saudi Arabia, Qatar, Kuwait, Oman and Bahrain with employer, salary, contract, industry and full text, as JSON, CSV or Excel, with no login. [Naukrigulf](https://www.naukrigulf.com) is the Gulf job board of Info Edge (the Naukri group), in English, and it listed about 41,000 postings on 22 November 2026 (40,997). The site shows them as a searchable list, not as a file you can download. This guide shows how to export them as a clean dataset instead of writing a scraper: one row per posting with the employer (or "confidential"), city and country, the experience asked in years, the monthly pay when the employer publishes it with its currency, the contract and the work model, the industry and the function, the nationality and education asked, the posting date and the full description in plain text. It uses a free-to-try Apify Actor, from the console or from code, with no login and nothing to configure.

Searches this page answers: Naukrigulf scraper, naukrigulf.com scraper, Naukrigulf API, Gulf job postings dataset, UAE job postings data, Saudi Arabia jobs dataset, Dubai salaries by role, how to scrape Naukrigulf, GCC job market data, monitor new Gulf jobs daily.

## What you get from the Naukrigulf scraper

- **The newest postings of the whole site.** With nothing typed in, the run reads the site newest first. Add keywords, a country or a city, the years of experience, a posting window, or paste a Naukrigulf search page with its filters (industry, function, salary band, nationality).
- **Pay as the employer entered it.** `salaryMin` and `salaryMax` are monthly amounts in the currency the employer chose (`AED`, `SAR`, `QAR`, `KWD`...), never converted. 17 of the 50 postings of the sample run carried one, all in `AED`. Nothing is estimated: a posting with no pay has `null`.
- **Contract and work model on the row.** `employmentType` (`full_time`, `part_time`, `contract`, `internship`) and `remote` (`onsite`, `remote`, `hybrid`) come from the site's own tags, read from each posting page (the `includeDetails` switch, on by default). Postings the site collects from other websites carry no such tag and stay `unknown`: 8 of the 10 postings of a Riyadh test run.
- **Industry, function, education and nationality asked.** `industry`, `functionalArea`, `education`, `nationalityWanted`, the experience as a label and as numbers, the skills the employer tagged, the benefits when listed, and the site's bullet summary of the job.
- **A daily watch that charges only for what is new.** Tick `onlyNew` and schedule the Actor: each run delivers, and bills, only the postings no earlier run of that search delivered, without even opening the ones it already knows.
- **No personal data.** The contact block of a posting (a recruiter's name, e-mail, phone) is never read; an employer named like a private person is left out; e-mail addresses, phone numbers and named contacts are removed from the texts.

Export the dataset as JSON, CSV or Excel, or read it through the Apify API. A real sample (five postings from a live run on 27 November 2026, 06:49 UTC, descriptions shortened to 300 characters, no personal data) is in [`sample-output.json`](sample-output.json).

## Output fields

The unified job fields (the same names as the other job scrapers in this series, following schema.org `JobPosting`) come first; the Naukrigulf fields come after them.

| Field | What it is |
|---|---|
| `id`, `sourceId`, `source` | Stable identifier (`naukrigulf:<posting number>`), the posting number, and `naukrigulf.com`; the same from one run to the next |
| `url`, `title` | The posting page on Naukrigulf (the link to cite) and the title as published |
| `companyName`, `confidentialCompany`, `companyUrl` | The employer, `null` with `true` when it is hidden ("Confidential Company") or named like a private person, and its page on Naukrigulf |
| `locationLabel`, `city`, `region`, `postalCode`, `country` | The place as the site shows it (`Dubai - United Arab Emirates (UAE)`), the first place it lists (`Dubai`), `null` and `null` (the site gives neither), and the ISO country (`AE`, `SA`, `QA`, `KW`, `OM`, `BH`, or `IQ`, `EG`... for the few postings elsewhere) |
| `remote` | `onsite`, `remote`, `hybrid` or `unknown`, from the site's own tag |
| `employmentType` | `full_time`, `part_time`, `contract`, `internship` or `unknown` |
| `salaryMin`, `salaryMax`, `salaryCurrency`, `salaryPeriod` | The published pay as numbers, the employer's currency (`AED`...) and `month`; `null` when there is none |
| `datePosted`, `validThrough` | The date the employer posted or last renewed the posting (ISO 8601, UTC); `validThrough` is `null`, the site publishes no expiry date |
| `experienceLevel`, `industry`, `skills` | The experience asked as the site words it (`4 - 9 years`), the employer's industry, and the skills the posting is tagged with |
| `places`, `functionalArea` | Every place the posting lists (`["Abu Dhabi", "Dubai"]`) and its function (`IT Software`) |
| `experienceMin`, `experienceMax`, `vacancies` | The experience bounds in years and the number of jobs the posting covers |
| `employerType`, `postingSource`, `isEasyApply` | `direct_employer` or `recruitment_agency`; how the site holds the posting (`POSTED`: written on Naukrigulf by the employer; `WEB`: collected from another website; other values, `TAG` for example, are the site's own codes); whether the site's quick apply is on |
| `benefits`, `education`, `nationalityWanted` | The benefits listed (mostly `null`), the education asked, and the nationalities the employer asks for (`Any Nationality`, `Indian`, `Any Arab National`...) |
| `highlights`, `candidateProfile`, `companyWebsite` | The site's bullet summary of the job, the candidate profile in plain text, and the employer's website |
| `searchUrl`, `scrapedAt` | The Naukrigulf page the posting came from when the run started from one (`null` for the form fields), and the extraction time |
| `description` | The posting as plain text, personal contact data removed; only with `includeDescriptions` on (default) |

`remote`, `employmentType`, `salaryMin`/`salaryMax`, `industry`, `functionalArea`, `benefits`, `education`, `nationalityWanted`, `candidateProfile` and `companyWebsite` come from the posting page itself: they are filled with `includeDetails` on (default), not without it.

Five real rows from the sample run:

| Title | Employer | Place | Contract | Work mode | Pay | Posted |
|---|---|---|---|---|---|---|
| Power Platform - Specialist Support | Techsource Solutions LLC | Dubai | full_time | onsite | AED 15,000-20,000 / month | 2026-11-27 |
| Marketing Executive / Social Media | ALRAMOOS TRADING CO. L.L.C | Abu Dhabi, Dubai | part_time | remote | AED 6,000-12,000 / month | 2026-11-26 |
| ServiceNow Developer | confidential | Abu Dhabi | contract | onsite | - | 2026-11-27 |
| Planning Engineer | Galadari Brothers Co. LLC | Sharjah | full_time | onsite | AED 10,000-12,000 / month | 2026-11-26 |
| Patient Admin Executive - UAEN | NMC GROUP SERVICES. | Abu Dhabi | full_time | onsite | - | 2026-11-27 |

## Use cases

- **Watch hiring in the Gulf.** Which employers, roles, cities and industries are hiring in Dubai, Abu Dhabi, Riyadh, Doha, Kuwait City, Muscat or Manama, day after day, with the contract and the work model on every posting.
- **Benchmark pay.** The postings that publish a pay give a minimum and a maximum monthly amount with its currency, as the employer entered it, so a salary study can sort and average them by role, city and years of experience. A minority of the postings publish one, see the notes below.
- **Study who is wanted.** `nationalityWanted`, `education` and the experience bounds come with each posting, for demand-by-profile counts.
- **Feed a job alert or an aggregator.** A stable `id`, the posting date, the Naukrigulf page (`url`) and the full text on every row, and `onlyNew` so each scheduled run only pays for fresh postings.
- **Copy a page from the site.** Run a search on naukrigulf.com (a keyword, a city, an industry, a posting date), copy the address bar into **Search URLs** and get exactly what the page lists, newest first.

## Input

| Field | What it does |
|---|---|
| `searchUrls` | Naukrigulf search pages: `naukrigulf.com/jobs-in-uae`, `naukrigulf.com/accountant-jobs-in-dubai`, with or without the site's filters in the address (`?freshness=7`, `experience`, `industryType`, `fa` for the function, `ctc` for the salary band, `nationalityCluster`). The site applies the filters written in the address; the sort order and the page number are ignored, the Actor reads newest first. A single posting, an employer page, the Arabic site or another site is refused. |
| `keywords` | A job title or skill (`accountant`, `site engineer`). Several keywords separated by commas match any of them, as on the site's own search bar. |
| `location` | A country or a city: `UAE`, `Saudi Arabia`, `Qatar`, `Kuwait`, `Oman`, `Bahrain`, `Dubai`, `Riyadh`, `Doha`... Several, separated by commas, match any of them. Empty means the whole site (the Gulf and a few neighbouring countries). |
| `experienceYears` | Keep the postings open to a candidate with this many years of experience, as the site's experience box does. Empty means any. |
| `postedWithin` | `any`, `1` (24 hours), `3`, `7`, `15` or `30` days: postings posted or renewed within that time. It applies to every search, pasted URLs included. |
| `sortBy` | `date` (newest first, the default) or `relevance` (the site's own order, best matches of your keywords first). `onlyNew` always reads newest first. |
| `maxItems` | The run stops once this many postings are saved (default 50, at most 45,000). The site serves at most 45,000 postings of any search. |
| `onlyNew` | For scheduled runs: skip postings an earlier run of this same search already delivered. The memory is a key-value store in your own Apify account. |
| `includeDetails` | Open every posting (one request per second) to add the pay, contract, work model, industry and function, benefits, education, nationality and the employer's website (default on). Off, the site serves 50 postings per request, about fifty times faster, with the title, employer, place, experience, skills, date and description only. |
| `includeDescriptions` | Add the full description as plain text (default on). It comes with the list, so it costs no request of its own. |

The fields make a search of their own when you fill them in; they do not narrow a pasted URL (except `postedWithin` and `experienceYears`). Leave everything empty to read the whole site, newest first.

Ready-to-copy inputs. The searches below were run on the Apify cloud on 28 November 2026 (00:42 UTC) with `maxItems` lowered to 10 and nothing else changed (`onlyNew` included). All three returned 10 postings, in 12, 7 and 13 seconds, for $0.0085 each at the free-plan price.

Site engineers in Riyadh with 5 years of experience (8 of the 10 postings were collected from other websites, so their contract and work model are `unknown`; one states its pay in Indian rupees, `INR`, as the employer chose):

```json
{
  "keywords": "site engineer",
  "location": "Riyadh",
  "experienceYears": 5,
  "maxItems": 100
}
```

A wider export: the last week of Saudi postings, listing fields only (no pay, contract or industry, so it is fast):

```json
{
  "location": "Saudi Arabia",
  "postedWithin": "7",
  "includeDetails": false,
  "maxItems": 1000
}
```

A daily watch on accountants and finance managers in the UAE, charged only for what is new (set it on a daily schedule; 200 is a safety cap):

```json
{
  "keywords": "accountant, finance manager",
  "location": "UAE",
  "postedWithin": "1",
  "onlyNew": true,
  "maxItems": 200
}
```

Exactly the postings of a Naukrigulf page (this is the pre-filled input of the Actor, and the run behind [`sample-output.json`](sample-output.json): 50 postings, 54 seconds):

```json
{
  "searchUrls": ["https://www.naukrigulf.com/jobs-in-uae"],
  "maxItems": 50
}
```

## Three ways to use it

### 1. Apify console, no code

1. Open [the Actor page](https://apify.com/bibian/naukrigulf-jobs-scraper) and click **Try for free** (a free Apify account is enough). The form is already filled with the page `naukrigulf.com/jobs-in-uae` and 50 postings; clear the search URL and the run reads the whole site, newest first.
2. Add keywords and a country or a city, years of experience or a posting window, or paste a Naukrigulf page address, then click **Start**.
3. When the run finishes, open the **Output** tab, then **Export** as CSV, Excel or JSON.
4. For a daily watch, open **Schedules**, create a daily schedule for the Actor, and tick **Only new results** with **Posted within** set to the last 24 hours in the input.

### 2. Apify API with JavaScript

Nothing to install: Node 18 or later has `fetch`.

```bash
export APIFY_TOKEN="your token from Apify console, Settings, Integrations"
node examples/run.js
```

```js
// Minimal example: run the naukrigulf-jobs-scraper Actor on the Apify API and print five job postings.
// Usage: APIFY_TOKEN=... node run.js   (Node 18 or later, no dependency: it uses the built-in fetch)
const token = process.env.APIFY_TOKEN;
if (!token) {
    console.error('Set the APIFY_TOKEN environment variable first.');
    process.exit(1);
}

const API = 'https://api.apify.com/v2';
const ACTOR = 'bibian~naukrigulf-jobs-scraper'; // the API writes owner~name
const headers = { Authorization: `Bearer ${token}`, 'Content-Type': 'application/json' };

// Accountants in Dubai. Five postings keep this test quick and cheap: raise maxItems for a real export.
const input = {
    keywords: 'accountant',
    location: 'Dubai',
    maxItems: 5,
};

async function api(path, options = {}) {
    const response = await fetch(`${API}${path}`, { headers, ...options });
    if (!response.ok) {
        throw new Error(`Apify API answered ${response.status} for ${path}: ${(await response.text()).slice(0, 200)}`);
    }
    return response.json();
}

async function main() {
    // 1024 MB is enough for this Actor and keeps the start fee low.
    let { data: run } = await api(`/acts/${ACTOR}/runs?memory=1024`, { method: 'POST', body: JSON.stringify(input) });
    console.log(`Run ${run.id} started`);

    // The API holds each of these requests for up to 60 seconds while the run is going.
    const finished = ['SUCCEEDED', 'FAILED', 'ABORTED', 'TIMED-OUT'];
    while (!finished.includes(run.status)) {
        ({ data: run } = await api(`/actor-runs/${run.id}?waitForFinish=60`));
    }
    if (run.status !== 'SUCCEEDED') {
        throw new Error(`Run ${run.id} ended with status ${run.status}`);
    }

    const jobs = await api(`/datasets/${run.defaultDatasetId}/items?clean=true&limit=5`);
    console.log(`${jobs.length} job postings`);
    for (const job of jobs) {
        const pay = job.salaryMin
            ? `${job.salaryMin}-${job.salaryMax ?? '?'} ${job.salaryCurrency}/${job.salaryPeriod}`
            : 'pay not stated';
        console.log(`${job.title} | ${job.companyName ?? 'confidential'} | ${job.locationLabel} | ${job.country} | ${job.employmentType} | ${pay} | ${job.datePosted?.slice(0, 10)}`);
    }
}

main().catch((error) => {
    console.error(error.message);
    process.exit(1);
});
```

The same file is [`examples/run.js`](examples/run.js). If you prefer a client library, the official `apify-client` package does the start and the wait in one call.

### 3. Apify API with Python

```bash
pip install requests
export APIFY_TOKEN="your token from Apify console, Settings, Integrations"
python examples/run.py
```

```python
"""Minimal example: run the naukrigulf-jobs-scraper Actor on the Apify API and print five job postings.

Usage: APIFY_TOKEN=... python run.py   (pip install requests)
"""
import os
import sys

import requests

token = os.environ.get("APIFY_TOKEN")
if not token:
    sys.exit("Set the APIFY_TOKEN environment variable first.")

API = "https://api.apify.com/v2"
ACTOR = "bibian~naukrigulf-jobs-scraper"  # the API writes owner~name
HEADERS = {"Authorization": f"Bearer {token}"}

# Job titles hold characters the Windows console code page cannot print: write UTF-8.
sys.stdout.reconfigure(encoding="utf-8")

# Accountants in Dubai. Five postings keep this test quick and cheap: raise maxItems for a real export.
run_input = {
    "keywords": "accountant",
    "location": "Dubai",
    "maxItems": 5,
}


def api(path, **kwargs):
    response = requests.request(headers=HEADERS, url=f"{API}{path}", timeout=90, **kwargs)
    response.raise_for_status()
    return response.json()


# 1024 MB is enough for this Actor and keeps the start fee low.
run = api(f"/acts/{ACTOR}/runs?memory=1024", method="POST", json=run_input)["data"]
print(f"Run {run['id']} started")

# The API holds each of these requests for up to 60 seconds while the run is going.
while run["status"] not in ("SUCCEEDED", "FAILED", "ABORTED", "TIMED-OUT"):
    run = api(f"/actor-runs/{run['id']}?waitForFinish=60", method="GET")["data"]
if run["status"] != "SUCCEEDED":
    sys.exit(f"Run {run['id']} ended with status {run['status']}")

jobs = api(f"/datasets/{run['defaultDatasetId']}/items?clean=true&limit=5", method="GET")
print(f"{len(jobs)} job postings")
for job in jobs:
    if job.get("salaryMin"):
        pay = f"{job['salaryMin']}-{job.get('salaryMax') or '?'} {job['salaryCurrency']}/{job['salaryPeriod']}"
    else:
        pay = "pay not stated"
    posted = (job.get("datePosted") or "")[:10]
    print(f"{job['title']} | {job.get('companyName') or 'confidential'} | {job.get('locationLabel')} | {job.get('country')} | {job.get('employmentType')} | {pay} | {posted}")
```

The same file is [`examples/run.py`](examples/run.py). Never put your token in the code: read it from the `APIFY_TOKEN` environment variable as above. On Windows, the file switches the console output to UTF-8, because some posting titles hold characters its default code page cannot print.

## Pricing

Pay per result: **$0.0006 per job posting** ($0.60 per 1,000 postings), plus a start fee of $0.0025 per GB of run memory, with no monthly subscription. These are the free-plan prices; paid Apify plans get lower ones (the Store page shows the lowest tier, from $0.48 per 1,000). A run that saves 100 postings costs about $0.06 plus the start fee. The Actor's default memory is 4 GB, which counts four start events ($0.01) when you start it from the console without changing it; the API examples above ask for 1 GB, one start event, and the test runs used 73 MB at most. Apify's free plan includes monthly credits, enough to try it. Prices are those the Apify API returned when this guide was written (28 November 2026); the [Store page](https://apify.com/bibian/naukrigulf-jobs-scraper) is the reference.

## Limits and honest notes

- **A large board.** About 41,000 postings on 22 November 2026. The site serves at most 45,000 postings of any one search, newest first, so a whole-site run fits; a country or keyword search always does.
- **Speed.** The pre-filled run (50 postings with pay, contract and industry) took 54 seconds on 27 November, one request per posting at one request per second. At that pace 1,000 postings take about 17 minutes with `includeDetails` on. With it off the site serves 50 postings per request: 10 Saudi postings took 7 seconds in the test above, and the Actor's own measure for the whole site is about 15 minutes.
- **Pay is a minority.** 17 of the 50 postings of the pre-filled UAE run (all in `AED`), 2 of the 10 UAE finance postings, 1 of the 10 Riyadh engineers. It is always a monthly amount in the currency the employer chose, never converted: the Riyadh test run holds a posting that states its pay in Indian rupees (`INR`, 77,300 to 132,500 a month). The amount the site also shows converted to dollars is not read.
- **`employmentType` and `remote` are the site's tags, not a reading of the text.** A posting the site collects from another website (`postingSource: WEB`) has no tag and stays `unknown` (8 of the 10 Riyadh engineers, 4 of the 10 UAE finance postings), unless its text says remote or hybrid in so many words. With `includeDetails` off they are `unknown` everywhere.
- **`datePosted` is the posted-or-renewed date.** A renewed posting keeps its `id` and moves to the top of the newest-first list, so `postedWithin` and the order follow the renewal date, not the first publication.
- **Several fields are empty by design.** `region` and `postalCode` are `null` (the site gives neither), `validThrough` is `null`, `benefits` is filled on 3 of the 50 postings of the sample run and `companyWebsite` on 5, and `companyUrl` is `null` on confidential employers.
- **Confidential employers.** 7 of the 50 postings of the sample run hide the employer: `companyName` is `null` and `confidentialCompany` is `true`. An employer named like a private person is treated the same way, on a best-effort test of the name alone (a common given name first, no organisation word).
- **Places.** `city` is the first place a posting lists; `places` keeps them all. The site writes governorates and regions where a city would stand (`Eastern Province`), as written.
- **Beyond the Gulf.** Without a location the whole site is read, and it carries a few postings in neighbouring countries (Iraq, Egypt, India...). `country` tells them apart; type a country in `location` to keep one.
- **Contact data is removed on a best-effort basis.** The site removes most e-mail addresses and phone numbers from its postings; the Actor removes what is left, with the sentence around it. The five rows of the sample were checked by hand and by pattern, and hold none.
- **Credit.** Naukrigulf is a site of Info Edge. The `url` field is the link to the posting on the site.
- **Polite by design.** At most one request per second, `Retry-After` respected, and the Actor stops at the last page the site announces.
- **A posting that disappears** between the list and its own page is skipped, with a warning in the log.
- This is an unofficial tool, not affiliated with Naukrigulf or Info Edge. Check the rules that apply to your use of the data, for example data protection law.

## FAQ

**Do I need an account, cookies or a proxy for Naukrigulf?**
No. The Actor reads publicly visible postings and picks its own proxy.

**Can I paste a search from the site?**
Yes: `naukrigulf.com/jobs-in-uae`, `naukrigulf.com/accountant-jobs-in-dubai`, or the same pages with filters in the address (`?freshness=7`). A single posting, an employer page and the Arabic site are refused with a message.

**How do I get only new postings every day?**
Set `postedWithin` to `1`, tick `onlyNew` and schedule the Actor daily. Each run reads newest first and delivers, and charges, only what no earlier run of the same search already delivered.

**Why is the salary empty?**
Most employers do not publish one, and the Actor reports what the posting states and nothing else. It is also empty when `includeDetails` is off.

**Why is `employmentType` or `remote` `unknown`?**
The site has no tag for postings it collects from other websites, and the tags are only read with `includeDetails` on.

**Why do I see postings outside the Gulf?**
Without a location the whole site is read, and it carries a few postings in neighbouring countries. Use `location` to keep one country.

**Can I get postings in Arabic?**
The Arabic site is not read. The postings carry the employer's text as written, in English mostly.

**Can I export to Excel or a database?**
Yes: JSON, CSV, Excel and XML downloads, the Apify API, or integrations such as Google Sheets, webhooks and Zapier.

## Related Actors

- [Shine.com Scraper: India Jobs, Salary & Skills](https://apify.com/bibian/shine-jobs-scraper): the Indian job board, salary in lakh per year as numbers, the same one-schema approach.
- [Foundit Scraper: Singapore, Malaysia & HK Jobs](https://apify.com/bibian/foundit-jobs-scraper): another large Asian job board, in the same one-schema approach.
- [Remote Jobs Worldwide · 8 Boards, One Schema](https://apify.com/bibian/remote-jobs-worldwide-scraper): remote postings from eight boards in one run.

## Feedback

Need another board, filter or field? Open an issue in the Issues tab of the Actor on Apify and say what you need: requests are read, and the most asked ones are built next.
