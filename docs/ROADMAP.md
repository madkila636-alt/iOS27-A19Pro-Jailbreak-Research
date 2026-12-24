# Roadmap

This roadmap prioritizes evidence and device preservation over speed.

## Phase 1 — Establish a trustworthy baseline

- [x] Record device model, product identifier, board, architecture, OS version, and build.
- [x] Confirm wired pairing and Developer Mode at baseline capture.
- [x] Complete an encrypted Finder backup.
- [x] Generate and verify a SHA-256 fingerprint of the baseline device-details file.
- [x] Create a local research workspace.
- [ ] Store a redacted baseline manifest in this repository.
- [ ] Document backup date, storage location, and a safe restore plan without publishing personal identifiers.

## Phase 2 — Source and compatibility audit

- [ ] Create a source ledger for Terminus, Liter8, Calif, hotd0g, CryptSn0w, and Procursus.
- [ ] Prefer primary repositories, release notes, advisories, and author statements.
- [ ] Record exact supported hardware and firmware ranges.
- [ ] Separate historical demonstrations from public, reproducible releases.
- [ ] Recheck every claim against build `24D5036h`.

## Phase 3 — Platform security study

- [ ] Document arm64e and relevant hardware-backed mitigations.
- [ ] Study KIP, SPTM, MIE, and PAC from public technical references.
- [ ] Map which security boundary each reported vulnerability affects.
- [ ] Identify what evidence would be required to demonstrate a complete exploit chain.
- [ ] Keep hypotheses clearly labelled; do not describe them as working exploits.

## Phase 4 — Safe validation plan

- [ ] Write a lab protocol with explicit stop conditions.
- [ ] Prefer a spare device and isolated test environment.
- [ ] Verify source provenance and cryptographic hashes before handling binaries.
- [ ] Avoid running unknown payloads on the primary device.
- [ ] Do not update, restore, or erase the target without a separate, documented decision.

## Phase 5 — Bootstrap and userland (blocked)

- [ ] Evaluate rootless filesystem layout only after a verified exploit chain exists.
- [ ] Evaluate Procursus compatibility separately from exploit compatibility.
- [ ] Validate Sileo and ElleKit independently on a supported test environment.
- [ ] Do not claim compatibility based on successful installation alone; verify stability and recovery.

## Phase 6 — Release criteria (not started)

A release must not be considered until the exact target build is independently reproducible, recovery is documented, all components have verified provenance, and the project has a clear safety and disclosure review.

**Current state:** Phase 1 partially complete; later phases are research tasks. No jailbreak release is available from this repository.
