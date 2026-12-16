# Receivify MCP server

<!-- mcp-name: io.github.receivify/receivify-mcp -->

Let Claude, Cursor, Codex, Gemini CLI, VS Code / GitHub Copilot and any MCP client **accept crypto payments** through [Receivify](https://receivify.io), a non-custodial crypto payment gateway. Every payment is forwarded straight to your own wallet.

- **Endpoint:** `https://receivify.io/api/mcp` (Streamable HTTP, stateless, no install)
- **Auth:** your Receivify API key as `Authorization: Bearer rcv_live_…`
- **Docs:** https://receivify.io/mcp

## Tools (17)

| Read | Write |
|---|---|
| `get_account`, `get_summary`, `get_fee_tier`, `list_invoices`, `get_invoice`, `list_payment_links`, `get_payment_link`, `list_supported_coins`, `estimate_network_fees`, `list_webhook_deliveries`, `search_docs`, `get_doc` | `create_invoice`, `cancel_invoice`, `create_payment_link`, `deactivate_payment_link`, `replay_webhook_delivery` |

The server **cannot** send or withdraw funds, change payout addresses, manage API keys or change account settings.

## Quick start

### Claude Code

```bash
claude mcp add --transport http receivify https://receivify.io/api/mcp --header "Authorization: Bearer $RECEIVIFY_API_KEY"
```

### Cursor / Claude Desktop / any client (`mcpServers` JSON)

```json
{
  "mcpServers": {
    "receivify": {
      "type": "http",
      "url": "https://receivify.io/api/mcp",
      "headers": { "Authorization": "Bearer ${RECEIVIFY_API_KEY}" }
    }
  }
}
```

Clients that only run local (stdio) servers can use the open-source `mcp-remote` bridge:

```json
{
  "mcpServers": {
    "receivify": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://receivify.io/api/mcp", "--header", "Authorization: Bearer ${RECEIVIFY_API_KEY}"]
    }
  }
}
```

## Example prompts

- "Create a $49 USDT invoice for order #1042 and give me the payment link."
- "Make a reusable payment link for my $9/month membership."
- "Which invoices were paid this week, and what fee tier am I on?"

## About Receivify

- 36 coins incl. BTC, ETH, USDT, USDC, SOL, XMR across 16 networks
- No KYC to start (email + payout address)
- Fees 1% falling to 0.1% at volume, with no setup or monthly fee
- Plugins: [WooCommerce](https://github.com/receivify/receivify-woocommerce), [Magento](https://github.com/receivify/receivify-magento), [PrestaShop](https://github.com/receivify/receivify-prestashop), [OpenCart](https://github.com/receivify/receivify-opencart) · [PHP SDK](https://github.com/receivify/receivify-php)

[Get an API key →](https://receivify.io/register)
