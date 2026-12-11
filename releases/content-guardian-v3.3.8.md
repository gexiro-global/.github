# Content Guardian Free v3.3.8 — Release Notes (Suite Status: Free v3.3.8 / Pro v3.3.7)

**Publisher:** Gexiro Global Enterprises Ltd (`@gexiro`, Gibraltar)  
**Free Edition Version:** `3.3.8` (`GPL-2.0-or-later`, `$0`)  
**Pro Edition Version:** `3.3.7` (Commercial `Ed25519`-signed build)  
**Compatibility:** WordPress `6.2 – 7.2` | PHP `7.4 – 8.4`  
**Open-Source Repository & Exposure CLI:** [gexiro-global/content-guardian-wp](https://github.com/gexiro-global/content-guardian-wp)  
**GitHub Release v3.3.8 ZIP (`SHA-256: b74ee2bfdf3ec2860e069534fd360b98e9c7ebf6a9529cf2e1cdbc2439d9f40c`):** [v3.3.8 Release](https://github.com/gexiro-global/content-guardian-wp/releases/tag/v3.3.8)  
**Direct Edge ZIP:** [https://gexiro.com/content-guardian/content-guardian-free-latest.zip?v=3.3.8](https://gexiro.com/content-guardian/content-guardian-free-latest.zip?v=3.3.8)  
**WordPress.org Plugin Directory:** [https://wordpress.org/plugins/gexiro-content-protection/](https://wordpress.org/plugins/gexiro-content-protection/) *(live on WordPress.org SVN r3861139, Tested up to WP 7.2)*  
**Product Page, Pro Checkout & Live WP-Admin Sandbox:** [https://gexiro.com/en/products/content-guardian-pro](https://gexiro.com/en/products/content-guardian-pro)

---

## Key Highlights in Free v3.3.8

- **Opt-In EU AI Act TDM & Crawler Controls:** Added opt-in W3C `TDM-Reservation: 1` frontend HTTP header toggle and opt-in virtual `/robots.txt` rules for top 6 AI training crawlers (keeping Google Search and Bing untouched).
- **Form & Editor Compatibility:** Preserved `<select>` controls, descendants inside `contenteditable="true"`, and right-click context menus inside editable fields.
- **Active vs. Passive Statistics Separation:** Separated Active Browser Blocks from passive AI/REST/CLI probes (`created_at` aligned with WordPress site time, added `is_404()` guard, split `cli_scraper_probe` from `ai_bot_probe`, added `Amazonbot`, `Meta-ExternalAgent`, `OAI-SearchBot`, `Applebot`, `Cohere-ai`, `YouBot`, `Diffbot`).
- **Admin Locale & Uninstall Hygiene:** Default admin locale override switched from `en_US` to `auto`, zero-post sites handled cleanly, and expanded `uninstall.php` option cleanup.
- **Localized Free Online Diagnostic Suite (`EN`, `DE`, `PL`):**
  - Full 4-Surface Exposure Check: [EN](https://gexiro.com/en/tools/wordpress-exposure-check) · [DE](https://gexiro.com/de/tools/wordpress-exposure-check) · [PL](https://gexiro.com/pl/tools/wordpress-exposure-check)
  - WooCommerce Catalog Scraping Check: [EN](https://gexiro.com/en/tools/woocommerce-scraping-check) · [DE](https://gexiro.com/de/tools/woocommerce-scraping-check) · [PL](https://gexiro.com/pl/tools/woocommerce-scraping-check)
  - AI Crawler & `robots.txt` Opt-Out Check: [EN](https://gexiro.com/en/tools/ai-crawler-robots-check) · [DE](https://gexiro.com/de/tools/ai-crawler-robots-check) · [PL](https://gexiro.com/pl/tools/ai-crawler-robots-check)
  - WordPress RSS Feed Leak Check: [EN](https://gexiro.com/en/tools/wordpress-rss-leak-check) · [DE](https://gexiro.com/de/tools/wordpress-rss-leak-check) · [PL](https://gexiro.com/pl/tools/wordpress-rss-leak-check)

---

## Editions & Pricing

- **Free Edition (`v3.3.8`, `GPL-2.0-or-later`, `$0`):** [GitHub Release v3.3.8](https://github.com/gexiro-global/content-guardian-wp/releases/tag/v3.3.8) · [Direct ZIP](https://gexiro.com/content-guardian/content-guardian-free-latest.zip?v=3.3.8) · [WordPress.org Directory](https://wordpress.org/plugins/gexiro-content-protection/)
- **Content Guardian Pro (`v3.3.7`, `LAUNCH25` -25% first year):** `PRO Personal` (`$29.25/yr`, `1` site), `PRO Business` (`$59.25/yr`, `5` sites), `PRO Agency` (`$111.75/yr`, `25` sites) -> [gexiro.com/en/products/content-guardian-pro](https://gexiro.com/en/products/content-guardian-pro)

---

© Gexiro Global Enterprises Ltd (Gibraltar) • `support@gexiro.com`
