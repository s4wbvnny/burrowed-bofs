# Upstream sync status

This repository vendors a set of third-party BOF projects and adds Sliver
`extension.json` manifests plus install scripts. The table records the upstream
commit each suite was last synced against, so a future refresh can be a diff
instead of a re-copy.

| Suite | Upstream repo | Synced commit | Date | Notes |
| --- | --- | --- | --- | --- |
| BOF-enumfiles | [wsummerhill/BOF-enumfiles](https://github.com/wsummerhill/BOF-enumfiles) | `dfce139` | 2026-08-06 | Local change only: portable include paths (`Windows.h` / `/`) for MinGW |
| Defender-Exclusions-Creator-BOF | [EspressoCake/Defender-Exclusions-Creator-BOF](https://github.com/EspressoCake/Defender-Exclusions-Creator-BOF) | `aa32267` | 2023-11-01 | Local change only: MinGW Makefile |
| PrintSpoofer-BOF | [SlimeOnSecurity/PrintSpoofer-BOF](https://github.com/SlimeOnSecurity/PrintSpoofer-BOF) | `222fbdb` | 2025-05-03 | Intentionally diverged: local reliability fixes (Spooler trigger, output capture) and BOF wrapper |
| PrivKit | [mertdas/PrivKit](https://github.com/mertdas/PrivKit) | `276fc90` | 2026-01-20 | Source tree matches upstream `src/` |
| SQL-BOF | [Tw1sm/SQL-BOF](https://github.com/Tw1sm/SQL-BOF) | `e7fbf9e` | 2025-12-02 | Upstream publishes compiled `.o` files; this repo keeps the `src/SQL` sources and adds manifests |
| UAC-BOF-Bonanza | [icyguider/UAC-BOF-Bonanza](https://github.com/icyguider/UAC-BOF-Bonanza) | `aca5f6f` | 2024-02-16 | Synced, including upstream `return;` warning fixes in EditionUpgradeManager |
| sliver_extension_uac_bypass_cmstp | [0xb11a1/sliver_extension_uac_bypass_cmstp](https://github.com/0xb11a1/sliver_extension_uac_bypass_cmstp) | `f1e26ef` | 2024-06-04 | Source matches upstream; local manifest and setup script added |

## Refreshing a suite

1. Clone the upstream repository.
2. Diff the upstream source tree against the matching directory here, ignoring
   this repository's `extension.json`, `extension-*.json`,
   `setup_sliver_extension.sh` and `setup_sliver_extensions.sh` files.
3. Copy only upstream source changes (keep the local manifests and scripts).
4. Rebuild and smoke-test on a Windows VM before updating the commit in the
   table above.

`SQL-BOF` is the exception: upstream ships compiled objects, so source changes
must be checked against upstream history rather than the tip of `main`.

## Licensing

Each vendored suite keeps its original license (see the `LICENSE` files inside
the respective directories). These files remain the work of their original
authors; this repository only packages them for Sliver.
