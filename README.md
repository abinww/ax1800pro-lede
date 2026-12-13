# AX1800 Pro (RE-SS-01) custom LEDE build

Minimal Lean LEDE build for JDCloud AX1800 Pro (`qualcommax/ipq60xx`).

- Source: `coolsnowwolf/lede` @ `cd2addbfd6380b053f1f0e7d0371bd8b644e1f08` (2026-12-03)
- Kernel: 6.12.120 (target defaults to 6.18; build forces 6.12)
- Device: `jdcloud_re-ss-01`
- Included: LuCI + Argon, OpenClash, NSS/ECM, PPPoE, diagnostics (`tcpdump`, `iperf3`, `htop`, `ethtool`)
- Excluded: OAF/appfilter, TurboACC, PassWall, Docker, Samba, AdGuard, MosDNS, SQM, game accelerators

## Build

GitHub Actions, triggered on push to `main` or manually (`workflow_dispatch`).
Artifacts: `bin/targets/qualcommax/ipq60xx/*.bin`.

## Flashing

Use the `*sysupgrade.bin` with `sysupgrade -n` (do not keep config).
Keep an image of the previous firmware for rollback.

Firmware is generic: LAN `192.168.1.1`, no PPPoE/WiFi credentials.
The DNS watchdog is intentionally not part of the image; deploy it after flashing.
