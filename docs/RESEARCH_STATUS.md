# Research status

**Last updated:** 2026-12-24  
**Target:** iOS 27.4 beta, build `24D5036h`

## Verified public release information

Apple Developer lists iOS 27.4 beta build `24D5036h` as released December 15, 2026. A separate beta 1 v2 build, `24D5036l`, was released December 22. Build-specific findings must not be assumed to transfer across releases.

- [Original beta release](https://developer.apple.com/news/releases/release-20261215f/)
- [Separate beta 1 v2 release](https://developer.apple.com/news/releases/release-20261222f/)

The device owner reports an iPhone 17 Pro Max with A19 Pro and confirms the original build in Settings. No device-unique identifiers are published.

## Lab observations

| Observation | Evidence status |
|---|---|
| Xcode development environment | Owner-reported terminal output |
| Wired device pairing and Developer Mode | Owner-reported |
| Encrypted Finder backup | Reported complete; not independently inspected |
| Local baseline integrity check | Reported SHA-256 check passed |
| Signed SwiftUI test app launched | Owner-reported success |
| Local temporary-file write/read test | PASS shown in supplied app screenshot |
| Physical-device diagnostic version | Inconsistent screenshot (27.2); owner confirms 27.4 in Settings |
| Jailbreak or elevated privileges | Not demonstrated |

The app test uses standard frameworks and its own temporary storage. It does not demonstrate a sandbox escape, privileged execution, or jailbreak.

## Security research references

- [Apple Platform Security: app security overview](https://support.apple.com/en-ie/guide/security/sec35dd877d0/web) — describes app isolation and signing.
- [Apple Security Research Device Program](https://security.apple.com/research-device) — controlled research devices; applications for the 2026 cycle are closed.
- [Apple Security Bounty](https://security.apple.com/bounty/) — official channel for reporting security issues.

Earlier third-party claims recorded in project notes have not been independently validated for this model and build. No compatible working jailbreak has been established by this project.

## Next actions

1. Maintain an evidence log distinguishing owner observations from independently verified facts.
2. Develop reproducible benign app-level tests and document outcomes.
3. Review official security guidance and submit genuine security findings privately through the appropriate disclosure channel.
4. Maintain a current encrypted backup, and review security risks before any firmware decisions.

## Privacy

Exclude raw terminal output, personal account information, backups, pairing records, network addresses, serial numbers, UDIDs, ECIDs, and device-specific UUIDs from public files. Keep private diagnostic records local.

## Change log

- 2026-12-24 — Initial public status drafted from local notes, excluding sensitive identifiers.
- 2026-12-24 — Added independently sourced Apple release information, reported app-test results and their limitations, and official security research references.
