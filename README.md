<div align="center">

<img src="assets/logo-192.png" alt="Murk Privacy logo" width="96" height="96">

# Murk Privacy

**Go in public. Come out private.**

The privacy Layer 0.

[Website](https://murkprivacy.xyz) &nbsp;|&nbsp; [X](https://x.com/MurkPrivacy) &nbsp;|&nbsp; [Protocol spec](https://github.com/MurkPrivacy/protocol-spec) &nbsp;|&nbsp; [MIPs](https://github.com/MurkPrivacy/mips) &nbsp;|&nbsp; [XMR swap model](https://github.com/MurkPrivacy/xmr-swap-model) &nbsp;|&nbsp; [Shielded pool model](https://github.com/MurkPrivacy/shielded-pool-model) &nbsp;|&nbsp; [Brand kit](https://github.com/MurkPrivacy/brand-kit)

</div>

> **Status: pre-launch, spec stage.** Everything here is a draft and may change. Nothing is deployed, audited or available to use yet.

## What is Murk Privacy

Murk Privacy is a privacy-first Layer 0 network. It has its own validators, and privacy is built into the base layer, so accounts, payments, swaps, assets and apps are private by default, settle in moments, and connect to Ethereum, Base, Robinhood Chain and Monero. It is the private base layer for onchain finance.

## What lives on Murk Privacy

1. **Private accounts.** Balances and history are hidden by default. One account holds any connected asset.
2. **Private payments.** Private transfers of ETH and stablecoins, payment links, batch payouts and merchant checkout.
3. **Private swaps.** A native exchange layer where trades, sizes and wallets are not visible, so no front-running or copy-trading. Includes native atomic swaps with Monero.
4. **Private assets.** Issue and hold tokenized assets, such as stablecoins and tokenized stocks, with private balances and transfer rules enforced by proofs.
5. **Private apps.** Deploy contracts whose inputs and state stay hidden. SDK and APIs for wallets, fintechs and apps.
6. **Proofs, not exposure.** View keys and credentials for audits, compliance checks and taxes. Private, not shady.
7. **Connected to everything.** Ethereum, Base, Robinhood Chain and Monero connect in and out.

## Key terms

Short versions. Full definitions are in the [glossary](https://github.com/MurkPrivacy/protocol-spec/blob/main/docs/glossary.md).

- **Layer 0.** A base network that other networks plug into. Murk Privacy is one, with privacy as a base-layer property.
- **Shielded account.** An account whose balances and history are hidden by default.
- **View key.** A read-only key that lets a chosen person see a scoped part of your history. It cannot spend.
- **Connection.** A door between Murk Privacy and Ethereum, Base, Robinhood Chain or Monero.
- **Association set.** An optional public list of vouched-for deposits. A withdrawal can prove it came from one of them without saying which. Proposed in MIP-6.
- **MIP.** A Murk Privacy Improvement Proposal, a public design document that proposes one change.

## Network

<p align="center"><img src="assets/layer0.svg" alt="Layered diagram of Murk Privacy: a validator network at the base, a private-by-default layer above it, product pillars on top, and connections to Ethereum, Base, Robinhood Chain and Monero" width="900"></p>

- **Its own validators.** An independent validator set secures the network by staking ETH.
- **Proofs, not trust in contents.** Validators verify zero-knowledge proofs without seeing amounts or parties.
- **Fast deterministic finality** is the design target.
- **Fees in ETH.** No token is required to use the network.
- **Connections.** Ethereum, Base and Robinhood Chain connect through contracts verified by the validator set, plus a liquidity network for fast transfers. Monero connects through trustless atomic swaps.

```mermaid
flowchart LR
    ETH["Ethereum"] <--> HC(("Murk Privacy<br/>Layer 0"))
    BASE["Base"] <--> HC
    RH["Robinhood Chain"] <--> HC
    XMR["Monero"] <--> HC
    VAL["Validator set<br/>(stakes ETH)"] --- HC
```

## Who it is for

- **People** who want to stop being tracked and pay and hold privately.
- **Traders** who want to trade without being front-run or copied.
- **Businesses and fintechs** that pay suppliers and staff, run treasury and accept payments without publishing finances, and can still prove them to auditors.
- **Builders** who want private apps without inventing cryptography.
- **Monero holders** who want to reach the Ethereum world without an exchange.

## Roadmap

Phases are an order of work, not a schedule. No phase has a date.

| Phase | Focus | State |
| --- | --- | --- |
| 0. Spec, website, community | The written design, the public site and an open community | Now |
| 1. Devnet | Private accounts and payments, validator client | Not started |
| 2. Public testnet | Private swaps, Base and Ethereum connections, SDK preview | Not started |
| 3. Audits and validator onboarding | Independent audits, onboarding of the first validator set | Not started |
| 4. Mainnet | Accounts, payments, swaps, Base and Ethereum | Not started |
| 5. Later | Robinhood Chain, Monero swaps, private assets and apps | Not started |

The full roadmap is in the [protocol spec](https://github.com/MurkPrivacy/protocol-spec/blob/main/docs/13-roadmap.md).

## Start here

- New to the project: read the [overview](https://github.com/MurkPrivacy/protocol-spec/blob/main/docs/00-overview.md) and the [FAQ](https://github.com/MurkPrivacy/protocol-spec/blob/main/docs/faq.md).
- Unfamiliar term: check the [glossary](https://github.com/MurkPrivacy/protocol-spec/blob/main/docs/glossary.md).
- What you would be trusting: [security and trust](https://github.com/MurkPrivacy/protocol-spec/blob/main/docs/09-security-and-trust.md) and the [threat model](https://github.com/MurkPrivacy/protocol-spec/blob/main/docs/14-threat-model.md).
- A proposed change to the design: browse the [MIPs](https://github.com/MurkPrivacy/mips).

## Repositories

- [protocol-spec](https://github.com/MurkPrivacy/protocol-spec): the written design of Murk Privacy, a draft, with research notes.
- [mips](https://github.com/MurkPrivacy/mips): Murk Privacy Improvement Proposals, the place where changes to the design are proposed and argued in public.
- [xmr-swap-model](https://github.com/MurkPrivacy/xmr-swap-model): a research model of the ETH and XMR atomic swap. Not a working swap. Do not use with funds.
- [shielded-pool-model](https://github.com/MurkPrivacy/shielded-pool-model): a research model of a note-based shielded pool with optional association sets. Not a working pool.
- [brand-kit](https://github.com/MurkPrivacy/brand-kit): logo, colors and typography for referencing Murk Privacy.

## Take part

Murk Privacy is at the spec stage, so careful criticism is the most useful contribution.

- Ask about something unclear in the spec with a [spec question](https://github.com/MurkPrivacy/protocol-spec/issues/new?template=spec-question.md).
- Suggest a change to a spec document with a [spec change](https://github.com/MurkPrivacy/protocol-spec/issues/new?template=spec-change.md) issue.
- Propose a design change through a [MIP](https://github.com/MurkPrivacy/mips/blob/main/mips/mip-0001.md). Start from an idea issue and discuss it in public first.
- Fix typos and broken links with a pull request in the repository concerned.

## Security

The trust model, risks and open design questions are documented in the [security and trust spec](https://github.com/MurkPrivacy/protocol-spec/blob/main/docs/09-security-and-trust.md). To report a vulnerability, open a private security advisory on the [protocol-spec](https://github.com/MurkPrivacy/protocol-spec/security/advisories/new) repository.

## Links

- Website: https://murkprivacy.xyz
- X: https://x.com/MurkPrivacy
- Protocol spec: https://github.com/MurkPrivacy/protocol-spec
- MIPs: https://github.com/MurkPrivacy/mips
- XMR swap model: https://github.com/MurkPrivacy/xmr-swap-model
- Shielded pool model: https://github.com/MurkPrivacy/shielded-pool-model
- Brand kit: https://github.com/MurkPrivacy/brand-kit
- Glossary: https://github.com/MurkPrivacy/protocol-spec/blob/main/docs/glossary.md
- FAQ: https://github.com/MurkPrivacy/protocol-spec/blob/main/docs/faq.md
- Latest release: [v0.2.0 draft specification](https://github.com/MurkPrivacy/protocol-spec/releases/tag/v0.2.0) ([changelog](https://github.com/MurkPrivacy/protocol-spec/blob/main/CHANGELOG.md))
