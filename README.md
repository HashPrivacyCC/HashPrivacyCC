<div align="center">

<img src="assets/logo-192.png" alt="Murk Privacy logo" width="96" height="96">

# Murk Privacy

**The surface stays calm. Everything below is yours.**

The privacy layer of Elysium.

[Website](https://murkprivacy.xyz) &nbsp;|&nbsp; [X](https://x.com/MurkPrivacyHL) &nbsp;|&nbsp; [Protocol spec](https://github.com/MurkPrivacy/protocol-spec) &nbsp;|&nbsp; [MIPs](https://github.com/MurkPrivacy/mips) &nbsp;|&nbsp; [XMR swap model](https://github.com/MurkPrivacy/xmr-swap-model) &nbsp;|&nbsp; [Shielded pool model](https://github.com/MurkPrivacy/shielded-pool-model) &nbsp;|&nbsp; [Connections model](https://github.com/MurkPrivacy/elysium-connections-model) &nbsp;|&nbsp; [Brand kit](https://github.com/MurkPrivacy/brand-kit)

</div>

> **Status: pre-launch, spec stage.** Everything here is a draft and may change. Nothing is deployed, audited or available to use yet.

## What is Murk Privacy

Murk Privacy is the privacy layer of Elysium, the Kinetiq L2 for the Hyperliquid ecosystem. Elysium settles to HyperEVM and uses HYPE for gas. Murk Privacy is a protocol whose contracts on Elysium verify proofs, so accounts, payments, swaps, assets and apps are private by default, settle in moments, and connect to HyperEVM, Hyperliquid and Monero. It is private onchain finance for the Hyperliquid ecosystem.

## What lives on Murk Privacy

1. **Private accounts.** Balances and history are hidden by default. One account holds any connected asset.
2. **Private payments.** Private transfers of HYPE and stablecoins, payment links, batch payouts and merchant checkout.
3. **Private swaps.** A native exchange layer where trades, sizes and wallets are not visible, so no front-running or copy-trading. Includes native atomic swaps with Monero.
4. **Private assets.** Issue and hold tokenized assets, such as stablecoins and tokenized stocks, with private balances and transfer rules enforced by proofs.
5. **Private apps.** Deploy contracts whose inputs and state stay hidden. SDK and APIs for wallets, fintechs and apps.
6. **Proofs, not exposure.** View keys and credentials for audits, compliance checks and taxes. Private, not shady.
7. **Connected.** HyperEVM and Hyperliquid connect through private doors, and Monero connects through atomic swaps.

## Key terms

Short versions. Full definitions are in the [glossary](https://github.com/MurkPrivacy/protocol-spec/blob/main/docs/glossary.md).

- **Elysium.** The Kinetiq L2 for the Hyperliquid ecosystem. It is the home of Murk Privacy, settles to HyperEVM and uses HYPE for gas.
- **Shielded account.** An account whose balances and history are hidden by default.
- **View key.** A read-only key that lets a chosen person see a scoped part of your history. It cannot spend.
- **Connection.** A door between Murk Privacy and HyperEVM, Hyperliquid or Monero.
- **Association set.** An optional public list of vouched-for deposits. A withdrawal can prove it came from one of them without saying which. Proposed in MIP-6.
- **MIP.** A Murk Improvement Proposal, a public design document that proposes one change.

## Network

<p align="center"><img src="assets/hub.svg" alt="Layered diagram of Murk Privacy: Elysium settling to HyperEVM at the base, a private-by-default layer above it, product pillars on top, and connections to HyperEVM, Hyperliquid and Monero" width="900"></p>

- **Built on Elysium.** Murk Privacy has no validator set and no layer of its own. Elysium orders and settles updates, and settles to HyperEVM.
- **Proofs, not trust in contents.** Contracts on Elysium verify zero-knowledge proofs without seeing amounts or parties.
- **Fast deterministic finality** is the design target.
- **Fees in HYPE.** The same gas as Elysium. There is no native token and no tokenomics.
- **Connections.** HyperEVM and Hyperliquid connect through private doors that Elysium settles, plus a liquidity network for fast transfers. Monero connects through trustless atomic swaps.

```mermaid
flowchart LR
    EL(("Murk Privacy<br/>on Elysium")) <--> HE["HyperEVM"]
    EL <--> HL["Hyperliquid"]
    EL <--> XMR["Monero"]
    HE --- SET["Elysium settles<br/>to HyperEVM"]
```

## Who it is for

- **People** who want to stop being tracked and pay and hold privately.
- **Traders** who want to trade without being front-run or copied.
- **Businesses and fintechs** that pay suppliers and staff, run treasury and accept payments without publishing finances, and can still prove them to auditors.
- **Builders** who want private apps without inventing cryptography.
- **Monero holders** who want to reach the Hyperliquid world without an exchange.

## Roadmap

Phases are an order of work, not a schedule. No phase has a date.

| Phase | Focus | State |
| --- | --- | --- |
| 0. Spec, website, community | The written design, the public site and an open community | Now |
| 1. Private accounts and payments | Shielded accounts and private transfers, live on Elysium | Not started |
| 2. Private swaps and doors | Private swaps, the HyperEVM and Hyperliquid doors, SDK preview | Not started |
| 3. Audits | Independent review of the proof system and the contracts | Not started |
| 4. Mainnet | Accounts, payments, swaps, and the HyperEVM and Hyperliquid doors | Not started |
| 5. More doors, more assets | Monero swaps, private assets and private apps | Not started |

The full roadmap is in the [protocol spec](https://github.com/MurkPrivacy/protocol-spec/blob/main/docs/13-roadmap.md).

## Start here

- New to the project: read the [overview](https://github.com/MurkPrivacy/protocol-spec/blob/main/docs/00-overview.md) and the [FAQ](https://github.com/MurkPrivacy/protocol-spec/blob/main/docs/faq.md).
- Unfamiliar term: check the [glossary](https://github.com/MurkPrivacy/protocol-spec/blob/main/docs/glossary.md).
- What you would be trusting: [security and trust](https://github.com/MurkPrivacy/protocol-spec/blob/main/docs/09-security-and-trust.md) and the [threat model](https://github.com/MurkPrivacy/protocol-spec/blob/main/docs/14-threat-model.md).
- A proposed change to the design: browse the [MIPs](https://github.com/MurkPrivacy/mips).

## Repositories

- [protocol-spec](https://github.com/MurkPrivacy/protocol-spec): the written design of Murk Privacy, a draft, with research notes.
- [mips](https://github.com/MurkPrivacy/mips): Murk Improvement Proposals, the place where changes to the design are proposed and argued in public.
- [xmr-swap-model](https://github.com/MurkPrivacy/xmr-swap-model): a research model of the HYPE and XMR atomic swap. Not a working swap. Do not use with funds.
- [shielded-pool-model](https://github.com/MurkPrivacy/shielded-pool-model): a research model of a note-based shielded pool with optional association sets. Not a working pool.
- [elysium-connections-model](https://github.com/MurkPrivacy/elysium-connections-model): a research model of how value moves between Hyperliquid, HyperEVM and Murk Privacy on Elysium. Not a working bridge.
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
- X: https://x.com/MurkPrivacyHL
- Protocol spec: https://github.com/MurkPrivacy/protocol-spec
- MIPs: https://github.com/MurkPrivacy/mips
- XMR swap model: https://github.com/MurkPrivacy/xmr-swap-model
- Shielded pool model: https://github.com/MurkPrivacy/shielded-pool-model
- Connections model: https://github.com/MurkPrivacy/elysium-connections-model
- Brand kit: https://github.com/MurkPrivacy/brand-kit
- Glossary: https://github.com/MurkPrivacy/protocol-spec/blob/main/docs/glossary.md
- FAQ: https://github.com/MurkPrivacy/protocol-spec/blob/main/docs/faq.md
- Latest release: [v0.2.0 draft specification](https://github.com/MurkPrivacy/protocol-spec/releases/tag/v0.2.0) ([changelog](https://github.com/MurkPrivacy/protocol-spec/blob/main/CHANGELOG.md))
