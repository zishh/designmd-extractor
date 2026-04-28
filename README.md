# designmd skill

> Turn any URL into a `DESIGN.md` — the foundation any AI agent reads to build on-brand anything.

A reusable agent skill that extracts a brand's full design system from a homepage and produces a [Stitch-compatible](https://stitch.withgoogle.com/docs/design-md/overview/) `DESIGN.md` file. Drop the file into Claude Code, Cursor, v0, pi, or any agent that reads design tokens — it'll generate decks, sites, emails, and pitches that actually look like the brand.

## What you get

A single `DESIGN.md` file with:

- **Colors** — semantic tokens + 50–900 tint scales for primary, secondary, tertiary
- **Typography** — full ladder (display through label-sm) with real font stacks
- **Layout, elevation, motion** — spacing scale, shadow scale, motion tokens
- **Components** — button states, input, card, chip, link, all tokenised
- **Voice + vocabulary** — tone, energy, audience, prefer/avoid words
- **Imagery + dataviz** — style notes + chart palette
- **Brand assets** — logo, favicon, og:image URLs
- **Do's and don'ts** — brand-specific, not generic startup-speak

## Stack

| Component | What it does |
|---|---|
| [Firecrawl Branding v2](https://www.firecrawl.dev/blog/branding-format-v2) | Scrapes colors, fonts, components, images in one call |
| Multimodal LLM (gpt-5.2, gpt-4o, Claude Sonnet) | Writes the rationale, validates colors via screenshot |
| The [Stitch DESIGN.md spec](https://stitch.withgoogle.com/docs/design-md/overview/) | The output format |

That's the whole stack. ~250 lines of code in [`references/pipeline.md`](references/pipeline.md) gives you a working extractor.

## Use it

Drop `SKILL.md` into your agent's skill directory (`~/.claude/skills/`, `.pi/skills/`, or wherever your agent loads skills from). The agent will pick it up and use it whenever someone asks to extract a brand or generate design tokens from a URL.

Or read [`references/pipeline.md`](references/pipeline.md) and build it yourself.

## Why this matters

Every co-branded artefact (prospect deck, partnership pitch, customer-facing site, branded email) needs the same raw material: colors, fonts, voice, do's and don'ts. Today that lives in a Figma file, a style-guide PDF, or someone's head — none of it readable by an agent.

`DESIGN.md` is the readable version. One file. Plain markdown with YAML tokens. Drop it into any agent. Your brand, portable.

## Related

- [Stitch DESIGN.md spec](https://stitch.withgoogle.com/docs/design-md/overview/) — the format
- [AGENTS.md](https://agents.md/) — the coding-agent counterpart
- [W3C Design Tokens](https://www.designtokens.org/) — underlying token format
- [Firecrawl Branding v2](https://www.firecrawl.dev/blog/branding-format-v2) — the scraper

## License

MIT. Build your own. Ship it. Let me know what you make.
