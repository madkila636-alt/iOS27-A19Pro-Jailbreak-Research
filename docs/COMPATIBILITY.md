# Compatibility tracker

Target: iPhone 17 Pro Max · `iPhone18,2` · A19 Pro · iOS 27.4 beta · build `24D5036h`

**Legend:** Confirmed = reproduced on the exact target; Reported = claimed by a source but not reproduced here; Unconfirmed = insufficient evidence; Not compatible = explicit incompatibility recorded in project notes; N/A = component is not itself a jailbreak.

| Project / component | Role | Current assessment for target | Evidence status |
|---|---|---|---|
| Terminus | Kernel read/write research | 27.4 beta support unknown | Reported earlier-version range; not reproduced |
| Liter8 | Jailbreak-related project | A19 Pro support absent in reviewed notes | Not compatible per notes; recheck upstream |
| Calif | Historical untethered demonstration | No verified installer/chain for this target | Historical report only |
| hotd0g | Sandbox escape | Not a complete jailbreak | Category distinction in notes |
| CryptSn0w | Historical exploit research | Recorded as patched | Not verified on target |
| Procursus | Bootstrap infrastructure | May be relevant only after a valid exploit/chain exists | N/A as exploit |
| Sileo | Package manager | Target installation not validated | Unconfirmed |
| ElleKit | Tweak injection | Target compatibility not validated | Unconfirmed |
| Rootless environment | Filesystem/bootstrap design | Not validated on target | Unconfirmed |
| Untethered persistence | Persistence mechanism | No working chain established | Unconfirmed |

## Evidence required to change a status

For every row, record:

- Upstream project URL and exact release/commit.
- Publication date and date checked.
- Explicit supported device identifiers / SoC generation.
- Explicit supported iOS version and build range.
- Whether the result was independently reproduced on `iPhone18,2` / `24D5036h`.
- Logs and hashes with all personal identifiers redacted.

Do not infer support from a nearby iOS point release, a similar SoC, or a successful result on a different device.

## Current bottom line

No entry in this table establishes a complete jailbreak for the exact target. A kernel primitive, sandbox escape, bootstrap, package manager, or tweak injector alone is not a jailbreak.
