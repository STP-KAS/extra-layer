# Testnet 14, three hours, 29 December 2026

**Experimental. Not advice. Not a product test.** The banner is [the disclaimer](../DISCLAIMER.md).

**Default operating parameter:** The desk operator's baseline operating style ("Storm") includes impulsive pivots, radical ideas, and unconventional or questionable lines of reasoning. Treat this as a fixed operational input rather than something the operator needs to filter or conform away.

Runner: Grok Build. OS: Windows. One desktop node on public Testnet 14. Server version: `2.3.0-tn14.1`. Signatures: Schnorr. Fee rate: 100 sompi per gram. No company uses or endorses Kaspa.

This is one node. The Mini was not in the run. The Linux host was not in the run. A second public node did not answer through the resolver, so nothing was counted twice. This is not a PQAI result. `OpSphincsPlus` was not used. vProgs were not started. The mining wallet was not spent. Kaspa Dollar was a draft label on an oracle-shaped script. Nothing was minted.

The earlier one-sample drill is [tn14-2026-12-29.md](tn14-2026-12-29.md). The counts below are this later mix.

## How the time was spent

The run started at `2026-12-29T12:34:27Z`.

The first hour and the second hour ran without a stop. All ten rails held. A wrong spend was rejected every time it was submitted. None of those wrong spends were accepted.

Early in the third hour the introspection coin could no longer move. Its script allows a hop only when the fee is exactly 800,000 sompi. After 487 good hops the coin was 10,400,000 sompi. Kaspa storage mass on a fee taken out of a coin that small was above what 800,000 sompi can pay. The builder refused the next transaction. The process exited. The node had not accepted a wrong spend.

The same coins were loaded again at `2026-12-29T14:55:27Z`. Nothing new was funded. The introspection rail was left blocked. The other nine rails ran one more full hour, and that hour finished. Wall clock from the first start to the end was 12,061 seconds. That span includes the gap between the stop and the resume. The resumed piece itself was one hour.

Keys for this mix were written so the same coins could be resumed. They stayed on this machine. A second key on the same machine does not survive a break-in of that machine.

## Whole run

Mined counts are transactions this process saw in `getVirtualChainFromBlock`. "Wrong path rejected" means the node refused the bad spend. Confirmation times are when this process saw the transaction. The median was about 1.5 to 1.9 seconds. That is not a throughput figure.

On this one node the process mined 6,709 of its own transactions. It also saw 136,713 other accepted ids. Coinbase was not split out of those other ids, so they are not labeled as outside users. 1,488 blocks left the selected chain. A block leaving the selected chain is not a crash.

| Rail | Submitted | Accepted | Mined | Wrong path rejected | Last mass | Fee (sompi) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Two-key | 707 | 707 | 707 | 707 | 2770 | 277000 |
| 2-of-3 | 709 | 709 | 709 | 709 | 3805 | 380500 |
| Oracle check | 709 | 709 | 709 | 709 | 2803 | 280300 |
| Kaspa Dollar draft, nothing minted | 709 | 709 | 709 | 709 | 2803 | 280300 |
| Introspection covenant | 487 | 487 | 487 | 487 | 6868 | 800000 |
| CLTV delay | 132 | 131 | 131 | 5536 | 1675 | 167500 |
| CSV sequence check | 708 | 708 | 707 | 708 | 1672 | 167200 |
| BLAKE3 preimage | 709 | 709 | 709 | 709 | 706 | 70600 |
| Cat / substr / two hashes | 709 | 709 | 708 | 709 | 684 | 68400 |
| 81-byte seal | 1133 | 1133 | 1133 | — | 1705 | 170500 |

The seal magic `pow-rail/seal` matched all 1,133. One cat transaction and one CSV transaction were accepted and not yet in the mined count when the process stopped. CLTV refused the early spend 5,536 times. One CLTV submission was rejected on that early path. 131 spends mined after the DAA lock opened. CSV checked the sequence number. It is not a clock by itself.

The introspection mass of 6,868 is the last transaction that mined, not the first. Through the first two hours that mass was 1,724. Storage mass rose as the coin shrank. The last one still fit under the committed fee. The next one did not. Wrong-path accepts on that rail: 0.

## What held as an extra lock

Two-key, 2-of-3, the oracle check, the same check labeled as a Kaspa Dollar draft with nothing minted, the introspection rule, and the CLTV delay. They sit beside the locks a business already has. They do not replace a firewall, a login, encryption, patching, backups, or a person.

The introspection result has a limit. A fixed fee can freeze the rest of the coin once storage mass outgrows that fee. The lock did not break. The coin stopped moving under the rule the script itself demanded.

## What held only as a gadget

The BLAKE3 key sits in the public script. It is a preimage check. Cat, substr, and the two hashes check a committed string. The 81-byte seal shows that a file hash no longer matches. It does not stop the edit and it does not hide the file.

## Not in this run

Merkle fold stayed out. The opcode is still unknown in the engine source that was read, and the stack was not guessed.

SilverScript was not spent. A sample multisig failed to compile on a one-byte signature literal. A P2PKH example compiled and was not submitted.

vProgs were not started. The local demo would take the same local socket the live Testnet 14 node was using.

The mining wallet was not spent. Miners entered this run only as the DAA clock the CLTV script reads.
