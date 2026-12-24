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

## Completed educational experiments

The following results are from owner-provided application reports and observations. They have not been independently reproduced on the device by the assistant.

| App version | Experiment | Reported result |
|---|---|---|
| 0.2 | Ordinary application storage, data integrity and serialization checks | 5/5 passed |
| 0.2 | Application run with Address Sanitizer and Xcode static analysis | Successful run; no issues reported by owner |
| 0.3 | Synthetic input validation comparison | 6 cases, 2 expected discrepancies |
| 0.4 | Reproducible synthetic parser input comparison | 2,000 cases; 925 expected discrepancies (46.25%); 39 ms reported |
| 0.5 | Application-owned JSON schema regression suite | 18/18 passed; 0.6 ms reported |

The deliberately flawed educational validator is an application-owned example. The 925 discrepancies are repeated observations of its intended validation defect, not 925 distinct vulnerabilities. The corrected validator passed the reported JSON regression suite, which does not establish comprehensive security.

**Scope:** No kernel, protected system service, or third-party application was tested by these exercises. No iOS vulnerability, privilege escalation, or jailbreak has been established. The educational application phase is complete. Future legitimate research should use authorized lab targets, record reproducible evidence, and privately disclose genuine findings through the appropriate vendor channel.

## Security research references

- [Apple Platform Security: app security overview](https://support.apple.com/en-ie/guide/security/sec35dd877d0/web) — describes app isolation and signing.
- [Apple Security Research Device Program](https://security.apple.com/research-device) — controlled research devices; applications for the 2026 cycle are closed.
- [Apple Security Bounty](https://security.apple.com/bounty/) — official channel for reporting security issues.

Earlier third-party claims recorded in project notes have not been independently validated for this model and build. No compatible working jailbreak has been established by this project.

## Next actions

1. Maintain an evidence log distinguishing owner observations from independently verified facts.
2. Treat completed application tests as educational results, not evidence of a platform vulnerability.
3. Review official security guidance and submit genuine security findings privately through the appropriate disclosure channel.
4. Maintain a current encrypted backup, and review security risks before any firmware decisions.

## Privacy

Exclude raw terminal output, personal account information, backups, pairing records, network addresses, serial numbers, UDIDs, ECIDs, and device-specific UUIDs from public files. Keep private diagnostic records local.

## Change log

- 2026-12-24 — Initial public status drafted from local notes, excluding sensitive identifiers.
- 2026-12-24 — Added independently sourced Apple release information, reported app-test results and their limitations, and official security research references.

- 2026-12-24 — Recorded completed educational experiments from supplied reports; excluded raw logs and unique device identifiers.
