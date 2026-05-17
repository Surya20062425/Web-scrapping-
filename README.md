Here is a comprehensive, developer-

## 1. The Core Stack

| Layer | Library | Purpose |
|-------|---------|---------|
| HTTP Client | `httpx`, `requests`, `urllib3` | Fetch raw HTML/JSON |
| HTML Parser | `BeautifulSoup4`, `lxml`, `html.parser` | Extract data from markup |
| Browser Automation | `Playwright`, `Selenium` | Render JavaScript, interact with UI |
| Framework | `Scrapy` | Large-scale crawling architecture |
| Anti-Detection | `scrapy-rotating-proxies`, `fake-useragent`, `undetected-chromedriver` | Avoid blocking |

---

## 2. HTTP Layer: Fetching Pages

### Using `httpx` (modern, async-capable)

```python
import httpx

# Basic GET
response = httpx.get("https://httpbin.org/get")
print(response.status_code)   # 200
print(response.text)          # HTML body
print(response.json())        # if JSON endpoint

# Headers & User-Agent
headers = {
    "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36",
    "Accept": "text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8",
    "Accept-Language": "en-US,en;q=0.5",
    "Accept-Encoding": "gzip, deflate, br",
    "DNT": "1",
    "Connection": "keep-alive",
}

with httpx.Client(headers=headers, timeout=30.0, follow_redirects=True) as client:
    resp = client.get("https://example.com")
    
    # Check before parsing
    resp.raise_for_status()  # Raises on 4xx/5xx
    
    # Cookies
    print(resp.cookies)
```

### Handling Sessions & Authentication

```python
# Session persistence (cookies auto-managed)
with httpx.Client() as client:
    # Login POST
    login_data = {"username": "admin", "password": "secret"}
    client.post("https://site.com/login", data=login_data)
    
    # Subsequent requests use the session cookie
    dashboard = client.get("https://site.com/dashboard")
```

### Async Requests (High Volume)

```python
import asyncio
import httpx

async def fetch(url):
    async with httpx.AsyncClient() as client:
        return await client.get(url)

async def main():
    urls = ["https://example.com/page/1", "https://example.com/page/2"]
    tasks = [fetch(u) for u in urls]
    results = await asyncio.gather(*tasks)
    return results

results = asyncio.run(main())
```

---

## 3. HTML Parsing

### BeautifulSoup4

```python
from bs4 import BeautifulSoup
import httpx

resp = httpx.get("https://news.ycombinator.com")
soup = BeautifulSoup(resp.text, "lxml")  # or "html.parser"

# ── Selectors ──
title = soup.find("title")              # first <title>
title_text = title.get_text(strip=True) # string content

# CSS selectors
items = soup.select("span.titleline > a")  # list of Tags
for item in items:
    href = item.get("href")            # attribute access
    text = item.get_text()
    
    # Safe navigation
    parent = item.find_parent("td")
    score = parent.select_one("span.score")
    if score:
        points = score.get_text()

# ── Advanced navigation ──
soup.find("div", class_="content")      # by class
soup.find("div", {"id": "main"})        # by arbitrary attr
soup.find_all(["h1", "h2", "h3"])      # multiple tags
soup.select_one("a[href*='pdf']")       # attr contains
```

### `lxml` (Faster, XPath support)

```python
from lxml import html
import httpx

resp = httpx.get("https://example.com")
tree = html.fromstring(resp.content)  # use .content for bytes (faster parsing)

# XPath
titles = tree.xpath('//h2[@class="post-title"]/text()')
links = tree.xpath('//a/@href')

# XPath with predicates
price = tree.xpath('//span[@id="price"]/text()')
# Returns list; get first safely:
price = tree.xpath('//span[@id="price"]/text()')[0] if tree.xpath('//span[@id="price"]') else None
```

---

## 4. Scraping Patterns

### Pagination

```python
def scrape_all_pages(base_url):
    page = 1
    while True:
        resp = httpx.get(f"{base_url}?page={page}")
        soup = BeautifulSoup(resp.text, "lxml")
        
        items = soup.select(".item")
        if not items:
            break  # Empty page = stop
        
        for item in items:
            yield extract_item(item)
        
        page += 1
        
        # Politeness
        import time
        time.sleep(1)
```

