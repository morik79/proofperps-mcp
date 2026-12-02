# ProofPerps MCP server

Read and trade your ProofPerps simulated trading accounts from Claude and other AI assistants: risk, positions, orders and quotes.

ProofPerps is a perps prop firm: traders take an evaluation on simulated accounts and trade perpetual futures on crypto, stocks, commodities, indices and forex. This remote MCP server lets a trader work with their own ProofPerps accounts from an AI assistant.

- **Server URL:** `https://app.proofperps.com/mcp` (Streamable HTTP)
- **Documentation:** https://docs.proofperps.com/mcp/
- **Website:** https://proofperps.com

This repository holds the listing only. The server is hosted by ProofPerps; there is nothing to install.

## Connect

### Claude (claude.ai, Claude Desktop)
1. In claude.ai, open Customize > Connectors, then Add > Add custom connector.
2. Paste `https://app.proofperps.com/mcp`, then Connect.
3. Sign in with your ProofPerps account and choose **Read only** or **Read and orders**, then Allow.
4. Ask: "List my ProofPerps accounts".

### Claude Code
```
claude mcp add --transport http proofperps https://app.proofperps.com/mcp
```
Then run `/mcp` and sign in.

### Other MCP clients
Clients that support OAuth sign in the same way. Clients that do not can send a ProofPerps API key (created in your Profile) as `Authorization: Bearer <key>`. See https://docs.proofperps.com/mcp/.

## Tools

Read (always available):
`list_accounts`, `get_account_status`, `get_risk_today`, `get_trading_terms`, `get_payout_requests`, `get_open_positions`, `get_orders`, `get_executions`, `list_markets`, `get_quote`

Orders (only with "Read and orders" access, marked as destructive so your assistant asks before each one):
`place_order`, `modify_order`, `cancel_order`, `close_position`, `set_brackets`, `set_leverage`

## Safety

- Every ProofPerps account is simulated: no order is sent to a real market.
- Every order goes through the same checks as the ProofPerps terminal: program rules, daily risk limits and rate limits (30 orders per minute per trader).
- The server cannot withdraw, pay, move funds or change your profile.
- You can see and revoke connected apps at any time in your ProofPerps Profile.

## Support

contact@proofperps.com · https://proofperps.com/contact/
