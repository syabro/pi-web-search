<p align="center">
  <img src="./assets/hero.png" alt="Free web search for Pi agents" />
</p>

# pi-web-search

Free web search for Pi agents — 22,000 free searches/month, plus ~18,500 starter searches.

Pi gets a `web_search` tool and routes across free provider quotas.

Monthly free quotas:

- Exa — 20,000 searches/month
- Brave — ~1,000 searches/month
- Tavily — 1,000 searches/month

Starter free quotas:

- Parallel — ~16,000 searches
- Serper — 2,500 searches

If one provider fails or hits a limit, Pi tries the next one.

## Quick start

1. Install:

   ```bash
   pi install git:github.com/syabro/pi-web-search
   ```

2. Register free accounts:

   - Parallel — https://platform.parallel.ai/settings?tab=api-keys
   - Serper — https://serper.dev/
   - Brave — https://api-dashboard.search.brave.com/app/plans
   - Tavily — https://app.tavily.com/
   - Exa — https://dashboard.exa.ai/api-keys

3. Export the keys in the environment that starts Pi.

   Use `.env.default` for the exact variable names.

4. Restart Pi and verify:

   ```text
   /websearch status
   ```

5. Ask Pi questions that need current web data.

   Examples:

   ```text
   Search the web for the latest Bun release notes.
   Search the web for current GLM 5.2 benchmarks.
   ```

   Pi will call `web_search` when it needs fresh sources.

## Provider order and fallback

Set provider order when you want a specific route:

```bash
export WEB_SEARCH_PROVIDER_ORDER="parallel,serper,brave,tavily,exa"
```

Without `WEB_SEARCH_PROVIDER_ORDER` or JSON `providerOrder`, env-configured providers are recognized in this order:

```text
serper → brave → parallel → tavily → exa → serpingapi → serply → keenable → serpkite → perplexity
```

To force a provider, ask Pi to use one enabled provider by name, for example Serper or Parallel.

## Optional providers

Extra supported providers:

- Serping API — Google results, 1,000 free searches/month, no credit card: https://serpingapi.com/signup (`WEB_SEARCH_SERPINGAPI_API_KEY`)
- Serply — Google results, 2,500 free credits for 30 days, no credit card: https://serply.io/ (`WEB_SEARCH_SERPLY_API_KEY`)
- Keenable — web search and page fetch; 100,000 free requests/month with a key, no card to start: https://docs.keenable.ai (`WEB_SEARCH_KEENABLE_API_KEY` or `KEENABLE_API_KEY`)
- SerpKite — Google results, 2,500 free searches with a GitHub or Google sign-in, then 1,000/month, no credit card: https://serpkite.com/ (`WEB_SEARCH_SERPKITE_API_KEY`)
- Perplexity
- OpenAI, Anthropic, xAI, Kimi, Z.AI, Codex through JSON config

See `.env.default` and `examples/websearch.json` for details.

## Advanced config

Normal setup uses env vars. For custom limits, domain filters, custom base URLs, model settings, or JSON-only providers, use `.pi/websearch.json` or `~/.pi/websearch.json`.

See `examples/websearch.json`.

## Local development

```bash
git clone https://github.com/syabro/pi-web-search.git
pi install /absolute/path/to/pi-web-search
```

## Credits

Based on [code-yeongyu/pi-websearch](https://github.com/code-yeongyu/pi-websearch).

MIT license.
