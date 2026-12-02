# Ghaim Perfumes · AI shopping assistant demo

**Live demo: [shop.awsankhaled.com](https://shop.awsankhaled.com)**

An Arabic-first shopping assistant for a sample perfume store in Saudi Arabia. Customers chat in Gulf Arabic, Modern Standard Arabic or English, and the assistant:

- **recommends perfumes** by taste, budget, occasion and recipient, as product cards with add-to-cart;
- **tracks orders** (try 1042 to 1046, Arabic-Indic digits work too);
- **adds products to the cart** on request;
- **hands the chat to a person** for complaints, refunds or payment problems, with a summary in the staff inbox.

It runs in three tabs: the **website** chat, a **WhatsApp preview** and the **staff inbox**. The website and WhatsApp chats are independent (own conversation and cart); handovers from both land in the one inbox. The page switches between Arabic (RTL) and English.

| Website chat (desktop) | Staff inbox |
| --- | --- |
| ![Chat on a laptop: a gift question answered with three product cards](docs/screenshot-desktop.png) | ![Staff inbox with a handed-over chat, its reason, summary and transcript](docs/screenshot-staff.png) |

| Website chat (phone) | WhatsApp preview (phone) |
| --- | --- |
| <img src="docs/screenshot-phone.png" alt="The chat on a phone" width="320"> | <img src="docs/screenshot-whatsapp.png" alt="The WhatsApp preview on a phone, with a handover card" width="320"> |

<sub>Screenshots taken against the test mock, so the replies are canned.</sub>

## How it works

1. **`index.html`** (one file, inline CSS/JS) keeps each chat, its cart and the tickets in the browser and posts the last 16 turns plus context to `api/chat.php`. The browser never sends prompt text or picks a model.
2. **`api/chat.php`** validates the request and Origin, applies rate limits and builds the system prompt on the server: a cacheable static block (instructions, policies, tools) and a per-request block (channel, date, cart, tickets).
3. **The tool loop** calls Gemini (default) or Claude with cURL, using four tools: `search_products`, `get_order_status`, `add_to_cart` and `handoff_to_staff`. At most 5 model calls per message.
4. **The reply** is `{text, actions, steps}`; the page shows the steps, applies the actions and renders product cards (`[[p01]]`) and quick replies (`[[chips: a | b]]`).

`api/health.php` returns `{"ok":true,"provider":"gemini"}` when the server is configured, without calling the AI provider.

## Project structure

```
index.html            front end (HTML, CSS, JS)
assets/               og image, product photos and credits
data/products.json    catalogue (public)
data/orders.json      sample orders (blocked from the web)
api/chat.php          POST: one assistant reply
api/health.php        GET: configuration check
api/lib/              server code: config, request checks, store, prompt, gemini, claude, limits
config.example.php    template for the private config
tests/                mocks, smoke test, browser check
.htaccess             access rules for LiteSpeed / Apache
```

Plain PHP 8.1+ with cURL. No SDK, Composer or build step.

## AI provider

One line in the private config picks the provider; only that provider's key is needed:

```php
'provider' => 'gemini',   // or 'claude'
```

- **Gemini**: `gemini_api_key`, `gemini_models`, `gemini_base_url`. Get a free key in [Google AI Studio](https://aistudio.google.com/) (**Get API key → Create API key**). On the free tier Google may use prompts to improve its products ([terms](https://ai.google.dev/gemini-api/terms)).
- **Claude**: `anthropic_api_key`, `workspace_id`, `models`, `anthropic_base_url`. Keys from the [Claude Console](https://platform.claude.com/).

While on Gemini, a free-plan notice under the chat box links to WhatsApp (the `CONTACT` constant in `index.html`).

| Reply speed | Gemini | Claude |
| --- | --- | --- |
| Fast (default) | `gemini-3.1-flash-lite` | `claude-haiku-5-5` |
| Smarter | `gemini-3.8-flash` | `claude-sonnet-5-5` |

## Deploying (Hostinger)

1. Set PHP 8.1+ in **Advanced → PHP Configuration**.
2. Create the `shop` subdomain and connect this repo's `main` branch via **Advanced → Git** (optionally add the auto-deploy webhook in GitHub).
3. Create `domains/<domain>/private/ghaim-config.php` (outside `public_html`) from [`config.example.php`](config.example.php) and fill in `provider`, the matching API key and `ip_salt`. The app searches up to 6 parent folders for `private/ghaim-config.php`, or uses the `GHAIM_CONFIG` env variable.
4. Enable SSL and **Force HTTPS**.
5. Check: `/api/health.php` returns `ok`; `/.git/config`, `/data/orders.json`, `/README.md` and `/api/lib/config.php` return 403; the page shows a green dot and answers.
6. On a paid key, set a budget alert or spend limit.

**Pause** the demo with `'enabled' => false` in the config. **Usage** is logged per month to `private/ghaim-storage/usage-YYYY-MM.csv` (provider, model, token counts, status; never message text or IPs).

## Local development

```bash
cp config.example.php config.local.php
```

Add your key to `config.local.php` (git-ignored), then:

```bash
php -S localhost:8000
```

To work without a key, run a mock and set the key to `'local'` and the base URL to `http://127.0.0.1:8090`:

```bash
php -S 127.0.0.1:8090 tests/mock-gemini.php
```

(or `tests/mock-anthropic.php` with `'provider' => 'claude'`).

### Tests

```bash
tests/smoke.sh
```

Runs against both mocks (`tests/smoke.sh gemini|claude` for one): lint, recommendations, order lookup, cart and handoff actions, the tool loop, retries and error mapping, input validation, limits, config lookup and key safety. With Node and Playwright installed it also runs `tests/browser-check.js` in headless Chromium.

## Editing the store

- **Products:** `data/products.json`: id (`p20`), names, notes, family, audience, size, price (SAR), longevity, stock, occasion tags, and an optional 600x400 WebP `img`. Credit new photos in [`assets/products/CREDITS.md`](assets/products/CREDITS.md).
- **Orders:** `data/orders.json`: items, status, and dates as day offsets from today (so they never go stale).
- **Policies and instructions:** `GHAIM_POLICIES` and `ghaim_static_prompt()` in `api/lib/prompt.php`.

Run `tests/smoke.sh` after editing; it also validates the data.

## Costs and limits

Free on the Gemini free tier (bounded by Google's rate limits). On a paid key, cost depends on 1–5 calls per message, short replies with minimal thinking (`max_tokens` 4096), and prompt caching of the ~2,000-token static prefix. Limits: 30 messages/hour and 100/day per visitor IP, 500/day site-wide.

## Security

- API keys live outside `public_html` and never reach the browser; the Gemini key is sent in a header, not the URL. No raw errors in responses.
- `.htaccess` blocks dotfiles, Markdown, configs, `orders.json`, `api/lib/` and `tests/`.
- Strict request checks: matching Origin, JSON ≤ 32 KB, ≤ 16 messages, length caps, known ids only, `no-store` caching.
- Visitor IPs are stored only as salted hashes; no message text is stored.
- The assistant can only read the catalogue and sample orders; its other tools only affect the visitor's own page.

## Troubleshooting

- **Red dot / "paused":** open `api/health.php`. A 503 means the config is missing, `enabled` is false, the provider or key is invalid, or storage can't be created. The PHP error log has a `ghaim:` line with the cause.
- **"Busy":** the provider is overloaded or rate limited (often the Gemini free tier).
- **"Paused" though enabled:** the API rejected the key or model, or Claude credit ran out.
- **"Reply was cut off":** keep `max_tokens` at 4096 (older configs may say 700).

---

Built by Awsan Khaled.
