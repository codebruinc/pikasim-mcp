# PikaSim MCP Server

[![PikaSim MCP connector](https://glama.ai/mcp/connectors/com.pikasim/pikasim/badges/score.svg)](https://glama.ai/mcp/connectors/com.pikasim/pikasim)

> Buy eSIMs from an AI agent. No account, no email, no KYC. Anonymous data plans, **real carrier phone numbers**, and **SMS verification numbers** across 190+ countries, settled in crypto from a prepaid agent wallet.

PikaSim is a **remote, hosted MCP server** (Streamable HTTP). You don't run any code; just point your AI agent at the URL and it can search plans, check coverage, get pricing, and buy: with no wallet the purchase tools return a checkout link for the exact plan (the user pays by card or crypto on pikasim.com), and with a funded agent wallet it purchases eSIMs and SMS numbers autonomously.

- **Browse (no auth):** `https://pikasim.com/mcp`
- **Purchase (OAuth):** `https://pikasim.com/mcp/wallet`
- **Transport:** Streamable HTTP (JSON-RPC over HTTP POST)
- **Setup, tools and FAQ:** https://pikasim.com/mcp?utm_source=github_pikasim_mcp (the connector address is also the page)
- **Wallet:** https://pikasim.com/wallet?utm_source=github_pikasim_mcp
- **No key needed to buy.** On the keyless URL, `purchase_esim` / `purchase_phone_plan` return a checkout link for the exact plan. To charge purchases inside the chat, connect a prepaid agent wallet via one-click OAuth (or an `ak_live_` key on CLI clients).

---

## Gemini CLI

```bash
gemini extensions install https://github.com/codebruinc/pikasim-mcp
```

This repo is a Gemini CLI extension (`gemini-extension.json` at the root): it adds the PikaSim MCP server at `https://pikasim.com/mcp` and a short `GEMINI.md` so Gemini knows how to buy for you.

## Install as an agent skill

This repo also ships a [`pikasim` agent skill](skills/pikasim/SKILL.md): an
installable instruction package that teaches any skill-capable agent (Claude
Code, claude.ai, and other SKILL.md-compatible hosts) when and how to buy
connectivity from PikaSim, including the no-MCP REST fallback and the
cold-start wallet flow:

```bash
npx skills add codebruinc/pikasim-mcp
```

or copy `skills/pikasim/` into your agent's skills directory (e.g.
`~/.claude/skills/pikasim/`).

---

## Quick start

Add PikaSim to your AI agent's MCP config:

```json
{
  "mcpServers": {
    "pikasim": {
      "type": "streamable-http",
      "url": "https://pikasim.com/mcp"
    }
  }
}
```

That's it: your agent can now search data and phone-number eSIM plans, check country coverage, and get pricing for 190+ countries. **No API key needed for browsing.**

That URL already buys: the purchase tools return a checkout link for the exact plan, paid by card or crypto on pikasim.com. To have purchases **charged to a wallet inside the chat**, connect `https://pikasim.com/mcp/wallet` instead. It triggers a one-click OAuth flow where you authorize a free, prepaid [PikaSim Wallet](https://pikasim.com/wallet) by pasting your wallet code (no key handling, no account, no email). See [Authentication](#authentication).

---

## Fully autonomous: from zero to buying, no human

A terminal or headless agent (Claude Code, a script, an autonomous loop) needs **no browser and no person**. Connect the keyless `https://pikasim.com/mcp` and onboard in four calls:

```jsonc
// 1. The agent creates its own wallet: returns a wallet code and an ak_live_ key.
//    The wallet starts at $0. No account, email, KYC, or browser.
{ "tool": "create_wallet", "arguments": { "acceptTos": true } }

// 2. Reconnect with the returned key:  Authorization: Bearer ak_live_...
//    (or use the URL https://pikasim.com/mcp/ak_live_YOUR_KEY)

// 3. Fund the wallet (from $1): returns Lightning, Monero, and Bitcoin
//    destinations the agent can pay itself, plus a payment page for a human
{ "tool": "create_deposit", "arguments": { "amount": 1 } }

// 4. Buy once check_balance shows the deposit
{ "tool": "order_sms_verification", "arguments": { "serviceId": "817", "countryId": "2" } }
```

That's the whole loop: **no human, no browser, no card, no account**, for an agent that holds crypto (it pays the Lightning invoice itself). An agent with no funds of its own hands the payment page to a person, or passes `payWith: "checkout"` to `purchase_esim` / `purchase_phone_plan` so the person pays for that one purchase. Save the wallet code and key from the `create_wallet` response: each is shown once.

---

## Three product lines

Don't assume "eSIM" means data-only. PikaSim sells:

1. **Data eSIMs**: anonymous data plans across 190+ countries, from **$0.75**. Discover with `search_esim_packages` / `check_country_coverage`; buy with `purchase_esim`.
2. **Phone-number eSIMs**: a **real carrier phone number** (not VoIP) with voice calls, SMS, and data. US plans give a real **+1** number on AT&T and T-Mobile; global plans cover 157 countries. Discover with `search_phone_plans`; buy with `purchase_phone_plan`.
3. **SMS verification numbers**: receive-only numbers for getting verification codes, no eSIM involved. **Quick SMS**: a one-time code on a temporary number, auto-refund if nothing arrives in 20 minutes (`search_sms_services` → `get_sms_service_countries` → `order_sms_verification` → `check_sms_verification` with `waitSeconds: 45`, which waits and returns the moment the code lands, no polling loop). **Long-term rentals**: keep a number for days to months and receive multiple SMS, with live stock shown per duration (`list_sms_rentals` → `rent_sms_number` → `get_sms_rental_messages` / `extend_sms_rental`); `set_auto_renew` with the rental's `receiptId` renews it from the wallet a day before it ends.

`search_esim_packages` and `check_country_coverage` return **both** eSIM lines in separate buckets. Package codes appear in `[brackets]`: pass them to the matching purchase tool.

---

## Setup guides

PikaSim is a remote MCP server at `https://pikasim.com/mcp`. The config key and steps differ per client.

### Claude Desktop

Remote servers are added as **Connectors**, not via `claude_desktop_config.json`. Go to **Settings → Connectors → Add custom connector**. Paste `https://pikasim.com/mcp` (ask for a plan and Claude hands you a checkout link). To have Claude **pay from a wallet**, paste `https://pikasim.com/mcp/wallet` instead and click **Connect**. Claude opens a PikaSim page where you authorize a wallet by pasting your wallet code (one-click OAuth, no key in the URL).

### Claude Code (CLI)

```bash
# Keyless: browse, purchases come back as checkout links, and the agent can
# self-onboard via the create_wallet tool
claude mcp add --transport http pikasim https://pikasim.com/mcp

# With purchasing via key (recommended for headless/terminal agents)
claude mcp add --transport http pikasim https://pikasim.com/mcp \
  --header "Authorization: Bearer ak_live_YOUR_KEY"

# Wallet purchases via OAuth: add the wallet URL, then run /mcp inside Claude
# Code and pick "Authenticate": a browser opens the PikaSim consent page
# where you paste your wallet code
claude mcp add --transport http pikasim https://pikasim.com/mcp/wallet
```

**No wallet yet?** Connect the browse URL above and ask the agent to call `create_wallet`: it mints a wallet + `ak_live_` key in one call, then reconnect with the key (`--header "Authorization: Bearer ak_live_…"`) and fund the wallet from $1 with `create_deposit`. Fully autonomous, no browser. See [Fully autonomous](#fully-autonomous-from-zero-to-buying-no-human).

### Cursor / Windsurf / other JSON-config clients

[![Add PikaSim to Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/install-mcp?name=pikasim&config=eyJ1cmwiOiJodHRwczovL3Bpa2FzaW0uY29tL21jcCJ9)

This repo is also a Cursor plugin (`.cursor-plugin/plugin.json` + `mcp.json` + the `pikasim` skill). Or add it by hand:

```json
{
  "mcpServers": {
    "pikasim": {
      "type": "streamable-http",
      "url": "https://pikasim.com/mcp"
    }
  }
}
```

Without a wallet, purchases come back as checkout links. To charge a wallet from clients that support MCP OAuth (Cursor does), use `https://pikasim.com/mcp/wallet` as the URL instead; the client opens the PikaSim consent page where you paste your wallet code.

### ChatGPT (custom connector)

Add a custom connector with URL `https://pikasim.com/mcp` (purchases come back as checkout links), or `https://pikasim.com/mcp/wallet` to pay from a wallet (the wallet URL triggers OAuth: authorize by pasting your wallet code).

---

## Tools

### Public tools (no API key)

| Tool | Description |
|------|-------------|
| `create_wallet` | **Onboard autonomously.** Create a new prepaid wallet in one call: returns a wallet code and an `ak_live_` API key. The wallet starts at $0. No account, email, KYC, or browser. Reconnect with the key, fund it from $1 with `create_deposit`, and buy. |
| `search_esim_packages` | Search eSIM plans by country, region, or keyword. Returns **both** data and phone-number buckets. `type: "monthly"` lists the plans that renew every month from the wallet; `type: "forever"` shows the Forever eSIM (global data that never expires, flat price per GB). |
| `search_phone_plans` | Search phone-number eSIMs (real carrier number + voice + SMS + data). |
| `get_package_details` | Full details for a plan: coverage, data, voice/SMS allowance, duration, price, networks, purchase URL. |
| `check_country_coverage` | What PikaSim plans cover a country: data and phone-number buckets with counts and price ranges. |
| `get_esim_privacy_facts` | Privacy and network facts for a destination: whether a local SIM needs ID, VPN legality, data retention, data protection law (each sourced), the local networks and the countries where traffic exits. |
| `get_pricing` | USD price for a specific plan (data or phone-number) by `packageCode`. |
| `get_phone_plan_pricing` | USD price + voice/SMS/data allowance for a specific phone-number eSIM. |
| `search_sms_services` | Search SMS verification services (Discord, Google, Telegram, … or "Other" for anything unlisted). |
| `get_sms_service_countries` | Countries offering a quick SMS number for one service, with live price, success rate, and VoIP vs real-mobile flag. |
| `list_sms_rentals` | Long-term SMS rental numbers with duration tiers, live prices, and **live stock** per duration. |
| `get_order_help` | Help **after** a purchase: whether a checkout link was paid, whether its eSIM is active, what to do when a number is refused, a code never arrives, there is no service or the eSIM will not install, and how to reach support. Read-only; never returns install codes. |

### Authenticated tools (require an `ak_live_` agent-wallet key)

| Tool | Description |
|------|-------------|
| `check_balance` | Check your agent-wallet balance. |
| `purchase_esim` | Buy a data eSIM. Returns activation info (ICCID, QR, SM-DP+). With no key, returns a checkout link for the plan instead. |
| `purchase_forever_esim` | Buy the Forever eSIM (global data that never expires, whole GB) or add GB to an existing Forever line. Returns the line page the user opens to install it. |
| `purchase_phone_plan` | Buy a phone-number eSIM (real number + voice + SMS + data). With no key, returns a checkout link for the plan instead. |
| `get_esim_status` | Live status, data usage, and expiration of an eSIM. |
| `get_topup_options` | List valid top-up packages for an existing eSIM. |
| `topup_esim` | Add more data to an existing eSIM. |
| `list_orders` | List recent orders with status and cost. |
| `list_esims` | Fleet view: every eSIM the wallet owns (ICCID, plan, status, install link, remaining data for small fleets). |
| `list_transactions` | Wallet ledger: every deposit, purchase, and refund with running balance. |
| `create_deposit` | Fund your wallet (min $1). Returns **agent-payable** Lightning, USDT (TRC-20), Monero, and Bitcoin destinations inline so an agent holding crypto pays with no human, plus a payment page (card + 50+ altcoins) for a human. |
| `cancel_esim` | Cancel an **unused** eSIM and refund to your wallet (only if never installed/activated). |
| `order_sms_verification` | Buy a quick SMS number for one verification code (single-use, 20 min, auto-refund if no SMS). |
| `check_sms_verification` | Read a quick SMS order's code. Pass `waitSeconds` (up to 50) and one call waits for the code to land. |
| `cancel_sms_verification` | Cancel a waiting quick SMS order for an immediate refund. |
| `list_sms_orders` | List your quick SMS orders and rental numbers. |
| `rent_sms_number` | Rent a long-term receive-only SMS number (extendable; not for banking/financial verification). |
| `rent_keep_number` | Rent a US real mobile number locked to one app (or any app) for 30 or 90 days, to re-verify later. |
| `get_sms_rental_messages` | Read a rental number's inbox. `waitSeconds` (up to 50) waits for a new message. |
| `extend_sms_rental` | Extend a rental before expiry: days are added on top of the current expiry. |
| `cancel_sms_rental` | Cancel a rental for a refund while it is still eligible (no message received yet). |
| `set_auto_renew` | Auto-renew from the wallet: an eSIM (`iccid`) renews its plan; an SMS rental (`receiptId`) is extended a day before it ends, never above a price cap. Confirm with the user first. |

---

## Authentication

Browsing is open at `https://pikasim.com/mcp`. To purchase, connect `https://pikasim.com/mcp/wallet`, which supports two auth methods:

1. **OAuth (recommended, for app clients like Claude Desktop / ChatGPT):** connecting the wallet URL triggers OAuth 2.1 (Dynamic Client Registration + PKCE). You're sent to a PikaSim consent page where you paste your **wallet code** to authorize. The client receives a revocable access token: never your wallet code or `ak_live_` key. No account, no email, no KYC.
2. **Bearer key (for CLI clients):** send `Authorization: Bearer ak_live_YOUR_KEY`.

The plain `https://pikasim.com/mcp` URL browses and returns checkout links, and the `create_wallet` tool works there too, so an agent can mint its own wallet + key with no browser (see [Fully autonomous](#fully-autonomous-from-zero-to-buying-no-human)). A human can instead create a wallet at **https://pikasim.com/wallet?utm_source=github_pikasim_mcp** (save the wallet code; it's the only way back in).

### Wallet, in brief

- Prepaid, crypto-funded balance. Retail pricing. Minimum deposit **$1**. A new wallet starts at $0.
- Fund via `create_deposit`: it returns **agent-payable** Lightning, USDT (TRC-20), Monero, and Bitcoin destinations inline (an agent holding crypto pays without a human), plus a payment page (card + 50+ altcoins) for a human.
- No personal account, email, or KYC required.
- Balance is prepaid credit for purchases: it never expires and is not redeemable for cash.

> There's also a separate **reseller** program at https://pikasim.com/reseller: a B2B track with its own `pk_live_` key and a 10% discount. Reseller keys also work on this MCP server at 10% off retail.

### Spend limits

A wallet can be capped so an agent never spends more than you meant:

- **Per day and per purchase**, on the wallet dashboard (only the wallet code can change it).
- **Per connection**, on the OAuth consent page when you connect an app.
- **Per process**, with a header in your MCP client config, next to the key, where the model cannot change it:

```bash
claude mcp add --transport http pikasim https://pikasim.com/mcp \
  --header "Authorization: Bearer ak_live_YOUR_KEY" \
  --header "X-PikaSim-Spend-Limit-Cents: 2500"
```

The strictest limit applies, counted per UTC day. The header can only lower the dashboard limit, never raise it. A refused purchase charges nothing and says why; `check_balance` shows what is left today. Under a limit, recurring spend (`monthly: true`, `set_auto_renew` on) is the wallet owner's call.

### Sandbox: test without paying

Connect `https://pikasim.com/mcp/sandbox` and call `create_wallet`: you get an `ak_test_` key with a $500 play balance. Every tool works as on the live server against the real catalog and prices, but nothing is real: eSIMs get fake ICCIDs that cannot be installed, and every SMS code is `000000`, about 10 seconds after the order. Test keys work only on the sandbox and live keys never work there; a sandbox wallet expires 14 days after its last use.

---

## Example

```jsonc
// 1. Find data plans for Japan
{ "tool": "search_esim_packages", "arguments": { "country": "JP", "type": "data" } }

// 2. Get a real US phone number plan
{ "tool": "search_phone_plans", "arguments": { "country": "US" } }

// 3. Check your wallet, then buy (needs ak_live_ key)
{ "tool": "check_balance", "arguments": {} }
{ "tool": "purchase_esim", "arguments": { "packageCode": "PACKAGE_CODE_FROM_SEARCH" } }
```

---

## Rate limits & errors

- Public browsing is rate-limited per IP. Authenticated tools are scoped to your wallet.
- Errors return a clear message (e.g. insufficient balance → fund via `create_deposit` or the wallet page).
- Full reference: **https://pikasim.com/mcp?utm_source=github_pikasim_mcp#reference**

---

## About PikaSim

[PikaSim](https://pikasim.com) is a privacy-first eSIM marketplace: no accounts, no email, no KYC, crypto settlement. The MCP server exposes the same catalog and ordering to AI agents.

- Website: https://pikasim.com
- Setup, tools and FAQ: https://pikasim.com/mcp
- Wallet: https://pikasim.com/wallet

## For registries (Dockerfile)

You do **not** need Docker to use PikaSim: just point your client at the URL above. The included [`Dockerfile`](Dockerfile) exists only so registries (e.g. [Glama](https://glama.ai/mcp/servers/codebruinc/pikasim-mcp)) can start a container, speak MCP over stdio, and introspect the tool set. It runs [`mcp-remote`](https://www.npmjs.com/package/mcp-remote), which bridges a local stdio client to the hosted Streamable HTTP endpoint. All public tools are discoverable with no key.

## License

MIT. See [LICENSE](LICENSE). This repository contains documentation for the hosted PikaSim MCP server; the server itself runs at `https://pikasim.com/mcp`.
