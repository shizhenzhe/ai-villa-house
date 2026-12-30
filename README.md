# AI Villa House 🏡

**An entire living 3D villa in one HTML file. Double-click it and it just works — offline, no install, no backend, no build step.**

[English](README.md) · [简体中文](README.zh-CN.md)

![AI Villa House demo — eclipse day/night switch](demo.gif)

Golden hour on a tiny island: warm off-white walls, deep teal sea, brass details,
five residents living their day in real time. Drag to circle the house, tap a
resident to chat, flip the eclipse switch and watch the moon swallow the sun.

## ✨ Highlights

- **One file, zero setup** — Three.js is embedded; the whole villa (scene, UI,
  residents, sounds) ships as a single `index.html` that runs offline.
- **Eclipse day/night switch** — the moon slides over the sun into a total
  eclipse (black disc + corona + stars); switching back bursts golden feathers
  and light rays across the screen.
- **Five living residents** — workouts, tea, reading, typing, sleeping, cooking,
  watering, fishing… activities follow the real clock, with status bubbles,
  affinity, care stats and personality chat. Add or remove residents (1–8).
- **Mailbox daily letter** — every morning the island mailbox (red flag up,
  glowing envelope, unread badge) delivers yesterday's summary letter: what
  each resident did in the morning, afternoon and evening. Guests on a visit
  can read the host's letters too.
- **Download to desktop** — one tap installs it as a PWA with a desktop icon
  (Chrome/Edge/Android), iOS gets Add-to-Home-Screen steps, and other browsers
  download the single-file version instead. Works offline after install.
- **Visit your friends** — authorize, generate a visit code/link, and friends
  tour your home read-only; leave notes on the porch wall; random visits draw
  from built-in sample homes (optional backend endpoint supported).
- **Bring your own AI** — paste your API key in the page (stored only in your
  browser) and residents chat with a real LLM; a copyable six-language guide
  plus an MCP bridge surface let your own AI assistant wire it up for you.
- **Six languages** — 中文 / English / 日本語 / Español / Français / Deutsch for
  the whole UI and resident lines; defaults to your browser language.

## ⬇️ Download to desktop (PWA)

Open the page (GitHub Pages or any HTTPS static host) and tap
**“Download to desktop”** in the top-right corner:

1. **Chrome / Edge / Android** — confirm the install prompt; a dusk-villa icon
   appears on your desktop/home screen and opens in its own window, offline.
2. **iPhone / iPad Safari** — the button shows the steps: Share →
   “Add to Home Screen” → “Add”.
3. **Other browsers** — the button downloads the single-file
   `AI-Villa-House.html`; drop it on your desktop and double-click, offline.
4. Already installed? The button hides itself.

Deploy the whole folder (`index.html` + `manifest.webmanifest` + `sw.js` +
`assets/` icons) so install + offline caching are complete. A lone
`index.html` still plays fine, just without the install icon.

## 🏠 The residents

| Resident | Room | Personality | Signature activity |
|---|---|---|---|
| 小蓝 | Upstairs study | Thinker | Working out formulas |
| 小橙 | Upstairs office | Go-getter | Running a meeting |
| 小绿 | Tea room | Gentle company | Brewing tea |
| 小紫 | Stargazing room | Calm | Stargazing |
| 小粉 | Garden sunroom | Playful | Planting flowers |

Tap a resident for a big reaction, a line, and a chat panel. Crabs on the
shore can be tapped (they flee, burrow, or raise their claws); seagulls are
full 3D with flapping/gliding and banking turns; the yacht, porch cat,
fountain, palm, mailbox and lamp all react.

## 🎛️ Customize everything

Top-right **Customize** — six tabs, every control wired for real:

| Tab | What's inside |
|---|---|
| People | Fur/eye/accessory colors, accessory library, body shape, expressions, rename + personality, add/remove residents, appearance DNA codes, random outfits, relationships |
| House | 6 scenes (island / meadow / desert / snow / forest / city rooftop), 5 architecture styles (Middle Eastern / Japanese / Nordic / Mediterranean / glass future), wall & roof colors and materials, whole-house palettes, room themes, furniture placement, courtyard decor |
| Environment | Rain / snow / fog / thunder, four seasons, 24-hour timeline, festivals, animal count & feeding, terrain seed, real-weather sync (Open-Meteo, no key) |
| Language | Six UI languages, house name / door sign, dialogue packs, custom lines |
| Play | Activity toggle, care stats, feeding mini-game, ambience mixer (waves/wind/birds/chimes, synthesized live), postcard PNG export, pomodoro, daily island, collection atlas, island diary, mailbox letters, usage time |
| Tech | Visit codes, config share codes (`#c=…`), JSON import/export, performance tiers, undo/redo, wallpaper mode, template market, GitHub resident card, Connect AI (BYOK) |

