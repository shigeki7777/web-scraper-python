> **ARCHIVED** — this repository is a historical case-study project and is no longer actively maintained. SaSame's current work is the [SaSame MCP Factory](https://srl-sasame.com) (see [sasame-mcp-observatory](https://github.com/shigeki7777/sasame-mcp-observatory)).

# Web scraping → structured data — case study

**Problem.** A website has data you need — products, listings, prices, contacts — but offers no export or API.

**Solution.** A scraper that crawls the pages, extracts **typed, deduped records**, and writes clean JSON/CSV ready to load into your database or spreadsheet. Static HTML uses requests + BeautifulSoup; JS-rendered sites swap in Playwright with the same output schema.

**Verified run (live crawl):**
```
scraped 60 records from 3 pages
price £12.84–£57.31  ·  avg £35.00  ·  ratings 1–5: {15, 8, 13, 10, 14}
sample: {"title":"A Light in the Attic","price_gbp":51.77,"rating":3,"in_stock":true}
```

**Why it sells:** clean, typed, deduped output you can use immediately — with polite crawling and resilience to layout changes. *(Demo target: books.toscrape.com, a public scraping sandbox.)* **Delivered in under a day.**
