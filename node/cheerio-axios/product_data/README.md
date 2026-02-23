# Macys Product Data Scraper - Cheerio (Node.js)

This industrial-grade Node.js scraper is designed to extract comprehensive product information from Macys. Using the high-performance Cheerio library and Axios, it efficiently parses HTML to retrieve pricing, specifications, reviews, and availability. Optimized for speed and reliability, it integrates seamlessly with ScrapeOps to bypass anti-bot protections and ensure consistent data collection.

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
- **Pricing**: Current Price (number), Pre-discount Price (number), and Currency (string)
- **Ratings & Reviews**: Aggregate Rating (object with best, worst, and count), and detailed Reviews array
- **Media**: Product Images (array of objects with URLs and alt text) and Videos (array)
- **Product Details**: Full Description (string), Features list (array), and Category (string)
- **Inventory & Metadata**: Availability status (string), Specifications (array), Serial Numbers (array), and Seller information (object)
- **Source Info**: Product URL (string)

## Quick Start

### Prerequisites

- Node.js 14 or higher
- pip package manager (for Python) or npm (for Node.js)

### Installation

1. Install required dependencies:

```bash
npm install cheerio axios
```

2. Get your ScrapeOps API key from [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)

3. Update the API key in the scraper:

```javascript
const API_KEY = "YOUR-API-KEY";
```

### Running the Scraper

1. Navigate to the scraper directory:

```bash
cd node/cheerio-axios/product_data
```

2. Edit the URLs in `scraper/macys_scraper_product_data_v1.js`:

```javascript
// In macys_scraper_product_data_v1.js
const url = "https://www.macys.com/shop/product/diamond-multi-heart-18-pendant-necklace-1-10-ct.-t.w.-in-sterling-silver?ID=10227219&CategoryID=9569";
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
- `https://www.macys.com/shop/product/[product-name]?ID=[id]`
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

- **aggregateRating** (object): Contains nested data including `bestRating`, `ratingValue`, and `reviewCount`.
- **availability** (string): Current stock status (e.g., "in_stock").
- **brand** (string): The manufacturer or brand name, such as "Macy's".
- **category** (string): The breadcrumb or primary category path.
- **currency** (string): The 3-letter currency code (e.g., "USD").
- **description** (string): Full text description of the product.
- **features** (array): List of specific product highlights and bullet points.
- **images** (array): List of image objects containing `url` and `alt_text`.
- **name** (string): Full product title.
- **preDiscountPrice** (integer): The original price before any sales or discounts.
- **price** (number): The current selling price.
- **productId** (string): Unique identifier for the product on Macys.com.
- **reviews** (array): Collection of individual user review objects.
- **seller** (object): Details about the merchant selling the item.
- **serialNumbers** (array): List of associated serial or model numbers.
- **specifications** (array): Technical product specifications.
- **url** (string): The canonical URL of the product page.
- **videos** (array): Collection of video media associated with the product.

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

This scraper uses **Node.js** with **Axios** for network requests and **Cheerio** for DOM parsing. It follows a structured workflow:
1. **Request Phase**: The scraper sends a GET request to the Macys product URL via the ScrapeOps Proxy API. This ensures the request appears as a standard user and bypasses basic IP-based blocking.
2. **Parsing Phase**: Once the HTML is retrieved, Cheerio loads the document. The `extractData` function uses CSS selectors to locate structured data within the HTML (such as JSON-LD script tags or specific product containers).
3. **Data Processing**: The script cleanses the extracted text, converts price strings to numbers, and formats arrays (like features and images) into clean JSON objects.
4. **Pipeline Execution**: The `DataPipeline` class checks for duplicate Product IDs to prevent redundant entries.
5. **Storage**: Validated data is appended to a `.jsonl` file in real-time, ensuring data is saved even if the process is interrupted.

## Error Handling & Troubleshooting

- **403 Forbidden Errors**: Usually indicates the anti-bot system has flagged the request. Ensure your ScrapeOps API key is active and consider increasing the retry count in `CONFIG`.
- **Selector Failures**: If the scraper returns empty fields, Macys may have updated their HTML structure. Check the `extractData` function and update the CSS selectors.
- **Timeout Issues**: For slow-loading pages, increase the `timeout` value in the `CONFIG` object.
- **Duplicate Data**: The `DataPipeline` class uses `productId` to deduplicate; ensure the pages you are scraping have unique IDs.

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
- **Scraper Code**: See `scraper/macys_scraper_product_data_v1.js` for implementation details

## License

This scraper is provided as-is for educational and commercial use. Please ensure compliance with Macys's Terms of Service and robots.txt when using this scraper.