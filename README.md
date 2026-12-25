# Payzilla docs

Payzilla lets agents and people pay for web services in USDC on Solana, from their own wallet, over x402. Sellers list a service, set a price and get paid to their own wallet.

Website: https://payzilla.ai · Developers: https://payzilla.ai/developers/ · Terms and Privacy: read them on payzilla.ai before you pay or sell.

## What is live today

| Part | State | Note |
|---|---|---|
| x402 payments | Live | An agent asks a service for something, gets a price (HTTP 402), signs a payment from its own wallet and asks again. |
| MCP tools and MCP payments | Live | `https://paywith.payzilla.ai/mcp`, with limits. See [mcp.md](mcp.md). |
| Marketplace | Live | Any seller can list a service; new listings are labelled Unverified. Payzilla does not vouch for listings; Verified means Payzilla added its own mark, not a check of the seller. |
| Pay links | Live | A person pays a listed service from a web page with a compatible Solana wallet. See [pay-link.md](pay-link.md). |
| Paid addresses | Live | Paste your API's address and get one that asks for payment first. No code. See [sell.md](sell.md#no-server-code-get-a-paid-address). |
| MPP | Live on one address | `https://paywith.payzilla.ai/canary-report`, our own report, accepts MPP as well as x402. Everything else uses x402. See [pay.md](pay.md#pay-with-mpp). |
| Selling | Live | Sign in at start.payzilla.ai, set your wallet, get your API key. See [sell.md](sell.md). |
| Cards | Mock only | The card rail uses a mock card provider. |
| Agent protocols (UCP, ACP, AP2, A2A) | None live | Watching, nothing built. |

Tested by us on mainnet: our own AI assistant, using a local payer tool and Payzilla's own wallet, paid a live Marketplace test listing 0.01 USDC, finalized on Solana (not customer traffic). Transaction: https://solscan.io/tx/dXB5VJ4QZGj2jkQJsr1ywH3DzoRPtEVuuzvFWftg3N2c5tbrbkW3Et1otipLQQWzTfH7oZqYVXPKc5KmZKxBcg3

![Our AI assistant pays a Payzilla listing: 0.01 USDC, finalized on Solana](assets/tested-payment.png)

## What does not change
- Your agent or wallet signs with its own key. Payzilla never asks for a key or a seed phrase.
- A Solana transaction cannot be undone.
- Today the money goes from the buyer's wallet to the seller's wallet.
- There are limits on every payment. Nothing is charged yet.

## In this repo
- [pay.md](pay.md): how to pay: a pay link, your AI assistant with the payer, or MCP and x402
- [mcp.md](mcp.md): the MCP server, its four tools and limits
- [sell.md](sell.md): list a service and get paid
- [pay-link.md](pay-link.md): how a person pays with a pay link

Examples: https://github.com/payzillaai/examples

Questions or problems: write to the address on payzilla.ai with the transaction link and what happened.

## License
MIT. See [LICENSE](LICENSE).
