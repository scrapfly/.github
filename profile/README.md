<p align="center">
<a href="https://scrapfly.io"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg"><img src="./assets/cover-orbweb-day.svg" alt="Scrapfly: the web data platform for scrapers and AI agents" width="100%"></picture></a>
</p>

# Scrapfly

### Web scraping API and Cloud Browser for AI agents.

[Website](https://scrapfly.io) · [Get a free API key](https://scrapfly.io/register) · [Documentation](https://scrapfly.io/docs) · [Pricing](https://scrapfly.io/pricing)

Scrapfly turns public web pages into data your code, pipelines and agents can use. One API key gives you:

- **Any page, in one call.** Proxies, JavaScript rendering and the Unblocker behind a single HTTP request.
- **A browser you control.** Drive managed Chromium over CDP with Playwright, Puppeteer or your own agent.
- **Data, not HTML.** Get markdown, or structured JSON from a template, a prompt or an automatic model.

More than 30,000 enterprises use Scrapfly, for over 15 billion requests a month.

### Try it

```bash
curl -G "https://api.scrapfly.io/scrape" \
  --data-urlencode "key=$SCRAPFLY_KEY" \
  --data-urlencode "url=https://web-scraping.dev/product/1" \
  --data-urlencode "render_js=true" \
  --data-urlencode "format=markdown"
```

The free plan comes with 1,000 credits. No credit card required.

### Products

| Product | What it does | |
| --- | --- | --- |
| [Web Scraping API](https://scrapfly.io/products/web-scraping-api) | Scrape any page, rendered, unblocked and in the format you need | [Docs](https://scrapfly.io/docs/scrape-api/getting-started) |
| [Cloud Browser API](https://scrapfly.io/products/cloud-browser-api) | Remote browser sessions you drive over CDP | [Docs](https://scrapfly.io/docs/cloud-browser-api/getting-started) |
| [Crawler API](https://scrapfly.io/products/crawler-api) | Crawl an entire site with one call | [Docs](https://scrapfly.io/docs/crawler-api/getting-started) |
| [Extraction API](https://scrapfly.io/products/extraction-api) | Structured data from HTML and documents | [Docs](https://scrapfly.io/docs/extraction-api/getting-started) |
| [Screenshot API](https://scrapfly.io/products/screenshot-api) | Captures of a full page, the viewport or one element | [Docs](https://scrapfly.io/docs/screenshot-api/getting-started) |
| [AI Browser Agent](https://scrapfly.io/products/ai-browser-agent) | Your AI agent, with your own LLM, on a stealth cloud browser | [Docs](https://scrapfly.io/docs/cloud-browser-api/browser-use) |
| [Proxy Saver](https://scrapfly.io/products/proxy-saver) | Cut the bandwidth of the proxies you already have | [Docs](https://scrapfly.io/docs/proxy-saver/getting-started) |
| [Antibot Detector](https://scrapfly.io/products/antibot-detector) (beta) | See which protections a site runs | [Repo](https://github.com/scrapfly/Antibot-Detector) |

### Connect your AI agent

| Tool | Install |
| --- | --- |
| [MCP server](https://github.com/scrapfly/scrapfly-mcp) | `https://mcp.scrapfly.io/mcp` |
| [Claude Code plugin](https://github.com/scrapfly/scrapfly-claude-plugin) | `/plugin marketplace add scrapfly/scrapfly-claude-plugin` |
| [Agent skills](https://github.com/scrapfly/skills) | `npx skills add scrapfly/skills --all` |
| [CLI](https://github.com/scrapfly/scrapfly-cli) | `curl -fsSL https://scrapfly.io/scrapfly-cli/install \| sh` |
| [Vercel AI SDK](https://github.com/scrapfly/ai-sdk) | `npm install @scrapfly/ai-sdk ai zod` |

Also for [LangChain](https://scrapfly.io/integration/langchain), [LlamaIndex](https://scrapfly.io/integration/llamaindex), [CrewAI](https://scrapfly.io/integration/crewai), [n8n](https://scrapfly.io/integration/n8n), [Zapier](https://scrapfly.io/integration/zapier), [Make](https://scrapfly.io/integration/make) and [Dify](https://github.com/scrapfly/scrapfly-dify-plugin).

### SDKs

| Language | Install |
| --- | --- |
| [Python](https://github.com/scrapfly/python-scrapfly) | `pip install scrapfly-sdk` |
| [TypeScript](https://github.com/scrapfly/typescript-scrapfly) | `npm install scrapfly-sdk` |
| [Go](https://github.com/scrapfly/go-scrapfly) | `go get github.com/scrapfly/go-scrapfly` |
| [Rust](https://github.com/scrapfly/rust-scrapfly) | `cargo add scrapfly-sdk` |
| [PHP](https://github.com/scrapfly/php-scrapfly) | `composer require scrapfly/scrapfly-sdk` |
| [Scrapy](https://scrapfly.io/docs/sdk/scrapy) | `pip install "scrapfly-sdk[scrapy]"` |

### Security and compliance

<p>
  <a href="https://trust.scrapfly.io"><img src="./assets/compliance/soc-2-type-ii.svg" alt="SOC 2 Type II" height="72"></a>
  <a href="https://scrapfly.io/compliance"><img src="./assets/compliance/soc-3.svg" alt="SOC 3" height="72"></a>
  <a href="https://scrapfly.io/compliance"><img src="./assets/compliance/iso-27001.svg" alt="ISO 27001" height="72"></a>
  <a href="https://scrapfly.io/compliance"><img src="./assets/compliance/hipaa.svg" alt="HIPAA" height="72"></a>
  <a href="https://scrapfly.io/compliance"><img src="./assets/compliance/gdpr.svg" alt="GDPR" height="72"></a>
  <a href="https://scrapfly.io/compliance"><img src="./assets/compliance/ccpa.svg" alt="CCPA / CPRA" height="72"></a>
</p>

SOC 2 Type II and SOC 3 audited, ISO 27001 certified, HIPAA and CCPA / CPRA attested, GDPR compliant. A signed BAA is available on Custom plans. Read the certificates on the [compliance page](https://scrapfly.io/compliance) or request the reports in the [trust center](https://trust.scrapfly.io).

### Learn more

| Resource | What you will find |
| --- | --- |
| [Example scrapers](https://github.com/scrapfly/scrapfly-scrapers) | Open source Python scrapers for 80+ popular sites |
| [Academy](https://scrapfly.io/academy) | Web scraping, from the first request to scaling |
| [Blog](https://scrapfly.io/blog) | Guides and technical articles |
| [Web scraping tools](https://scrapfly.io/web-scraping-tools) | Free tools for fingerprints, selectors, cURL and more |
| [OpenAPI](https://scrapfly.io/docs/openapi) · [llms.txt](https://scrapfly.io/docs/llms.txt) | The API and its docs, for machines |
| [Status](https://scrapfly.statuspage.io) · [Changelog](https://scrapfly.io/changelog) | Service health and what shipped |

---

[LinkedIn](https://www.linkedin.com/company/scrapfly) · [YouTube](https://www.youtube.com/@scrapfly) · [scrapfly.io](https://scrapfly.io)
