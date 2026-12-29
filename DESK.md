# Desk note

**Experimental. Not advice. Not a break-in report.** The banner is [DISCLAIMER.md](DISCLAIMER.md). This page says what a chain can change about the desk we already run. It does not list hosts, addresses, or files that hold keys.

## What is already true

The public site is GitHub Pages. The HTML is in a public repository. Readers do not need a chain to see it.

A process on the operator's computer serves the parts that are not static: the classroom ledger and the help desk. A tunnel makes that process reachable from the public pages. The process is the exposure. The chain is not a firewall in front of it.

Money keys for that classroom sit in local files the public repository does not track. This pass did not open those files. It did not spend the mining wallet.

## If the session is owned

Assume every key that this session can read is burned. Assume every agent that can sign from this session is burned. A post-quantum address does not help a key that was copied, because the thief has the key, not a forgery problem.

Still possible, if it was arranged before that day:

- A coin that will not move without a second key kept on a different machine.
- A public seal of the site tree, so a changed page can be compared with the hash from before.
- A backup the broken machine cannot rewrite.

Not possible from the chain:

- Encrypting disks that were never encrypted.
- Closing the tunnel.
- Unreading a file the thief already copied.
- Recovering a coin whose only key was on the machine.

## What we will not do in the name of this study

We will not attack the site to "see if it falls." CISA's public list is enough to know the class of problem: exposed services, missing patches, logs that live only on the victim, tools switched off, agents with too much access. Checking our own desk means reading how it is shaped and shrinking what a stolen session can do. It does not mean writing an intrusion.

The Testnet 14 targets in [STUDY.md](STUDY.md) are the chain half of that shrink: a seal, and a two-key spend. They are not a scan of the website.
