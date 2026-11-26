# CLAUDE.md

## Rendering for SEO (applies to every project)
Every public, indexable page must deliver its full content in the server's HTML response, via static generation (SSG/ISR) or server-side rendering (SSR). Search engines and AI crawlers (GPTBot, ClaudeBot, PerplexityBot) often don't run JavaScript, so content they can't see in raw HTML doesn't exist to them.
- Body copy, headings, internal links, title, meta description, canonical, Open Graph and JSON-LD structured data must all be in the initial HTML. Never fetch or render them client-side.
- Prefer static generation or ISR, with SSR per request only when content truly changes per request. Static is faster, cheaper and cacheable at the edge.
- Client JavaScript only adds interactivity on top of content that is already rendered (forms, menus, animations).
- Verify with JavaScript off: `curl -s <url>` must show the main content, title, meta tags, canonical, links and JSON-LD.
- Exempt: authenticated or internal app screens that are `noindex`.
