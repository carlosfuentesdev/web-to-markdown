<div align="center">

# 📄 web-to-markdown

**Turn any web page or raw HTML into clean, dense, LLM-ready Markdown.**
Strips the navigation, cookie banners, ads and footers; keeps the headings,
lists, code blocks, links and tables. Runs at the edge (Cloudflare Workers) and
in your terminal.

[![npm](https://img.shields.io/npm/v/@karlangas12/web-to-markdown?color=cb3837&logo=npm)](https://www.npmjs.com/package/@karlangas12/web-to-markdown)
[![tests](https://img.shields.io/badge/tests-88%20passing-brightgreen)](#testing)
[![latency](https://img.shields.io/badge/html%E2%86%92md-~3ms-blue)](#performance)
[![license](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
[![node](https://img.shields.io/badge/node-%E2%89%A520.19-brightgreen)](https://nodejs.org)
[![zero telemetry](https://img.shields.io/badge/telemetry-none-success)](#privacy)

[Quick start](#quick-start) · [CLI](#cli) · [SDK](#sdk) · [Deploy](#deploy-it-on-your-own-worker) · [Limitations](#honest-limitations) · [Español](README.es.md)

</div>

```
  https://a-page.com/article          # ...or a blob of raw HTML
            │
            ▼
   ┌───────────────────┐   strip nav / header / footer / aside / ads / cookies
   │  web-to-markdown  │   keep h1–h6, lists, code, links, tables (GFM)
   └───────────────────┘   collapse whitespace · estimate tokens
            │
            ▼
   # Clean Markdown, ready to paste into a context window
```

---

## Why

Feeding a raw web page to an LLM is expensive and lossy. A typical article page
is 90% chrome — menus, cookie notices, "related posts", tracking scripts — and
the HTML markup itself burns tokens that carry no meaning. You pay for all of it
and the model reads around it.

`web-to-markdown` does one thing: it extracts the actual content and emits the
densest faithful Markdown it can, so a context window holds more signal per
token. No headless browser, no heavyweight parser — a small AST pass that runs
in **single-digit milliseconds** and deploys to the edge at zero idle cost.

It's built for the places that consume context: Cursor, Claude Code, RAG
pipelines, and autonomous agents that need to read a page mid-task.

## Quick start

Convert a URL straight from your terminal — no install:

```bash
npx @karlangas12/web-to-markdown https://example.com/article
```

Or use it as a library:

```bash
npm install @karlangas12/web-to-markdown
```

```ts
import { convertUrl } from '@karlangas12/web-to-markdown';

const { markdown } = await convertUrl('https://example.com/article');
console.log(markdown);
```

## CLI

```bash
web-to-markdown <url>                 # download and convert a URL
web-to-markdown page.html             # convert a local HTML file
cat page.html | web-to-markdown -     # convert HTML from stdin
```

| Flag | Effect |
| --- | --- |
| `-o, --output <file>` | Write to a file instead of stdout |
| `--images` | Keep images as `![alt](src)` (dropped by default) |
| `--json` / `--metadata` | Emit `{ markdown, metadata }` JSON instead of raw Markdown |
| `--timeout <ms>` | Download timeout (default `5000`) |
| `--user-agent <ua>` | Override the User-Agent sent when fetching |
| `-h, --help` · `-v, --version` | Help / version |

```bash
# Save an article, images included, as a file
web-to-markdown https://example.com/post --images -o post.md

# Get metadata (title, description, canonical, published date, token estimate)
web-to-markdown https://example.com/post --json > post.json
```

Markdown goes to **stdout**; status lines go to **stderr** — so pipes stay clean.

## SDK

Everything the CLI uses is exported and dependency-light (one HTML
parser, one validator). It's synchronous for HTML, async only when it has to
fetch.

```ts
import {
  convertHtml,      // (html, options?) => { markdown, metadata }
  convertUrl,       // (url, options?) => Promise<{ markdown, metadata }>
  fetchHtml,        // (url, options?) => Promise<{ html, url }>
  estimateTokens,   // rough token count for any string
  ConvertError,     // typed errors with a stable `code`
} from '@karlangas12/web-to-markdown';

// From raw HTML (no network) — great for scrapers you already run
const { markdown, metadata } = convertHtml(rawHtml, {
  includeImages: false,
  extractMetadata: true,
  baseUrl: 'https://example.com/article',   // resolves relative links
});

// From a URL, with an injectable fetch (handy in tests)
const page = await convertUrl('https://example.com', {
  timeoutMs: 4000,
  fetchImpl: myFetch,
});
```

### Options

| Option | Default | Meaning |
| --- | --- | --- |
| `includeImages` | `false` | Emit images as `![alt](src)` |
| `extractMetadata` | `false` | Compute the `metadata` object |
| `baseUrl` | — | Base for resolving relative links/images (auto-filled by `convertUrl`) |
| `timeoutMs` | `5000` | Fetch timeout (`convertUrl` / `fetchHtml`) |
| `maxBytes` | `5 MB` | Hard cap on the downloaded response |
| `userAgent` | identifiable UA | User-Agent header sent when fetching |

## What it does

**Removes the noise.** `script`, `style`, `iframe`, `svg`, `form` and friends
go first. Then `nav`, `aside`, page `header`/`footer`, and any container whose
`class`/`id`/`role` reads as chrome — `cookie-banner`, `ad-container`,
`newsletter`, `sidebar`, `related`, … — matched by whole token, so `gradient`
isn't mistaken for `ad` and an `entry-header` that carries the title survives.

**Keeps the meaning.** Headings map to `#`–`######`, ordered/unordered lists
nest with correct indentation, `<pre><code class="language-x">` becomes a fenced
block with its language, blockquotes get `>`, and tables become GitHub-flavored
Markdown with escaped pipes.

**Shrinks the tokens.** Redundant whitespace collapses, trailing spaces go, runs
of blank lines fold to a single paragraph break. The result is Markdown a model
reads cleanly with nothing spent on layout.

**Reads the metadata.** Optionally returns title (Open Graph → `<title>` →
first `<h1>`), description, canonical URL, detected publish date (normalized to
ISO 8601), word count, a fast token estimate and reading time.

### Framework-hydrated pages

**Recovers content a SPA left behind — without running any JavaScript.** When
the visible DOM comes back essentially empty (the classic
`<div id="root"></div>`), it looks for the data the framework already
serialized into the HTML for its own hydration, and reads that instead. Four
sources, tried in order of how much they can be trusted:

| Source | What it is |
| --- | --- |
| `application/ld+json` | schema.org JSON-LD. A real standard, explicitly labelled, framework-independent — by far the most reliable, so it wins when several are present. |
| `__NEXT_DATA__` | Next.js Pages Router. One well-formed JSON blob. |
| `self.__next_f.push(...)` | Next.js App Router (RSC). A chunked, escaped stream; prose is recovered from it best-effort, since the format is neither public nor stable. |
| `window.__NUXT__` | Nuxt, and only when that value happens to be JSON. Sometimes it's a self-invoking function instead, and then it's skipped rather than evaluated. |

Be clear about what this is and isn't. It is **parsing text that already
arrived in the response** — no JS engine, no browser, no evaluation of
anything. It is not rendering, and it is not a general answer to "handle
JavaScript sites". If a page fetches its content after load, or hides it behind
a framework this doesn't recognise, you get the same empty result as before.
The fallback only kicks in when the normal extraction yields under 200
characters, and only replaces it when it actually recovers more text — a short
but legitimate page is never traded for stray fragments of a JSON blob.

**Refuses to touch your internal network.** URLs pointing at loopback, private
or link-local addresses — `127.0.0.1`, `10.0.0.0/8`, `172.16.0.0/12`,
`192.168.0.0/16`, `169.254.0.0/16` (which includes the `169.254.169.254` cloud
metadata endpoint), `localhost`, `::1`, `fc00::/7`, `fe80::/10` — are rejected
before any request goes out. This is deliberate, not configurable: this library
is built to be handed URLs that came from your users, and without that filter it
would be an SSRF proxy into whatever network you run it on. Every redirect hop
is re-checked too, so a public URL can't bounce you somewhere private. On
Node.js the hostname is also resolved and each resulting IP is checked, which
catches public domains that quietly point at `127.0.0.1`; on Cloudflare Workers,
where no DNS resolver is exposed, only the literal check applies.

## Deploy it on your own Worker

The conversion core uses only web-standard APIs, so it also runs on Cloudflare
Workers. [`examples/cloudflare-worker`](https://github.com/carlosfuentesdev/web-to-markdown/tree/main/examples/cloudflare-worker)
is a minimal Worker you can deploy to your own account.

It is deliberately unauthenticated. Before making it public, add authentication
and a rate limit, and restrict which addresses it can fetch.

The hosted API that used to be offered with this package is closed to new users.

## Performance

Conversion is pure CPU on the request path, so the budget is tight: the target
is **under 10 ms for a standard document**. Measured on Node 22 / Windows 11, a
14.5 KB article page (≈2 000 tokens of output), 2 000 iterations:

| | mean | p50 | p90 | **p99** |
| --- | --- | --- | --- | --- |
| HTML → Markdown (+ metadata) | 3.1 ms | 2.9 ms | 4.4 ms | **5.4 ms** |

Cost scales roughly with document size (~n·log n in practice); a very large
58 KB page runs ~19 ms. The `convertUrl` path adds the network fetch, bounded by
the 5 s timeout and the 5 MB size cap. No headless browser is ever launched.

## Privacy

The library and CLI make exactly one network call — the page you asked for —
and only in `convertUrl`. `convertHtml` touches no network at all. No telemetry,
no analytics, nothing phones home. What you deploy on your own Worker is yours.

## Part of a combo

`web-to-markdown` is part of a small toolkit for people wiring up AI
agents. They compose:

- **[openapi-to-mcp](https://www.npmjs.com/package/@karlangas12/openapi-to-mcp)** — turn any OpenAPI spec into a live MCP server.
- **[mcp-shield-proxy](https://github.com/carlosfuentesdev/mcp-shield-proxy)** — a local firewall that inspects what your MCP tools do.
- **web-to-markdown** — feed those tools clean, dense context from the web.

## Honest limitations

Worth reading before you rely on this.

- **It's a heuristic extractor, not a renderer.** It reads the HTML you give it
  and **never executes JavaScript** — there is no JS engine and no browser
  anywhere in this package. When a client-rendered page ships an empty
  `<div id="root">`, it falls back to reading the data the framework already
  serialized into the response (see [Framework-hydrated pages](#framework-hydrated-pages)),
  which covers a good share of Next.js and Nuxt sites but not all of them. A
  page whose content only exists after its own code runs — fetched on mount,
  say — still has nothing to extract, and no amount of parsing will change
  that. For those you need a headless browser upstream, which this
  deliberately isn't.
- **Content selection is rules-based.** Whole-token class/id matching plus a
  `<main>`/`<article>` density pick handles the common cases well; an unusual
  layout can still leak a stray sidebar or clip a section. It's not a trained
  readability model.
- **The token count is an estimate.** A ~4-chars-per-token heuristic, close
  enough to size a context window — not a real BPE tokenizer, so don't bill on
  it.
- **Tables and code assume valid HTML.** Deeply malformed markup, or `<`
  characters left unescaped inside `<pre>`, can still confuse any HTML parser.

## Testing

```bash
npm test          # 91 tests
npm run typecheck # strict TypeScript, no emit
npm run build     # compile the publishable SDK + CLI to dist/
```

## License

MIT — see [LICENSE](LICENSE).
