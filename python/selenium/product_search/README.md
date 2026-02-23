# Macys Product Search Scraper - Selenium (Python)

The Macys Product Search Scraper is a powerful Python-based tool designed to extract comprehensive product listing data from Macys.com search result pages. Utilizing Selenium with undetected-chromedriver and ScrapeOps residential proxies, it efficiently bypasses anti-bot measures to collect product details, pricing, and availability. This scraper is ideal for competitive price monitoring, inventory tracking, and market research on one of the world's leading department store websites.

## Table of Contents

- [What This Scraper Extracts](#what-this-scraper-extracts)
- [Quick Start](#quick-start)
- [Supported URLs](#supported-urls)
- [Configuration](#configuration)
- [Output Schema](#output-schema)
- [Anti-Bot Protection](#anti-bot-protection)
- [How It Works](#how-it-works)
- [Error Handling & Troubleshooting](#error-handling--troubleshooting)
- [Alternative Implementations](#alternative-implementations)

## What This Scraper Extracts

- **breadcrumbs**: Navigation hierarchy (null in search results)
- **pagination**: Current page, total pages, and next/previous page URLs
- **products**: An array of product objects including:
    - **Product Name**: Full title of the item (string)
    - **Product ID**: Unique identifier (string)
    - **Brand**: Manufacturer or designer name (string)
    - **Price**: Current sale price (number)
    - **Pre-Discount Price**: Original MSRP or list price (number)
    - **Currency**: Currency code, e.g., "USD" (string)
    - **Availability**: Stock status (string)
    - **Aggregate Rating**: Average star rating and review count (object)
    - **Images**: Array of high-resolution image URLs and alt text (array)
    - **Seller**: Information about the merchant (object)
    - **URL**: Direct link to the product detail page (string)
- **searchMetadata**: Metadata regarding the search query and result count
- **recommendations**: Suggested alternative products
- **relatedSearches**: Common related search terms
- **sponsoredProducts**: List of promoted items appearing in results

## Quick Start

### Prerequisites

- Python 3.7 or higher
- pip package manager (for Python) or npm (for Node.js)

### Installation

1. Install required dependencies:

```bash
pip install selenium beautifulsoup4 undetected-chromedriver selenium-wire
```

2. Get your ScrapeOps API key from [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)

3. Update the API key in the scraper:

```python
API_KEY = "YOUR-API-KEY"
```

### Running the Scraper

1. Navigate to the scraper directory:

```bash
cd python/selenium/product_search
```

2. Edit the URLs in `scraper/macys_scraper_product_search_v1.py`:

```python
# In macys_scraper_product_search_v1.py
url = "https://www.macys.com/shop/featured/designer-handbags?ss=true"
```

3. Run the scraper:

```bash
python macys_scraper_product_search_v1.py
```

The scraper will generate a timestamped JSONL file (e.g., `Macys_com_product_search_page_scraper_data_20260114_120000.jsonl`) containing all extracted data.

### Example Output

See `example-data/product_search.json` for a sample of the extracted data structure.

## Supported URLs

The scraper supports the following URL patterns:

- `https://www.macys.com/shop/featured/{search-term}`
- `https://www.macys.com/shop/featured/designer-handbags?ss=true`
- `https://www.macys.com/shop/featured/{query}/Pageindex/{number}`

## Configuration

### Scraper Parameters

The scraper supports several configuration options. See the scraper code for available parameters.

### ScrapeOps Configuration

The scraper can use ScrapeOps for anti-bot protection and request optimization:

```python
# ScrapeOps proxy configuration
PROXY_CONFIG = {
    'proxy': {
        'http': f'http://scrapeops:{API_KEY}@residential-proxy.scrapeops.io:8181',
        'https': f'http://scrapeops:{API_KEY}@residential-proxy.scrapeops.io:8181',
        'no_proxy': 'localhost:127.0.0.1'
    }
}
```

**ScrapeOps Features:**
- Proxy rotation (may help reduce IP blocking)
- Request header optimization (can help reduce detection)
- Rate limiting management
- Note: CAPTCHA challenges may occur depending on site behavior and cannot be guaranteed to be resolved automatically

## Output Schema

The scraper outputs data in JSONL format (one JSON object per line). Each object contains:

| Field | Type | Description |
| :--- | :--- | :--- |
| `breadcrumbs` | null | null value |
| `pagination` | object | Object containing nested fields |
| `products` | array | Array of objects |
| `recommendations` | null | null value |
| `relatedSearches` | null | null value |
| `searchMetadata` | object | Object containing nested fields |
| `sponsoredProducts` | null | null value |

### Field Descriptions

- **breadcrumbs** (null): Usually empty on search result pages.
- **pagination** (object): Contains `currentPage`, `hasNextPage`, `nextPageUrl`, and `totalPages`.
- **products** (array): A collection of individual product entries found on the page.
- **recommendations** (null): Placeholder for suggested items if available.
- **relatedSearches** (null): Placeholder for similar search queries.
- **searchMetadata** (object): Contains the search query and execution context.
- **sponsoredProducts** (null): List of paid advertisement listings.

**Field Details:**
The `products` array contains objects with detailed attributes like `aggregateRating` (nested object with `ratingValue` and `reviewCount`), `images` (array of URL objects), and `seller` (object with name and URL).

## Anti-Bot Protection

This scraper can integrate with ScrapeOps to help handle Macys's anti-bot measures:

### Why ScrapeOps?

Macys may employ various anti-scraping measures including:
- Rate limiting and IP blocking
- Browser fingerprinting
- CAPTCHA challenges (may occur depending on site behavior)
- JavaScript rendering requirements
- Request pattern analysis

### ScrapeOps Integration

The scraper can use ScrapeOps proxy service which may provide:

1. **Proxy Rotation**: May help distribute requests across multiple IP addresses
2. **Request Optimization**: May optimize headers and request patterns to reduce detection
3. **Retry Logic**: Built-in retry mechanism with exponential backoff

**Note**: Anti-bot measures vary by site and may change over time. CAPTCHA challenges may occur and cannot be guaranteed to be resolved automatically. Using proxies and browser automation can help reduce blocking, but effectiveness depends on the target site's specific anti-bot measures.

### Getting Started with ScrapeOps

1. Sign up for a free account at [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)
2. Get your API key from the dashboard
3. Replace `YOUR-API-KEY` in the scraper code
4. The scraper can use ScrapeOps for requests (if configured)

**Free Tier**: ScrapeOps offers a generous free tier perfect for testing and small-scale scraping.

## How It Works

This scraper uses **Selenium** with the **undetected-chromedriver** patch to simulate a real user session, which is essential for bypassing modern bot detection systems that look for standard WebDriver signatures.

1.  **Initialization**: It sets up a thread-local Selenium instance configured with **selenium-wire** to route traffic through ScrapeOps Residential Proxies.
2.  **Navigation**: The scraper loads the Macys search URL and uses `WebDriverWait` to ensure elements are fully rendered via JavaScript.
3.  **Extraction**: It utilizes a combination of Selenium's `find_elements` and BeautifulSoup for parsing the DOM to locate product cards, prices, and metadata.
4.  **Data Processing**: Extracted data is structured using Python `dataclasses` to ensure schema consistency.
5.  **Persistence**: The `DataPipeline` class checks for duplicates and appends each result as a new line in a `.jsonl` file, ensuring data safety even if the process is interrupted.

## Error Handling & Troubleshooting

- **TimeoutErrors**: Occur when the page takes too long to load. Try increasing the `WebDriverWait` timeout or checking proxy connectivity.
- **NoSuchElementException**: Macys often updates its CSS classes. If extraction fails, inspect the page to see if selectors like `.product-card` have changed.
- **Rate Limiting**: If you receive 403 or 429 errors, ensure your ScrapeOps API key is active and consider reducing the number of concurrent threads.
- **StaleElementReferenceException**: Handled automatically by the scraper's retry logic when the DOM updates mid-extraction.

### Debugging

Enable detailed logging:

```python
# Enable debug logging
import logging
logging.basicConfig(level=logging.DEBUG)
```

This will show:
- Request URLs and responses
- Extraction steps
- Parsing errors
- Retry attempts

### Retry Logic

The scraper includes retry logic with configurable retry attempts and exponential backoff.

## Alternative Implementations

This repository provides multiple implementations for scraping Macys Product Search pages:

### Python Implementations

- [BeautifulSoup - Product Search](./python/BeautifulSoup/product_search/README.md)
- [Playwright - Product Search](./python/playwright/product_search/README.md)

### Node.js Implementations

- [Cheerio - Product Search](./node/cheerio-axios/product_search/README.md)
- [Playwright - Product Search](./node/playwright/product_search/README.md)
- [Puppeteer - Product Search](./node/puppeteer/product_search/README.md)

### Choosing the Right Implementation

**Use BeautifulSoup/Cheerio** when:
- You need fast, lightweight scraping
- JavaScript rendering is not required
- You want minimal dependencies
- You're scraping simple HTML pages

**Use Playwright** when:
- You need modern browser automation with excellent API
- You want built-in waiting and auto-waiting features
- You need cross-browser support (Chromium, Firefox, WebKit)
- You want reliable network interception

**Use Puppeteer** when:
- You only need Chromium/Chrome support
- You want a mature, stable API
- You need Chrome DevTools Protocol features
- You prefer a smaller dependency footprint

**Use Selenium** when:
- You need maximum browser compatibility
- You're working with legacy systems
- You need WebDriver standard compliance
- You want the most widely-used framework


## Performance Considerations

### Concurrency

The scraper supports concurrent requests using `ThreadPoolExecutor`. See the scraper code for configuration options.

**Recommendations:**
- Start with minimal concurrency (2-3 threads) for testing
- Gradually increase based on your ScrapeOps plan limits
- Monitor for rate limiting or blocking

### Output Format

Data is saved in JSONL format (one JSON object per line):
- Efficient for large datasets
- Easy to process line-by-line
- Can be imported into databases or data processing tools
- Each line is a complete, valid JSON object

### Memory Usage

The scraper processes data incrementally:
- Products are written to file immediately after extraction
- No need to load entire dataset into memory
- Suitable for scraping large pages

## Best Practices

1. **Respect Rate Limits**: Use appropriate delays and concurrency settings
2. **Monitor ScrapeOps Usage**: Track your API usage in the ScrapeOps dashboard
3. **Handle Errors Gracefully**: Implement proper error handling and logging
4. **Validate URLs**: Ensure URLs are valid Macys pages before scraping
5. **Update Selectors**: Macys may change HTML structure; update selectors as needed
6. **Test Regularly**: Test scrapers regularly to catch breaking changes early

## Support & Resources

- **ScrapeOps Documentation**: [https://scrapeops.io/docs/intro/](https://scrapeops.io/docs/intro/)
- **Framework Documentation**: [Selenium Documentation](https://www.selenium.dev/documentation/)
- **Example Output**: See `example-data/product_search.json` for sample data structure
- **Scraper Code**: See `scraper/macys_scraper_product_search_v1.py` for implementation details

## License

This scraper is provided as-is for educational and commercial use. Please ensure compliance with Macys's Terms of Service and robots.txt when using this scraper.