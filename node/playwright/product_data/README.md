# Macys Product Data Scraper - Playwright (Node.js)

This specialized tool is designed to extract detailed product information from Macys.com using the powerful Playwright automation framework and Node.js. It efficiently captures comprehensive data including pricing, descriptions, customer reviews, and product specifications, while utilizing ScrapeOps residential proxies to ensure high success rates and reliable data collection.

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

- **Product Identity**: Name (string), Brand (string), and Product ID (string)
- **Pricing**: Current Price (number), Pre-Discount Price (number), and Currency (string)
- **Availability**: Stock status (string)
- **Media**: Product Images (array of objects with URLs and alt text) and Videos (array)
- **Product Details**: Full Description (string), Category (string), and Features list (array)
- **Social Proof**: Aggregate Ratings (object with score and count) and individual Reviews (array)
- **Technical Data**: Specifications (array) and Serial Numbers (array)
- **Source Info**: Original Product URL (string) and Seller information (object)

## Quick Start

### Prerequisites

- Node.js 14 or higher
- pip package manager (for Python) or npm (for Node.js)

### Installation

1. Install required dependencies:

```bash
npm install playwright cheerio
```

2. Get your ScrapeOps API key from [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)

3. Update the API key in the scraper:

```javascript
const API_KEY = "YOUR-API-KEY";
```

### Running the Scraper

1. Navigate to the scraper directory:

```bash
cd node/playwright/product_data
```

2. Edit the URLs in `scraper/macys_scraper_product_data_v1.js`:

```javascript
// In macys_scraper_product_data_v1.js
const url = "https://www.macys.com/shop/product/diamond-multi-heart-18-pendant-necklace-1-10-ct.-t.w.-in-sterling-silver?ID=10227219";
```

3. Run the scraper:

```bash
node macys_scraper_product_data_v1.js
```

The scraper will generate a timestamped JSONL file (e.g., `Macys_com_product_data_page_scraper_data_20260114_120000.jsonl`) containing all extracted data.

### Example Output

See `example-data/product_data.json` for a sample of the extracted data structure.

## Supported URLs

The scraper supports various Macys product page structures, including:

- Direct product links: `https://www.macys.com/shop/product/diamond-multi-heart-18-pendant-necklace-1-10-ct.-t.w.-in-sterling-silver?ID=10227219&CategoryID=9569`
- Shortened product URLs: `https://www.macys.com/shop/product/[product-name]?ID=[id]`
- General store domain: `https://www.macys.com`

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
| `aggregateRating` | object | Object containing ratingValue, reviewCount, bestRating, and worstRating |
| `availability` | string | Current stock status (e.g., "in_stock") |
| `brand` | string | The manufacturer or brand name |
| `category` | string | Product department or category |
| `currency` | string | Three-letter currency code (e.g., "USD") |
| `description` | string | Full text description of the product |
| `features` | array | Array of bullet points describing product highlights |
| `images` | array | Array of objects containing image URLs and alt text |
| `name` | string | Full product title |
| `preDiscountPrice` | integer | Original price before any sales or discounts |
| `price` | number | Current selling price |
| `productId` | string | Unique Macy's product identifier |
| `reviews` | array | List of individual customer review objects |
| `seller` | object | Information about the merchant selling the item |
| `serialNumbers` | array | List of associated identification numbers |
| `specifications` | array | Technical attributes and product details |
| `url` | string | The source URL of the scraped product |
| `videos` | array | List of product video URLs or objects |

### Field Descriptions

- **aggregateRating** (object): Contains nested data including the average score and total number of reviews.
- **availability** (string): Indicates if the item is currently purchasable (e.g., "in_stock").
- **brand** (string): The brand name, such as "Macy's" or specific designers.
- **category** (string): The primary breadcrumb or department, like "Jewelry & Watches".
- **currency** (string): The currency used for the transaction, typically "USD".
- **description** (string): Detailed marketing text describing the product.
- **features** (array): A list of strings representing the key selling points or "bullet points".
- **images** (array): A list of objects, each containing a `url` and `alt_text`.
- **name** (string): The descriptive title of the product.
- **preDiscountPrice** (integer): The "List Price" or "Regular Price".
- **price** (number): The actual price the customer pays.
- **productId** (string): The numeric ID used by Macy's to identify the item (e.g., 10227219).
- **reviews** (array): Individual review data points.
- **seller** (object): Information regarding the legal entity selling the product.
- **serialNumbers** (array): List of specific identifiers if applicable.
- **specifications** (array): Technical measurements, materials, or attributes.
- **url** (string): The canonical URL of the product page.
- **videos** (array): Links to hosted product videos.

### Field Details
- **images**: Each item in the array is an object: `{ "url": "https://...", "alt_text": "..." }`.
- **aggregateRating**: Structured as `{ "ratingValue": 4, "reviewCount": 965, ... }`.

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

The scraper uses **Playwright** to launch a headless browser instance, which is enhanced with the **Stealth Plugin** to mimic real user behavior and evade basic bot detection. Once the page is loaded, the scraper captures the full HTML content. This HTML is then passed to **Cheerio**, a fast jQuery-like parsing library, to extract structured data using CSS selectors. The `DataPipeline` class manages the flow of information, checking for duplicate entries and saving the results line-by-line into a JSONL file to ensure data integrity even if the process is interrupted.

## Error Handling & Troubleshooting

- **Timeout Errors**: If the page fails to load within 180 seconds, the scraper will attempt a retry. You can increase the `timeout` in the `CONFIG` object if you have a slow connection.
- **Missing Selectors**: Retail sites like Macy's frequently update their DOM. If fields return empty, check if the CSS selectors in the `extractData` function need updating.
- **Proxy Issues**: Ensure your ScrapeOps API key is valid. If requests are blocked, the scraper is configured to retry up to 3 times by default.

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
- **Scraper Code**: See `scraper/macys_scraper_product_data_v1.js` for implementation details

## License

This scraper is provided as-is for educational and commercial use. Please ensure compliance with Macys's Terms of Service and robots.txt when using this scraper.