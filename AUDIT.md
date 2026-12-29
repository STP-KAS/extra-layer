# Self-audit, 29 December 2026

**Experimental.** The banner is [DISCLAIMER.md](DISCLAIMER.md). This pass reads [STUDY.md](STUDY.md), [DESK.md](DESK.md), and Draft 07. It does not add a new theory. Grok Build wrote the pages and then checked them. That is weaker than a second person. The gaps below stay in the text on purpose.

A line is HELD when the study's wording matches the source or stays inside an opinion labeled C. FAILED when the wording overclaims. UNVERIFIABLE when we did not open the source in this pass.

| # | Claim | Result | Why |
| --- | --- | --- | --- |
| 1 | Kaspa replaces existing security layers | FAILED if said. Not said. | The study's first section refuses it. |
| 2 | The idea is an extra layer beside those locks | HELD as C | It is the voice note, labeled opinion. |
| 3 | NIST CSF 2.0 has six functions and was published 26 February 2024 | HELD | NIST's publication page, opened this pass. |
| 4 | FIPS 203 is key establishment, dated 13 August 2024, and the same page points at FIPS 204 and 205 | HELD | [csrc.nist.gov FIPS 203](https://csrc.nist.gov/pubs/fips/203/final) opened this pass. Date Published: August 13, 2024. Related publications list FIPS 204 and FIPS 205. The study does not quote parameter sets as if we ran them. |
| 5 | Newman's 13 December 2026 post targets end of January 2027, subject to adoption, and keeps Schnorr addresses working | HELD | The Medium post, already the desk's pin, re-opened via search this pass. |
| 6 | Pull 1199 merged into branch `pq` | HELD | GitHub API this pass: title "Add OpSphincsPlus and OpSigHash", base `pq`, merged, author someone235, opened 2026-12-13. |
| 7 | The desk binary `2.3.0-tn14.1` verifies `OpSphincsPlus` | UNVERIFIABLE | Not checked this pass. The study says it was not checked. |
| 8 | 27 December seals and the lock-time vault happened | HELD as their log | Cited to the pow-rail working branch. This audit did not re-run them. |
| 9 | A seal stops a website defacement | FAILED if said. Not said. | The study says the mismatch becomes visible. The commit still wins until a person acts. |
| 10 | A break-in is removed by the chain | FAILED if said. Not said. | DESK.md says the hot key is burned. |
| 11 | Two keys help even if both files sit on the same machine | FAILED if said. Not said. | The pushback says a second file in the same folder is one break-in. |
| 12 | The 29 December log's two-key accept, one-key reject, and seal fetch | HELD as that log | Re-read against the runner output. Mass 2,759 and 1,705. Fees are mass times 100. One-key result used for the claim is `false stack entry`, not the two earlier hash-type rejects. n=1. Schnorr. One node. |
| 13 | CISA has described faster intrusions with agentic offensive tools, and still points at exposure, patching, off-host logs, and people | HELD at that altitude | The 15 December 2026 alert and the May 2026 guide were opened this pass. Tool names and detection rules were left out on purpose. |
| 14 | O64 (ZK precompile encodings after the PQ branch) | HELD as our prior note | Quoted as our pushback, not re-read line by line against the PR in this pass. The study uses it only as "do not lock a defense on that opcode." |
| 15 | Public pages name a host, an address, a port, or a key path | HELD as absent | Scanned after writing. The desk note refuses paths. |

## What the audit changes

Nothing in the study had to be withdrawn. The gate in section 7 stands: no Testnet 14 claim is added until the two targets are actually run and written as their own log.

What this audit cannot do: it cannot prove the site has no bug, and it cannot prove a second key will be kept off the machine. Those are operations, not sentences.

## After the drill

The two targets ran. They do not become a scale result by being written down once. A second node, a second host, and a hash-based signature are still unrun. The second key in the drill was on the same machine as the first. That does not meet the desk note.
