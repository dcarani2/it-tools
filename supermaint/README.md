# SuperMaint

An all-in-one Windows maintenance and repair tool: updates, system file repair, disk checks, manufacturer updates and account fixes from one menu, at three levels of effort.

**Started:** November 2026, with AI assistance (Claude).
**Status:** design and a first draft (v0.1). The script hasn't been run on real machines yet, so it isn't published here until it has been tested on a spare machine or VM.

## Why

Troubleshooting a Windows machine usually means running the same handful of tools by hand: Windows Update, Store and `winget` updates, DISM, SFC, CHKDSK and the manufacturer's update utility. I couldn't find one open-source tool that covers all of them. Existing options do one part (WinUtil), have stalled (Tron), or aren't open source (Hiren's BootCD PE).

## Planned design

**Tiers**

| Tier | What it runs |
| --- | --- |
| Quick | Health checks, cleanup, Store, `winget` and Office updates |
| Medium | Quick, plus DISM and SFC repair, Windows Update and manufacturer updates |
| Extreme | Backup first (stops if the backup fails), then everything above, plus account resets and an offline CHKDSK |

**Individual tools** from a menu: system info and serial number, DISM, SFC, CHKDSK, Windows Update, `winget`, Store updates, a Defender scan, Dell/Lenovo/HP updates, a driver age report, a health report (SMART, recent crashes), Windows Update component reset, network reset, Microsoft 365 and Adobe sign-in refresh, Office repair and backup only.

**Order matters:**

- DISM runs before SFC, because SFC repairs from the component store DISM fixes.
- `chkdsk /scan` (online, read-only) runs before `chkdsk /f /r`, which is only scheduled if the scan finds errors.
- `wmic` is no longer available on current Windows 11, so the serial number comes from `Get-CimInstance Win32_BIOS`.

**Output:** every run writes an HTML and a JSON report. An unattended switch runs a tier with no prompts.

## What's left

1. Test v0.1 on a VM and a spare machine, fix what breaks, then publish the script here
2. Add a Quick-tier version for macOS
3. Build a boot USB for offline repairs (Windows PE for SFC/DISM/CHKDSK, plus disk imaging and memory testing)
4. Later: a small "plug in and diagnose" box, likely a Raspberry Pi acting as a boot drive and network adapter
