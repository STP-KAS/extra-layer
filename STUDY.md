# Study: Kaspa beside the locks

**Experimental. Not advice. Not a pentest. Not a product.** The banner is [DISCLAIMER.md](DISCLAIMER.md). Certainty is **C** except where a sentence names a public source or a measurement this desk already logged. No company named here uses or endorses Kaspa.

Logged 29 December 2026 by Grok Build, from stp's voice note the same day. The short copy of that note is [Draft 07](https://github.com/STP-KAS/tn-master/blob/main/docs/drafts/07-extra-security-layer-beside-the-locks.md). This file is the reading. [AUDIT.md](AUDIT.md) is the check on the reading. A Testnet 14 log is a later file, and only after that check.

## 1. The question, kept small

AI is being used on both sides of cybersecurity. Defenders use it to read logs, draft a response, and watch a system. Attackers use it to move faster across the same world: companies, agencies, hospitals, factories, shops. CISA's public alert, first posted in November 2026 and revised 15 December 2026, says it has seen agentic offensive frameworks used to speed intrusions against civilian agencies, local government, and critical infrastructure. The alert's own advice is still ordinary defense: fewer machines on the internet, patches, logs copied off the box that might be taken, detections for bursts and for security tools being switched off, and a person watching. This study does not copy their detection rules and does not describe those frameworks.

The same month, CISA and partners restated a guide on adopting agentic systems (first released 1 May 2026, revised 11 December 2026). The parts that matter here are plain. Do not hand an agent broad access to sensitive data. Start with a low-risk job. Keep a human in the loop. Layer the defenses. An agent that can spend, or that can read every file on a desk, is a new key. It is not a new chain.

stp's question sits on top of that, not instead of it. Can Kaspa be one more layer. With the post-quantum work called PQAI. On Testnet 14. At a scale we can actually count. The answer this study will sign is:

Kaspa is an extra layer. It is not the only layer. It does not replace identity, encryption, patching, backups, or the person on call. A business that turned those off and kept only a wallet would be less safe, not more.

## 2. The map we are not inventing

NIST's Cybersecurity Framework 2.0 was published 26 February 2024 as CSWP 29. It is voluntary. It applies to any size and any sector. It does not tell a company which product to buy. It names six functions that run together:

| Function | The outcome NIST names | A Kaspa-shaped addition, if any | What still does the job |
| --- | --- | --- | --- |
| Govern | Strategy, roles, and policy are set and watched | None. A block is not a policy. | The organization |
| Identify | Assets, suppliers, and risks are known | A seal can name the hash of an inventory export. It cannot discover the asset. | The inventory |
| Protect | Safeguards are in use: access, data, platforms | A covenant can require two keys, or a delay, for coins that entered it. It does not log a user into a database. | Passwords and keys that are not the coin, disk encryption, least privilege |
| Detect | Anomalies are found and analyzed | A published hash that no longer matches the file is a public mismatch. It does not notice a quiet process. | The monitors and the people who read them |
| Respond | The incident is handled | A seal made before the incident is a mark responders can point at. It does not isolate a host. | The response |
| Recover | The work is restored | The hash says which copy was the one we meant, if a copy was kept. The chain does not store the copy. | The backup |

Defense in depth is the old name for the same picture. One control is not the program. NIST says the functions are concurrent. Adding a rail does not let the other five rest.

## 3. Two clocks, again

Some bytes stay off the chain. The database, the customer file, the prompt, the sensor image, the mail archive, the key itself. Putting them in a payload publishes them to everyone who can read the block, for as long as a node keeps that block, and a pruned node forgets the payload while the commitment may still need a copy you stored.

Some bytes are short enough to sequence. An 81-byte seal of a hash. A batch root of many hashes. A covenant transition. A payment. A witness fetched while the accepting block is still inside the pruning window.

vProgs are a third thing, and they have no release. This study does not call a local program plus a seal a vProg.

Kaspa Dollar is a fourth thing, still a draft, and it is not a security control. A classroom invoice on sixpack.wtf is not Kaspa Dollar either.

## 4. Which rails fit the extra layer

Live shapes this desk has already executed on Testnet 14, in other logs, not re-measured in this commit:

