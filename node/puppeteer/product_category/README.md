# Macys Product Category Scraper - Puppeteer (Node.js)

This professional-grade scraper is designed to extract comprehensive product listing data from Macys category pages using Node.js and Puppeteer. It features integrated stealth plugins and ScrapeOps proxy support to efficiently navigate Macys' anti-bot measures while capturing product details, pricing, and pagination metadata.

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

- **Category Metadata**: categoryName (string), categoryId (string), categoryUrl (string), and description (string).
- **Navigation Data**: Breadcrumbs (array of objects with name and url) and appliedFilters (array).
- **Visual Assets**: bannerImage (string URL).
- **Pagination Details**: currentPage, totalPages, totalResults, and links for next/previous pages.
- **Product List**: An array of product objects containing:
    - Product name (string)
    - Product ID (string)
    - Brand (string)
    - Price and preDiscountPrice (numbers)
    - Currency (string)
    - Rating (number) and reviewCount (number)
    - Product URL and high-resolution Image URL
    - Availability status (string)
    - Badges (isPrime, isSponsored boolean flags)
- **Subcategories**: List of related sub-category links and names (array).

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
cd node/puppeteer/product_category
```

2. Edit the URLs in `scraper/macys_scraper_product_category_v1.js`:

```javascript
// In macys_scraper_product_category_v1.js
const url = "https://www.macys.com/shop/home/home-decor/window-treatments?id=198072";
```

3. Run the scraper:

```bash
node macys_scraper_product_category_v1.js
```

The scraper will generate a timestamped JSONL file (e.g., `Macys_com_product_category_page_scraper_data_20260114_120000.jsonl`) containing all extracted data.

### Example Output

See `example-data/product_category.json` for a sample of the extracted data structure.

## Supported URLs

The scraper supports the following URL patterns:

- `https://www.macys.com/shop/home/home-decor/window-treatments?id=198072`
- `https://www.macys.com/shop/featured/[keyword]`
- `https://www.macys.com/shop/product-category-path?id=[category_id]`

General structure: Any Macys category or "shop" URL that displays a grid of products.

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
| `appliedFilters` | array | List of currently active filters on the page |
| `bannerImage` | string | URL of the category header banner |
| `breadcrumbs` | array | Navigation path leading to the current category |
| `categoryId` | string | Unique identifier for the Macys category |
| `categoryName` | string | The display name of the category |
| `categoryUrl` | string | The canonical URL of the category page |
| `description` | string | SEO or display description of the category |
| `pagination` | object | Details about current page and total results |
| `products` | array | List of product objects found on the page |
| `subcategories` | array | List of related sub-categories |

### Field Descriptions

- **appliedFilters** (array): Contains a list of items currently filtering the results.
- **bannerImage** (string): Direct link to the main category image.
- **breadcrumbs** (array): Array of objects containing `name` and `url` for site navigation.
- **categoryId** (string): The internal ID used by Macys to identify this specific collection.
- **categoryName** (string): Human-readable title of the section.
- **categoryUrl** (string): The full URL of the page being scraped.
- **description** (string): The text summary often found at the bottom or top of category pages.
- **pagination** (object): Includes `currentPage`, `nextPageUrl`, `prevPageUrl`, and `totalResults`.
- **products** (array): Array of objects including `name`, `brand`, `price`, `rating`, and `url`.
- **subcategories** (array): Links to deeper or related category levels.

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

The scraper uses **Puppeteer** augmented with the **Stealth Plugin** to mimic a real user session. It navigates to the specified Macys category URL and waits for the DOM to stabilize. Once the page is loaded, it passes the HTML content to **Cheerio** for efficient parsing of product grids and metadata.

The script includes a `DataPipeline` class that handles deduplication (ensuring the same product isn't saved twice) and streams data directly into a `.jsonl` file. This approach ensures low memory overhead even when processing categories with hundreds of items. It also utilizes a proxy configuration through ScrapeOps to rotate residential IPs, making the scraper more resilient against blocks.

## Error Handling & Troubleshooting

- **Timeout Errors**: Macys pages can be heavy. If the scraper times out, increase the `CONFIG.timeout` value.
- **Selector Failures**: If the scraper returns empty data, Macys may have updated their HTML structure. Check the `cheerio` selectors in the code.
- **Rate Limiting**: If you receive 403 or 429 errors, ensure your ScrapeOps API key is active and that you are using the residential proxy settings.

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

This repository provides multiple implementations for scraping Macys Product Category pages:

### Python Implementations

- [BeautifulSoup - Product Category](./python/BeautifulSoup/product_category/README.md)
- [Playwright - Product Category](./python/playwright/product_category/README.md)
- [Selenium - Product Category](./python/selenium/product_category/README.md)

### Node.js Implementations

- [Cheerio - Product Category](./node/cheerio-axios/product_category/README.md)
- [Playwright - Product Category](./node/playwright/product_category/README.md)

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
- **Scraper Code**: See `scraper/macys_scraper_product_category_v1.js` for implementation details

## License

This scraper is provided as-is for educational and commercial use. Please ensure compliance with Macys's Terms of Service and robots.txt when using this scraper.