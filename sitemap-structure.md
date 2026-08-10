# Technical Walkthrough: sitemap.xml

This page documents the search engine indexing configuration, URL discovery structure, and SEO metadata line by line for the Gacha Deadlines Tracker.

## 📄 XML Declaration and Namespace (Lines 1-2)

Defines the file format and sitemap protocol version. Line 1 declares XML 1.0 compliance with UTF-8 character encoding. Required for all valid XML documents to ensure proper parsing across systems.

Line 2 opens root element for Sitemap Protocol 0.9. The xmlns attribute registers the official Google sitemaps namespace, validating against search engine standards.

## 🌐 Main URL Entry (Lines 3-10)

Single-page declaration for the site's homepage. Location Tag on Line 4 specifies absolute canonical URL that search engines should crawl. Value: https://genshinerebus.github.io/GachaDeadlines/

Last Modified Timestamp on Line 5 indicates when content last changed in ISO 8601 date format. Value: 2026-07-15. Helps crawlers prioritize recrawling frequency.

Change Frequency Hint on Line 6 suggests how often content updates. Value: daily. Options include: always, hourly, daily, weekly, monthly, yearly, never.

Priority Weight on Line 7 sets relative importance among site URLs. Value: 1.0 (highest priority). Range: 0.0 to 1.0.

Closing Tags on Lines 8-10 close url and urlset elements properly. Required for valid XML structure.

## 📊 Sitemap Architecture Summary

Protocol Version: Sitemap 0.9 - Official Google/Bing standard. Total URLs: 1 - Single-page application structure.

Canonical URL: GitHub Pages domain - Hosted on github.io. Update Frequency: Daily - Event data changes frequently.

Priority: 1.0 - Highest ranking signal.

## 📈 SEO Impact

XML Format - Machine-readable for crawler automation. Lastmod Tag - Signals freshness, improves crawl rate.

Priority 1.0 - Maximizes visibility in search index. Changefreq Daily - Encourages frequent re-indexing.

Absolute Path - Prevents canonical URL confusion.

## ⚠️ Edge Cases Handled

Single-page SPA - One URL entry covers entire site. GitHub Pages hosting - Uses canonical github.io domain.

Frequent content updates - Daily changefreq signals activity. New site launch - High priority accelerates initial indexing.

## 🔒 Critical Implementation Notes

Sitemap must be accessible at root level for automatic discovery. Submit sitemap via Google Search Console for faster indexing.

Update lastmod value whenever event data in script.js changes. Single-entry sitemap is valid with no minimum URL requirement.

UTF-8 encoding supports special characters in URLs.

## 📌 Maintenance Recommendations

Verify sitemap accessibility - Frequency: Weekly - Visit https://genshinerebus.github.io/GachaDeadlines/sitemap.xml

Update lastmod timestamp - Frequency: After each script.js edit - Change ISO date value to current day.

Submit to Search Console - Frequency: Once - Register at google.com/search/console.

Check indexing status - Frequency: Monthly - Use Sitemaps report in Search Console.