### Infinite Scroll / AJAX APIs

```python
# Often easier to hit the JSON API directly
headers = {"X-Requested-With": "XMLHttpRequest"}
resp = httpx.get("https://site.com/api/items?page=3", headers=headers)
data = resp.json()

for item in data["results"]:
    print(item["title"])
```

### Handling Relative URLs

```python
from urllib.parse import urljoin

base = "https://example.com/blog/"
relative = "/article/1"
absolute = urljoin(base, relative)  # https://example.com/article/1
```

---

## 5. JavaScript-Rendered Sites (SPA)

When data is loaded by React/Vue/Angular after initial page load, use a real browser.

### Playwright (Recommended)

```python
from playwright.sync_api import sync_playwright

with sync_playwright() as p:
    browser = p.chromium.launch(headless=True)
    page = browser.new_page(
        user_agent="Mozilla/5.0 (Windows NT 10.0; Win64; x64) Chrome/120.0.0.0"
    )
    
    # Block unnecessary resources for speed
    page.route("**/*.{png,jpg,jpeg,css}", lambda route: route.abort())
    
    page.goto("https://spa-site.com")
    page.wait_for_selector(".loaded-content")  # wait for JS render
    
    # Interact if needed
    page.click("button.load-more")
    page.wait_for_timeout(1000)
    
    # Extract
    html = page.content()
    soup = BeautifulSoup(html, "lxml")
    
    # Or evaluate JS directly
    data = page.evaluate("() => window.__INITIAL_STATE__")
    
    browser.close()
```

### Extracting from `window` variables

Many SPAs embed JSON in `<script>` tags:

```python
import re
import json

script = soup.find("script", string=re.compile("window.__DATA__"))
if script:
    json_str = re.search(r"window\.__DATA__ = ({.*?});", script.string, re.DOTALL).group(1)
    data = json.loads(json_str)
```

---

## 6. Scrapy Framework (Production Scale)

Scrapy is the industrial-strength solution for large crawls.

```python
# spider.py
import scrapy

class QuoteSpider(scrapy.Spider):
    name = "quotes"
    start_urls = ["https://quotes.toscrape.com/"]
    
    custom_settings = {
        "DOWNLOAD_DELAY": 1,
        "CONCURRENT_REQUESTS": 16,
        "USER_AGENT": "Mozilla/5.0...",
    }
    
    def parse(self, response):
        for quote in response.css("div.quote"):
            yield {
                "text": quote.css("span.text::text").get(),
                "author": quote.css("small.author::text").get(),
                "tags": quote.css("div.tags a.tag::text").getall(),
            }
        
        # Follow pagination
        next_page = response.css("li.next a::attr(href)").get()
        if next_page:
            yield response.follow(next_page, callback=self.parse)
```

**Run:** `scrapy crawl quotes -o quotes.jsonl`

### Scrapy Middleware (Anti-Bot)

```python
# settings.py
DOWNLOADER_MIDDLEWARES = {
    'scrapy.downloadermiddlewares.useragent.UserAgentMiddleware': None,
    'scrapy_fake_useragent.middleware.RandomUserAgentMiddleware': 400,
    'rotating_proxies.middlewares.RotatingProxyMiddleware': 610,
}

ROTATING_PROXY_LIST = [
    'http://proxy1:8080',
    'http://proxy2:8080',
]
```

---

## 7. Anti-Detection Techniques

### Headers Fingerprinting

Sites check for headless browser signatures. Patch them:

```python
from playwright.sync_api import sync_playwright

with sync_playwright() as p:
    browser = p.chromium.launch()
    context = browser.new_context(
        viewport={"width": 1920, "height": 1080},
        locale="en-US",
        timezone_id="America/New_York",
    )
    
    page = context.new_page()
    
    # Inject scripts to mask `navigator.webdriver`
    page.add_init_script("""
        Object.defineProperty(navigator, 'webdriver', {
            get: () => undefined
        });
        window.chrome = { runtime: {} };
    """)
```

### `undetected-chromedriver` (Selenium)

```python
import undetected_chromedriver as uc

driver = uc.Chrome(headless=True)
driver.get("https://nowsecure.nl")  # tests bot detection
```

### Proxy Rotation

