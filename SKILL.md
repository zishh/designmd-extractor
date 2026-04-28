---
name: designmd
description: Extract any brand into a DESIGN.md file. Use when the user asks to extract a brand, get colors and fonts from a website, generate brand guidelines from a URL, build on-brand assets for a specific company, or prepare design tokens for AI agents. Outputs a Stitch-compatible DESIGN.md any AI agent (Claude Code, Cursor, v0, pi) can read to build on-brand decks, sites, emails, pitches.
---

# designmd

Turn any URL into a `DESIGN.md` — the foundation any AI agent reads to build on-brand anything.

You produce structured brand identity files, not finished artefacts. Hand the `DESIGN.md` off to whatever skill is actually building the deck / site / email / pitch.

## Stack

Use [Firecrawl](https://www.firecrawl.dev) as the scraping engine. Specifically the [Branding Format v2](https://www.firecrawl.dev/blog/branding-format-v2), which returns colors, fonts, typography, spacing, components, and brand images in one structured response. Combine it with `markdown`, `images`, and `screenshot` formats so a single API call gives you everything needed for both the token extraction and the LLM rationale step.

One call. Four formats. ~$0.01 per extraction. Don't roll your own scraper — Firecrawl already handles JS-rendered sites, anti-bot, geo redirects, and Wix/Framer edge cases that will eat days of your life otherwise.

Then use any vision-capable LLM (gpt-5.2, gpt-4o, Claude Sonnet) to write the rationale and validate colors against the screenshot.

## When to use

- User says "extract [brand]", "get colors for [url]", "design tokens for [company]"
- Before any co-branded artefact: prospect deck, partnership pitch, customer-facing site
- When another agent needs structured brand context before generating UI

## What's a DESIGN.md

`DESIGN.md` is a plain-text design system file. Two layers:

1. **YAML front matter** — machine-readable design tokens (colors, type, spacing, components)
2. **Markdown body** — human-readable rationale (overview, do's and don'ts, voice)

It's the design counterpart to `AGENTS.md` (which tells coding agents how to build) and `README.md` (which tells humans what the project is). It tells design agents how the brand should look and feel.

The format is the [Google Stitch DESIGN.md spec (v=alpha)](https://stitch.withgoogle.com/docs/design-md/overview/), a developing open standard adopted by Stitch, with optional brand extensions.

## Sections produced

| Section | Source |
|---|---|
| `colors` (semantic tokens + 50–900 tint scales) | Scraped from CSS, validated by LLM vision pass |
| `typography` (display, headline-lg/md/sm, body-lg/md/sm, label-md/sm) | Scraped font families + sizes |
| `rounded`, `spacing`, `layout`, `elevation`, `motion` | Scraped or scaled from base unit |
| `components` (button-primary/secondary/ghost, input, card, chip, link) | Tokenised from scraped values |
| `voice` + `vocabulary` (prefer/avoid) | LLM rationale from page content |
| `brand` (logo, favicon, og:image, aesthetic) | Scraped assets |
| `imagery` (style, subjects, treatment, avoid) | LLM rationale + scraped image URLs |
| `dataviz_palette` (categorical, sequential, notes) | LLM derived from primary/secondary |
| `dos_and_donts` | LLM, brand-specific not generic |
| `guidelines` | URLs to official brand pages found via Firecrawl map |

## Instructions

### Step 1 · Get the URL

```
Question: "What URL should I extract?"
Header: "URL"
Options:
  - "I have a specific URL"
  - "Search for the brand"
```

If they give a name, use a web search to find the homepage URL. If the URL doesn't have a scheme, prepend `https://`. Verify reachable with `curl -sI` if uncertain.

### Step 2 · Extract

You have two paths.

**Path A — Use a hosted extractor.** If the user has access to a hosted DESIGN.md extractor service (e.g. one they've built or one a team operates), send them the deep-link:

```
https://<extractor-host>/?url=<merchant-url>
```

The site handles scraping, AI synthesis, and saves the result. User comes back with the DESIGN.md.

**Path B — Run the pipeline directly.** Build it yourself with these four steps:

1. **Scrape brand identity** with [Firecrawl Branding Format v2](https://www.firecrawl.dev/blog/branding-format-v2)
2. **Capture a screenshot** to ground the LLM's color decisions
3. **Synthesize rationale** with a multimodal LLM (gpt-5.2, Claude, etc.)
4. **Assemble** the DESIGN.md output

See [pipeline.md](references/pipeline.md) for the complete code.

### Step 3 · Save and hand off

Save the DESIGN.md to the right place:

- **Project root** at `./DESIGN.md` if the user is in a repo
- **Reference file** alongside any skill that builds on-brand output
- **Inline** in chat for one-off use

Always tell the user:

```
✓ DESIGN.md for {BrandName} ready
  · {X} colors, {Y} typography levels, {Z} components
  · Voice: {tone}
  · Saved to: ./DESIGN.md

Next: hand this to whatever skill builds your deck / site / email.
```

## Decision tree

```
User asks for extraction
  │
  ├─ URL provided?
  │   ├─ Yes → normalize to https://
  │   └─ No  → ask, or look up via search
  │
  ├─ Hosted extractor available?
  │   ├─ Yes → deep-link the user, wait for done
  │   └─ No  → run pipeline directly (Path B)
  │
  ├─ Extraction succeeded?
  │   ├─ Yes → save + hand off
  │   └─ No  → see error handling
  │
  └─ User's actual goal known?
      ├─ Yes → recommend the next skill
      └─ No  → ask what they want to build with this
```

## Error handling

Tell the user what happened. Never fail silently.

| Failure | Symptom | Recovery |
|---|---|---|
| Invalid URL | `new URL()` throws | Ask user for the full homepage URL |
| Site behind login | 403 / empty result | Try `/about`, `/press`, or ask user for a brand PDF |
| Timeout (>30s) | API hangs | Abort at 45s. Tell user. Retry once or fall back to a public subpage |
| Rate limit (429) | Firecrawl returns 429 | Back off 60s, retry once |
| Geo-redirect (Nike → German) | `<html lang="de">` returned | Pass `location: { country: 'US', languages: ['en-US','en'] }` to Firecrawl |
| Logo URL broken | Image 404s | Fall back to favicon |
| LLM fails | Rationale step errors | Save token-only DESIGN.md and tell user rationale is missing |
| Wrong primary color | CSS scrape returns a CTA-button color, not the real brand | Send screenshot to LLM and ask for a `colors_override` JSON patch |

## Output format

The DESIGN.md is a single file. The shape:

```yaml
---
version: alpha
name: <Brand>
source_url: <URL>
extracted_at: <ISO timestamp>
color_scheme: light | dark

colors:
  primary: "#XXXXXX"
  secondary: "#XXXXXX"
  tertiary: "#XXXXXX"
  neutral: "#XXXXXX"
  surface: "#FFFFFF"
  on-surface: "#XXXXXX"
  link: "#XXXXXX"
  error: "#XXXXXX"

color_scales:
  primary:    { 50: "...", 100: "...", ..., 900: "..." }
  secondary:  { 50: "...", ..., 900: "..." }
  tertiary:   { 50: "...", ..., 900: "..." }

typography:
  display:      { fontFamily, fontSize, fontWeight, lineHeight, letterSpacing }
  headline-lg:  { ... }
  headline-md:  { ... }
  headline-sm:  { ... }
  body-lg:      { ... }
  body-md:      { ... }
  body-sm:      { ... }
  label-md:     { ... }
  label-sm:     { ... }

rounded:   { none, sm, md, lg, xl, full }
spacing:   { 0, xs, sm, md, lg, xl, 2xl }
layout:    { max_width, gutter, container_padding, grid_columns, grid_gap }
elevation: { flat, sm, md, lg }
motion:    { duration_fast, duration_base, duration_slow, easing }

components:
  button-primary:        { backgroundColor, textColor, rounded, padding }
  button-primary-hover:  { backgroundColor, textColor }
  button-secondary:      { ... }
  button-ghost:          { ... }
  input:                 { ... }
  card:                  { ... }
  chip:                  { ... }
  link:                  { textColor, textDecoration, textDecorationHover }

voice:
  tone: "..."
  energy: calm | energetic | bold | playful | confident | quiet
  audience: "..."
  perspective: first-person | second-person | third-person
  reading_level: plain | conversational | technical | editorial
  sample_copy: [...]

vocabulary:
  prefer: [...]   # 1-3 word distinctive vocabulary
  avoid: [...]    # words that contradict the brand

brand:
  logo_primary: "<URL>"
  favicon: "<URL>"
  og_image: "<URL>"
  aesthetic: "..."

imagery:
  style: "..."
  subjects: "..."
  treatment: "..."
  avoid: "..."

dataviz_palette:
  categorical: ["#XXXXXX", ...]
  sequential:  ["#XXXXXX", ...]
  notes: "..."

guidelines:
  - { url, label, bucket }   # official brand pages found
---

# <Brand>

## Overview
...

## Colors
- **Primary (#XXXXXX):** role, when to use, when not to
...

## Typography
- **Headlines:** ...
- **Body:** ...

## Layout
...

## Elevation & Motion
...

## Shapes
...

## Components
- **Button (primary):** uses `{colors.primary}` background, `{rounded.md}` corners
...

## Do's and Don'ts
- Do ...
- Don't ...

## Voice & Vocabulary
**Tone:** ... **Energy:** ... **Audience:** ...
**Prefer:** `word1`, `word2`, ...
**Avoid:** `word1`, `word2`, ...

## Imagery
...

## Data viz
...
```

## Notes

- **The format matters.** Use the Stitch v=alpha schema. Token names follow Stitch conventions: `primary` not `brand-primary`, `headline-lg` not `h1`.
- **Vision is non-optional.** CSS-scraped primary colors are wrong ~30% of the time. A brand's primary is often *not* the most-used CSS variable — it's the one humans see as the brand. Always pass a screenshot to the LLM and let it override.
- **Vocabulary is single words, sample_copy is sentences.** Don't conflate. Vocabulary entries should be ≤3 words.
- **Sample copy must be verbatim** from the page. No paraphrasing.
- **Lock the locale.** Sites like Nike, Apple, IKEA geo-redirect. Force US/EN at scrape time.
- **Strip nav/footer chrome** aggressively before feeding markdown to the LLM. "Subscribe", "Free shipping", "© 2026" pollute everything.
- **Logo luminance picks the cover background.** Light logo → dark surface. Dark logo → light surface. Don't apply `filter: invert` hacks — render the original.

## What this skill is NOT

- Not a deck builder. Hand the DESIGN.md to your deck-building skill.
- Not a site builder. Hand it to whatever generates your prospect site.
- Not a copywriter. The `voice` section guides a copywriting skill; it doesn't replace one.
- Not a Figma plugin. The DESIGN.md is the artefact. What downstream agents do with it is up to them.

## Related

- [Stitch DESIGN.md spec](https://stitch.withgoogle.com/docs/design-md/overview/) · the format
- [AGENTS.md](https://agents.md/) · the coding-agent counterpart
- [W3C Design Tokens](https://www.designtokens.org/) · the underlying token format DESIGN.md is inspired by
- [Firecrawl Branding v2](https://www.firecrawl.dev/blog/branding-format-v2) · the scraping engine this skill uses