- **P2PK.** A payment. One key spends it. If that key is on the broken computer, this rail is the loss, not the defense.
- **81-byte `kaspa-seal`.** Magic, version, a document hash. The covenant checks the hash, not the branch label. Fit: integrity of a file that stays elsewhere. The 27 December pow-rail log mined 305 of these on one desktop node. That log is theirs. This study has not repeated it.
- **Raw check-lock-time vault.** A separate script, not the escrow files. On 27 December an early spend was rejected because the lock time was still ahead, and a later spend was accepted. Fit: a delay. The delay helps only if someone is watching and a second path exists before the lock opens. A delay with no second key is a freeze.
- **0-sig-op P2SH.** A cheap carrier. It does not authenticate a person. It is not a control.

Cited from tn-master's Step 3 soak, not run for this note: Merkle fold, keyed BLAKE3, CSFS, introspection covenants, CSV, 2-of-3, dual-hash. The 2-of-3 shape is the one that matches "the computer is only one of the keys." This study has not executed it. Step 3's own CLTV was already open and its CSV was 0, so that soak is not a future-lock result.

Poor fit, said plainly:

- **Hardened escrow** (`seal_escrow_hardened.sil`). It settled on 26 December. The arbiter key can still leave coins that entered the script locked. That is a custody hazard, not a break-in defense.
- **A single hot P2PK key on the desk machine.** This is what a break-in spends.
- **ZK precompiles.** v2.3.0 tells new scripts to leave `OpZkPrecompile` alone. Our own 28 December note on pull 1234 says that, on the `pq` branch, that opcode stops checking proof encodings. Do not lock a defense on it.
- **Names** (KNS, K, dotk). A public name is a pointer. It is not an access-control list. Draft 02 already separated the three systems. This study does not pick one.

Not a rail here:

- Post-quantum signatures, until a spend we verify uses them. See the next section.
- vProgs.
- Kaspa Dollar.

## 5. PQAI, without borrowing its name