```python
import random

proxies = [
    "http://user:pass@host:port",
    "http://host:port",
]

proxy = random.choice(proxies)
resp = httpx.get(url, proxies={"http://": proxy, "https://": proxy})
```

### Rate Limiting & Retry Logic

```python
from tenacity import retry, stop_after_attempt, wait_exponential

@retry(stop=stop_after_attempt(3), wait=wait_exponential(multiplier=1, min=4, max=10))
def fetch(url):
    resp = httpx.get(url, timeout=30)
    resp.raise_for_status()
    return resp
```

---

## 8. Data Storage

```python
# JSON Lines (best for streaming)
import json

def save_jsonl(data, filename):
    with open(filename, "a", encoding="utf-8") as f:
        f.write(json.dumps(data, ensure_ascii=False) + "\n")

# CSV
import csv

def save_csv(items, filename):
    if not items:
        return
    with open(filename, "w", newline="", encoding="utf-8") as f:
        writer = csv.DictWriter(f, fieldnames=items[0].keys())
        writer.writeheader()
        writer.writerows(items)

# SQLite (structured storage)
import sqlite3

conn = sqlite3.connect("data.db")
conn.execute("""
    CREATE TABLE IF NOT EXISTS products (
        id INTEGER PRIMARY KEY,
        title TEXT,
        price REAL,
        url TEXT UNIQUE
    )
""")
conn.execute("INSERT OR IGNORE INTO products VALUES (?, ?, ?, ?)", 
             (None, "Item", 19.99, "http://..."))
conn.commit()
```

---

## 9. Advanced: Crawling Architecture

### Distributed with Redis

```python
# Use scrapy-redis for distributed crawling across multiple machines
# pip install scrapy-redis

# settings.py
SCHEDULER = "scrapy_redis.scheduler.Scheduler"
DUPEFILTER_CLASS = "scrapy_redis.dupefilter.RFPDupeFilter"
REDIS_URL = "redis://localhost:6379"
```

### Crawling with Celery

```python
from celery import Celery
import httpx
from bs4 import BeautifulSoup

app = Celery("scraper", broker="redis://localhost:6379")

@app.task
def scrape_page(url):
    resp = httpx.get(url)
    soup = BeautifulSoup(resp.text, "lxml")
    return {"url": url, "title": soup.title.get_text()}
```

---

## 10. Legal & Ethical Checklist

| Rule | Implementation |
|------|----------------|
| **Check `robots.txt`** | `https://site.com/robots.txt` — respect `Disallow` |
| **Terms of Service** | Read ToS; scraping may violate contract (not always illegal, but risky) |
| **Rate limiting** | `time.sleep(1)` minimum; match human browsing speed |
| **Identify yourself** | Custom User-Agent with contact: `MyBot (+http://mydomain.com/bot)` |
| **No personal data** | GDPR/CCPA: never scrape PII without legal basis |
| **Copyright** | Facts aren't copyrighted, but creative expression is |

---

## 11. Complete Working Example

```python
import httpx
from bs4 import BeautifulSoup
import json
import time
from urllib.parse import urljoin

BASE_URL = "https://quotes.toscrape.com"

def scrape_quotes():
    quotes = []
    page = 1
    
    with httpx.Client(
        headers={"User-Agent": "Mozilla/5.0 (compatible; MyScraper/1.0)"},
        timeout=30.0,
    ) as client:
        
        while True:
            url = urljoin(BASE_URL, f"/page/{page}/")
            resp = client.get(url)
            
            if resp.status_code == 404:
                break
            
            soup = BeautifulSoup(resp.text, "lxml")
            items = soup.select("div.quote")
            
            if not items:
                break
            
            for item in items:
                quote = {
                    "text": item.select_one("span.text").get_text(),
                    "author": item.select_one("small.author").get_text(),
                    "tags": [t.get_text() for t in item.select("a.tag")],
                }
                quotes.append(quote)
                print(f"Scraped: {quote['author'][:30]}...")
            
            page += 1
            time.sleep(1)  # be polite
    
    with open("quotes.json", "w", encoding="utf-8") as f:
        json.dump(quotes, f, indent=2, ensure_ascii=False)
    
    print(f"Total quotes scraped: {len(quotes)}")

if __name__ == "__main__":
    scrape_quotes()
```

