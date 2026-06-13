# Framework Analyzer — BYOK / Frontend-Only Reimplementation Spec

Status: draft v1 · Target: ground-up rewrite of the current FastAPI prototype as a
static, bring-your-own-key web app backed by a public GitHub skills library.

---

## 1. Goals & non-goals

### Goals
- **No backend.** The entire app is static assets servable from GitHub Pages (or any
  static host / CDN). No server process, no `.env`, no secrets at rest on a server.
- **BYOK.** The user supplies their own **OpenRouter** API key, stored only in their
  browser. All LLM calls go browser → OpenRouter directly.
- **Skills live in a public GitHub repo.** The FrameworkSkill library is data, versioned
  and PR-curated, fetched at runtime as raw JSON. Adding/improving skills is a docs-style
  contribution, decoupled from app releases.
- **Preserve the product.** Same five capabilities as today: recommend, analyze,
  synthesize, discover, build. Same FrameworkSkill schema. Same chat-style UX.
- **Keep it buildless.** Plain JavaScript with `// @ts-check` + JSDoc typedefs for the
  schema and LLM response shapes. No npm/Vite/tsc required to ship.

### Non-goals
- No accounts, no login, no analytics, no server-side persistence.
- No live SEP scraping (impossible from the browser; see §3.3).
- No automated PR creation (contribution is manual copy-paste; see §6.4).

---

## 2. Architecture overview

```
┌────────────────────────────────────────────────────────────────┐
│  Browser (static app on GitHub Pages)                          │
│                                                                │
│   UI (chat)  ──►  Orchestrator  ──►  Provider client (OpenRouter)│──► OpenRouter API
│      ▲              │   │  │                                    │      (user's key)
│      │              │   │  └─► Skills loader ──────────────────┼──► raw.githubusercontent
│      │              │   │         (manifest + skill JSON)       │      / jsDelivr CDN
│      │              │   └─► Sources (build only) ──────────────┼──► Wikipedia REST (origin=*)
│      │              │                                          │
│   localStorage  ◄───┘  (BYOK key, model config, chat history,  │
│                         personal/built skills cache)           │
└────────────────────────────────────────────────────────────────┘
```

Two repositories:

1. **`framework-analyzer-app`** — the static frontend (this spec, §5).
2. **`framework-skills`** — the public skills library: manifest + per-skill versioned
   JSON, PR-curated (this spec, §3).

The app reads from `framework-skills` at runtime; it never writes to it. Contribution
back is a manual GitHub PR the user opens with exported JSON (§6.4).

---

## 3. The skills library repo (`framework-skills`)

### 3.1 Layout

```
framework-skills/
  index.json                     # manifest — the catalog the app loads first
  schema/
    framework-skill.schema.json  # JSON Schema for validation (CI + optional client)
  skills/
    stoicism/
      v1.json
      v2.json
      latest.json                # copy of the newest approved version
    first-principles/
      v1.json
      latest.json
    ...
  CONTRIBUTING.md                # how to add/improve a skill, PR checklist
  .github/workflows/validate.yml # CI: validate every skill against the schema
```

Mirrors today's `skill_library/` layout (`<slug>/vN.json` + `latest.json`) so the existing
five fallback skills port over directly (§9).

### 3.2 Manifest (`index.json`)

There is no directory listing over HTTP, so the app cannot enumerate `skills/`. The
manifest is the source of truth for "what skills exist."

```jsonc
{
  "schema_version": 2,
  "generated_at": "2026-06-04T00:00:00Z",
  "skills": [
    {
      "name": "Stoicism",
      "slug": "stoicism",
      "version": 2,
      "description": "Ancient Greek/Roman philosophy focused on virtue, reason...",
      "domains": ["philosophy", "ethics", "resilience"],
      "review_status": "approved",
      "path": "skills/stoicism/latest.json"
    }
    // ...
  ]
}
```

Recommendation/discovery only need name + description + domains, so the **manifest alone is
enough to render the catalog and run recommendation** — full skill JSON is fetched lazily
only for skills actually being applied (§4.2). This keeps first paint cheap.

`generated_at` (or a content hash) is the cache key the app stores in localStorage to
decide whether to refetch (§7.3). The manifest can be regenerated from the `skills/` tree
by a small script in CI so it never drifts from the files.

### 3.3 Fetch transport & CORS

