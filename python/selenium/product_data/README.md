# Macys Product Data Scraper - Selenium (Python)

This professional-grade Python scraper is designed to extract comprehensive product information from Macys.com using Selenium and the ScrapeOps Residential Proxy aggregator. It features robust data extraction capabilities, including pricing, specifications, and full review data, while utilizing advanced browser automation to navigate complex e-commerce layouts.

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

- **Product Identity**: Name (string), Product ID (string), and Brand (string)
- **Pricing Data**: Current Price (number), Pre-Discount Price (number), and Currency (string)
- **Categorization**: Product Category (string) and Source URL (string)
- **Product Details**: Full Description (string), Features (array of strings), and Specifications (array of objects)
- **Media**: Product Images (array of objects with URLs and Alt Text) and Videos (array)
- **Ratings & Reviews**: Aggregate Rating (object with value, count, and scale) and detailed Reviews list (array)
- **Stock Information**: Availability status (string)
- **Seller Info**: Seller details (object) and Serial Numbers (array)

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
cd python/selenium/product_data
```

2. Edit the URLs in `scraper/macys_scraper_product_data_v1.py`:

```python
# In macys_scraper_product_data_v1.py
url = "https://www.macys.com/shop/product/diamond-multi-heart-18-pendant-necklace-1-10-ct.-t.w.-in-sterling-silver?ID=10227219"
```

3. Run the scraper:

```bash
python macys_scraper_product_data_v1.py
```

The scraper will generate a timestamped JSONL file (e.g., `Macys_com_product_data_page_scraper_data_20260114_120000.jsonl`) containing all extracted data.

### Example Output

See `example-data/product_data.json` for a sample of the extracted data structure.

## Supported URLs

The scraper supports the following URL patterns:

- `https://www.macys.com/shop/product/[product-name]?ID=[product-id]`
- `https://www.macys.com/shop/featured/[category]`
- Example: `https://www.macys.com/shop/product/diamond-multi-heart-18-pendant-necklace-1-10-ct.-t.w.-in-sterling-silver?ID=10227219&CategoryID=9569`

## Configuration

### Scraper Parameters

The scraper supports several configuration options. See the scraper code for available parameters.

### ScrapeOps Configuration

The scraper can use ScrapeOps for anti-bot protection and request optimization:

```python
# ScrapeOps residential proxy configuration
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
| `aggregateRating` | object | Object containing nested fields (ratingValue, reviewCount, etc.) |
| `availability` | string | Stock status (e.g., "in_stock") |
| `brand` | string | The manufacturer or brand name |
| `category` | string | Breadcrumb or primary category |
| `currency` | string | Three-letter currency code (e.g., "USD") |
| `description` | string | Full text product description |
| `features` | array | Array of strings highlighting key product points |
| `images` | array | Array of objects containing image URLs and alt text |
| `name` | string | Full product title |
| `preDiscountPrice` | integer | Original price before any sales |
| `price` | number | Current selling price |
| `productId` | string | Unique Macy's product identifier |
| `reviews` | array | Array of objects representing individual user reviews |
| `seller` | object | Information about the merchant |
| `serialNumbers` | array | Array of objects for specific serial or model codes |
| `specifications` | array | Array of objects for technical product specs |
| `url` | string | The direct URL of the scraped product |
| `videos` | array | Array of objects for video links and metadata |

### Field Descriptions

- **aggregateRating** (object): Contains nested data like `ratingValue` and `reviewCount`.
- **availability** (string): Current stock status, usually "in_stock" or "out_of_stock".
- **brand** (string): The brand name, e.g., "Macy's".
- **category** (string): The department or category, e.g., "Jewelry & Watches".
- **currency** (string): Currency used for pricing, default "USD".
- **description** (string): Detailed marketing text about the item.
- **features** (array): List of bullet-point features extracted from the page.
- **images** (array): List of image objects with `url` and `altText`.
- **name** (string): The full display name of the item.
- **preDiscountPrice** (integer): The original MSRP or list price.
- **price** (number): The final current price shown to the user.
- **productId** (string): The unique ID, e.g., "10227219".
- **reviews** (array): List of user-submitted reviews.
- **seller** (object): Data regarding the seller (typically Macy's).
- **serialNumbers** (array): List of related serial or model identifiers.
- **specifications** (array): Technical details like material, dimensions, or weight.
- **url** (string): The canonical URL of the product.
- **videos** (array): List of product video assets.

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

The scraper utilizes **Selenium** with the `undetected_chromedriver` extension to mimic human browser behavior and bypass standard bot detection. It follows a multi-step process:
1. **Initialization**: Sets up a Chrome instance through `selenium-wire` to allow for proxy integration at the network level.
2. **Navigation**: Loads the Macy's product page and uses `WebDriverWait` to ensure dynamic elements (like pricing and reviews) are fully rendered.
3. **Extraction**: Uses a combination of Selenium's `By.CSS_SELECTOR` and BeautifulSoup for high-speed HTML parsing once the page is loaded.
4. **Data Handling**: Scraped data is structured using Python `dataclasses` to ensure schema consistency.
5. **Concurrency**: Employs `ThreadPoolExecutor` and `thread_local` storage to manage multiple browser instances for faster data collection.
6. **Persistence**: Validates data for duplicates using a pipeline and saves results into a JSONL file.

## Error Handling & Troubleshooting

The scraper includes comprehensive error handling for common web scraping issues:
- **TimeoutException**: Triggered if the page fails to load within the specified time; the scraper will automatically retry.
- **NoSuchElementException**: Handled gracefully if certain optional fields (like "preDiscountPrice") are missing for specific products.
- **StaleElementReferenceException**: Managed by re-locating elements if the DOM updates during extraction.
- **Proxy Failures**: If the ScrapeOps proxy returns an error, the script logs the issue and attempts a retry with a fresh proxy session.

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

This repository provides multiple implementations for scraping Macys Product Data pages:

### Python Implementations

- [BeautifulSoup - Product Data](./python/BeautifulSoup/product_data/README.md)
- [Playwright - Product Data](./python/playwright/product_data/README.md)

### Node.js Implementations

- [Cheerio - Product Data](./node/cheerio-axios/product_data/README.md)
- [Playwright - Product Data](./node/playwright/product_data/README.md)
- [Puppeteer - Product Data](./node/puppeteer/product_data/README.md)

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
- **Example Output**: See `example-data/product_data.json` for sample data structure
- **Scraper Code**: See `scraper/macys_scraper_product_data_v1.py` for implementation details

## License

This scraper is provided as-is for educational and commercial use. Please ensure compliance with Macys's Terms of Service and robots.txt when using this scraper.