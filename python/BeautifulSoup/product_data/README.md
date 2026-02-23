# Macys Product Data Scraper - BeautifulSoup (Python)

This powerful Python scraper is designed to extract comprehensive product information from Macys. Using the BeautifulSoup library and the ScrapeOps Proxy, it efficiently captures detailed product specifications, pricing, and metadata. It features built-in concurrency and robust data validation to ensure high-quality data extraction for e-commerce analysis and monitoring.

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

- **Product Identity**: Name, Product ID, Brand, and Category.
- **Pricing**: Current Price (number) and Pre-discount Price (number) in USD.
- **Availability**: Stock status (string).
- **Media**: Product Images (array of objects) and Videos (array of objects).
- **Ratings & Reviews**: Aggregate rating value, review count, and detailed reviews list.
- **Descriptions**: Full product description and a list of key features/bullets.
- **Metadata**: Product URL, Seller details, Serial numbers, and technical specifications.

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
cd python/beautifulsoup/product_data
```

2. Edit the URLs in `scraper/macys_scraper_product_data_v1.py`:

```python
# In macys_scraper_product_data_v1.py
url = "https://example.com/product"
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

- `https://www.macys.com`
- `https://www.macys.com/shop/product/[product-name]?ID=[ID]`
- `https://www.macys.com/shop/product/diamond-multi-heart-18-pendant-necklace-1-10-ct.-t.w.-in-sterling-silver?ID=10227219&CategoryID=9569`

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
| `aggregateRating` | object | Object containing nested fields like ratingValue and reviewCount |
| `availability` | string | Current stock status (e.g., "in_stock") |
| `brand` | string | The brand name of the product |
| `category` | string | Product category breadcrumb path |
| `currency` | string | The currency code (e.g., "USD") |
| `description` | string | Full text product description |
| `features` | array | Array of strings containing bullet points |
| `images` | array | Array of objects containing image URLs |
| `name` | string | Full product title |
| `preDiscountPrice` | integer | Original price before discounts |
| `price` | number | Current selling price |
| `productId` | string | Unique Macy's product identifier |
| `reviews` | array | Array of objects representing individual customer reviews |
| `seller` | object | Information about the merchant |
| `serialNumbers` | array | Array of objects for specific identifiers |
| `specifications` | array | Technical specs and attributes |
| `url` | string | The canonical URL of the product |
| `videos` | array | Array of objects containing video links |

### Field Descriptions

- **aggregateRating** (object): Contains nested data including `bestRating`, `ratingValue`, and `reviewCount`.
- **availability** (string): Standardized availability status, typically `in_stock` or `out_of_stock`.
- **brand** (string): The manufacturer or brand name, e.g., "Macy's".
- **category** (string): The primary category the item belongs to, e.g., "Jewelry & Watches".
- **currency** (string): Currency used for pricing, default is "USD".
- **description** (string): The main product marketing text.
- **features** (array): List of product highlights and specific details extracted from the "Features" section.
- **images** (array): List of objects containing source URLs for product photography.
- **name** (string): The descriptive name of the product.
- **preDiscountPrice** (integer): The "List Price" or "Original Price" before any sales were applied.
- **price** (number): The actual price the customer pays.
- **productId** (string): The internal Macy's ID (often the 'ID' parameter in the URL).
- **reviews** (array): Detailed list of user reviews if available on the page.
- **seller** (object): Details regarding the entity selling the product.
- **serialNumbers** (array): Specific manufacturing or tracking identifiers.
- **specifications** (array): Structural data about dimensions, materials, or technical attributes.
- **url** (string): The full URL from which the data was scraped.
- **videos** (array): Links to product demonstration or marketing videos.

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

This scraper uses **Python** with the **BeautifulSoup** library to parse the HTML structure of Macy's product pages. It initiates requests via the `requests` library, routing them through the **ScrapeOps Proxy** to bypass basic IP-based blocking.

1. **Navigation**: The script takes a list of URLs and processes them using a `ThreadPoolExecutor` for concurrent execution.
2. **Extraction**: It looks for specific HTML tags and JSON-LD scripts embedded in the page to find product details like `productId`, `price`, and `brand`.
3. **Processing**: It uses a `DataPipeline` class to handle deduplication (checking `productId` or `url`) and formatting.
4. **Storage**: Data is streamed directly into a `.jsonl` file, ensuring that even if the process is interrupted, previously scraped data is saved.

## Error Handling & Troubleshooting

- **403 Forbidden**: Usually indicates an IP block. Ensure your ScrapeOps API key is valid and you are using the proxy URL.
- **Missing Fields**: Macy's often updates its DOM. Check if selectors in the extraction logic need updating.
- **Rate Limiting**: If you receive 429 errors, reduce the `max_workers` in the `ThreadPoolExecutor`.
- **Connection Errors**: The script includes a retry mechanism; check your internet connection or proxy credits if retries fail consistently.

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

- [Playwright - Product Data](./python/playwright/product_data/README.md)
- [Selenium - Product Data](./python/selenium/product_data/README.md)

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