# Macys Product Category Scraper - BeautifulSoup (Python)

This professional-grade Python scraper is designed to extract comprehensive product listings and category metadata from Macys. Using the BeautifulSoup framework and ScrapeOps proxy integration, it efficiently captures product details, pagination data, and category hierarchies. The scraper is optimized for high-performance data collection while navigating Macys' complex web structure.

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

- **appliedFilters (array)**: List of active filters applied to the category view.
- **bannerImage**: URL or data for the category header banner.
- **breadcrumbs (array)**: Navigation path leading to the current category.
- **categoryId**: Unique identifier for the Macys category.
- **categoryName**: The human-readable name of the category.
- **categoryUrl**: The direct canonical link to the category page.
- **description**: SEO or marketing description of the category.
- **pagination (object)**: Includes current page, total results, total pages, and next/previous page URLs.
- **products (array)**: Detailed list of products including Name, Price, Brand, Rating, and Review Count.
- **subcategories (array)**: List of related sub-sections within the current category.

## Quick Start

### Prerequisites

- Python 3.7 or higher
- pip package manager (for Python) or npm (for Node.js)

### Installation

1. Install required dependencies:

```bash
pip install -r requirements.txt
```

2. Get your ScrapeOps API key from [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)

3. Update the API key in the scraper:

```python
API_KEY = "YOUR-API-KEY"
```

### Running the Scraper

1. Navigate to the scraper directory:

```bash
cd python/beautifulsoup/product_category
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

- `https://www.macys.com`
- `https://proxy.scrapeops.io/v1/?`
- `https://www.macys.com/shop/home/home-decor/window-treatments?id=198072`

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
| `appliedFilters` | array | Array of currently active filters |
| `bannerImage` | null | null value |
| `breadcrumbs` | array | Array of objects containing name and url |
| `categoryId` | string | Unique Macy's category identifier |
| `categoryName` | string | Name of the category |
| `categoryUrl` | string | Full URL of the category page |
| `description` | string | Meta or page description text |
| `pagination` | object | Object containing nested fields like currentPage and totalResults |
| `products` | array | Array of objects representing individual products |
| `subcategories` | array | Array of objects representing child categories |

### Field Descriptions

- **appliedFilters** (array): Contains a list of items
- **bannerImage** (null): Usually null unless a specific promotional banner is detected
- **breadcrumbs** (array): Contains a list of object items with 'name' and 'url' keys
- **categoryId** (string): 198072
- **categoryName** (string): Window Treatments & Blinds
- **categoryUrl** (string): https://www.macys.com/shop/home/home-decor/window-treatments?id=198072
- **description** (string): Text content describing the category products
- **pagination** (object): Contains nested data (currentPage, totalResults, etc.)
- **products** (array): Contains a list of object items (including name, price, brand)
- **subcategories** (array): Contains a list of object items for further navigation

### Field Details
The `products` array contains nested objects with keys such as `productId`, `name`, `brand`, `price`, `preDiscountPrice`, `currency`, `rating`, and `reviewCount`. The `pagination` object provides structural navigation data to help manage multi-page crawls.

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

This scraper uses **Python** with the **BeautifulSoup** library for high-speed HTML parsing. It functions by:
1. **Requesting Data**: Sending HTTP GET requests via the ScrapeOps Proxy API to bypass basic IP rate limits.
2. **Parsing HTML**: Utilizing BeautifulSoup to locate specific CSS classes and IDs that hold product data (e.g., product grids, category titles).
3. **Data Normalization**: Functions like `clean_numeric` and `detect_currency` process raw text into structured floats and standard currency codes.
4. **Pagination Handling**: The scraper identifies the "Next Page" URL from the pagination object to allow for sequential crawling of large categories.
5. **Data Storage**: Using a `DataPipeline` class, it deduplicates items and streams them into a JSONL file to ensure low memory usage.

## Error Handling & Troubleshooting

- **Missing Selectors**: If Macys updates their website layout, BeautifulSoup might fail to find certain elements. Check the `logger` output to identify which fields are returning null.
- **Rate Limiting**: If you receive 403 or 429 status codes, ensure your ScrapeOps API key is valid and consider increasing the retry count in the configuration.
- **Connection Timeouts**: Use the `ThreadPoolExecutor` settings to manage how many concurrent requests are sent; too many can lead to local network bottlenecks.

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

- [Playwright - Product Category](./python/playwright/product_category/README.md)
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