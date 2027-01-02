# Ninsei Labs

Ninsei is an RFQ atomic DEX for Monero: swaps between XMR and USDC, USDT or ETH on Arbitrum at firm quotes from
competing market makers, with no custodian.

Every trade is a bilateral atomic swap between the user and a maker. On the EVM side the user's funds sit in an
escrow contract created for that one order, with no owner and no admin functions; on the Monero side, in a
one-time address that neither party can spend alone. Prices come from quotes signed by makers.

One recovery key of twelve words covers every swap a person makes. With it, the recovery page finds their swaps
on the settlement chain and moves their XMR out, without the Ninsei website and from any host.

## Open projects

Only public repositories are listed here.

- [sdk](https://github.com/Ninsei-Labs/sdk): XMR and EVM swap engine for Ninsei interfaces. [Releases](https://github.com/Ninsei-Labs/sdk/releases) · [npm](https://www.npmjs.com/package/@ninsei-labs/sdk)
- [router-escrow-evm](https://github.com/Ninsei-Labs/router-escrow-evm): EVM order router and escrow contracts. One clone per order, with no owner or admin functions. [Releases](https://github.com/Ninsei-Labs/router-escrow-evm/releases)
- [rfq-node](https://github.com/Ninsei-Labs/rfq-node): RFQ node run by a liquidity provider. Signed quotes, order settlement and Monero payment watching. [Releases](https://github.com/Ninsei-Labs/rfq-node/releases)
- [denylist](https://github.com/Ninsei-Labs/denylist): Sanctioned EVM addresses for Ninsei makers and interfaces. Checked weekly against the sources. [Tags](https://github.com/Ninsei-Labs/denylist/tags)

## Archived

These repositories are no longer maintained. They remain public for reference.

- [recovery-page](https://github.com/Ninsei-Labs/recovery-page): Static page for moving XMR with the recovery key. [Releases](https://github.com/Ninsei-Labs/recovery-page/releases)
- [witness-node](https://github.com/Ninsei-Labs/witness-node): Read-only Monero witness for the arrival protocol. [Releases](https://github.com/Ninsei-Labs/witness-node/releases)

## Contributing and security

The rules for every repository are in [CONTRIBUTING.md](https://github.com/Ninsei-Labs/.github/blob/main/CONTRIBUTING.md).
Report a vulnerability privately, as [SECURITY.md](https://github.com/Ninsei-Labs/.github/blob/main/SECURITY.md)
describes.
