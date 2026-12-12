# PikaSim over MCP (preferred path)

Remote Streamable-HTTP MCP server, two endpoints:

| Endpoint | Auth | Use for |
|---|---|---|
| `https://pikasim.com/mcp` | none (keyless) | browse/search all products; `purchase_esim` / `purchase_phone_plan` return a checkout link for the exact plan (the user pays on pikasim.com); `create_wallet` |
| `https://pikasim.com/mcp/wallet` | OAuth 2.1 (DCR + PKCE) | interactive clients: triggers a consent page where the user pastes their wallet code |

A wallet's `ak_live_` API key also works directly on the keyless endpoint: 
send header `Authorization: Bearer ak_live_...` (or connect the URL
`https://pikasim.com/mcp/ak_live_YOUR_KEY`). With a key attached, purchase
tools charge the wallet; without one, `purchase_esim` / `purchase_phone_plan`
return a checkout link to hand the user, and browsing and `create_wallet`
still work.

## Connect

- **Claude Desktop / Claude.ai:** Settings → Connectors → Add custom
  connector. Simplest: `https://pikasim.com/mcp` (purchases come back as
  checkout links the user pays by card or crypto). To charge a wallet in the
  chat: `https://pikasim.com/mcp/wallet` → Connect → paste wallet code on the
  consent page.
- **Claude Code:**
  `claude mcp add --transport http pikasim https://pikasim.com/mcp`
  (append `--header "Authorization: Bearer ak_live_..."` to charge a wallet;
  without it, purchases return checkout links).
- **Cursor / other OAuth-capable clients:** add `https://pikasim.com/mcp/wallet`
  as a remote server; the client runs the OAuth flow.
- **ChatGPT:** add a custom connector with `https://pikasim.com/mcp`
  (checkout links), or `https://pikasim.com/mcp/wallet` to charge a wallet.

## Tool map (~30 tools; names are self-describing)

- **Discovery (keyless):** `search_esim_packages`, `check_country_coverage`, `get_esim_privacy_facts`,
  `get_pricing`, `get_package_details`, `search_phone_plans`,
  `get_phone_plan_pricing`, `search_sms_services`, `get_sms_service_countries`,
  `list_sms_rentals` (live stock), `search`, `fetch`.
- **Onboarding (keyless):** `create_wallet`: mints wallet code + `ak_live_`
  key in one call (balance starts at $0). Both credentials shown ONCE; save
  them.
- **Wallet (authed):** `check_balance`, `create_deposit` (from $1: returns a
  Lightning/BTC/XMR/USDT invoice the agent can pay itself, plus a payment-page
  URL to hand a human), `list_transactions`, `list_orders`.
- **Purchase:** `purchase_esim`, `purchase_phone_plan` (authed: charge the
  wallet; keyless: return a checkout link for the exact plan). Pass
  `monthly: true` (wallet only) for a plan `search_esim_packages`
  `type: "monthly"` lists: it renews every month from the wallet, so confirm
  with the user; stop it with `set_auto_renew`. `purchase_forever_esim`
  (wallet only): global data that never expires, or GB added to a line,
  `order_sms_verification` → `check_sms_verification` with
  `waitSeconds: 45` (one call waits for the code; no polling loop),
  `rent_sms_number` / `rent_keep_number` → `get_sms_rental_messages`
  (also takes `waitSeconds`) / `extend_sms_rental`; `set_auto_renew` with a
  `receiptId` renews a rental from the wallet before it ends (confirm first).
- **Fleet (authed):** `list_esims`, `get_esim_status`, `get_topup_options`,
  `topup_esim`, `cancel_esim` (unused → refund to wallet),
  `cancel_sms_verification`, `cancel_sms_rental`.

## Flow: nothing → live purchase (no human)

1. Connect keyless `https://pikasim.com/mcp`.
2. `create_wallet` → SAVE wallet code + `ak_live_` key.
3. Reconnect with `Authorization: Bearer ak_live_...`.
4. Fund it: a new wallet starts at $0. `create_deposit` (from $1), pay the
   invoice (or hand the payment URL to the user), poll `check_balance` until
   credited. For a single purchase the user pays themselves, skip funding and
   pass `payWith: "checkout"` to `purchase_esim` / `purchase_phone_plan`.
5. Discover (`search_*`) → confirm price with the user → `purchase_*`.
6. Deliver the returned install/invoice URL (never raw activation codes).

Common trap: connecting only `/mcp/wallet` in a headless environment: it
401-challenges for OAuth and a headless agent can't complete the browser
consent. Headless agents should use `/mcp` with a Bearer key instead.

## Testing and limits

- **Sandbox:** `https://pikasim.com/mcp/sandbox` + `create_wallet` → an
  `ak_test_` key with a $500 play balance. Same tools, real catalog, nothing
  real is bought (fake ICCIDs, SMS code always `000000`). Test keys never work
  on the live server, live keys never work on the sandbox.
- **Spend limit:** send `X-PikaSim-Spend-Limit-Cents: <cents>` on every
  request to cap the day's spend (it can only lower the wallet's own limit).
  A refusal returns `code: SPEND_LIMIT` and charges nothing: tell the user, do
  not retry or deposit around it.