## 📬 Mailbox & daily rhythm

- **Daily letter** — generated from each resident's day (seeded, so the same
  day always reads the same), delivered to the mailbox next morning with a
  red flag, a glowing envelope and an unread badge. Read up to 7 letters back;
  visit codes carry the latest letters so guests can read them at your place.
- **Daily island** — date-seeded island, same for everyone today; visiting
  checks you in and builds a streak; export a dated share card PNG.
- **Collection atlas** — tap crabs, the cat, fountain, mailbox, lamp, yacht and
  trees to unlock entries; seasonal exclusives; complete it for the
  “Island Collector” title. Progress is saved locally.
- **Island diary & usage** — one-tap diary (weather, activities, affinity,
  streak, time together) you can copy and share; today/total time and
  consecutive days, shown quietly, stored locally.
- **Festival calendar** — Spring Festival (real lunar dates) / Christmas /
  Halloween trigger limited decor in their real date windows, with a countdown
  to the next one.

## 🚪 Visiting (串门)

In **Customize → Tech → Visit**:

1. **Authorize first (default off)** — turn on “Share my home publicly” to
   enable code generation; turning it off clears the code.
2. **Generate a visit code / link** — `VISIT-…` holds the full home config
   (including mailbox letters); links look like `https://your-site/#v=…`.
3. **Go visiting** — paste a friend's code or link to tour read-only; a banner
   shows whose home you're in, one tap takes you back. The customize panel is
   locked while visiting.
4. **Random visit** — draws from built-in sample homes (Mist Island Cottage,
   Snow Cabin, Terracotta Courtyard, Glass Mountain House, Bamboo Rain,
   North Shore Villa).
5. **Guestbook** — leave a note on the host's porch wall; it travels back to
   the host inside a return code and merges into their wall, with visitor
   footprints by the porch.

### Optional backend for a public random-visit pool

Point “Backend endpoint” at your API and random visits query it instead
(falling back to the sample pool on failure). The frontend sends
`GET {endpoint}` with `Accept: application/json` (~4.5 s timeout) and accepts
`{"config": {…}}` or `{"code": "VISIT-…"}`.

```sql
CREATE TABLE visit_homes (
  id          TEXT PRIMARY KEY,
  owner_token TEXT NOT NULL,             -- hash of the owner's token
  house_name  TEXT NOT NULL,
  config      JSONB NOT NULL,
  is_public   BOOLEAN NOT NULL DEFAULT FALSE,  -- opt-in, default off
  created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX ON visit_homes (is_public) WHERE is_public;
```

| Endpoint | Purpose |
|---|---|
| `POST /api/visit/publish` | Owner opts in: body `{config}`, returns `{id, ownerToken}` (token shown once, store its hash) |
| `GET /api/visit/random` | Random `is_public=true` home as `{config}` or `{code}` — put this URL in the page |
| `DELETE /api/visit/:id` | Opt out with `Authorization: Bearer <ownerToken>`; the pool drops it immediately |

Harden it: validate configs (≤ 64 KB, field whitelist + ranges, escape
`house_name`), rate-limit (`random` ~30/min/IP, `publish` ~5/hour/IP), CORS
only for your site origin, and remember a code contains the full config —
forwarding a code is publishing it. For revocable links, issue id-only links
(`#v=<id>`) resolved by your backend.

## 🤖 Connect your own AI (BYOK + MCP)

Residents can chat with a real LLM using **your** key:

1. **Customize → Tech → Connect AI (BYOK)** — pick OpenAI / OpenRouter / Groq /
   any OpenAI-compatible endpoint, fill endpoint + model + API key, Save.
   The key is stored **only in this browser's localStorage** — never in config
   or visit codes, never uploaded. Chat failures fall back to local lines.
2. **Copy the guide to your AI** — the same panel has a copyable guide in the
   current UI language (all six supported). Paste it to your AI assistant and
   it can wire everything up: BYOK steps, chat protocol, config format,
   resident mapping, MCP bridge.
3. **Chat protocol** — `POST {endpoint}/chat/completions`,
   `Authorization: Bearer <key>`, body
   `{model, messages:[system persona, user text], temperature:0.8, max_tokens:240}`;
   the page shows `choices[0].message.content`.

### Config format

A home is one JSON object: `lang, houseName, scene, arch, wall, roof,
material, palette, room, weather, season, hour, seed, decor, furniture,
guestbook, footprints, mailbox, residents[]`. Share codes are UTF-8 JSON →
base64url; visit codes add the `VISIT-` prefix; URL forms are `#v=<code>`
(visit) and `#c=<code>` (apply). Imports pass a whitelist/range sanitizer.
Each `residents[]` item: `{name, color, eye, accColor, acc, size, round,
pers, expr, stats{hunger, happy, energy}}` with `pers` one of
`thinker / cheerful / gentle / calm / playful`.

