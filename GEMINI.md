If python is needed, know that on this PC Python is installed and managed through `uv`.
When making git commits, always write in the english language and follow the latest standards to write the commit message.

For web scraping, fetching, and web page inspection:
- Never use curl, Invoke-WebRequest, or unstealthed HTTP requests to visit target websites or read URLs.
- Always use the installed Scrapling MCP tools (or `scrapling` CLI with `--ai-targeted`) to fetch and extract content cleanly.
- For dynamic pages, JavaScript rendering, or sites protected by anti-bot/Cloudflare, leverage Scrapling's stealth browser capabilities (e.g. `browser_fetch`, `solve_cloudflare=True`).
- When writing Python code or scripts that involve web scraping, parsing, or crawling, use Scrapling (`scrapling.fetchers`, `scrapling.spiders`, `scrapling.parser`) as the primary framework instead of BeautifulSoup, Selenium, or raw Requests.

Before changing anything, list every file you'll need and read them in one pass. Then make all edits, then run the tests once.
Never open, read, or print the contents of `.env` files.

Niche Design Hacks:
- Rounded corners inside rounded corners shouldn't match. Make the inner radius equal the outer radius minus padding.
- Solid hex borders can look ugly depending on the background. Use alpha borders and they'll blend into whatever is behind them.
- Our eyes perceive brightness differently, so HSL isn't optimal. Use OKLCH instead.
- If your gradients look gray in the middle, add "in oklch" to stay vivid the whole way.
- A thin icon looks sloppy beside bold text. Match the stroke to the font weight.
- Fade out your carousels with a mask.
- When you swap icons, add a little blur to make the transition more tasteful.
- Shadows barely show up in dark mode, so use lighter surfaces as a way to add depth.
- If your product shots have white backgrounds, use multiply for blending to make the white disappear.