# Internal Linking Checker (n8n)

An n8n workflow that crawls a blog from its XML sitemap, maps the links between articles, flags articles that receive few or no links from other articles, and drafts new internal link suggestions with anchor text for human review.

Built by Alie Ranti as an SEO automation project.

<!-- Add a canvas screenshot at screenshots/workflow.png and show it here: ![Workflow canvas](screenshots/workflow.png) -->

## Why

Internal links help search engines and AI answer engines understand which pages matter and how topics connect. On content-heavy blogs, new articles often get published and never linked from the archive, while a few old guides collect most of the links. Checking this by hand across 100+ articles takes hours. This workflow does the first pass in about three minutes.

## What it does

0. Opens a simple web form where the user enters the sitemap URL, the blog path, the CSS selector of the article text and the maximum number of articles. Works on any site with a page-level sitemap.
1. Reads the site's `sitemap.xml` and keeps only blog article URLs.
2. Fetches each article politely (one request per second).
3. Extracts the title, the article body and every link inside the article text.
4. Builds a link map between articles and labels each one:
   - **Orphan**: no in-text links from any other article
   - **Weak**: 1 or 2 links from other articles
   - **OK**: 3 or more
5. Suggests up to 3 new links per article: if article A mentions the topic of article B but does not link to it, it proposes the anchor text and shows the surrounding sentence so a person can judge it.
6. Exports everything to a CSV that downloads in the user's browser when the run finishes.

## Workflow

| # | Node | Purpose |
|---|------|---------|
| 1 | n8n Form Trigger | Collect the sitemap URL, blog path, content selector and max articles |
| 2 | HTTP Request | Download the sitemap from the form's URL |
| 3 | XML | Convert the sitemap to JSON |
| 4 | Split Out | One item per URL |
| 5 | Filter | Keep URLs containing the blog path from the form |
| 6 | Limit | Cap the run size (form value, default 50) |
| 7 | HTTP Request | Fetch each article, batched at 1 request per second |
| 8 | HTML | Extract `h1`, article text and in-text links using the form's selector (default `.w-richtext`, the Webflow rich text class) |
| 9 | Code (JavaScript) | Work out the site domain from the sitemap URL, normalize links, build the link map, score articles, generate suggestions |
| 10 | Convert to File | Build the CSV report |
| 11 | n8n Form (ending) | Return the CSV to the user's browser |

### Form fields

| Field | Example | Notes |
|---|---|---|
| Sitemap URL | `https://www.example.com/sitemap.xml` | Must list pages directly. For WordPress sitemap indexes, enter the posts sitemap (e.g. `post-sitemap.xml` with Yoast) |
| Blog path | `/blog/` | Only URLs containing this text are analyzed |
| Article content selector | `.w-richtext` | The element that wraps the article text. Find it by right-clicking the article text, choosing Inspect, and reading the container's class |
| Max articles | `50` | Keeps runs short; about 1 second per article |

### How suggestions are chosen

- Topic phrases (2 and 3 words) are taken from each article's title, ignoring filler words and years.
- Phrases that appear in more than one title are skipped, because they cannot point to one specific article (for example, "product photography").
- Matches in ALL CAPS headings are skipped.
- Text that is already a link is skipped.
- Each phrase is suggested once per article, longer phrases first.

## Example result

A test run on a B2B AI imaging company's blog (126 articles):

| Finding | Result |
|---|---|
| Orphan articles (no in-text links from other articles) | 63 (50%) |
| Weak articles (1 or 2 links) | 38 (30%) |
| Articles linking to no other article | 60 (48%) |
| Articles with no internal links in the text at all | 39 (31%) |
| Link suggestions drafted | 353 across 125 articles |

Links were concentrated on a few older guides (the top three articles received 23, 18 and 16 links), while a frequently mentioned topic article received none. A manual spot-check suggests about two thirds of the drafted links are usable as written.

## Run it yourself

1. Install [Node.js](https://nodejs.org) (a version supported by n8n, for example v22 LTS).
2. Install and start n8n:
   ```
   npm install -g n8n
   n8n
   ```
3. Open `http://localhost:5678`, then **Import from file** and choose `internal-linking-checker.json`.
4. Open the form node and click **Test step**. A form opens in your browser.
5. Enter your sitemap URL, blog path and content selector. Start with Max articles = 10.
6. Submit. When the run finishes, the CSV report downloads.

## Limitations

- Counts only links inside the article text. Menus, footers, "related posts" widgets and links from non-blog pages are not included, so "Orphan" means "no in-text links from other articles", not "unreachable page".
- Suggestions use phrase matching, not meaning. Some phrases have more than one sense (for example "AI models" as machine learning models vs. virtual fashion models), so every suggestion needs a human review.
- Only reads public pages listed in the sitemap. Sitemap index files (sitemaps that list other sitemaps) are not supported yet.
- Runs locally: the form is available at `localhost` while n8n is running on your machine.

## Next steps

- Support sitemap index files.
- Write results to Google Sheets and run on a weekly schedule, alerting only when a new article goes live without internal links.
- Add an AI step that ranks suggestions by topical relevance and proposes natural anchor text.
- Combine with Search Console data to prioritize articles that already get impressions but rank on page 2.

## Files

- `internal-linking-checker.json`: the n8n workflow (import into n8n)
- `screenshots/`: workflow canvas and sample output
