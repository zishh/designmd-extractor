# DESIGN.md extraction pipeline

Build your own DESIGN.md extractor in ~200 lines. Four steps:

1. Scrape with Firecrawl Branding v2
2. Capture screenshot for vision-based color correction
3. Synthesize rationale with a multimodal LLM
4. Assemble the DESIGN.md

## Prerequisites

- A [Firecrawl API key](https://firecrawl.dev) (free tier covers ~500 extractions)
- An LLM API key (OpenAI, Anthropic, or any vision-capable model)
- Node.js or Python (examples below in JavaScript)

## Step 1 · Scrape

```javascript
const FIRECRAWL_KEY = process.env.FIRECRAWL_API_KEY;

async function scrape(url) {
  const res = await fetch('https://api.firecrawl.dev/v2/scrape', {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${FIRECRAWL_KEY}`,
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      url,
      formats: [
        'branding',
        'markdown',
        'images',
        { type: 'screenshot', fullPage: false, quality: 70 }
      ],
      onlyMainContent: false,
      // Lock to US/EN to avoid geo-redirected scrapes (Nike, IKEA, Apple)
      location: { country: 'US', languages: ['en-US', 'en'] },
      headers: { 'Accept-Language': 'en-US,en;q=0.9' }
    })
  });
  const json = await res.json();
  if (!json.success) throw new Error(json.error || 'scrape failed');
  return json.data;
}

// Returns: { branding, markdown, images, screenshot, metadata }
```

The `branding` object has the shape:

```js
{
  colorScheme: 'light' | 'dark',
  colors: { primary, secondary, accent, background, textPrimary, link, ... },
  fonts: [{ family, count }, ...],
  typography: { fontFamilies, fontSizes, fontWeights, lineHeights },
  spacing: { baseUnit, borderRadius },
  components: { buttonPrimary, buttonSecondary, input },
  images: { logo, favicon, ogImage },
  personality: { tone, energy, targetAudience }
}
```

## Step 2 · Parse & normalise

```javascript
function parseBranding(b, meta, url) {
  const c = b.colors || {};
  const scheme = b.colorScheme || 'light';
  const colors = {
    primary: c.primary || c.accent || '#1A1A1A',
    secondary: c.secondary || '#6C7278',
    tertiary: c.accent || c.tertiary || c.link || '#B8422E',
    neutral: scheme === 'dark' ? c.background : '#F7F5F2',
    surface: scheme === 'dark' ? c.background : '#FFFFFF',
    'on-surface': c.textPrimary || (scheme === 'dark' ? '#FFFFFF' : '#1A1A1A'),
    link: c.link || c.primary,
    error: c.error || '#C43D2A'
  };

  // Generate 50-900 tint scales for primary/secondary/tertiary
  const color_scales = {
    primary:   buildScale(colors.primary),
    secondary: buildScale(colors.secondary),
    tertiary:  buildScale(colors.tertiary)
  };

  // Type ladder
  const generic = new Set(['sans-serif','serif','monospace','-apple-system','BlinkMacSystemFont','Segoe UI','Roboto','Helvetica Neue','Arial','Helvetica']);
  const fonts = (b.fonts || []).filter(f => f.family && !generic.has(f.family));
  const headFont = b.typography?.fontFamilies?.heading || fonts[0]?.family || 'Inter';
  const bodyFont = b.typography?.fontFamilies?.primary || fonts[0]?.family || 'Inter';

  // Sanitise body size — sometimes scrapers pick up a hero heading as body
  const rawBody = parsePx(b.typography?.fontSizes?.body, 16);
  const bodySize = (rawBody > 24 || rawBody < 12) ? 16 : rawBody;
  const h1Size = parsePx(b.typography?.fontSizes?.h1, 48);

  const typography = {
    'display':     { fontFamily: headFont, fontSize: Math.max(h1Size * 1.5, 72) + 'px', fontWeight: 600, lineHeight: 1, letterSpacing: '-0.03em' },
    'headline-lg': { fontFamily: headFont, fontSize: h1Size + 'px', fontWeight: 600, lineHeight: 1.1, letterSpacing: '-0.02em' },
    'headline-md': { fontFamily: headFont, fontSize: '32px', fontWeight: 600, lineHeight: 1.2 },
    'body-md':     { fontFamily: bodyFont, fontSize: bodySize + 'px', fontWeight: 400, lineHeight: 1.6 },
    'body-sm':     { fontFamily: bodyFont, fontSize: (bodySize - 2) + 'px', fontWeight: 400, lineHeight: 1.5 },
    'label-md':    { fontFamily: bodyFont, fontSize: (bodySize - 2) + 'px', fontWeight: 600, lineHeight: 1.3 },
    'label-sm':    { fontFamily: bodyFont, fontSize: (bodySize - 4) + 'px', fontWeight: 600, lineHeight: 1.3, letterSpacing: '0.06em' }
  };

  // Rounded scale
  const detectedRadius = parsePx(b.spacing?.borderRadius, 8);
  const rounded = {
    none: '0px',
    sm: Math.max(Math.round(detectedRadius * 0.5), 2) + 'px',
    md: detectedRadius + 'px',
    lg: Math.round(detectedRadius * 2) + 'px',
    xl: Math.round(detectedRadius * 3) + 'px',
    full: '9999px'
  };

  // Spacing scale
  const baseUnit = b.spacing?.baseUnit || 8;
  const spacing = {
    xs: (baseUnit / 2) + 'px',
    sm: baseUnit + 'px',
    md: (baseUnit * 2) + 'px',
    lg: (baseUnit * 4) + 'px',
    xl: (baseUnit * 8) + 'px'
  };

  return {
    name: meta.ogSiteName || new URL(url).hostname.replace(/^www\./, '').split('.')[0],
    url, scheme, colors, color_scales, typography, rounded, spacing,
    brand: {
      logo_primary: b.images?.logo || null,
      favicon: b.images?.favicon || null,
      og_image: b.images?.ogImage || null
    }
  };
}

