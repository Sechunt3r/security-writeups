# The Menu That Let Me Out: Escaping a "Locked Down" Hosted Desktop Application Through a Shortcut Button

*A note before we start: this write-up is based on a real finding from a recent authorized engagement.*

---

## The setup

Picture a fairly common enterprise arrangement: a line-of-business application, something like an accounting or ERP package, delivered to end users not as a local install but as a "hosted desktop." You log into a portal, a remote session spins up somewhere in a data center, and you are dropped straight into the application. No Start menu, no taskbar you recognize, no visible file explorer. Just the app, filling the screen, as if it were the entire operating system.

This is a deliberate design. Organizations do this so that a low-privilege user, sitting in an accounting department, can't wander off into the underlying Windows OS, poke around the file system, or reach anything else running on that host. The application is the desktop, as far as the user is supposed to know.

## What "application breakout" and "kiosk breakout" actually mean

Before getting into the specific finding, it's worth being precise about the vocabulary, because these two terms get used almost interchangeably and the overlap is real, but the emphasis differs.

**Kiosk breakout** usually refers to escaping a system that was built to run *only one thing*, often for unauthenticated or semi-anonymous use: a library catalog terminal, a shopping mall directory, a self-checkout screen, a hotel lobby browser. The user typically isn't meant to log in as themselves at all; the whole point is that anyone can walk up. The security model rests almost entirely on the shell being locked to a single application window.

**Application breakout** is the broader, more enterprise-flavored version: an *authenticated* user, with a real account and real (if limited) privileges, is confined to one application inside a session that is otherwise a full desktop OS. Citrix-published applications, RDS RemoteApp sessions, Azure Virtual Desktop application groups, and the hosted ERP scenario in this article all fall into this bucket. The attacker already has legitimate credentials; the question is what those credentials let them reach *beyond* the application they were issued for.

