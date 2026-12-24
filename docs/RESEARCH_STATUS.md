# Research status

**Last updated:** 2026-12-24  
**Target build:** iOS 27.4 beta, `24D5036h`

## Executive summary

The research environment and baseline documentation are in place. The target iPhone was paired over a cable, Developer Mode was enabled, an encrypted Finder backup was completed, and a device-details fingerprint was verified. No exploit development or jailbreak installation has been validated.

**Conclusion:** no verified public jailbreak is established for iPhone 17 Pro Max (`iPhone18,2`, A19 Pro) on build `24D5036h`.

## Environment readiness

| Item | Status | Notes |
|---|---|---|
| Device baseline | Recorded | Product type, board, architecture, OS/build |
| Wired pairing | Complete | Recorded in local terminal history |
| Developer Mode | Enabled | At time of baseline capture |
| Encrypted Finder backup | Complete | Reported in terminal history |
| Device-details SHA-256 | Verified | Local check returned OK |
| Research folders | Created | Local workspace under `~/iOS27-Research` |
| Public repository | Created | This repository; currently documentation-first |

## Technical readiness

| Component | Status |
|---|---|
| A19 Pro kernel exploit | Unconfirmed |
| Kernel read/write on build 24D5036h | Unconfirmed |
| SPTM bypass | Unconfirmed |
| PAC / KIP / MIE mitigation analysis | Not yet independently completed |
| Rootless bootstrap on target | Not validated |
| Sileo on target | Not validated |
| ElleKit on target | Not validated |
| Untethered persistence | Not available / not validated |

## Research notes currently on record

- **Terminus:** reported kernel read/write research range includes earlier iOS 27 versions; 27.4 beta compatibility remains unconfirmed.
- **Liter8:** recorded as lacking A19 Pro support.
- **Calif:** historical untethered demonstration on iOS 27.0.1; public installer availability for this target is not established.
- **hotd0g:** sandbox escape category; not a jailbreak by itself.
- **CryptSn0w:** recorded as patched historical research.
- **Procursus:** bootstrap infrastructure; does not supply a kernel exploit.

These are project notes, not fresh independent verification. Before relying on any entry, add the original publication, commit, release, or advisory and record the exact tested build.

## Next actions

1. Build a source ledger with primary links and dates for each project.
2. Confirm the exact support matrix for A19 Pro and build `24D5036h`.
3. Document relevant kernel mitigations using public Apple/platform documentation.
4. Define a safe, reproducible lab protocol before any code execution.
5. Keep the device on its current firmware unless an explicit risk review supports a change.

## Change log

- 2026-12-24 — Initial public-facing status drafted from the supplied terminal-history notes. Sensitive device identifiers excluded.