function parsePx(v, fallback) {
  const m = String(v || '').match(/([\d.]+)\s*px/);
  return m ? parseFloat(m[1]) : fallback;
}

function buildScale(hex) {
  if (!hex || !hex.startsWith('#')) hex = '#888888';
  return {
    50:  mixColor(hex, '#FFFFFF', 0.92),
    100: mixColor(hex, '#FFFFFF', 0.82),
    200: mixColor(hex, '#FFFFFF', 0.65),
    300: mixColor(hex, '#FFFFFF', 0.48),
    400: mixColor(hex, '#FFFFFF', 0.25),
    500: hex,
    600: mixColor(hex, '#000000', 0.1),
    700: mixColor(hex, '#000000', 0.22),
    800: mixColor(hex, '#000000', 0.38),
    900: mixColor(hex, '#000000', 0.55)
  };
}

function mixColor(hex, target, ratio) {
  hex = hex.replace('#', '');
  if (hex.length === 3) hex = hex.split('').map(c => c + c).join('');
  target = target.replace('#', '');
  if (target.length === 3) target = target.split('').map(c => c + c).join('');
  const m = i => Math.round(parseInt(hex.substr(i, 2), 16) * (1 - ratio) + parseInt(target.substr(i, 2), 16) * ratio);
  return '#' + [0, 2, 4].map(i => m(i).toString(16).padStart(2, '0')).join('').toUpperCase();
}
```

## Step 3 · Synthesize rationale (vision-aware)

The LLM step does two things: writes the prose sections, AND validates the scraped colors by *seeing* the screenshot.

```javascript
async function writeRationale(parsed, markdown, meta, screenshot) {
  // Strip nav/footer chrome before feeding markdown to LLM
  const cleaned = cleanScrapedMarkdown(markdown);

  const prompt = `You are a senior brand strategist and design system author. Synthesise a DESIGN.md for the brand below.

${screenshot ? 'You have a screenshot of the brand homepage. Use it as the PRIMARY visual signal. The CSS-scraped colors can be wrong; the screenshot shows what the brand actually looks like. If the scraped primary doesn\\'t appear prominently in the screenshot, override it via colors_override.' : ''}

Return VALID JSON with these keys (no extras, no code fence):

{
  "overview": "3-4 sentences. What this brand is, who it serves, what its visual/verbal personality signals.",
  "aesthetic": "2-3 sentences describing the visual aesthetic concretely. No generic adjectives.",
  "colors_override": {
    "_explain": "Only populate if scraped colors visibly disagree with the brand's actual identity. Each entry includes a 1-sentence rationale. Empty {} if scrape looks correct.",
    "primary": { "hex": "#XXXXXX", "reason": "..." }
    // ... only the tokens that need correcting
  },
  "colors_prose": ["bullets like '- **Primary (#HEX):** role'"],
  "typography_prose": ["3-5 bullets"],
  "shapes_prose": "1-2 sentences",
  "layout_prose": "2-3 sentences",
  "dos_and_donts": ["8-12 rules. Brand-specific not generic."],
  "voice": {
    "tone": "3-5 adjectives",
    "energy": "calm|energetic|bold|playful|confident|quiet",
    "audience": "1 phrase",
    "perspective": "first|second|third-person",
    "reading_level": "plain|conversational|technical|editorial"
  },
  "vocabulary": {
    "prefer": ["1-3 word distinctive vocabulary, MAX 3 WORDS PER ITEM"],
    "avoid": ["words contradicting THIS brand specifically, not generic startup-speak"]
  },
  "sample_copy": ["4-6 verbatim lines from page. NEVER button labels, CTAs, footer chrome. ≥5 words each."],
  "imagery": { "style", "subjects", "treatment", "avoid" },
  "dataviz_palette": {
    "categorical": ["5-7 hex values anchored on brand primary/secondary/tertiary"],
    "sequential": ["5 hex values, single-hue scale on primary"],
    "notes": "1 sentence on chart style"
  }
}

Context:
BRAND: ${parsed.name}
URL: ${parsed.url}
Scheme: ${parsed.scheme}
Primary (scraped): ${parsed.colors.primary}
Heading font: ${parsed.typography['headline-lg'].fontFamily}

PAGE CONTENT (cleaned):
${cleaned}`;

  // Multimodal: send screenshot if we have one
  const content = screenshot
    ? [
        { type: 'image_url', image_url: { url: screenshot } },
        { type: 'text', text: prompt }
      ]
    : prompt;

  const res = await fetch('https://api.openai.com/v1/chat/completions', {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${process.env.OPENAI_API_KEY}`,
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      model: 'gpt-4o',
      messages: [{ role: 'user', content }],
      response_format: { type: 'json_object' }
    })
  });
  const data = await res.json();
  return JSON.parse(data.choices[0].message.content);
}

function cleanScrapedMarkdown(md) {
  if (!md) return '';
  return md
    .replace(/!\[[^\]]*\]\([^)]+\)/g, '')
    .replace(/\[([^\]]+)\]\([^)]+\)/g, '$1')
    .replace(/^#+ +/gm, '')
    .split('\n')
    .filter(line => {
      const l = line.trim();
      if (!l || l.length < 4) return false;
      if (/^(menu|skip to|sign in|log in|cart|search|home|cookie|subscribe|sign up|newsletter|free shipping|free returns|©|copyright|privacy policy|terms of service)/i.test(l)) return false;
      if (/^[A-Z\s]+$/.test(l) && l.length < 20) return false; // BUTTON LABELS
      if (/^(https?:\/\/|\S+@\S+|[+\d\s\-()]+)$/.test(l)) return false;
      if (/^[$£€¥\d.,\s]+$/.test(l)) return false; // pure prices
      return true;
    })
    .join('\n')
    .replace(/\n{3,}/g, '\n\n')
    .slice(0, 7000);
}

// Apply LLM color overrides if it flagged scrape errors
function applyColorOverrides(parsed, rationale) {
  const overrides = rationale.colors_override || {};
  for (const token of ['primary', 'secondary', 'tertiary', 'neutral', 'on-surface']) {
    const o = overrides[token];
    if (o?.hex && /^#[0-9A-Fa-f]{3,6}$/.test(o.hex)) {
      parsed.colors[token] = o.hex.toUpperCase();
    }
  }
  // Regenerate scales after override
  parsed.color_scales = {
    primary:   buildScale(parsed.colors.primary),
    secondary: buildScale(parsed.colors.secondary),
    tertiary:  buildScale(parsed.colors.tertiary)
  };
  return parsed;
}
```

## Step 4 · Assemble the DESIGN.md

```javascript
function buildDesignMd(p, r) {
  const yamlMap = (obj, indent = '  ') =>
    Object.entries(obj || {})
      .filter(([, v]) => v !== undefined && v !== null && v !== '')
      .map(([k, v]) => {
        if (typeof v === 'object' && !Array.isArray(v)) {
          return `${indent}${k}:\n${yamlMap(v, indent + '  ')}`;
        }
        if (Array.isArray(v)) {
          return `${indent}${k}:\n${v.map(i => `${indent}  - ${JSON.stringify(i)}`).join('\n')}`;
        }
        const needsQuote = /[#:{}\[\],&*!|>%@`]/.test(String(v)) || /^\s|\s$/.test(String(v));
        return `${indent}${k}: ${needsQuote ? JSON.stringify(v) : v}`;
      })
      .join('\n');

  return `---
version: alpha
name: ${p.name}
source_url: ${p.url}
extracted_at: ${new Date().toISOString()}
color_scheme: ${p.scheme}

colors:
${yamlMap(p.colors)}

color_scales:
${Object.entries(p.color_scales).map(([k, v]) => `  ${k}:\n${yamlMap(v, '    ')}`).join('\n')}

typography:
${Object.entries(p.typography).map(([k, v]) => `  ${k}:\n${yamlMap(v, '    ')}`).join('\n')}

rounded:
${yamlMap(p.rounded)}

spacing:
${yamlMap(p.spacing)}

voice:
${yamlMap(r.voice || {})}

vocabulary:
${yamlMap(r.vocabulary || {})}

brand:
${yamlMap(p.brand)}

imagery:
${yamlMap(r.imagery || {})}

dataviz_palette:
${yamlMap(r.dataviz_palette || {})}
---

# ${p.name}

## Overview

${r.overview || ''}

## Colors

${(r.colors_prose || []).join('\n')}

## Typography

${(r.typography_prose || []).join('\n')}

## Shapes

${r.shapes_prose || ''}

## Components

- **Button (primary):** uses \`{colors.primary}\` background, \`{rounded.md}\` corners
- **Input:** uses \`{colors.surface}\` background, 1px border
- **Card:** uses \`{colors.surface}\`, hairline border, \`{rounded.md}\` corners
- **Chip:** uses primary-tinted background, \`{rounded.full}\` corners

## Do's and Don'ts

${(r.dos_and_donts || []).map(d => `- ${d}`).join('\n')}

## Voice & Vocabulary

**Tone:** ${r.voice?.tone || 'n/a'}. **Energy:** ${r.voice?.energy || 'n/a'}. **Audience:** ${r.voice?.audience || 'n/a'}.

${r.vocabulary?.prefer?.length ? `**Prefer:** ${r.vocabulary.prefer.map(w => `\`${w}\``).join(', ')}.` : ''}
${r.vocabulary?.avoid?.length ? `**Avoid:** ${r.vocabulary.avoid.map(w => `\`${w}\``).join(', ')}.` : ''}

## Imagery

${r.imagery?.style ? `**Style:** ${r.imagery.style}. ` : ''}${r.imagery?.subjects ? `**Subjects:** ${r.imagery.subjects}. ` : ''}${r.imagery?.treatment ? `**Treatment:** ${r.imagery.treatment}.` : ''}

## Data viz

${r.dataviz_palette?.notes || ''}
`;
}
```

## Putting it together

```javascript
async function extract(url) {
  const data = await scrape(url);
  const parsed = parseBranding(data.branding, data.metadata, url);
  const rationale = await writeRationale(parsed, data.markdown, data.metadata, data.screenshot);
  applyColorOverrides(parsed, rationale);
  const designMd = buildDesignMd(parsed, rationale);
  return designMd;
}

// Usage
const md = await extract('https://www.tatcha.com');
console.log(md);
// → write to ./DESIGN.md or pipe into your generator
```

That's it. ~250 lines for a working extractor.

## What to add next

- **Gallery / cache** — store extractions in a DB so you don't re-scrape the same brand twice
- **Refinement loop** — let users click a token and prompt the LLM to adjust it
- **Co-brand pairing** — keep a canonical `your-brand.md` and pair it with merchant extractions
- **Tone matrix** — situational voice (error / onboarding / marketing / legal)
- **Format modes** — `deck`, `email`, `pitch` sections with format-specific rules
- **Token outputs** — pre-generate `tokens.css`, `tokens.tailwind.js`, Figma variables
