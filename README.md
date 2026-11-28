# How can banks connect private blockchains to public DeFi liquidity?

![cover](images/1_cover.png)

A bank can keep its ledger private and still reach public DeFi liquidity through a bridge: tokens are locked or burned on the private side and minted or unlocked on the public side. On Rayls, this is a direct one-to-one route from a Rayls Sovereign ledger (the bank's own chain) to the Rayls Public Chain, and the bank's user registration checks travel with it.

That is the documented design. I did not run a Sovereign ledger, so below I separate what the docs say from what I could check myself on the public chain.

## How other projects approach it

Chainlink describes the common pattern in its article on private blockchain interoperability: "In enterprise contexts, this typically uses a lock and mint or burn and mint mechanism." It says its CCIP lets institutions "securely transfer data and value between their existing private networks and public blockchains."
Source: https://chain.link/article/private-blockchain-interoperability

Canton takes a different route. Its docs describe it as "a public layer 1 blockchain designed for privacy-preserving transactions" where "parties see only the data they're entitled to see". The same page says Canton "does not natively interoperate with Ethereum smart contracts".
Source: https://docs.canton.network/overview/understand/what-is-canton

Rayls is EVM-compatible, so its public route works with Ethereum-style contracts and tooling. That is a design difference, not a ranking.

## Where Rayls fits: two routes

The Rayls docs say a Sovereign ledger has two routes out. The Private Network route goes through the shared Private Network Hub to another institution. The Public Chain route is a direct path between one Sovereign ledger and a single public chain, with no Hub involved.

| Aspect | Private Network route | Public Chain route |
|---|---|---|
| Path | Ledger, Hub, another Sovereign ledger | Ledger directly to the public chain |
| Relayer | The main Relayer | A separate public relayer process |
| Contracts | Endpoint and Teleport | The RN-prefixed contract family |
| Encryption | Always encrypted | Optional |
| Token model | Resource identifiers in the Hub token registry | Mirror token contracts on the public chain |
| Asset mechanics | Burn on source, mint on destination | Lock or burn on source, mint or unlock on destination |

Source (table): https://docs.rayls.com/docs/connecting-rayls-sovereign-to-the-public-chain

![docs table](images/docs_two_routes_table.png)

![route diagram](images/2_path.png)

How a token gets across, according to the same page:
1. The token owner registers the token in RNTokenGovernanceV1. It starts as INACTIVE.
2. The owner sets it to ACTIVE.
3. The relayer deploys a mirror contract on the public chain and whitelists it.
4. The user calls teleportToPublicChain. To return, the user calls teleportToPrivacyNode.

Users must be registered in RNUserGovernanceV1. The docs say this "is how KYC and compliance requirements are carried into the bridge itself". Each message also carries a revert payload, so tokens are either delivered or returned to the sender. Supported standards are ERC-20, ERC-721 and ERC-1155.

On privacy, the Sovereign introduction page says outsiders "see that a transaction occurred and that it was valid; they do not see what it contained", and that a designated auditor can get a view through Auditor View. Encryption on the public route is listed as optional, and the page does not say what becomes visible on the public chain. I treat that as an open question for any bank reading this.
Source: https://docs.rayls.com/docs/a-warm-introduction-rayls-sovereign

## What I checked myself

I cannot test a bank's Sovereign link. What anyone can test is the public side: how bridged dollars arrive on Rayls Public Chain and who can mint them. I ran a read-only Python script (no wallet, no transactions) on 28 Nov 2026, 09:09 UTC, at Rayls block 15,368,090.

![evidence](images/3_evidence.png)

Mint rights on USDC.e (0x9001dbe4D68d36ab87923A2a9Dfb0c745fd25001, "Bridged USDC (Stargate)", 6 decimals):
- The token is a Circle-style FiatToken. The one approved minter I found is StargateOFTUSDC (0x74c9f2b00581F1B11AA7ff05aa9F608B7389De67), with an unlimited allowance.
- masterMinter() and owner() are the same address, 0x44143b3de2f977b92c054c6f32fdbd3b3cb74120, a contract of 7,197 bytes. By interface it is not a Safe or a timelock. USDT0.s and WETH have the same owner.
- paused() returned False.

Supply against transfers:
- 697 transfers on the explorer: 186 mints totalling 885,969.950698 and 111 burns totalling 859,927.021944.
- Minted minus burned is 26,042.928754, which equals totalSupply(). All burns came from StargateOFTUSDC.

Escrow against the gas token (all from the same run):
- The escrow (0xD19A5e28FEd41FA289E92Ae61B9Bc5BD883DB0D2) holds 25,872.947099 USDC.e, which is 99.35% of supply. 169.981655 USDC.e sits outside it (my subtraction).
- USDr supply is 24,881.985728. Escrow minus USDr is 990.961371. The escrow reports withdrawableSurplus() of 990.961372. I read the 0.000001 gap as rounding, since USDr has more decimals than USDC.e; that is my reading, not documented.
- Since my run on 4 Nov 2026, escrow fell from 26,842.631500 to 25,872.947099 and USDr from 25,851.670129 to 24,881.985728. Both dropped by exactly 969.684401. The surplus did not change.

The Ethereum side:
- The pool the research names (0xc026395860Db2d07ee33e05fE50ed7bD583189C7) held 45,272,513.25 USDC. Rayls USDC.e is about 0.058% of that (my calculation), and the pool is shared with other chains, so its balance cannot show Rayls backing.

Files in this repo: `rayls_bridge_trace.py` (the script), `bridge_trace_evidence_2026-11-28.json` (raw output), `terminal_output_2026-11-28.txt` (terminal text). Run it with `python rayls_bridge_trace.py`.

## What I could not check

![limits](images/4_limits.png)

- A Sovereign ledger, its relayer or the RN contracts. That part of this piece is the docs' description only.
- What becomes visible on the public chain when encryption is off on the public route.
- Who controls the owner and masterMinter contract at 0x4414...4120, and under what rules.
- What happens on Ethereum after a burn on Rayls. I did not test a redemption.
- Where the 990.96 surplus comes from.
- This is one snapshot, not an audit.

## For a compliance reader

Documented: registered users only, token registration before bridging, revert on failure, an auditor view on the private side. Verified on the public side: one named minter, supply that reconciles to the transfer history, and an escrow that holds more USDC.e than USDr issued. Unconfirmed: the owner contract's governance and the public-route privacy settings. Privacy on Rayls is meant to be shielded from the public, not from the auditor.

## Sources
- Connecting Rayls Sovereign to the Public Chain: https://docs.rayls.com/docs/connecting-rayls-sovereign-to-the-public-chain
- Rayls Sovereign introduction: https://docs.rayls.com/docs/a-warm-introduction-rayls-sovereign
- Bridging to the public chain: https://docs.rayls.com/docs/bridging-to-the-public-chain
- Chainlink, private blockchain interoperability: https://chain.link/article/private-blockchain-interoperability
- Canton docs: https://docs.canton.network/overview/understand/what-is-canton
- USDC.e on the Rayls explorer: https://explorer.rayls.com/token/0x9001dbe4D68d36ab87923A2a9Dfb0c745fd25001
- Escrow: https://explorer.rayls.com/address/0xD19A5e28FEd41FA289E92Ae61B9Bc5BD883DB0D2
- Owner contract: https://explorer.rayls.com/address/0x44143b3de2f977b92c054c6f32fdbd3b3cb74120
- My run: bridge_trace_evidence_2026-11-28.json, 28 Nov 2026 09:09 UTC
