# Contributing

> ◈ Thanks for considering it. Paydata moves slowly on purpose — quality over volume — so let's talk before you send a PR.

## ▍ Before you start

Open an issue first. Two reasons:

1. **We do upstream-first work.** If your contribution belongs upstream (OrcaSlicer for the bambu mirror, the upstream project repo for any other entry), we'll redirect you there. We're a mirror, not a competing fork.
2. **Paydata coordinates with other mirrors** (Rossmann, Gamers Nexus, FULU). Sometimes your contribution is better placed there than here.

## ▍ How merging works

We squash-merge every PR. That means:

- Your individual commit history on the PR branch is preserved in the closed PR — find it any time, even after merge.
- The merged commit on `main` is authored and GPG-signed by the maintainer.
- You **don't need** a GPG-signed commit or DCO line to contribute. Just write good patches.

This keeps `main` linear, signed, and easy to audit. It also keeps friction low for contributors who'd rather not set up cryptographic identity to help us fix a printer driver.

If you'd rather work from the upstream and skip us entirely, that's a feature, not a bug — every paydata repo prominently links to its upstream and other public mirrors. Use whichever source serves you.

## ▍ What we will and won't merge

**We will:**
- Improve install guides.
- Fix typos, broken links, version drift.
- Add coverage of an existing controversy where you have firsthand info.
- Catch errors in legal-context callouts.

**We won't:**
- Add new candidate targets via PR. Open an issue with the "Nominate a new target" template instead.
- Merge anything that strips an upstream attribution or license header.
- Merge tooling that requires running unsigned binaries against devices you don't own.

## ▍ Style

For install guide content: cyber framing in headers, plain instructions in steps. Reader is an adult who didn't sign up to fight their hardware — treat them like a peer.

For code: match the upstream project's style. We don't impose ours on top of theirs.

## ▍ Questions

- **General discussion:** https://ckuro.art/forum (a dedicated Paydata category is in the works).
- **Private or legal:** `kuroninja@ckuro.cc`, subject `PAYDATA — <repo-name>`.
