# Macys Product Search Scraper - Cheerio (Node.js)

Automate the extraction of search results from Macys using this high-performance Node.js scraper. Utilizing Cheerio and Axios, this tool efficiently parses product listings, pricing, and metadata from Macys search pages, delivering structured data for market analysis and price monitoring.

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

- **breadcrumbs (array)**: Navigation path leading to the current search result page.
- **pagination (object)**: Details on current page, total pages, and links to next/previous results.
- **products (array)**: Comprehensive list of product items including:
    - Product Name and Brand
    - Price and Currency (number/string)
    - Product ID and Availability status
    - Ratings and Review counts
    - Primary and Additional Images (array of URLs)
    - Promotional Badges and Deals
- **relatedSearches (array)**: Suggested search terms provided by Macys.
- **searchMetadata (object)**: Meta information regarding the search query and total result count.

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
cd node/cheerio-axios/product_search
```

2. Edit the URLs in `scraper/macys_scraper_product_search_v1.js`:

```javascript
// In macys_scraper_product_search_v1.js
const url = "https://example.com/product";
```

3. Run the scraper:

```bash
node macys_scraper_product_search_v1.js
```

The scraper will generate a timestamped JSONL file (e.g., `Macys_com_product_search_page_scraper_data_20260114_120000.jsonl`) containing all extracted data.

### Example Output

See `example-data/product_search.json` for a sample of the extracted data structure.

## Supported URLs

The scraper supports the following URL patterns:

- `https://www.macys.com`
- `https://www.macys.com/shop/featured/[keyword]`
- `https://www.macys.com/shop/featured/designer-handbags?ss=true`
- `https://proxy.scrapeops.io/v1/?` (When routed through the proxy service)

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
| `breadcrumbs` | array | Array of navigation link objects |
| `pagination` | object | Object containing nested fields like `currentPage` and `totalPages` |
| `products` | array | Array of objects containing individual product details |
| `relatedSearches` | array | Array of suggested search strings |
| `searchMetadata` | object | Object containing nested fields regarding search context |

### Field Descriptions

- **breadcrumbs** (array): Contains a list of items representing the site hierarchy for the search.
- **pagination** (object): Contains nested data including page numbers and navigation URLs.
- **products** (array): Contains a list of object items, each representing a product found in the search.
- **relatedSearches** (array): Contains a list of items suggested to the user.
- **searchMetadata** (object): Contains nested data about the search results count and sorting.

### Field Details
- **products.additionalImages**: An array of objects containing `url` and `altText` for secondary product views.
- **products.aggregateRating**: Nested object with `ratingValue` (number) and `reviewCount` (number).
- **products.badges**: Array of promotional labels like "deal" or "clearance".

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

This scraper uses **Axios** to fetch the HTML content of Macys search pages and **Cheerio** to parse the static HTML. It follows a structured workflow:
1. **Request**: It sends a request to the Macys URL through the ScrapeOps Proxy API to bypass basic IP filtering.
2. **Parsing**: Once the HTML is received, Cheerio loads the DOM. The scraper targets specific CSS selectors to extract product details, pagination info, and metadata.
3. **Data Processing**: It includes helper functions like `stripHTML` to clean text and `detectCurrency` to normalize pricing data.
4. **Pipeline**: The `DataPipeline` class manages the extracted items, checking for duplicates via `productId` before appending them as JSON lines to the output file.

## Error Handling & Troubleshooting

### Troubleshooting
- **Empty Results**: Macys often updates its CSS classes. If the scraper returns empty lists, check if the selectors in the code match the current website structure.
- **403 Forbidden**: This usually means the scraper has been detected. Ensure your ScrapeOps API key is active and consider increasing the retry count.
- **Rate Limiting**: If you encounter 429 errors, reduce the `maxConcurrency` in the `CONFIG` object.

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

This repository provides multiple implementations for scraping Macys Product Search pages:

### Python Implementations

- [BeautifulSoup - Product Search](./python/BeautifulSoup/product_search/README.md)
- [Playwright - Product Search](./python/playwright/product_search/README.md)
- [Selenium - Product Search](./python/selenium/product_search/README.md)

### Node.js Implementations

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
- **Example Output**: See `example-data/product_search.json` for sample data structure
- **Scraper Code**: See `scraper/macys_scraper_product_search_v1.js` for implementation details

## License

This scraper is provided as-is for educational and commercial use. Please ensure compliance with Macys's Terms of Service and robots.txt when using this scraper.