Both of these send `access-control-allow-origin: *`, so either works from the browser:
- `https://raw.githubusercontent.com/<owner>/framework-skills/main/<path>`
- `https://cdn.jsdelivr.net/gh/<owner>/framework-skills@main/<path>` (CDN-cached, preferred
  for read; supports `@<tag>` pinning for reproducibility)

Default to **jsDelivr** for caching and pin to a tag/release for stability; fall back to
`raw.githubusercontent.com` if jsDelivr errors.

> SEP (`plato.stanford.edu`) sends no CORS headers → browser fetch is blocked. This is why
> live SEP sourcing is dropped and building grounds on Wikipedia + LLM fallback (§6.2).

### 3.4 FrameworkSkill schema (unchanged from today)

Carried over verbatim (`schema_version: 2`):

| Field | Type | Notes |
|---|---|---|
| `name` | string | |
| `version` | int | bumped per regeneration |
| `schema_version` | int | currently `2` |
| `description` | string | shown in catalog/manifest |
| `domains` | string[] | multi-domain tags |
| `core_claims` | string[] | distinctive, non-platitude assertions |
| `key_vocabulary` | object | term → definition; nested objects allowed |
| `operative_procedure` | string[] | framework-shaped steps using its own vocabulary |
| `canonical_examples` | {problem, analysis}[] | from source only; never invented |
| `failure_modes` | string[] | |
| `scope_and_limits` | string | |
| `source_texts` | {title, url?, kind}[] | kind ∈ primary/secondary/tertiary |
| `relationships` | {related, ancestors, descendants, rivals, composes_with} | string[] each |
| `built_at` | ISO string | |
| `builder_model` | string | |
| `review_status` | "approved" \| "needs_attention" | |
| `source_summary` | string | trimmed extracted text |

A JSON Schema file (`schema/framework-skill.schema.json`) enforces this in repo CI and can
optionally validate client-built skills before export.

### 3.5 Versioning & review

- Each accepted change writes `vN.json` and updates `latest.json` (same as today).
- CI validates every changed skill against the schema and fails the PR on violation.
- `review_status: "needs_attention"` skills are listed but visibly flagged in the UI.

---

## 4. Core analysis pipeline (client-side port)

The five LLM roles port from `engine/` + `prompts/` with their **prompts unchanged**. Only
the transport changes: `asyncio.to_thread(call_llm…)` → `await fetch` to OpenRouter.

### 4.1 Provider client (`provider.js`)

Single module wrapping OpenRouter's `POST /api/v1/chat/completions`.

