# Macys Product Category Scraper - Selenium (Python)

This professional-grade Python scraper is designed to extract comprehensive product listing data from Macys category pages using the Selenium framework. It features robust data extraction capabilities, including product details, pagination metadata, and category hierarchies, while utilizing ScrapeOps residential proxies to navigate anti-bot protections effectively.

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
- **bannerImage (string/null)**: URL of the category header or hero image.
- **breadcrumbs (array)**: Navigation path including names and URLs (e.g., Home > Home Decor).
- **categoryId (string)**: Unique identifier for the specific Macys category.
- **categoryName (string)**: The human-readable name of the category.
- **categoryUrl (string)**: The full web address of the scraped category.
- **description (string)**: SEO or marketing description of the category.
- **pagination (object)**: Details including `currentPage`, `nextPageUrl`, and `totalResults`.
- **products (array)**: Comprehensive list of product objects containing:
    - Product Name, Brand, and ID
    - Price and Pre-discount Price (number)
    - Rating and Review Count
    - Product URL and Image URL
    - Availability status
- **subcategories (array)**: Related or nested categories found on the page.

## Quick Start

### Prerequisites

- Python 3.7 or higher
- pip package manager (for Python) or npm (for Node.js)

### Installation

1. Install required dependencies:

```bash
pip install selenium beautifulsoup4 selenium-wire undetected-chromedriver
```

2. Get your ScrapeOps API key from [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)

3. Update the API key in the scraper:

```python
API_KEY = "YOUR-API-KEY"
```

### Running the Scraper

1. Navigate to the scraper directory:

```bash
cd python/selenium/product_category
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
- `https://www.macys.com/shop/[category-path]?id=[category-id]`
- `https://www.macys.com/shop/featured/[search-term]`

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
| `appliedFilters` | array | Array of active filter strings |
| `bannerImage` | string/null | URL of the category banner image |
| `breadcrumbs` | array | Array of objects containing `name` and `url` |
| `categoryId` | string | The unique internal ID for the category |
| `categoryName` | string | Name of the category (e.g., "Window Treatments") |
| `categoryUrl` | string | The source URL of the category |
| `description` | string | Textual description of the category content |
| `pagination` | object | Object containing `currentPage`, `totalResults`, and navigation links |
| `products` | array | Array of product objects with pricing and rating data |
| `subcategories` | array | Array of related sub-category links |

### Field Descriptions

- **appliedFilters** (array): Contains a list of items currently filtering the results.
- **bannerImage** (null): The URL for the top-of-page promotional image, if present.
- **breadcrumbs** (array): Contains a list of object items representing the site hierarchy.
- **categoryId** (string): Unique ID, example: 198072.
- **categoryName** (string): The title of the category page.
- **categoryUrl** (string): The direct link to the category.
- **description** (string): Marketing text describing the category.
- **pagination** (object): Contains nested data like `totalPages` and `nextPageUrl`.
- **products** (array): Contains a list of object items representing individual items for sale.
- **subcategories** (array): Contains a list of object items for further navigation.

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

This scraper uses **Selenium** with the `undetected-chromedriver` and `selenium-wire` extensions to simulate a real user session. 

1. **Initialization**: It initializes a Chrome instance that is modified to bypass standard bot detection patterns.
2. **Navigation**: The scraper navigates to the specified Macys category URL through the ScrapeOps Residential Proxy gateway.
3. **Waiting**: It utilizes `WebDriverWait` to ensure that dynamic elements (like the product grid) are fully rendered before extraction begins.
4. **Extraction**: Data is extracted using a combination of Selenium's `find_element` methods and BeautifulSoup for faster HTML parsing of the page source.
5. **Data Processing**: Extracted products are cleaned, structured into a DataClass, and checked for duplicates using a `DataPipeline`.
6. **Output**: The results are appended to a JSONL file, ensuring data persists even if the script is interrupted.

## Error Handling & Troubleshooting

- **TimeoutErrors**: If the page fails to load, the scraper will catch `TimeoutException` and attempt a retry.
- **Stale Elements**: Uses `StaleElementReferenceException` handling to ensure data is re-queried if the DOM changes during extraction.
- **Proxy Issues**: If the ScrapeOps proxy returns a 403 or 429, ensure your API key is active and has remaining credits.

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
- [Playwright - Product Category](./python/playwright/product_category/README.md)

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