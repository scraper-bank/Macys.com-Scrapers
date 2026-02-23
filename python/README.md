# Macys Scrapers - Python

[![Python](https://img.shields.io/badge/Python-3.7+-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](../LICENSE)
[![ScrapeOps](https://img.shields.io/badge/ScrapeOps-Integrated-orange.svg)](https://scrapeops.io)

Efficient Python-based web scrapers for Macys.com using BeautifulSoup, Playwright, and Selenium to extract product data, search results, and category listings.

This repository provides a comprehensive suite of Python scrapers designed to extract high-quality data from Macys.com. Utilizing industry-standard frameworks like BeautifulSoup for speed and Playwright or Selenium for JavaScript-heavy interactions, these tools allow you to programmatically collect product details, pricing, and availability at scale.

## 📊 What Data You Can Scrape

These Python scrapers extract data from Macys.com:

- **Product Data**: Detailed information from individual product pages, including titles, prices, descriptions, ratings, and specifications.
- **Product Search**: Extracts lists of products from search result pages based on specific keywords.
- **Product Category**: Scrapes all products within a specific department or category hierarchy.

## 📁 Scraper Structure

Each scraper type in the Macys repository follows this structure:

```
{framework}/
├── product_data/
│   ├── scraper/
│   │   └── macys_scraper_product_v1.py
│   ├── example/
│   │   └── product.json
│   └── README.md
├── product_search/
│   ├── scraper/
│   │   └── macys_scraper_product_search_v1.py
│   ├── example/
│   │   └── product_search.json
│   └── README.md
├── product_category/
│   ├── scraper/
│   │   └── macys_scraper_product_category_v1.py
│   ├── example/
│   │   └── product_category.json
│   └── README.md
├── reviews/          # Coming soon
└── sellers/          # Coming soon
```

Each scraper directory contains:
- `scraper/` - Implementation files
- `example/` - Sample JSON output files
- `README.md` - Detailed documentation for that scraper

## 🚀 Features

- **Multiple Framework Support**: BeautifulSoup, Playwright, Selenium
- **Production-Ready**: Battle-tested scrapers with error handling and retry logic
- **Anti-Bot Protection**: Optional ScrapeOps support that may help with proxy rotation and request optimization
- **Comprehensive Data Extraction**: Product data, search results, and category listings
- **JSONL Output Format**: Efficient, line-by-line JSON output for easy processing
- **Well-Documented**: Detailed READMEs for each scraper with examples and troubleshooting
- **Active Maintenance**: Regular updates to handle Macys's changing HTML structure

## 📋 Requirements

- **Python**: Python 3.7 or higher
- **pip**: pip
- **ScrapeOps API Key**: Free tier available at [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)
- **Virtual Environment** (recommended): For dependency isolation

## 🎯 Quick Start

1. **Choose a framework** based on your needs (see comparison below)
2. **Navigate to the framework directory** and follow its README for setup
3. **Get your ScrapeOps API key** from [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)

For framework-specific setup and usage, see:
- [BeautifulSoup](./BeautifulSoup/README.md)
- [Playwright](./playwright/README.md)
- [Selenium](./selenium/README.md)

## 📚 Supported Frameworks

| Framework | Type | Best For | Performance | Complexity | JavaScript Support |
|-----------|------|----------|-------------|------------|-------------------|
| BeautifulSoup | HTTP Library | Fast, static data extraction | Very Fast | Easy | No |
| Playwright | Browser | Modern web apps, SPAs | Fast (Async) | Medium | Yes |
| Selenium | Browser | Legacy automation, testing | Slow | Medium | Yes |

### Framework Documentation

- **BeautifulSoup**: [README](./BeautifulSoup/README.md) | [Official Docs](https://www.crummy.com/software/BeautifulSoup/bs4/doc/)
- **Playwright**: [README](./playwright/README.md) | [Official Docs](https://playwright.dev/)
- **Selenium**: [README](./selenium/README.md) | [Official Docs](https://www.selenium.dev/documentation/)

## 🛡️ Anti-Bot Protection

All scrapers can integrate with **ScrapeOps** to help handle Macys's anti-bot measures:

- **Proxy Rotation**: May help distribute requests across multiple IP addresses
- **Request Header Optimization**: May optimize headers to reduce detection
- **Rate Limiting Management**: Built-in rate limiting and retry logic

**Note**: Anti-bot measures vary by site and may change over time. CAPTCHA challenges may occur and cannot be guaranteed to be resolved automatically. Using proxies and browser automation can help reduce blocking, but effectiveness depends on the target site's specific anti-bot measures.

**Free Tier Available**: ScrapeOps offers a generous free tier perfect for testing and small-scale scraping.

Get your API key at [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)

## 📦 Output Format

All scrapers output data in **JSONL format** (one JSON object per line):

- **Efficient**: Each line is a complete JSON object
- **Streamable**: Process line-by-line without loading entire file
- **Database-Friendly**: Easy to import into databases
- **Large Dataset Support**: Handles millions of records efficiently

Example output file: `macys_com_product_page_scraper_data_20260114_120000.jsonl`

## 🤔 Choosing the Right Framework

Choosing the right framework depends on your specific requirements for speed and the complexity of the Macys site structure:

- **Use BeautifulSoup** when you need maximum speed and the data is available in the initial HTML source. It is the most resource-efficient method and ideal for large-scale crawling of static pages.
- **Use Playwright** for the best balance of performance and capability. It handles JavaScript-rendered content (like dynamic pricing or reviews) much better than BeautifulSoup and is generally faster and more reliable than Selenium.
- **Use Selenium** if you have existing Selenium infrastructure or require specific browser automation features not yet available in newer frameworks.
- **Performance vs. Complexity**: BeautifulSoup is easy to learn but limited to static content. Browser-based tools (Playwright/Selenium) can scrape anything a user sees but require more CPU/Memory and handle anti-bot challenges differently.

## ⚠️ Common Issues & Solutions

- **Installation Problems**: Ensure you are using a virtual environment. For Playwright, remember to run `playwright install` to download the required browser binaries.
- **Dependency Conflicts**: If you encounter version mismatches, try creating a fresh `venv` and installing requirements using `pip install -r requirements.txt`.
- **Anti-bot Blocking**: Macys uses sophisticated bot detection. If you receive 403 Forbidden errors, integrate the ScrapeOps Proxy SDK and rotate your User-Agents.
- **Selector Changes**: E-commerce sites update their UI frequently. If a scraper stops returning data, check if the CSS selectors or XPaths in the `scraper/` file need updating.
- **Performance Issues**: Browser automation is resource-intensive. If your system slows down, reduce the number of concurrent browser contexts or switch to BeautifulSoup for non-JS pages.
- **Timeout Challenges**: Large category pages may take time to load. Increase the wait times or use "wait for selector" methods in Playwright/Selenium.

## 🔗 Alternative Implementations

This repository also provides Node.js implementations:

- [Node.js Scrapers](../node/README.md)

## 📖 Best Practices

1. **Use Virtual Environments**: Isolate dependencies per project
2. **Respect Rate Limits**: Use appropriate delays and concurrency settings
3. **Monitor ScrapeOps Usage**: Track your API usage in the ScrapeOps dashboard
4. **Handle Errors Gracefully**: Implement proper error handling and logging
5. **Validate URLs**: Ensure URLs are valid Macys pages before scraping
6. **Update Selectors Regularly**: Macys may change HTML structure
7. **Test Regularly**: Test scrapers regularly to catch breaking changes early
8. **Handle Missing Data**: Some products may not have all fields; handle null values appropriately
9. **Browser Management**: For browser automation, ensure proper cleanup and resource management
10. **Use JSONL Format**: Efficient for large datasets and streaming processing

## 📚 Resources & Documentation

### Framework Documentation
- **BeautifulSoup**: [https://www.crummy.com/software/BeautifulSoup/bs4/doc/](https://www.crummy.com/software/BeautifulSoup/bs4/doc/)
- **Playwright**: [https://playwright.dev/](https://playwright.dev/)
- **Selenium**: [https://www.selenium.dev/documentation/](https://www.selenium.dev/documentation/)

### External Resources
- **ScrapeOps Documentation**: [https://scrapeops.io/docs/intro/](https://scrapeops.io/docs/intro/)
- **Python Documentation**: https://docs.python.org/3/

### Project Resources
- **Root README**: [../README.md](../README.md) - Overview of all implementations
- **Framework READMEs**: See individual framework directories for specific guides
- **Scraper READMEs**: See individual scraper directories for detailed documentation

## ⚖️ License

This scraper is provided as-is for educational and commercial use. Please ensure compliance with Macys's Terms of Service and robots.txt when using these scrapers.

See [LICENSE](../LICENSE) for full license details.

## ⚠️ Disclaimer

This software is provided for educational and commercial purposes. Users are responsible for ensuring their use complies with:

- Macys's Terms of Service
- Macys's robots.txt
- Applicable laws and regulations
- Rate limiting and respectful scraping practices

The authors and contributors are not responsible for any misuse of this software.