- `callLLM(system, user, {model, temperature, maxTokens})` → text.
- `callLLMJson(system, user, {model, temperature, maxTokens})` → parsed object, using
  `response_format: {type: "json_object"}` (preserve today's JSON mode). Mirror the
  defensive coercion helpers (`asList`, `asDict`, `asExamples`, …) as JS so malformed LLM
  JSON degrades gracefully instead of throwing deep in the UI.
- Reads key + per-role model from settings (§7.1). Sends OpenRouter's recommended
  `HTTP-Referer` / `X-Title` headers for attribution.
- Per-call timeout via `AbortController` (port the 45–50s timeouts).
- Concurrency: analyses run in parallel via `Promise.allSettled` (today's
  `asyncio.gather(return_exceptions=True)` semantics — one framework failing yields an
  error card, not a dead request).

### 4.2 The `analyze` flow (the main path)

Ports `POST /api/analyze`:

1. **Resolve skills.** Manual mode → use the selected names from the manifest. Auto mode →
   **recommend** (§4.3) over the manifest catalog, take top 3.
2. **Lazy-load full skill JSON** for the selected skills from the repo (manifest only has
   summaries). Cache in localStorage (§7.3).
3. **Apply** each skill in parallel (§4.4), passing the relevance rationale per skill.
4. **Synthesize** if >1 skill (§4.5).
5. Render recommendation banner → per-framework analysis cards → synthesis card.
6. If "discover" is toggled, kick off the discovery pipeline in the background (§6),
   updating the UI as it resolves — replaces today's server task + polling with an
   in-page async job (no `/api/discoveries/{id}` needed).

### 4.3 Recommend
`prompts/recommendation.py` → catalog (from manifest) + problem → JSON
`{recommendations:[{name,reason}]}`. Filter to names present in the manifest.

### 4.4 Analyze (apply one skill)
`prompts/analysis.py` + `ANALYZER_SYSTEM_PROMPT`. Input payload = the full FrameworkSkill +
problem + relevance rationale (same JSON the Python `analyzer_input` builds). Output is
free-form markdown rendered into a collapsible card (today's `addCollapsibleMessage`).

### 4.5 Synthesize
`prompts/synthesis.py` — convergences / conflicts / orthogonal insights / overall. Only
when ≥2 analyses.

> **Optional enhancement:** stream the analyze/synthesis calls
> (`stream: true`) so cards fill token-by-token. Not in today's app; nice-to-have.

---

## 5. Frontend app (`framework-analyzer-app`)

### 5.1 Stack
- Plain JS modules, `// @ts-check` at the top of each file, JSDoc `@typedef` for the
  FrameworkSkill and every LLM response shape (the one thing worth typing). `jsconfig.json`
  turns on editor type-checking. **No build step** — files are served as-is.
- Single `index.html` + ES modules (`<script type="module">`). Plain CSS (port today's
  stylesheet). No component framework.

### 5.2 File layout
```
framework-analyzer-app/
  index.html
  jsconfig.json
  css/styles.css
  js/
    main.js          # bootstrap, wiring
    ui.js            # DOM rendering: chat cards, collapse/copy, catalog tags, settings
    state.js         # localStorage: key, models, chat history, skill cache, built skills
    provider.js      # OpenRouter client (§4.1)
    skills.js        # manifest + skill loader, caching, validation
    orchestrator.js  # analyze flow (recommend → apply → synthesize → discover)
    discovery.js     # discover + build pipeline (§6)
    sources.js       # Wikipedia REST fetch (§6.2)
    types.js         # JSDoc @typedefs only (FrameworkSkill, LLM responses, settings)
    coerce.js        # defensive JSON coercion helpers ported from builder.py
  CONFIG.js          # repo owner/name, CDN base, default models — single edit point
```

### 5.3 UI (port today's `index.html`, plus settings)
- Chat column with user / system / framework-reply (collapsible, copy-as-markdown) / error
  cards — **keep as-is**.
- Auto-recommend ↔ Manual-select toggle; framework tags from the manifest — **keep**.
- "Discover new frameworks" checkbox — **keep**, now driving the client-side job.
- Chat history in localStorage — **keep** (today's `chatCards` model).
- **New: Settings panel** — OpenRouter API key field (password input, "stored only in this
  browser" note), per-role model selectors (recommend/analyze/synthesize/discover/build,
  defaulting to one model), and a "Test key" button hitting a cheap endpoint.
- **New: empty-key state** — if no key is set, the composer is disabled with a prompt to
  add one in settings.
- **New: skill detail view** — click a tag to inspect the full skill (claims, vocabulary,
  procedure, provenance, review status).

---

## 6. Discovery + build (client-side)

Replaces the server background task. Runs in-page as an async job with live status cards.

### 6.1 Discover
`prompts/discovery.py` → problem + manifest catalog → JSON `{discoveries:[{name, relevance,
suggested_wikipedia, suggested_sep_search}]}`. Dedupe against manifest names. (`suggested_sep_search`
is retained in the prompt output but unused for sourcing now.)

### 6.2 Build — grounding: **Wikipedia + LLM fallback**
For each discovered framework:
1. **Try Wikipedia.** Fetch via the CORS-friendly REST/`api.php?origin=*`
   (`suggested_wikipedia` → article extract). Port `extract → build → critic` (with one
   retry) over that text.
2. **Fallback to LLM knowledge.** If the article is missing/disambiguation/thin, build from
   the model's own knowledge (no fetched source), and force `review_status:
   "needs_attention"` so it's clearly marked unverified.
3. `source_texts` records whichever grounding was used (Wikipedia tertiary, or none).

Ports `engine/builder.py` (`_call_builder`, `_review_skill`, `_skill_dict_from_response`,
coercion) and `sources/` minus SEP.

### 6.3 Where built skills live
The browser can't write to the public repo. Built skills are stored in **localStorage as a
personal library**, merged into the in-memory catalog alongside repo skills, and visibly
tagged "local / unverified." They persist for that browser only.

### 6.4 Contribute back — **manual PR via export**
Each locally built skill gets an **Export** action that:
- Validates against the JSON Schema (§3.4) and shows any issues.
- Offers **Download `vN.json`** and **Copy JSON**.
- Deep-links to the repo with a prefilled flow: GitHub "create new file" URL at
  `skills/<slug>/v1.json` and/or a "Contribute a skill" issue template prefilled with the
  JSON, plus a link to `CONTRIBUTING.md`.
- No GitHub auth, no tokens in the app. The maintainer reviews the PR; CI validates it.

---

## 7. State, persistence, security

### 7.1 Settings (localStorage)
```jsonc
{
  "openrouter_key": "sk-or-...",
  "models": {
    "recommendation": "…", "analysis": "…", "synthesis": "…",
    "discovery": "…", "builder": "…"
  }
}
```
Default all five roles to one model (configurable in `CONFIG.js`).

### 7.2 Chat history
Today's `chatCards` array under a versioned key — **ported unchanged**.

### 7.3 Skill cache
- Manifest cached with its `generated_at`/hash; refetch only when the remote key changes
  (or on manual "refresh skills").
- Full skill JSON cached by `slug@version`; immutable per version so cache-forever is safe.
- Personal/built skills under a separate key (§6.3).

### 7.4 Security & honest framing
- The OpenRouter key lives in localStorage → readable by any script on the origin (XSS
  exposure). This is the accepted BYOK trade-off; state it plainly in the UI and README.
  Keep the app dependency-light to shrink XSS surface; strict CSP on the Pages site.
- Recommend users create a **scoped/limited OpenRouter key** with a spend cap.
- `escapeHtml` everything rendered (today already does for message content); never inject
  raw LLM/skill HTML.
- No third-party scripts/CDNs for code (only data from jsDelivr/raw.github); pin skill
  fetches to a tag.

---

## 8. Error handling & limits
- **No key / invalid key** → settings prompt; surface OpenRouter 401 clearly.
- **Rate limit / 429 / insufficient credit** → friendly card with the provider message; no
  auto-retry storms.
- **Per-call timeout** (AbortController) → error card, other parallel analyses still render
  (`Promise.allSettled`).
- **Malformed LLM JSON** → coercion + one retry for builder/critic (today's behavior); for
  recommend/discover, fall back to empty list, not a crash.
- **Skill fetch failure** → fall back raw.github ↔ jsDelivr; if both fail, disable analysis
  with a clear message.
- **Wikipedia miss** → LLM fallback path (§6.2), no hard failure.

---

## 9. Migration / seeding the skills repo
1. Take the five `FALLBACK_SKILLS` (`frameworks/skills.py`) as the initial library.
2. Write each as `skills/<slug>/v1.json` + `latest.json` in the schema shape (they already
   match `schema_version: 2`).
3. Generate `index.json` from the tree (CI script).
4. Add the JSON Schema + validation workflow + `CONTRIBUTING.md`.
5. (Optional) Run the existing builder once server-side/locally to enrich the five with
   `source_texts`/`canonical_examples` before first publish — a one-time bootstrap, not a
   runtime dependency.

---

## 10. Build milestones
1. **Skills repo MVP** — five skills as JSON, manifest, schema, CI. Publish via jsDelivr.
2. **Consumer app** — settings/BYOK, manifest load, manual select, apply, synthesize, chat
   UI ported. (This alone is a usable product.)
3. **Auto-recommend** — recommendation role wired to the manifest catalog.
4. **Discovery + build** — Wikipedia+LLM-fallback pipeline, personal library, status cards.
5. **Contribute export** — schema validation + download/copy + prefilled GitHub PR links.
6. **Polish** — streaming, skill detail view, key spend-cap guidance, CSP, a11y.

---

## 11. Open questions
- Pin skills to a **release tag** vs track `main`? (Reproducibility vs freshness — lean tag
  with a "check for updates" action.)
- Should auto-recommend ever fetch full skill JSON to improve picks, or is the manifest
  summary enough? (Default: summary only, for cost.)
- Model presets: ship a curated short list of OpenRouter models per role, or free-text any
  model id? (Lean: presets + "advanced: custom id".)
- Do we want a tiny optional CI step in the **app** repo to typecheck via `tsc --noEmit`
  against the JSDoc, even though runtime is buildless? (Recommended.)
```