Both terms describe the same underlying failure mode: **the restriction lives entirely in what the interface shows you, not in what the operating system will actually let you do.** The practical difference is mostly about starting privilege (anonymous kiosk user vs. authenticated employee) and blast radius (a public terminal usually isn't domain-joined; a hosted business application almost always is).

### Types of restricted desktop environments you'll run into

In practice, "locked down desktop" assessments tend to fall into a handful of recognizable buckets, each with a slightly different attack surface:

- **Full remote desktop, restricted shell.** A complete Windows session, but `explorer.exe` has been swapped for something else in the registry, or a custom shell wraps the desktop. Often the weakest variant, because plenty of standard Windows UI still exists underneath if you can reach it.
- **Published/RemoteApp sessions.** Only a single application window is delivered (Citrix XenApp published apps, RDS RemoteApp, AVD application groups). No desktop is visible at all, in theory, but the application's own dialogs (Open, Save, Print, Help) are still real Windows components running on a full OS underneath.
- **Purpose-built kiosk mode.** Windows' own Assigned Access or Shell Launcher v2, or a third-party kiosk product, replacing the shell at a lower level than "just maximize the window." Generally the strongest variant when configured correctly, because it's designed specifically to prevent shell escape rather than relying on an app simply covering the screen.
- **Thin client / browser-only kiosks.** The entire session is a locked-down browser (often in "kiosk mode" at the browser level) pointed at one web app. The interesting attack surface shifts to browser dialogs, DevTools, and any file-picker the browser exposes, rather than native Windows dialogs.
- **Thick client business applications on a hosted desktop.** This is the category this finding falls into: a full native Windows application (not a browser tab), with its own menus, dialogs, and, in this case, a built-in customization feature that happened to include unrestricted process execution.

### A general methodology for assessing whether a lock can be escaped

Whenever assessing whether a restricted or kiosk-style environment can be escaped, the same rough methodology applies, regardless of which of the above buckets you're in:

1. **Map every dialog box the environment exposes.** Any Open, Save, Save As, Print, Print to PDF, Insert Picture, Import, Export, or Browse button is a candidate. Each one is potentially a full file-system browser wearing a costume.
2. **Inventory the application's own "advanced" or "customization" features.** Menu customization, macro/scripting support, plugin managers, "launch external tool" integrations, and report designers are common places where vendors accidentally bake in generic execution capability, exactly like the shortcut feature in this finding.
3. **Test standard OS-level escape gestures.** Right-clicking the taskbar or Start button, Ctrl+Alt+Del, Ctrl+Shift+Esc, Windows key combinations, and F1 Help links all deserve a quick, low-effort check before diving into anything application-specific.
4. **Check whether allow-listing is actually enforced, not just assumed.** A locked-down *appearance* is not evidence of AppLocker or WDAC underneath. Confirming (read-only) whether an allow-listing policy is present at all should happen early, since it changes what the rest of the assessment should focus on.
5. **Document each step with reproduction evidence as you go**, not retroactively. Screenshots of exact menu paths and exact typed values make the eventual report defensible and make retesting straightforward for the client.
6. **Escalate incrementally and stop at the point that answers the client's actual risk question.** Proving arbitrary code execution is usually the goal; going further into full domain compromise is a scoping decision, not an assumption.

This is the same shape of methodology whether the target is a public kiosk terminal or a hosted ERP deployment. What differs is which specific dialog boxes and features exist to test.

## The feature that broke the wall

The application in question (I'll call it "the ERP app" from here) had a legitimate, documented feature: users could customize their own navigation menu. Add a shortcut here, remove one there, organize things by department. Reasonable enough for software that different customers configure differently.

One of the shortcut types on offer was "Execute Application." The idea, presumably, is that a business might want a menu button that launches a companion tool, a calculator, a scanner utility, a PDF viewer, something outside the ERP app itself but still useful to have one click away.

The problem is that "Execute Application" doesn't discriminate. It will happily launch *any* executable on the host that the underlying Windows account has permission to run. There was no allow-list restricting it to a pre-approved set of binaries, and no check on whether the target path pointed at a legitimate helper tool or at, say, `notepad.exe`.

That's the entire vulnerability, in one sentence: a UI-level restriction (you can only interact with the app) sitting directly on top of an OS-level capability (launch any process) with nothing enforcing the boundary between them.

## Walking the chain

**1 - Reach the customization screen:** From the user menu, there was an option to open the menu customization interface.

**2 - Add a shortcut, pick "Execute Application:"** Inside that interface, adding a new item under any of the existing menu sections offered an "Execute Application" shortcut type, alongside more mundane options like linking to another report or screen.

**3 - Point it at Notepad:** The shortcut's target was simply a file path:

```
C:\Windows\notepad.exe
```

Saving the shortcut added a new "Notepad" button to the live navigation menu, right next to legitimate business functions.

**4 - Click it. You're out:** Clicking the new shortcut launched Notepad inside the hosted session, but *outside* the ERP application's window entirely. This is the actual breakout moment: proof that arbitrary process execution was possible from inside what was supposed to be an application-only session.

**5 - Turn Notepad into a file browser:** Notepad's own File > Open dialog is a full Windows Explorer-style file picker. That gave a way to browse the entire accessible file system of the host, not just whatever the ERP app chose to expose.

**6 - Find the crown jewels:** Navigating to the application's own data directory (something like `D:\<App>Data\<Product>\sql2022` in the real case) surfaced a plaintext server configuration file. Opening it in Notepad revealed the database name, SQL Server username and password, and physical database file paths. A single text file undid whatever access controls the database itself might otherwise have enforced, because the credentials it stored were reusable and unencrypted.

**7 - Escalate the shortcut technique:** Having proven arbitrary execution once, the same "Execute Application" shortcut mechanism was used again, this time pointed at:

```
C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe
```

PowerShell launched cleanly inside the hosted session.

**8 - Enumerate the domain:** With a PowerShell prompt in hand, a single built-in cmdlet was enough to pull a full listing of Active Directory user accounts and their domain metadata:

```powershell
Get-ADUser -Filter *
```

This is a completely standard, read-only, no-special-tooling-required command that ships with the RSAT/ActiveDirectory PowerShell module. No exploit code, no custom tooling, just a cmdlet the domain already trusted.

At that point, an authenticated low-privilege accounting user had gone from "can only click buttons inside an ERP screen" to "can read the database credentials and enumerate every account in the domain," in about ten minutes, using nothing but features the application shipped with on purpose.

## CVSS Score

The finding was rated **High**, CVSS 3.1 base score **8.5**, vector `AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:L/A:N`. Breaking that down for anyone newer to CVSS scoring:

- **AV:N (Network)** — the hosted desktop is reached over the network, not from a local console.
- **AC:L (Low)** — no special conditions or timing needed; the feature works exactly as designed, every time.
- **PR:L (Low)** — you need to already be an authenticated, low-privilege application user. Not admin, just *a* user.
- **UI:N (None)** — no separate victim has to click anything; the attacker drives the whole chain themselves.
- **S:C (Scope Changed)** — this is the interesting one, and arguably the whole reason the score is as high as it is. The vulnerable component (the ERP app's menu feature) and the impacted component (the underlying Windows OS, file system, and Active Directory) are different security boundaries. Scope Changed is CVSS's way of saying "the blast radius extends past the thing that was actually broken."
- **C:H (High confidentiality impact)** — database credentials and full AD user enumeration is about as complete a confidentiality loss as this kind of finding gets.
- **I:L (Low integrity impact)** — some ability to affect data exists (e.g., through the file system access gained), but full write/tamper capability wasn't the focus of this finding.
- **A:N (None)** — availability wasn't directly impacted.

## This is not a new problem, and that's the point

If you search around, you'll find this exact category of bug documented from multiple angles, under names like "Citrix breakout," "kiosk breakout," or "VDI escape." Security researchers have been cataloguing these tricks for years. Akimbo Core has written about the general methodology: gain access to any dialog box, use that dialog box to reach command execution, then escalate from there, and notes that the specific path depends heavily on how locked-down the environment is. TrustedSec has documented a similar set of "breakout keys" specific to kiosk and point-of-sale terminals, things like key combinations that minimize the foreground app or summon Task Manager. A widely-shared micro-blog on the topic catalogs an entire menu of ways to spawn `cmd.exe` or `powershell.exe` from inside Microsoft Edge alone, using its Print, Save As, and DevTools dialogs as file-picker launch points.

The common thread across all of these is the same lesson this ERP finding teaches: **restricting what a user interface shows you is not the same as restricting what the operating system will let you do.** Any dialog box that lets you type or browse to a file path is a potential doorway back to the full OS, because Windows itself doesn't know or care that the dialog was supposed to be "just for opening documents."

## Other ways in, if "Execute Application" hadn't existed

Part of what makes this bug class worth learning properly is that it rarely depends on one specific feature. If the ERP app hadn't shipped an "Execute Application" shortcut type, there were almost certainly other paths to the same place. A few worth trying on any restricted/kiosk-style target, from most to least direct:

**1. Any native Open/Save file dialog.** These are real Explorer windows in disguise. Typing a full path directly into the address bar and hitting Enter will launch that file, not just navigate to it:

```
C:\Windows\System32\cmd.exe
```

Right-clicking inside the dialog often also exposes "Open," "Open in new window," or "Open PowerShell window here," any of which can pop a shell without typing a path at all.

**2. Browser-based dialogs, if any web view is reachable.** If the environment exposes even a sliver of a browser (an embedded help viewer, a WebView2 pane, an update checker), its Print-to-file, Save Page As, or "Load profile" style dialogs are all just file pickers wearing a different hat. The same address-bar trick applies.

**3. Task Manager's "Run new task."** If Ctrl+Alt+Del or Ctrl+Shift+Esc isn't blocked, Task Manager's File menu includes a literal "Run new task" box, meant for admins to relaunch `explorer.exe`, equally happy to run anything else.

**4. Right-clicking the taskbar or Start button.** On many Windows versions this context menu surfaces direct links to PowerShell, File Explorer, or Device Manager, bypassing the restricted shell entirely.

**5. Help dialogs and "About" screens.** Some built-in accessibility tools (On-Screen Keyboard, Magnifier) have Help links that open a real browser, which then becomes an entry point via method 2.

**6. LOLBins, if allow-listing is present but naive.** Where a security team *has* deployed AppLocker or WDAC but scoped it by filename or simple path rules, signed Microsoft utilities like `rundll32.exe`, `mshta.exe`, or `installutil.exe` can often still execute arbitrary code because they're trusted by name, even though their legitimate purpose has nothing to do with running arbitrary code. The [LOLBAS Project](https://lolbas-project.github.io/) catalogs these systematically and is worth bookmarking if you test allow-listed environments regularly.

None of this is exotic. All six of these are old, well-documented tricks, and that's exactly why they keep working: fixing the specific feature that got abused (the ERP app's menu shortcut, in this case) does nothing about the other five.

## When cmd.exe is blocked: other administrative tools worth checking

A reasonably common (and reasonably weak) hardening step is blocking `cmd.exe` specifically, by name or by AppLocker path rule, while leaving everything else alone. Testing whether that's the *only* thing blocked, in your own authorized lab or an in-scope client environment, is a quick and worthwhile check. A few tools that are functionally equivalent to Command Prompt, or more capable than it, and are easy to overlook when hardening focuses narrowly on `cmd.exe`:

- **PowerShell (`powershell.exe`) and PowerShell ISE (`powershell_ise.exe`).** Both are full scripting environments, and ISE in particular is sometimes left unblocked because it "looks like a development tool" rather than "a shell." Worth checking for both explicitly, since blocking one and not the other is a common gap.
- **`mmc.exe` (Microsoft Management Console) and its snap-ins.** Computer Management (`compmgmt.msc`), Group Policy Editor (`gpedit.msc`), Event Viewer (`eventvwr.msc`), and Services (`services.msc`) all give substantial administrative visibility and, depending on the snap-in, some execution capability, even where `cmd.exe` and `powershell.exe` are both blocked.
- **`wmic.exe`.** Deprecated by Microsoft in favor of PowerShell's CIM cmdlets, but still present on many builds, and capable of process listing, process creation, and a fair amount of system enumeration on its own.
- **Windows Terminal, Windows Admin Center, or any RMM/remote-support agent already installed on the host.** If IT has left a remote support tool or an admin portal reachable from the session, it often provides its own execution path independent of anything native to Windows.
- **Legacy Control Panel applets and Settings pages.** Certain applets (Programs and Features, Device Manager) can spawn secondary dialogs, which loops back into the file-dialog technique above.

## Security controls you'll actually encounter, and how to test around them without evading them

It's tempting, when writing about this bug class, to assume the target host has no antivirus or EDR running, or that script execution is unmonitored. That's rarely true in a real, reasonably mature environment, and assuming otherwise produces advice that doesn't hold up outside a bare-bones lab. Here's what's actually likely to be present, and the difference between *testing whether a control works* and *trying to defeat it*.

- **Real-time antivirus / EDR.** Modern endpoint protection inspects process creation, not just files on disk, and PowerShell activity is one of the most heavily instrumented behaviors on a managed Windows endpoint. A legitimate way to check the health of this control, without disabling anything, is simply reading its reported status:
  ```powershell
  Get-MpComputerStatus | Select-Object AMServiceEnabled, RealTimeProtectionEnabled, AntivirusSignatureLastUpdated
  ```
  This is a read-only query against Windows Defender's own status, useful for confirming the control is actually active during a test window, and for including in a report as evidence the environment wasn't artificially weakened for the assessment.

- **AMSI (Antimalware Scan Interface).** AMSI lets the installed antivirus engine inspect script content, including PowerShell, VBScript, and JScript, at the point of execution, even if the script was built or decoded dynamically at runtime. The correct way to "test" AMSI in an authorized assessment is to run a normal, benign script and confirm the engine had visibility into it (via the AV product's own console or logs), not to search for ways to blind it.

## Enumerating safely: read-only recon without touching the controls

A large part of any locked-down environment assessment is simply gathering information, and almost all of the useful information can be collected with commands that are read-only, don't modify system state, and don't touch security tooling at all. A few categories worth structuring recon around, all using stock Windows or PowerShell commands with no custom tooling required:

**System information**
```powershell
systeminfo
Get-CimInstance Win32_OperatingSystem | Select-Object Caption, Version, OSArchitecture
```

**Installed application details**
```powershell
Get-ItemProperty HKLM:\Software\Microsoft\Windows\CurrentVersion\Uninstall\* |
  Select-Object DisplayName, DisplayVersion, Publisher
```

**Current user and permission context**
```powershell
whoami /all
Get-LocalGroupMember -Group "Administrators"
```

**Running processes**
```powershell
Get-Process | Select-Object Id, ProcessName, Path
tasklist /v
```

**Network configuration**
```powershell
Get-NetIPConfiguration
Get-NetTCPConnection -State Listen
```

**Domain and account context (already covered above, included here for completeness)**
```powershell
Get-ADUser -Filter * -Properties MemberOf
```

None of these require elevation beyond whatever the compromised session already has, none of them attempt to uninstall, disable, or kill anything related to security tooling, and none of them clear or tamper with logs.

## What actually fixes this

The recommendations from the assessment map closely onto general kiosk/VDI hardening guidance, and they're worth restating with the reasoning attached, not just as a checklist:

- **Move from feature removal to application allow-listing.** Turning off "Execute Application" fixes this one bug. Windows Defender Application Control (WDAC) or AppLocker, configured with a positive allow-list of exactly which binaries a session may run, fixes this entire *category* of bug, including the alternate paths described above. Guidance from national cybersecurity agencies consistently recommends allow-listing as the primary control against living-off-the-land technique abuse generally, precisely because it doesn't depend on anticipating every individual UI feature that could be misused.
- **Use Shell Launcher or Assigned Access instead of "an app that fills the screen."** Windows has purpose-built kiosk mechanisms (Shell Launcher v2, Assigned Access) designed to replace `explorer.exe` at the shell level, rather than relying on an application window simply covering the screen. This closes off Start-menu and taskbar-context-menu escapes by construction.
- **Restrict child process creation.** WDAC and modern EDR platforms can constrain which processes a given parent is allowed to spawn. An accounting application spawning `powershell.exe` is a strong, cheap detection signal even where prevention isn't fully in place, since Sysmon Event ID 1 (or Security Event ID 4688 with command-line auditing enabled) makes that parent-child relationship trivially visible.
- **Get rid of reusable, plaintext credentials in config files.** The database credential exposure here was arguably worse than the breakout itself. Windows Integrated Authentication, or a managed secrets store, removes an entire class of "read one file, own the database" findings, independent of whether the breakout is ever fixed.
- **Segment and least-privilege the account the session runs as.** If the Windows account behind the hosted session has no legitimate reason to run `Get-ADUser`, it shouldn't have the rights, or the network reachability to a domain controller, to do so in the first place.
- **Enable and actually monitor script logging.** A control that's technically turned on but whose logs nobody reviews provides forensic value after the fact and nothing during the incident. Script Block Logging (4104) paired with process-creation telemetry is only useful if it's shipped somewhere a human or a detection rule will see it.

## The takeaway

None of the individual steps here required a zero-day, a fuzzer, or custom exploit code. Every single action, from adding a menu shortcut to reading a config file to enumerating a domain, was a documented, intended feature of either the application or Windows itself. That's the real lesson of the whole "desktop breakout" bug class: when your only security boundary is *what the interface shows the user*, you haven't actually built a security boundary. You've built a suggestion, and the operating system underneath was never told to enforce it.

**Author: Shivam Kamboj | [Twitter/X](https://twitter.com/sechunt3r) | [GitHub](https://github.com/sechunt3r) | [Linkedin](https://www.linkedin.com/in/sechunt3r)**

**Tags:** `Kiosk Breakout`, `Application Breakout`, `VDI Security`, `Citrix`, `AppLocker`, `WDAC`, `PowerShell`, `Active Directory`, `LOLBAS`, `CVSS`, `Penetration Testing`, `Vulnerability Research`, `Red Team`, `Windows Security`, `Security Research`
