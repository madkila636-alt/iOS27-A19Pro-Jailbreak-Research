# iOS 27 / A19 Pro Jailbreak Research

A carefully documented, preservation-first research project focused on understanding the feasibility of an untethered, rootless jailbreak for the iPhone 17 Pro Max (A19 Pro) on iOS 27.4 beta.

> **Current conclusion:** There is no verified public jailbreak for the exact device and build documented here. This repository is a research log and compatibility tracker—not an installer, exploit release, or claim that a jailbreak currently works.

## Target baseline

| Item | Recorded value |
|---|---|
| Device | iPhone 17 Pro Max |
| Product identifier | `iPhone18,2` |
| Board | `V54AP` |
| SoC | Apple A19 Pro |
| Architecture | `arm64e` |
| OS | iOS 27.4 beta |
| Build | `24D5036h` |
| Storage | 256 GB |
| Host | Mac with Apple M4 |
| Xcode | 27.2 |

The baseline was captured from a paired, wired device with Developer Mode enabled. An encrypted Finder backup was reported complete. A SHA-256 fingerprint of the saved device-details file was verified locally. Sensitive identifiers and raw device dumps are intentionally excluded.

## Research objectives

- Establish whether a reproducible kernel exploit exists for this exact hardware and build.
- Understand relevant mitigations and the feasibility of any required bypasses.
- Evaluate a rootless bootstrap without modifying the device prematurely.
- Assess compatibility requirements for Sileo and ElleKit.
- Preserve a reproducible evidence trail for every claim.

## Current findings

- **Liter8:** recorded as not supporting A19 Pro in the reviewed notes.
- **Terminus:** kernel read/write research has been reported for earlier iOS 27 releases; compatibility with build `24D5036h` is unconfirmed.
- **Calif:** a historical untethered demonstration on iOS 27.0.1 is noted; no public installer for this target is verified.
- **hotd0g:** described in the notes as a sandbox escape, not a complete jailbreak.
- **CryptSn0w:** treated as patched historical research in the notes.
- **Procursus:** bootstrap infrastructure, not an exploit or jailbreak by itself.
- **A19 kernel exploit, SPTM bypass, rootless bootstrap, and complete untethered chain:** unconfirmed or not validated for this target.

See [Compatibility](docs/COMPATIBILITY.md), [Research status](docs/RESEARCH_STATUS.md), and [Roadmap](docs/ROADMAP.md).

## Preservation policy

1. Do not update, restore, or erase the target device as part of routine research.
2. Keep encrypted backups and verify backup integrity.
3. Do not install unverified exploit binaries or profiles on the daily-use device.
4. Keep experiments on disposable test devices or isolated environments whenever possible.
5. Record exact versions, hashes, provenance, and reproduction steps.
6. Never publish UDID, ECID, serial number, pairing data, personal paths, or unredacted device logs.

## Repository map

- `docs/` — project status, compatibility matrix, roadmap, and project page.
- `notes/` — redacted research notes and decision records.
- `updates/` — per-project source review notes.
- `hardware/` — hardware and mitigation references.
- `firmware/` — non-sensitive firmware metadata only; no personal device dumps.

## Evidence standard

Every compatibility claim should identify the exact device, OS version/build, source or artifact, date checked, and whether it was independently reproduced. Distinguish **confirmed**, **reported**, **unconfirmed**, and **not applicable**. Absence of evidence is not evidence of compatibility.

## Scope and safety

This project is for authorized security research on devices you own or are permitted to test. It does not provide instructions for bypassing someone else's access controls, extracting private data, or deploying software without consent. No device changes are performed by this repository.

## Status

Research-only. No jailbreak package, exploit chain, bootstrap, Sileo integration, or ElleKit integration is currently verified for the target baseline.
