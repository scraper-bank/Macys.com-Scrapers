# Macys Product Category Scraper - Playwright (Python)

This powerful Python-based scraper is designed to extract comprehensive product listing data from Macys category pages using the Playwright framework. It efficiently captures product details, pagination metadata, and category hierarchies, utilizing ScrapeOps residential proxies to navigate anti-bot protections seamlessly.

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

- **appliedFilters (array)**: List of currently active filters on the category page.
- **bannerImage (string/null)**: URL of the category header banner if available.
- **breadcrumbs (array)**: Navigation path leading to the current category.
- **categoryId (string)**: Unique internal identifier for the Macys category.
- **categoryName (string)**: Human-readable name of the category.
- **categoryUrl (string)**: The full canonical URL of the category.
- **description (string)**: SEO or marketing description text for the category.
- **pagination (object)**: Includes current page, total results, and next/previous page URLs.
- **products (array)**: Detailed list of products including name, price, brand, rating, and availability.
- **subcategories (array)**: Related or nested sub-categories for further navigation.

## Quick Start

### Prerequisites

- Python 3.7 or higher
- pip package manager (for Python) or npm (for Node.js)

### Installation

1. Install required dependencies:

```bash
pip install playwright beautifulsoup4
```

2. Get your ScrapeOps API key from [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)

3. Update the API key in the scraper:

```python
API_KEY = "YOUR-API-KEY"
```

### Running the Scraper

1. Navigate to the scraper directory:

```bash
cd python/playwright/product_category
```

2. Edit the URLs in `scraper/macys_scraper_product_category_v1.py`:

```python
# In macys_scraper_product_category_v1.py
url = "https://www.macys.com/shop/home/home-decor/window-treatments?id=198072"
```

3. Run the scraper:

```bash
python macys_scraper_product_category_v1.py
```

The scraper will generate a timestamped JSONL file (e.g., `Macys_com_product_category_page_scraper_data_20260114_120000.jsonl`) containing all extracted data.

### Example Output

See `example-data/product_category.json` for a sample of the extracted data structure.

## Supported URLs

The scraper supports the following URL patterns:

- `https://www.macys.com/shop/home/home-decor/window-treatments?id=198072`
- `https://www.macys.com/shop/category-slug?id=12345`

Example URL: `https://www.macys.com/shop/home/home-decor/window-treatments?id=198072`

## Configuration

### Scraper Parameters

The scraper supports several configuration options. See the scraper code for available parameters.

### ScrapeOps Configuration

The scraper can use ScrapeOps for anti-bot protection and request optimization:

```python
# ScrapeOps proxy configuration
proxy_url = f"https://proxy.scrapeops.io/v1/?api_key={API_KEY}"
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
| `appliedFilters` | array | Array of active filter strings |
| `bannerImage` | null | URL string or null if no banner exists |
| `breadcrumbs` | array | Array of objects containing `name` and `url` |
| `categoryId` | string | The unique ID of the category |
| `categoryName` | string | The name of the category |
| `categoryUrl` | string | The full URL of the category |
| `description` | string | Marketing text for the page |
| `pagination` | object | Object containing nested fields like `totalResults` |
| `products` | array | Array of objects containing product details |
| `subcategories` | array | Array of objects for related categories |

### Field Descriptions

- **appliedFilters** (array): Contains a list of items currently filtering the results.
- **bannerImage** (null): Usually null unless a specific promotional banner is detected.
- **breadcrumbs** (array): Contains a list of object items representing the site hierarchy.
- **categoryId** (string): 198072 (Example ID).
- **categoryName** (string): Window Treatments & Blinds.
- **categoryUrl** (string): https://www.macys.com/shop/home/home-decor/window-treatments?id=198072.
- **description** (string): SEO text content found at the bottom or top of the page.
- **pagination** (object): Contains nested data such as `currentPage` and `totalPages`.
- **products** (array): Contains a list of object items, each representing a single product card.
- **subcategories** (array): Contains a list of object items for related shopping links.

### Field Details
The `products` array contains objects with: `productId`, `name`, `brand`, `price`, `preDiscountPrice`, `reviewCount`, and `rating`.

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

The scraper uses **Playwright** to launch a headless browser instance. It navigates to the specified Macys category URL and uses `playwright-stealth` to minimize detection. Once the page is loaded, it executes an extraction script that parses the DOM for structured product data, pagination links, and metadata. The data is then validated against a `ScrapedData` dataclass and passed through a `DataPipeline` which handles de-duplication before saving the results into a JSONL file.

## Error Handling & Troubleshooting

- **Timeout Errors**: If the page fails to load, increase the `timeout` parameter in the Playwright `goto` function.
- **Selector Changes**: If Macys updates their website layout, the extraction logic in `extract_data` may need to be updated with new CSS selectors.
- **Proxy Issues**: Ensure your ScrapeOps API key is active and has remaining credits.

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

This repository provides multiple implementations for scraping Macys Product Category pages:

### Python Implementations

- [BeautifulSoup - Product Category](./python/BeautifulSoup/product_category/README.md)
- [Selenium - Product Category](./python/selenium/product_category/README.md)

### Node.js Implementations

- [Cheerio - Product Category](./node/cheerio-axios/product_category/README.md)
- [Playwright - Product Category](./node/playwright/product_category/README.md)
- [Puppeteer - Product Category](./node/puppeteer/product_category/README.md)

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

The scraper supports concurrent requests. See the scraper code for configuration options.

**Recommendations:**
- Start with minimal concurrency for testing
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
- **Framework Documentation**: See framework-specific documentation
- **Example Output**: See `example-data/product_category.json` for sample data structure
- **Scraper Code**: See `scraper/macys_scraper_product_category_v1.py` for implementation details

## License

This scraper is provided as-is for educational and commercial use. Please ensure compliance with Macys's Terms of Service and robots.txt when using this scraper.