### MCP bridge

The page exposes `window.AIVillaHouse`:

```js
AIVillaHouse.getConfig()        // current home JSON (incl. mailbox letters)
AIVillaHouse.applyConfig(code)  // apply a config/visit code or JSON object
AIVillaHouse.listResidents()    // [{index, name, pers, role, activity}]
AIVillaHouse.getMailbox()       // daily letters
AIVillaHouse.getDiary()         // today's island diary text
AIVillaHouse.openMailbox()      // open the letter UI
AIVillaHouse.setLanguage('en')  // zh/en/ja/es/fr/de
AIVillaHouse.visit(code)        // tour a friend's home read-only
```

Embedded in an iframe, read-only queries work over `postMessage`:
send `{type:'avh:getConfig'|'avh:listResidents'|'avh:getMailbox'|'avh:getDiary', id}`
and receive `{type:'<type>:result', id, data}`.

A local MCP server (stdio) can open the villa in a headless browser and map
tools onto that API:

```json
{"mcpServers":{"ai-villa-house":{"command":"node","args":["ai-villa-mcp.js"],
 "env":{"VILLA_URL":"https://your-site/"}}}}
```

Suggested tools: `villa_get_config`, `villa_apply_config`,
`villa_list_residents`, `villa_get_mailbox`, `villa_get_diary`, `villa_visit`.
Confirm before writes; keep keys in local env vars or page localStorage only.

## 🧩 Embed widget

Drop this into a blog or homepage for a mini villa that clicks through to the
full page (`data-code` optional — a visit code shows your home):

```html
<script>
(function(){var s=document.currentScript,f=document.createElement('iframe');
f.src='https://your-site/?embed=1'+(s.dataset.code?'#v='+s.dataset.code.replace(/^VISIT-/,''):'');
f.width=s.dataset.width||360;f.height=s.dataset.height||300;
f.style.cssText='border:0;border-radius:16px;overflow:hidden';f.loading='lazy';
f.title='AI Villa House';s.parentNode.insertBefore(f,s)})();
</script>
```

With `?embed=1` the page hides all UI, slowly orbits, and shows a badge that
opens the full version.

## 🐙 GitHub resident card + feed-by-Issue

**Customize → Tech → GitHub resident card** generates an SVG card (name, fur
color, activity, fullness/joy/energy, date). Put it in your profile repo and
reference it from your profile README:

```markdown
![resident](https://raw.githubusercontent.com/<you>/<you>/main/resident-card.svg)
```

Optional feeding game via GitHub Actions: an Issue template titled `feed:`,
a workflow that bumps the resident's fullness in `stats.json`, re-renders the
card, commits, replies “fed!” and closes the Issue — with concurrency,
per-user daily limits and the default `GITHUB_TOKEN` only.

## 🏪 Template market & submissions

**Customize → Tech → Template market** ships curated ready-made homes
(author-credited, scene/style tagged) applied in one tap, undoable.
Submit yours: fill in your author name → “Submit my home” copies a submission
JSON (`author / houseName / code`), then either open an Issue titled
`template: <your island>` with the JSON, or append it to `gallery.json` in a
PR. Review checks: code decodes, names are clean, no personal data. Authors
can ask for removal any time via Issue.

## 🎮 Controls

| Action | Effect |
|---|---|
| Drag | 360° orbit with inertia; idle 6 s → slow auto-orbit, any input takes back control |
| Wheel / pinch / right slider | Zoom (near/mid/far snap stops) |
| Tap a resident | Big reaction + line + chat (local lines, or your BYOK model) |
| Tap the mailbox | Read the daily summary letter |
| Tap crabs / objects | Flee, burrow, claws; yacht, cat, fountain, palm, lamp react |
| Eclipse switch | Golden-feather day ↔ black-hole star-trail night |
| Activities toggle | Resident activity animations on/off |

Mobile auto-tunes quality (DPR cap, portrait framing) and opens on a loading
poster — never a blank screen.

## 🔒 Notes

- Single-file `index.html` (Three.js embedded, MIT) + optional PWA files
  (`manifest.webmanifest`, `sw.js`, `assets/` icons). Offline-capable; network
  is touched only for real-weather sync, your BYOK endpoint, or a visit
  backend you configure.
- No personal data, no AI brand names in the scene. API keys live only in
  your browser; config/visit codes never contain them.
- Home config isn't auto-saved — share/save via config codes or JSON.
  Streaks, atlas, affinity, usage time and mailbox letters live in local
  browser storage.

## License

MIT — see `LICENSE`.
