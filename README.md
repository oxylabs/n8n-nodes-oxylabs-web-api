[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/banners/158-n8n-web-api.png)](https://oxylabs.io/products/web-api/scrape?utm_source=github&utm_medium=referral&utm_content=n8n-nodes-oxylabs-web-api&utm_campaign=banner&groupid=877)

<p align="left">
  <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=n8n-nodes-oxylabs-web-api&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%9A%80_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
  <a href="https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=n8n-nodes-oxylabs-web-api&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%9A_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
  <a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=n8n-nodes-oxylabs-web-api&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%8A_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
  <a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
  <a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
</p>

# n8n-nodes-oxylabs-web-api

This is an n8n community node for the [Oxylabs Web API](https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=n8n-nodes-oxylabs-web-api&groupid=877). It lets your workflows and AI agents search the live web and read any page, including JavaScript-heavy and complex ones, as Markdown, HTML, a screenshot or structured JSON.

[n8n](https://n8n.io/) is a [fair-code licensed](https://docs.n8n.io/sustainable-use-license/) workflow automation platform.

[Installation](#installation) ·
[Operations](#operations) ·
[Credentials](#credentials) ·
[Compatibility](#compatibility) ·
[Usage](#usage) ·
[Resources](#resources)

- [What is the Oxylabs Web API node?](#what-is-the-oxylabs-web-api-node)
- [Installation](#installation)
- [Operations](#operations)
- [Credentials](#credentials)
- [Compatibility](#compatibility)
- [Usage](#usage)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Resources](#resources)
- [Contacts](#contacts)

## What is the Oxylabs Web API node?

This is an n8n web scraping node: a community node that puts Oxylabs Web API inside an n8n workflow,
so a step in your automation can fetch a live page or a search result and pass structured data to
whatever comes next.

Without it, scraping from n8n means an HTTP Request node, hand-built auth, your own retry logic and
your own parsing. The node replaces all of that with a credential and a dropdown: pick the scraper,
fill in the parameters, and the output arrives as JSON that the following nodes can read.

## Installation

Follow the [installation guide](https://docs.n8n.io/integrations/community-nodes/installation/) in the n8n community nodes documentation, and install the package `n8n-nodes-oxylabs-web-api`.

## Operations

| Resource | Operation | What it does |
|---|---|---|
| Search | Search the Web | Ranked organic results (title, outline, URL) for a query, optionally for a country |
| Scrape | Scrape a URL | Read one page as Markdown (default), HTML, a PNG screenshot (binary data), or the fields you describe as JSON |
| Scraper | Run | Run a dedicated scraper (Amazon, Google, Walmart, ChatGPT, YouTube and many more) with its own parameters, as content or parsed JSON |
| Scraper | Get Parameters | The JSON Schema of the parameters a scraper accepts |
| Request | Get Result | The result of a queued scrape, by its `request_id` |

The node can also be used as a tool by the n8n AI Agent.

## Credentials

1. In the [Oxylabs dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=n8n-nodes-oxylabs-web-api&groupid=877), create a **Web API** instance, open it, and copy the API key shown at the top of the instance page.
2. In n8n, create an **Oxylabs Web API** credential and paste the key.

The key is sent as `Authorization: Bearer <key>`. **Test** checks it with a free call that lists the scrapers.

## Compatibility

Tested with n8n 2.x (local `npm run dev`). Requires n8n with `n8nNodesApiVersion` 1.

## Usage

### Examples

**Research agent.** Add an **AI Agent** node with a chat model, and attach **Oxylabs Web API** as a tool twice: once with *Search the Web*, once with *Scrape a URL*. Click the sparkle next to **Query** and **URL** to let the model fill them in. The agent can then search for sources and read the pages it picks.

**Read a list of pages.** Feed rows with a `url` column (for example from Google Sheets) into **Scrape a URL**, set **URL** to the expression `{{ $json.url }}` and **Format** to *Markdown*. Each row comes out with the page in its `markdown` field, ready for an LLM or a document store.

**Pull fields out of a page.** In **Scrape a URL**, choose *Structured Data (JSON)* and describe the fields, for example *the book titles and their prices*. The item's `json` field holds the result.

**Track Google results.** Start with a **Schedule Trigger**, then **Scraper > Run** with scraper `scrape/google/search`, **Parameters** `{"query": "best running shoes", "location": "US"}` and **Output** *Structured Data (JSON)*. Each run returns the parsed results page, which you can append to a sheet to watch rankings over time.

### Slow pages and queued scrapes

Every scrape is tried synchronously first. If it outlives the synchronous call, the node sends the same request to the API's queue and waits for it, checking every 5 seconds, for up to **Max Wait** (5 minutes by default). Scrapers marked *(queued only)* are always queued.

If the wait runs out, or **Wait for Queued Results** is off, the item carries a `request_id` and `state: "pending"`. Fetch it later with **Request > Get Result**.

### Structured data

- **Scrape a URL** with the *Structured Data (JSON)* format uses the AI parser. Describe the fields in plain words, or give a JSON Schema.
- **Scraper > Run** with *Structured Data (JSON)* uses the scraper's dedicated parser, which returns search results, products, sellers, hotels and the like in a fixed shape. Set **AI Fallback Prompt** to have the AI parser step in when the dedicated parser fails, returns nothing, or does not exist for that scraper. Choose the *AI* parser to skip the dedicated one.

Each output item says which parser answered in its `parser` field.

### Scraper parameters

**Parameters** is the scraper's own request body as JSON, for example `{"query": "wireless earbuds", "domain": "de"}` for `scrape/amazon/search`. Run **Scraper > Get Parameters** to see every key, its type and its allowed values.

### Errors

A wrong key, a spent quota (429 `QUOTA_EXCEEDED`) and invalid parameters fail at once with a message that says what to fix. Rate limits and transient server errors are retried twice with backoff. Faulted requests are not charged; quote the `request_id` in the error to Oxylabs support if one keeps failing.

## Practical use cases

| Workflow | What the node does in it |
| --- | --- |
| Price watch into a spreadsheet | Scrape a product page on a schedule, append the parsed price to Google Sheets |
| Lead enrichment | Take a company domain from a CRM trigger, scrape the site, write the result back |
| Daily search-ranking report | Run the same queries each morning, send the positions to Slack or email |
| Content pipeline | Scrape an article, pass the text to an AI node for a summary, publish the summary |
| Stock alerts | Poll a listing and branch on availability, so a message is only sent when something changes |
| Feeding a database | Scrape on a schedule and insert rows, with n8n handling the retries around it |

## Why choose Oxylabs?

- **Improves web access reliability:** CAPTCHA handling, JavaScript rendering and browser parameter configuration included, with proxy rotation handled by the service, not your code.
- **Built for scale:** the same infrastructure behind millions of daily requests, with a 195+ country proxy pool underneath.
- **Output you can use:** Markdown, HTML, structured JSON or a screenshot, chosen per request.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=n8n-nodes-oxylabs-web-api&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### How do I install a community node in n8n?

Through n8n's own community-nodes installer, with this package's npm name — the Installation section
above gives the exact steps. Self-hosted instances allow community nodes by default.

### What credentials does it need?

A Web API key, created in the Oxylabs Dashboard and stored as an n8n credential. The Credentials
section above shows where it goes.

### What happens when a page is slow or queued?

The node handles the wait for you; the "Slow pages and queued scrapes" section above explains the
behaviour and what to expect in the output.

### Can I pass my own scraper parameters?

Yes. The Parameters field takes the scraper's own request body as JSON, so anything the API accepts
can be set from the workflow.

### Does it return parsed data or raw HTML?

Both are available — the Structured data section above shows how to ask for parsed output rather
than markup.

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=n8n-nodes-oxylabs-web-api&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.

## Resources

- [n8n community nodes documentation](https://docs.n8n.io/integrations/#community-nodes)
- [Oxylabs Web API remote MCP server](https://github.com/oxylabs/web-api-mcp), for agents that speak MCP: n8n's MCP Client Tool can connect to `https://mcp.oxylabs.io/web-api-mcp` with the same key
