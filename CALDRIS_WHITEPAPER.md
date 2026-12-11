CALDRIS

A Peer-to-Peer Digital Currency

Ticker: CDR (provisional)
Whitepaper Version: 0.1
Status: Initial Technical Proposal
Consensus: Proof-of-Work

⸻

Abstract

Caldris is a proposed peer-to-peer digital currency designed to enable direct electronic payments without requiring a central financial intermediary.

The network will use cryptographic signatures to establish ownership, a distributed peer-to-peer network to broadcast transactions, and Proof-of-Work consensus to establish a shared transaction history.

Its objective is to create an open monetary network in which anyone can participate in transaction verification, mining, and transfers without requiring permission from a central authority.

1. Introduction

Traditional digital payments generally depend on financial institutions or centralized payment processors.

Caldris proposes an alternative: a decentralized network in which participants communicate directly and independently verify transactions.

The network is intended to operate continuously, with no central institution controlling balances or authorizing ordinary transactions.

2. Network Architecture

Caldris is proposed as an independent blockchain using a peer-to-peer network.

Its main components will include:

* Full nodes that independently validate transactions and blocks.
* Miners that compete to produce valid blocks.
* Wallet software that creates and signs transactions.
* A public blockchain ledger recording confirmed transactions.

No single participant should have the authority to create arbitrary balances or reverse valid transactions.

3. Cryptographic Ownership

Users will control their funds through private cryptographic keys.

A wallet will generate a private key and corresponding public information used to establish ownership.

Transactions must contain valid digital signatures.

Users must protect their private keys because losing control of them can result in permanent loss of access to their funds.

4. Transactions

Caldris will use a UTXO transaction model.

Unspent transaction outputs represent funds that remain available to be spent.

When a user sends CDR, the transaction will reference previous unspent outputs and create new outputs for the recipient and, when necessary, change returned to the sender.

Full nodes will independently verify that:

* Inputs exist and remain unspent.
* Digital signatures are valid.
* Transactions follow protocol rules.
* No transaction creates unauthorized currency.

5. Proof-of-Work Consensus

Caldris proposes SHA-256 Proof-of-Work.

Miners will collect valid transactions and assemble candidate blocks.

They will repeatedly calculate block hashes until a hash satisfies the network’s current difficulty target.

The network will recognize the valid chain with the greatest accumulated Proof-of-Work, subject to all consensus rules.

This mechanism is intended to make rewriting confirmed transaction history computationally expensive.

6. Block Production

The proposed target block interval is 10 minutes.

The protocol will include difficulty adjustment rules to help maintain this target as mining participation changes.

The exact difficulty adjustment algorithm, including its limits and protection against manipulation, must be specified and tested before launch.

7. Monetary Supply

The proposed maximum supply is:

72,000,000 CDR

The intended monetary policy includes:

* A fixed maximum supply.
* Mining-based initial distribution.
* Declining block rewards over time.
* No discretionary creation of additional coins.
* No undisclosed founder allocation.

The initial block reward, halving interval, rounding rules, and final issuance calculation remain under development.

The final implementation must mathematically enforce the supply limit.

8. Mining Incentives

Miners will receive block rewards and eligible transaction fees for producing valid blocks.

Mining is intended to be open to participants without requiring approval from the founder.

All miners must follow the same consensus rules.

The security of the network will depend on sufficient independent mining participation and accumulated computational work.

9. Transaction Fees

Users may include transaction fees to incentivize miners to include their transactions in blocks.

The protocol must define how fees are calculated and how they are collected.

Fees must not permit unauthorized creation of currency.

10. Privacy

Transactions will be publicly verifiable through the blockchain.

Wallet addresses will not inherently reveal a person’s legal identity, but transaction patterns may expose information.

Caldris will not claim complete anonymity.

11. Decentralization

The intended network design will allow independent participants to:

* Run full nodes.
* Verify the blockchain.
* Broadcast transactions.
* Mine blocks.
* Develop compatible wallet software.

The long-term objective is to avoid dependence on a single operator.

12. Security Considerations

Potential threats include:

* Majority-hash-rate attacks.
* Double-spending attempts.
* Network partitioning.
* Software vulnerabilities.
* Private-key theft.
* Mining concentration.

A new blockchain begins without Bitcoin’s accumulated mining security.

Caldris will therefore require independent security testing, public testnet operation, and sufficient mining participation before mainnet launch.

13. Development Roadmap

Phase 1 — Specification

* Publish the whitepaper.
* Finalize monetary policy.
* Define consensus and transaction rules.

Phase 2 — Development

* Implement the blockchain node.
* Implement transaction validation.
* Develop mining software.
* Develop wallet software.

Phase 3 — Testing

* Launch a private development network.
* Test transaction validation.
* Test mining and difficulty adjustment.
* Conduct independent security reviews.

Phase 4 — Public Testnet

* Invite independent miners and node operators.
* Publish testnet software.
* Test network reliability and security.

Phase 5 — Mainnet Preparation

* Finalize genesis block parameters.
* Publish reproducible software builds.
* Complete security reviews.
* Publish the final launch specification.

14. Conclusion

Caldris aims to establish an open, peer-to-peer digital currency based on cryptographic ownership, distributed verification, and Proof-of-Work consensus.

Its success will depend on transparent rules, reliable software, independent participation, and verifiable monetary issuance.

Caldris — Open by design.