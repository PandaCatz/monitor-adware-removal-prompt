# Remove auto-installed monitor vendor apps (Windows)

A copy-paste prompt for an AI coding agent with shell access (Claude Code or similar).
It walks the agent through removing a monitor vendor app that Windows installed without
asking, and — the part most guides miss — closing the mechanism that reinstalls it.

## Background

In July 2026, owners of LG, Alienware, and Dell monitors began reporting that Windows was
silently installing vendor companion apps the moment a monitor was connected, via the
device-metadata mechanism (Windows matches the display's metadata to a Microsoft Store
listing and installs it unprompted). Some installs surfaced McAfee promotions. Removing
the app alone doesn't help: Windows re-fetches it the next time it processes the
monitor's metadata.

Coverage: [Tom's Hardware](https://www.tomshardware.com/software/windows/companies-are-now-using-automatic-windows-installers-to-display-adware-through-the-microsoft-store-when-you-install-new-hardware-customer-immediately-gets-mcafee-ads-on-their-pc-after-connecting-new-lg-monitor-heres-how-to-block-the-new-ads),
[TechSpot](https://www.techspot.com/news/113031-lg-alienware-monitors-caught-auto-installing-windows-adware.html),
[Notebookcheck](https://www.notebookcheck.net/LG-TVs-and-monitors-said-to-surveil-users-and-install-bloatware-without-asking.1345261.0.html).
Setting reference: [Microsoft Learn — DeviceInstallation Policy CSP](https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-deviceinstallation#preventdevicemetadatafromnetwork).

## The prompt

Also in [prompt.txt](prompt.txt) for raw copying. 1,982 characters — fits a single
Discord message.

```text
Windows silently installed a monitor vendor app on my PC (e.g. "LG Monitor App Installer" in Startup). Remove it and stop it returning. If this PC is company-managed, stop - I'll go through IT.

1. INVESTIGATE ONLY - no changes yet:
- Get-AppxPackage | ? { $_.SignatureKind -eq 'Store' -and $_.Publisher -notmatch 'CN=Microsoft' }
- Win32 uninstall keys (HKLM 64/32 + HKCU), Startup folder, Run keys, services, scheduled tasks; also grep for bundled McAfee etc.
- For each hit: install date + InstallSource. For the suspect Appx compare three timestamps: package dir CreationTime, running process StartTime, Startup .lnk CreationTime. Process start within seconds of .lnk creation = it planted its own autostart - proof. (Store-app .lnk files often have an empty TargetPath - that's normal.)

2. SEPARATE deliberate from self-installed. InstallSource in my Downloads = I chose it, LEAVE IT ALONE. Store package dated when I installed nothing = auto-installed. Ask me before touching anything ambiguous.

3. NAME TRAP: LGHUB / LGHUBUpdaterService is Logitech G HUB, NOT LG Electronics. Don't sweep it into an "LG" match.

4. After I confirm: back up the .lnk, stop the process, delete the .lnk, Remove-AppxPackage, then verify package + process + .lnk + %LOCALAPPDATA%\Packages dir + AppModel key are ALL gone.

5. ROOT CAUSE, or Windows reinstalls it: set PreventDeviceMetadataFromNetwork=1 (DWORD) in BOTH
HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Device Metadata
HKLM\SOFTWARE\Policies\Microsoft\Windows\Device Metadata
gpedit.msc does NOT exist on Home - check edition first ((Get-CimInstance Win32_OperatingSystem).Caption) and use the registry. Needs admin. Driver updates are unaffected.

6. Write a rollback script BEFORE applying. Verify the end state with a fresh registry read, not the apply script's own output.

7. After the next reboot or monitor replug, re-run step 1's Appx check to prove it stayed gone.

Prove every step with real command output. Never assume.
```

## Design notes

The prompt is written so a blind paste can't do damage:

- **Investigate-then-confirm.** The agent reports findings and waits; nothing is deleted
  on pattern-matching alone.
- **Evidence over vibes.** The three-timestamp check (package creation → process start →
  Startup shortcut creation, seconds apart) is what separates "demonstrably installed and
  persisted itself" from "looks like bloat." Removal is justified by evidence.
- **Deliberate installs are protected.** A vendor utility with an `InstallSource` in the
  user's own Downloads was chosen by the user and stays.
- **Name-collision guard.** `LGHUB` is Logitech G HUB, not LG Electronics — a naive
  "LG" match sweeps up the wrong vendor's software.
- **Root cause, not whack-a-mole.** `PreventDeviceMetadataFromNetwork=1` closes the
  delivery mechanism; without it the app returns.
- **Reversible and verified.** Rollback script written before the change; end state
  verified by a fresh read; re-verified after reboot/replug.

## FAQ

**Does this block driver updates?** No. Driver delivery and metadata-app delivery are
separate mechanisms; only the second is touched. GPU/audio/peripheral drivers update
normally.

**Can I block one vendor but keep auto-delivery for others?** No — the setting is a
global on/off with no per-vendor scope (see the CSP doc). Any companion app you actually
want remains a manual Microsoft Store search away; you lose only the unprompted installs,
plus vendor-supplied icons for newly connected devices.

**Windows edition?** The popular `gpedit.msc` advice fails on Windows 11 Home, where
Group Policy Editor doesn't exist. The registry values above are the Home-compatible
route; the prompt has the agent check the edition first.

**Is this Windows-only?** Yes.

## License

CC0 1.0 (public domain). Copy, adapt, and share freely.
