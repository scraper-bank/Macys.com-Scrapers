# Macys Product Data Scraper - Puppeteer (Node.js)

This professional-grade web scraper is designed to extract comprehensive product information from Macys using Node.js and the Puppeteer framework. It features robust data extraction capabilities, including pricing, specifications, reviews, and high-resolution images, while leveraging ScrapeOps for enhanced reliability and anti-bot bypass.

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

- **aggregateRating**: Object containing ratings (best, worst, value) and total review count.
- **availability**: Current stock status (string).
- **brand**: The manufacturer or brand name (string).
- **category**: Product category hierarchy (string).
- **currency**: The currency code, e.g., USD (string).
- **description**: Full product marketing description (string).
- **features**: A detailed list of product highlights and attributes (array of strings).
- **images**: List of all product image URLs and their associated alt text (array of objects).
- **name**: The full title of the product (string).
- **preDiscountPrice**: The original MSRP or list price (number).
- **price**: The current selling price (number).
- **productId**: Unique identifier for the item (string).
- **reviews**: Individual customer review data (array of objects).
- **seller**: Information about the merchant selling the item (object).
- **serialNumbers**: Unique identifiers like GTIN or MPN (array of objects).
- **specifications**: Technical details and measurements (array of objects).
- **url**: The source URL of the scraped product (string).
- **videos**: Embedded product video links (array of objects).

## Quick Start

### Prerequisites

- Node.js 14 or higher
- pip package manager (for Python) or npm (for Node.js)

### Installation

1. Install required dependencies:

```bash
npm install puppeteer cheerio
```

2. Get your ScrapeOps API key from [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)

3. Update the API key in the scraper:

```javascript
const API_KEY = "YOUR-API-KEY";
```

### Running the Scraper

1. Navigate to the scraper directory:

```bash
cd node/puppeteer/product_data
```

2. Edit the URLs in `scraper/macys_scraper_product_data_v1.js`:

```javascript
// In macys_scraper_product_data_v1.js
const url = "https://example.com/product";
```

3. Run the scraper:

```bash
node macys_scraper_product_data_v1.js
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

```javascript
// ScrapeOps proxy configuration
const proxyUrl = `https://proxy.scrapeops.io/v1/?api_key=${API_KEY}`;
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
| `aggregateRating` | object | Object containing nested fields |
| `availability` | string | String value |
| `brand` | string | String value |
| `category` | string | String value |
| `currency` | string | String value |
| `description` | string | String value |
| `features` | array | Array of strings |
| `images` | array | Array of objects |
| `name` | string | String value |
| `preDiscountPrice` | integer | Numeric value |
| `price` | number | Numeric value |
| `productId` | string | String value |
| `reviews` | array | Array of objects |
| `seller` | object | Object containing nested fields |
| `serialNumbers` | array | Array of objects |
| `specifications` | array | Array of objects |
| `url` | string | String value |
| `videos` | array | Array of objects |

### Field Descriptions

- **aggregateRating** (object): Contains nested data including ratingValue and reviewCount.
- **availability** (string): Current stock status, typically "in_stock".
- **brand** (string): The brand name, e.g., Macy's.
- **category** (string): Breadcrumb or category name.
- **currency** (string): The currency used for pricing (e.g., USD).
- **description** (string): A detailed text description of the product.
- **features** (array): Contains a list of string items highlighting product specs.
- **images** (array): Contains a list of object items with 'url' and 'alt_text'.
- **name** (string): The full product title.
- **preDiscountPrice** (integer): The original price before any sales or discounts.
- **price** (number): The current active numeric price.
- **productId** (string): The unique Macy's ID for the product.
- **reviews** (array): Contains a list of object items representing individual user reviews.
- **seller** (object): Contains nested data regarding the merchant.
- **serialNumbers** (array): Contains a list of object items for GTIN/SKU data.
- **specifications** (array): Contains a list of object items for technical details.
- **url** (string): The direct link to the product page.
- **videos** (array): Contains a list of object items with video metadata.

**Field Details:**
- `preDiscountPrice` and `price` are parsed as numbers to facilitate easier data analysis.
- `images` and `videos` are structured as arrays of objects to preserve metadata like alt text or resolutions.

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

This scraper uses **Puppeteer** combined with the **Stealth Plugin** to automate a headless Chromium browser. It navigates to the specified Macys product URLs and waits for the page to load. Once the page is ready, it passes the HTML content to **Cheerio** for efficient parsing. 

The extraction logic utilizes a `DataPipeline` class to manage the results, ensuring that duplicate items are filtered out before being written to a local `.jsonl` file. The scraper also includes a residential proxy configuration via ScrapeOps to mask the scraping activity and avoid IP-based blocks.

## Error Handling & Troubleshooting

- **Timeout Errors**: If pages take too long to load, increase the `CONFIG.timeout` value.
- **Selector Failures**: If the site updates its layout, the `extractData` function may need selector updates.
- **Rate Limiting**: If you receive 403 or 429 errors, ensure your ScrapeOps API key is active and consider lowering concurrency.

### Debugging

Enable detailed logging:

```javascript
// Enable debug logging
console.log('Debug mode enabled');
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
- [Selenium - Product Data](./python/selenium/product_data/README.md)

### Node.js Implementations

- [Cheerio - Product Data](./node/cheerio-axios/product_data/README.md)
- [Playwright - Product Data](./node/playwright/product_data/README.md)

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
- **Scraper Code**: See `scraper/macys_scraper_product_data_v1.js` for implementation details

## License

This scraper is provided as-is for educational and commercial use. Please ensure compliance with Macys's Terms of Service and robots.txt when using this scraper.