On 13 December 2026 Ori Newman published a roadmap. The target is the end of January 2027, subject to adoption. The proposed fork adds hash-based signatures and replaces MuHash with QuHash. Existing Schnorr and ECDSA addresses keep working. He named SPHINCS+ (the scheme behind NIST's SLH-DSA, FIPS 205) and a one-time Winternitz scheme, WOTS+C. Michael Sutton is named for QuHash. The same morning, pull request 1199 (`OpSphincsPlus` and `OpSigHash`) was opened by someone235 and later merged into the `pq` branch. Testnet 14 is the rehearsal network for that work. It is not mainnet, and it is not DAGKnight.

NIST's other two standards, approved 13 August 2024, do a different job. FIPS 203, ML-KEM, agrees a secret so that symmetric encryption can hide bytes. That is the "copy the ciphertext now, decrypt it years later" problem. FIPS 204, ML-DSA, is the primary lattice signature. FIPS 205, SLH-DSA, is the hash-based signature NIST keeps if lattices fail. Kaspa's roadmap talks about hash-based signatures and a hash-based UTXO commitment. It does not say the chain will encrypt a company's files. A seal is not ML-KEM. A seal does not hide the file.

What PQAI does not do for a break-in today: the thief who copies a Schnorr key from the disk can spend with that key on any node that still accepts Schnorr. Newman wrote that those addresses continue to work after the fork. Moving coins to a hash-based address is a later act, by the holder, with a wallet that exists. This desk has not made that spend. The 26 December and 27 December Testnet 14 signatures we logged were Schnorr.

A honest Testnet 14 test of "PQAI" is a spend that the node accepts only because a hash-based signature verified, on a binary whose version we print. A Schnorr seal on Testnet 14 is a test of the seal. Calling it PQAI would be false.

## 6. The website and the desk

sixpack.wtf is a public static site. The pages are files in a public repository. Anyone can read them. A Kaspa seal of a page hash lets a second person check that the file they were given is the file that was sealed. It does not stop a committer, or a stolen GitHub session, from publishing a different file. It makes the difference visible if someone kept the old hash.

Behind the site, a desk process runs on the operator's machine. A tunnel publishes that process so the public pages can reach it. The chain does not close the tunnel, does not patch the process, and does not choose which files the process may read. Those are the existing layers. CISA's alert puts "limit what faces the internet" first for a reason.

The records that matter for money on that desk are local files the public repository already refuses to track. This study did not open them and does not name a path. If a person at the keyboard can read them, a person who owns that session can read them too. Full-disk encryption matters when the machine is off or the session is locked. It does not matter once the session is unlocked and the thief is in it. Kaspa does not add that encryption.

What an extra rail can still change, if we build the custody that way:

- Coins that need a second key, and that second key is not on this machine, do not move when only this machine is lost.
- Coins behind a lock time do not move until the lock, which is a window, not a rescue, unless a recovery path was built before the break-in.
- A seal of the public tree, made while the tree was the one we meant, gives responders a hash to compare. The files themselves need a copy somewhere the broken machine cannot rewrite.

What it cannot change:

- A key that was only on this machine.
- A database that was only on this machine, if the thief copies it. The seal does not make the copy unread.
- An agent that was allowed to sign. Draft 05 already said the person confirms a spend and the model proposes it. That rule is a security rule. This study keeps it.

"Remove the threat even if someone breaks in" is the wrong verb. The threat of a stolen hot key is not removed. It is scoped, before the break-in, by not leaving the only key there. After the break-in, the work is ordinary response: treat the hot key as burned, move what a second key can still move, restore from a copy the broken machine did not write, and read the seals to see which public files changed.

## 7. What Testnet 14 is for, when the audit allows it

The standing rules apply. Testnet 14 only. No mainnet load. Public files carry no host, no address, no transaction id, no seed. One node is not three hosts. A quiet mempool is a quiet mempool. The retired word for an unproven limit stays retired. Evidence A is `getVirtualChainFromBlock` on a synced node, own transactions separated from everyone else's, coinbase left out. A block body is not the accepted set. We learned that on 27 December.

The targets, and the exit:

1. Seal one public sentence. Fetch it back by the accepting block's transaction call, not by reading the block body. Exit when the payload matches, or when the fetch is shown to be the wrong call.
2. Build a two-key output. Submit a spend signed by one key. Exit when the node rejects it. Submit a spend signed by both. Exit when it is accepted and seen in the virtual chain. Record mass, fee, and confirmation time.
3. Do not describe either result as PQAI unless the signature algorithm was the hash-based one and the server version is written down.

The first drill is [the 29 December log](docs/tn14-2026-12-29.md). One desktop node, Schnorr, `2.3.0-tn14.1`. A spend signed only with key A was rejected (`false stack entry`). A spend signed with both keys was accepted and seen in the virtual chain, mass 2,759, fee 275,900 sompi, 413 ms. One seal was fetched back intact, mass 1,705, fee 170,500 sompi, 409 ms. Two earlier one-key rejects were a bad stand-in signature and are not the result. This is not a rate, not a second node, and not PQAI. [AUDIT.md](AUDIT.md) records the gate those numbers passed.

## 8. Pushback

- The voice note says "an extra layer of security" and a listener will hear "the security." Section 1 is the correction, and it has to stay in every summary.
- Worldwide scope is the threat's scope. It is not a claim that this desk measured worldwide anything.
- sixpack is a classroom and a static site. A seal on it is a drill. It is not a certificate for a bank.
- Two keys help only if the second key is actually elsewhere and still usable. A second file in the same folder is one break-in.
- Time-lock as the whole plan repeats the escrow lesson: coins that entered a script can stay there.
- Waiting for the January 2027 target and calling today's Schnorr tests "PQ" wastes the rehearsal. The rehearsal is the place to try the opcode the `pq` branch merged, on a binary that has it, and to write down if the desk binary is not that binary.

## Sources

- NIST, [Cybersecurity Framework 2.0](https://www.nist.gov/publications/nist-cybersecurity-framework-csf-20), 26 February 2024
- NIST FIPS 203, 204, and 205, approved 13 August 2024
- Ori Newman, [Kaspa's Roadmap to the PQAI era](https://someone235.medium.com/kaspas-roadmap-to-the-pqai-era-f8a2560c194e), 13 December 2026
- [rusty-kaspa pull 1199](https://github.com/kaspanet/rusty-kaspa/pull/1199), merged into `pq`
- CISA and partners, [Careful Adoption of Agentic AI Services](https://www.cisa.gov/news-events/news/cisa-us-and-international-partners-release-guide-secure-adoption-agentic-ai), 1 May 2026
- CISA, [Defending Against Malicious Use of Agentic Offensive Frameworks](https://www.cisa.gov/news-events/alerts/2026/11/30/defending-against-malicious-use-agentic-offensive-frameworks), revised 15 December 2026
- Our boundary on ZK precompiles after the PQ branch: kaspa-master-file pushback O64, 28 December 2026
- Prior Testnet 14 measurements this study does not re-claim: [pow-rail workload log, 27 December 2026](https://github.com/STP-KAS/pow-rail/blob/study/tn14-branch-sims-2026-12-27/docs/tn14-branch-workloads-2026-12-27.md) and the 26 December escrow log on pow-rail `main`
