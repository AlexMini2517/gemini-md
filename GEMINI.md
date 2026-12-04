Use `uv` for all Python tasks.
Write git commits in English. Follow latest commit message standards.

Web scraping, fetching, and inspection:
- Never use `curl`, `Invoke-WebRequest`, or unstealthed HTTP requests.
- Always use Scrapling MCP tools or `scrapling` CLI with `--ai-targeted`.
- Use Scrapling stealth browser (`browser_fetch`, `solve_cloudflare=True`) for dynamic pages, JS rendering, anti-bot, or Cloudflare.
- In Python, use Scrapling (`scrapling.fetchers`, `scrapling.spiders`, `scrapling.parser`) instead of BeautifulSoup, Selenium, or raw Requests.

Edit workflow:
1. List every needed file before changing anything.
2. Read all listed files in one pass.
3. Make all edits.
4. Run tests once.

Security: Never open, read, or print `.env` files.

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