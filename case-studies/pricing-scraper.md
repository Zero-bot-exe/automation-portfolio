# Case Study 2: Competitive Pricing Intelligence Scraper

**Client:** E-commerce boutique (anonymized)
**Problem:** Manual price checking of 12 competitor sites, 200+ SKUs, taking 15+ hours/week. Competitors changed prices daily, and the client was consistently 2 days behind.
**Solution:** Automated web scraper that:
- Crawls 12 competitor product pages daily via rotating residential proxies
- Extracts price, stock status, and promo badges
- Compares against client's pricing tiers and flags opportunities (match, undercut, premium)
- Outputs a clean Google Sheets-compatible CSV with "Action" column

**Tech:** Python (requests + BeautifulSoup, Playwright for JS-heavy sites), anti-detection with random user-agent rotation + 2-6s delays
**Result:** Time spent: 0 (fully automated). Client repriced within 2 hours of competitor changes. Gross margin improved 3% in first month from data-driven pricing.
**Result:** 3% gross margin improvement in first month.
