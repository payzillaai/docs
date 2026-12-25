# How to pay with Payzilla

Early. Real money. Use with caution. A Solana payment cannot be undone.

Pick the route that fits you. Each one pays a Marketplace listing in USDC on Solana.

| I am... | Use | Start here |
|---|---|---|
| a person with a wallet | a pay link | [pay-link.md](pay-link.md) |
| running an AI assistant | the payer tool | below |
| a developer building an agent | MCP or x402 | [mcp.md](mcp.md) |

## Let your AI assistant pay (the payer)

The payer gives your assistant a small wallet of its own. You put in a little USDC and set a cap per payment, and the assistant can pay Marketplace listings up to that cap. The key stays in your computer's keychain; Payzilla never sees it. The tool is free. You pay only the listing's price (from 0.01 USDC). Payzilla pays the network fee today.

You need Node.js 24 or newer, git, and an assistant that runs local MCP servers (tested with Claude Code on macOS). On Windows, follow [the payer README](https://github.com/payzillaai/payer).

1. **Install it.** This makes the small wallet, connects the payer (`payzilla-wallet`) and the Marketplace to Claude Code, and prints the wallet's address.
   ```bash
   git clone --branch v0.4.0 https://github.com/payzillaai/payer.git ~/payzilla-payer; node ~/payzilla-payer/src/setup.ts
   ```
   git may print `is not a commit`; that is the signed tag and is harmless.
2. **Fund it a little.** From your own wallet, send that address a small amount of USDC on Solana. For a first try, 0.20 USDC is enough. No SOL is needed to pay. Check the address before you send.
3. **Set the cap per payment.** The default is 0.50 USDC and the most is 10.
   ```bash
   node ~/payzilla-payer/src/server.ts cap 0.10
   ```
4. **Ask it to check, then pay.** Restart your assistant first. For example: "Check the Payzilla listing 'Payzilla assistant payment test (0.01 USDC)', then pay it with payzilla-wallet." Checking is free. Your assistant may ask you to approve the `pay_listing` tool the first time. That is expected.
5. **Look at the result.** The answer is `settled` with a transaction. Look it up on a Solana explorer. Your small wallet's balance drops by the price.

When you are done: `node ~/payzilla-payer/src/small-wallet.ts address` shows the balance, `withdraw <address> <USDC>` sends it out (this needs about 0.003 SOL), and `remove` deletes the key (it refuses while USDC is left).

### Pay Unverified sellers too
The payer pays Verified listings only, until you turn on paid addresses:
```bash
node ~/payzilla-payer/src/server.ts paid-addresses on
```
Then it also pays Unverified sellers at `https://paywith.payzilla.ai/x/<service id>` and gives your assistant the seller's answer, marked as seller data. Payzilla has not checked these sellers. Your cap still applies. Turn it off with `paid-addresses off`.

We tested this on 25 December 2026: the payer paid our own Unverified test service 0.01 USDC and returned its answer, finalized on Solana ([the transaction](https://solscan.io/tx/4VxtRYykY5kuL73AWApvdGmMpmfevJZD7daVZbwbKRTMzSgf62D8YKaiRU73u4oLbo6nMtE1xTAPQSA9igjEZk8V)). Our own test, not customer traffic.

## Pay with MPP

One address accepts MPP (Machine Payments Protocol) today: `https://paywith.payzilla.ai/canary-report`, Payzilla's own report, for 0.05 USDC on Solana mainnet. It accepts x402 too. Paid addresses, other listings and the payer do not support MPP.

Your MPP client signs with its own wallet (method `solana`, intent `charge`). If the answer is `503`, send the same `Authorization` header again. Do not sign a new payment.

We tested this on 25 December 2026 with `@solana/pay-kit` 0.15.1: one payment of 0.05 USDC, finalized on Solana ([the transaction](https://solscan.io/tx/4NicVW259r7GfsFrvhSja5hsHLje9nrTj9Sd3CofRyyGjvkYStCpnAUTLfaSZDkfVehnP1YvF8dUU2gnHd7n277W)). Our own test, not customer traffic. We have not tested other MPP clients on mainnet.

## What protects you, and what does not

Only the small balance, the cap you set (at most 10 USDC), a limit of 10 payments an hour, and Payzilla's service limits (50 USDC per payment, 5,000 USDC a day for everyone). These are safety nets, not guarantees. An assistant can pay without asking each time and can be misled by listing text or a seller's answer. Put in only what you are ready to lose.

Full details, other systems and the safety text: [the payer README](https://github.com/payzillaai/payer) and [Install the payer](https://payzilla.ai/for-agents/install/).
