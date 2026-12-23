# User Creation Tool (UCTool) — Electron Desktop App

> **v3.8.5** — Standalone Electron desktop application.  
> Double-click to launch. No web server, no ports, no dependencies to start manually.  
> v3.8.5 is a lab-test build and needs Cyber team approval before production use. See [SECURITY.md](SECURITY.md) and [ROADMAP.md](ROADMAP.md).

---

## Quick Start

```bash
cd uctool-electron
npm install
npm run dev          # Development mode — hot reload + DevTools
npm test             # Automated tests — no AD or Windows needed
npm run typecheck    # TypeScript check (the build does not do this)
npm run test:ps      # Runs the AD scripts in PowerShell 7 against a stand-in directory
npm run audit:gate   # Fails on high or critical dependency advisories
```

Build the installer:

```powershell
.\build.ps1 -Clean                                    # Lab build, unsigned
.\build.ps1 -Release -CertThumbprint <thumbprint>     # Signed release
```

---

## Why Electron?

The previous v2.x web architecture required three separate processes before the UI worked. The desktop shortcut pointed at `localhost:5173` — a port that nothing served after install.

| | Web v2.x | Electron v3.x |
|---|---|---|
| Launch | 3 manual steps | Double-click |
| Port dependency | 5173 + 8080 | None |
| Serves frontend | Vite / IIS required | Built-in Chromium |
| Runs PowerShell | Via HTTP API | Direct `child_process` |
| Close button quits | ❌ kept running | ✅ fully quits |
| Works offline | ❌ | ✅ |
| Audit log | ❌ | ✅ HMAC-signed JSON-Lines |
| Session timeout | ❌ | ✅ 15-minute inactivity lock |

---

## ⚙️ Domain Configuration

No domain is hardcoded. Configure at runtime via Settings.

**Option 1 — Settings page (recommended)**

1. Open the app → **Settings**
2. Click **Auto-Detect Domain** — reads from `Get-ADDomain` (RSAT), `$env:USERDNSDOMAIN`, or WMI
3. The detected domain auto-fills the Email Domain field
4. Save — stored in `%APPDATA%\user-creation-tool\settings.json`

**Option 2 — Build-time default**

```env
# .env  (copy from .env.example)
VITE_EMAIL_DOMAIN=yourdomain.local
```

---

## Table of Contents

1. [Architecture](#architecture)
2. [Prerequisites](#prerequisites)
3. [Project Structure](#project-structure)
4. [Development](#development)
5. [Building & Packaging](#building--packaging)
6. [Mock vs Production Mode](#mock-vs-production-mode)
7. [Features](#features)
8. [Active Directory Delegation Requirements](#active-directory-delegation-requirements)
9. [Security](#security)
10. [Production Deployment](#production-deployment)
11. [Troubleshooting](#troubleshooting)
12. [Known Issue History](#known-issue-history)

---

## Architecture

```
┌────────────────────────────────────────────────────────────┐
│  Electron Process (no network listener, no open ports)     │
│                                                            │
│  ┌───────────────────────┐   ┌──────────────────────────┐  │
│  │  Main Process         │   │  Renderer Process        │  │
│  │  (Node.js)            │   │  (Chromium)              │  │
│  │                       │   │                          │  │
│  │  ipc-handlers.ts      │◄──│  React 18 + Tailwind     │  │
│  │  ad-operations.ts     │   │  ipc-client.ts (guard()) │  │
│  │  powershell.ts        │   │  All pages / UI          │  │
│  │  templates-store.ts   │   │                          │  │
│  │  audit-log.ts         │   │                          │  │
│  │  session-guard.ts     │   │                          │  │
│  └──────────┬────────────┘   └──────────────────────────┘  │
│             │  contextBridge (preload/index.ts)             │
└─────────────┼──────────────────────────────────────────────┘
              │ child_process.spawn (minimal env, 30s timeout)
              ▼
    ┌──────────────────────┐
    │  PowerShell 7        │
    │  pwsh.exe            │
    │  ActiveDirectory     │
    │  module (RSAT)       │
    └──────────────────────┘
```

**IPC flow:** Renderer calls `window.api.resetPassword(payload)` → preload forwards via `ipcRenderer.invoke` → main process checks the reason, then the protected-account guard → runs PowerShell with the service account credential → writes the audit entry → result returned as JSON → renderer updates UI.

No HTTP server. No open ports. No browser required.

---

## Prerequisites

| Requirement | Version | Notes |
|---|---|---|
| Node.js | 22.12+ | [nodejs.org](https://nodejs.org) — build only |
| PowerShell | 7+ | [aka.ms/pwsh](https://aka.ms/pwsh) — required at runtime on target machines |
| RSAT: AD DS Tools | Any | **Production only** — interactive installs add it; deploy it separately for Intune or SCCM |
| Code-signing certificate | Internal CA | Releases only. See [CODE-SIGNING.md](deploy/signing/CODE-SIGNING.md) |

---

## Project Structure

```
uctool-electron/
├── src/
│   ├── main/
│   │   ├── index.ts              ← Window, tray, session guard, app lifecycle
│   │   ├── ipc-handlers.ts       ← All ipcMain.handle() registrations + audit entries
│   │   ├── ad-operations.ts      ← AD functions (mock + real PS cmdlets)
│   │   ├── powershell.ts         ← child_process.spawn (minimal env, 30s timeout)
│   │   ├── templates-store.ts    ← JSON CRUD + DPAPI credential storage
│   │   ├── audit-log.ts          ← Audit log file, signing key and chain
│   │   ├── audit-forward.ts      ← Copies entries to the event log and central share
│   │   ├── policy.ts             ← Group Policy settings
│   │   ├── ipc-guard.ts          ← Accepts calls only from the app's own page
│   │   ├── audit-core.ts         ← Signing, verification, filters, statistics, CSV
│   │   ├── account-guard.ts      ← Protected-account rules
│   │   ├── justification.ts      ← Reason and ticket rules
│   │   ├── reports.ts            ← Read-only reports
│   │   ├── secret-clipboard.ts   ← Copy with timed clear
│   │   └── session-guard.ts      ← 15-minute inactivity lock
│   ├── preload/
│   │   └── index.ts              ← contextBridge — imports ONLY from 'electron'
│   └── renderer/
│       ├── index.html            ← CSP: no external origins
│       └── src/
│           ├── App.tsx           ← Page routing + session lock overlay
│           ├── api/ipc-client.ts ← window.api wrappers with guard()
│           ├── types/            ← TypeScript interfaces
│           ├── pages/            ← Dashboard, ResetPassword, CreateUser, DisableUser,
│           │                        Templates, Reports, AuditLog, Settings
│           └── components/       ← Layout, Toast, ConfirmModal, ErrorBoundary
├── tests/
│   ├── run.cjs                   ← npm test
│   ├── ps.cjs                    ← npm run test:ps
│   └── ps/ActiveDirectory/       ← Stand-in AD module
├── scripts/audit-gate.cjs        ← Dependency gate
├── security/audit-exceptions.json ← Approved advisory exceptions
├── deploy/
│   ├── DEPLOYMENT.md             ← Intune, SCCM, Group Policy, central audit
│   ├── package/                  ← Install, uninstall, detection and audit share scripts
│   ├── policy/                   ← ADMX and ADML
│   └── signing/                  ← Internal CA guide and request script
├── package-lock.json             ← Exact dependency versions; commit it
├── resources/
│   └── icon.ico                  ← 4-size ICO: BMP/BITMAPINFOHEADER (16/32/48px) + PNG (256px)
├── SECURITY.md                   ← CISO review findings and remediations
├── CHANGELOG.md
├── postcss.config.cjs            ← Explicit CJS (no "type":"module" conflict)
├── build.bat                     ← Double-click build launcher
├── build.ps1                     ← Full build pipeline
├── electron.vite.config.ts       ← Build config (NOT electron-builder config)
└── package.json                  ← electron-builder config lives here under "build" key
```

> **Note:** `electron-builder.config.ts` was intentionally removed. All electron-builder
> configuration is in `package.json` under `"build"` to avoid `__dirname` resolution
> failures when ts-node processes TypeScript config files in ESM mode.

---

## Development

```bash
npm install
npm run dev    # Opens native window with hot reload + DevTools
```

---

## Building & Packaging

```powershell
.\build.ps1              # Full build + NSIS installer
.\build.ps1 -FrontendOnly   # electron-vite build only
.\build.ps1 -PackageOnly    # Re-package without rebuilding
.\build.ps1 -Clean          # Delete out\ and dist\ first (ALWAYS use after pulling new version)
```

### PowerShell 7 bundled install

Place `PowerShell-7.6.2-win-x64.msi` in the **same folder** as `UCTool-Setup-3.8.5.exe` before running. The installer checks for `pwsh.exe` and installs from the MSI if not found. Non-fatal if the MSI is absent.

```
📁 (deployment folder)
├── UCTool-Setup-3.8.5.exe
└── PowerShell-7.6.2-win-x64.msi   ← optional, place here for auto-install
```

### Output

```
out/                          ← Compiled app (main + preload + renderer)
dist/
└── UCTool-Setup-3.8.5.exe    ← NSIS installer (~120 MB with Electron runtime)
build/
└── build-YYYYMMDD-HHmmss.log
```

---

## Mock vs Production Mode

Controlled via **Settings → Operation Mode** toggle. Persisted to `settings.json`.

| | Mock Mode (default) | Production Mode |
|---|---|---|
| AD calls | Demo users (jsmith, lnguyen locked, mbrown disabled, adm.wilson protected) | Live PS cmdlets against domain |
| User search | Partial match on demo data | `Get-ADUser -LDAPFilter` |
| OU browser | Sample OU list | `Get-ADOrganizationalUnit -Filter *` |
| Lockout check | Simulated (lnguyen is locked) | `Get-ADUser -Properties LockedOut` |
| Reports | Demo accounts | `Get-ADUser -LDAPFilter` |
| Password policy | Sample policy | `Get-ADDefaultDomainPasswordPolicy` / FGP |
| RSAT required | ❌ | ✅ |
| Audit log | ✅ (mockMode flag set in entries) | ✅ |

When mode is toggled, all pages automatically clear their state — no stale mock data persists.

**To switch to Production:**

1. Settings → **Install / Update RSAT** (triggers UAC elevation)
2. Settings → **Check RSAT Status** to verify
3. Settings → toggle **Production Mode**
4. Settings → click **Auto-Detect Domain**
5. Optionally enter a service account under **Service / Admin Account**

---

## Features

### Every change

- **Reason for Change** is required before any action is available. A ticket reference is optional,
  except for the reason "Other". Both are stored in the audit log.
- **Protected-account guard** refuses changes to administrative accounts (protected group membership,
  direct or nested, or `adminCount = 1`), your own account, and the service account.
- An account that used to be an administrator can keep `adminCount = 1` and will be refused until an
  administrator clears it.

### Reset Password

- Partial-match search across username, display name, and email address
- **Multi-word search** — "Grace Lee" searches givenName AND surname simultaneously (AND-of-ORs LDAP filter)
- Disambiguation picker when multiple accounts match — shows Title, Department, Office/Site, Manager, Email, Description
- Auto-selects when only one result found
- **Account Status panel** (auto-queries on user selection):
  - Enabled / Disabled badge
  - Locked Out badge with last bad attempt timestamp and bad logon count
  - Password Expired badge, Password Last Set date
  - **Enable Account** button (blue) if account is disabled — verifies change succeeded
  - **Unlock Account** button if locked — permission checked via `-WhatIf`
  - **Service desk contact card** when insufficient permissions — name and phone from Settings
- **Domain Password Policy** inline banner above password field — shows min length, complexity, history, lockout threshold
- Password generator (CSPRNG) or manual entry with real-time 5-criterion strength meter
- "Must change at next logon" option
- **Copy** button; the clipboard clears after 30 seconds. A revealed password masks itself after 60 seconds
- Confirmation modal before applying

### Disable User

- **Use Case A — Resignation / Notice Period** — date picker to schedule account expiry on last day
  (account stays active until the end of that day, then expires via `Set-ADAccountExpiration`)
- **Use Case B — Immediate Termination** — red Disable Account Now button with confirmation modal;
  post-operation verification detects silent permission failures; service desk contact shown if denied
- Account Status panel showing enabled/locked/expired badges with Refresh
- Step 03 — Change Password: same as Reset Password (CSPRNG, strength meter, force-change-at-logon)
- All actions audited with full detail

### Create User

- Auto-generates username, display name, and UPN from First + Last name
- **Real-time username existence check** (600ms debounce) with 3 numbered suggestions when taken
- **Clone from existing user** — copies OU placement, group memberships, department, title, office
- Template selection auto-populates OU, groups, and default attributes
- **OU browser** — fetches all OUs from AD with human-readable paths (`Users > IT`)
- Administrative groups cannot be assigned
- Phone: mandatory. Department: optional free-text with suggestions
- **Account expiry date** — optional date picker, plain-English confirmation
- Permission error routes to service desk contact toast
- Review modal with full summary including expiry date and OU location before creating
- Success toast shows exact OU location and F5 reminder for ADUC

### Templates

- Full CRUD with confirmation
- OU browser in editor
- Required and optional groups per template
- Default attributes (Department, Title, Office, Company)

### Settings

- **Auto-detect domain** — RSAT → `$env:USERDNSDOMAIN` → WMI cascade
- Email domain for auto-generated UPNs
- **Service Desk Contact** — name and phone shown when unlock/enable/create permissions are missing
- **Service / Admin Account** — DPAPI-encrypted credential (see Security)
- **Install / Update RSAT** — triggers UAC elevation for RSAT install
- **Domain Password Policy viewer** — queries DC for complexity, min length, history, lockout, max/min age, reversible encryption; supports Fine-Grained Password Policies
- **Business Hours** — days and times used by the After-Hours Digest
- RSAT health check
- Audit log path display

### Reports

Read-only. Each run is audited, and each report can be exported to CSV.

| Report | Shows |
|---|---|
| Locked Out | Accounts locked out right now |
| Accounts Expiring | Enabled accounts reaching their expiry date within N days |
| Passwords Expiring | Enabled accounts whose password expires within N days |
| Disabled | All disabled accounts, with the date last changed |
| Stale | Enabled accounts with no logon for N days (approximate: AD replicates this every 9 to 14 days) |

Results are capped at 500 rows. Reports have a 2-minute limit; Passwords Expiring is the slowest on a
large domain because AD cannot filter on that date.

### Audit Log

- Filter by date, action, result, mode or text. Entries with an invalid signature are flagged.
- **After-Hours Digest** tab: account changes made outside the business hours set in Settings.
  Public holidays are not detected.
- CSV export.
- **Verify** checks the whole log for edited, missing, added or reordered entries, and records the result.
- **All operators:** when policy sets a central audit share, people allowed to read it can switch from
  **This computer** to **All operators**. This is how a supervisor reviews the night shift.
- Shows whether entries are reaching the Windows event log and the central share.

### Dashboard

- Operation mode, active templates, resets and users created today, failed or denied in 24 hours,
  after-hours changes in 7 days, and recent activity. All from this computer's audit log.

### Managed by policy

Settings fixed by Group Policy or Intune are shown as locked, and functions that are turned off say so.
Policy is read when UCTool starts. See [DEPLOYMENT.md](deploy/DEPLOYMENT.md).

---

## Active Directory Delegation Requirements

UCTool uses a dedicated service account to perform AD operations. The account requires **only the minimum permissions** for each function. Assign via:

**Active Directory Users and Computers → Right-click target OU → Delegate Control**

> Grant permissions on the **specific OUs** where operations will be performed, not the domain root, unless required by your security policy.

---

### Delegation: Reset Password

**Wizard option:** "Reset user passwords and force password change at next logon"

| Permission | Attribute / Right |
|---|---|
| Reset Password | `User-Force-Change-Password` extended right |
| Write Password Last Set | Write `pwdLastSet` |

**How to configure:**
1. Run Delegation of Control Wizard on the target OU
2. Select "Delegate the following common tasks"
3. Tick **"Reset user passwords and force password change at next logon"**

---

### Delegation: Read User Information

**Wizard option:** "Read all user information"

| Permission | Attribute / Right |
|---|---|
| Read all user attributes | `Read` on all user object properties |

**How to configure:**
1. Run Delegation of Control Wizard on the target OU
2. Tick **"Read all user information"**

> This permission is required for user search, displaying the disambiguation picker,
> and showing account status (lockout, bad logon count, password expiry).

---

### Delegation: Unlock Account

**Requires custom task — not in the common tasks list.**

| Permission | Attribute / Right |
|---|---|
| Write lockoutTime | Write `lockoutTime` attribute |

**How to configure:**
1. Run Delegation of Control Wizard on the target OU
2. Select **"Create a custom task to delegate"**
3. Choose "Only the following objects in the folder" → tick **User objects**
4. Tick **"Property-specific"**
5. Find and tick **"Write lockoutTime"**

> Alternatively: the "Reset user passwords" common task sometimes includes lockout
> reset depending on your Windows Server version. Test with `-WhatIf` via
> Settings → Check RSAT or by attempting an unlock — the app will show
> "insufficient permissions" if the right is missing.

---

### Delegation: Enable / Disable Account

**Requires custom task — not in the common tasks list.**

| Permission | Attribute / Right |
|---|---|
| Write userAccountControl | Write `userAccountControl` attribute |

**How to configure:**
1. Run Delegation of Control Wizard on the target OU
2. Select **"Create a custom task to delegate"**
3. "Only the following objects" → **User objects**
4. Tick **"Property-specific"**
5. Find and tick **"Write Account Restrictions"** (covers userAccountControl)
   — or specifically **"Write userAccountControl"** if available

> **Important:** `Enable-ADAccount` does not always throw an error when this
> permission is missing — it may silently succeed without making any change.
> UCTool detects this by re-reading the account after the operation and will show
> an error + service desk contact if the account is still disabled.

### Delegation: Create User Account

> From v3.7.0 this runs as the configured service account, not the signed-in user. The service
> account needs these rights, plus Write Members on any group it assigns.

**Requires custom task — not in the common tasks list.**

| Permission | Attribute / Right |
|---|---|
| Create User objects | `Create Child — User` on target OU |
| Write all user attributes | `Write` on all user object properties in target OU |

**How to configure:**
1. Run Delegation of Control Wizard on the target OU
2. Select **"Create a custom task to delegate"**
3. Choose **"Only the following objects"** → tick **"User objects"**
   AND tick **"Create selected objects in this folder"**
4. On the permissions screen, tick **"General"** + **"Property-specific"**
   + tick **"Write"**

> Or use the common task **"Create, delete, and manage user accounts"** which
> bundles Create, Delete, and Write-all-properties together. Only use this if
> you also want to allow deletion.

---

### Delegation: Group Membership

**Requires custom task on each target group.**

| Permission | Attribute / Right |
|---|---|
| Write Members | Write `member` attribute on target security groups |

**How to configure:**
1. Run Delegation of Control Wizard on the **OU containing the target groups**
   (usually a Groups OU, not the Users OU)
2. Select **"Create a custom task to delegate"**
3. Choose "Only the following objects" → **Group objects**
4. Tick **"Property-specific"** → tick **"Write Members"**

---

### Delegation: Enumerate OUs (OU Browser)

| Permission | Attribute / Right |
|---|---|
| Read OU objects | `Read` on Organizational-Unit objects |

This is typically inherited from the domain root via default AD permissions.
No additional delegation is usually required.

---

### Delegation: Read Domain Password Policy

| Permission | Attribute / Right |
|---|---|
| Read domain object | `Read` on the domain root object (`Get-ADDefaultDomainPasswordPolicy`) |
| Read Fine-Grained PSO | `Read` on Password Settings Objects (if FGPs are used) |

Default domain user read permissions are usually sufficient. No additional delegation required unless PSOs have restricted read ACLs.

---

### Summary Table

| Function | Common Task | Custom Task Required | Attributes |
|---|---|---|---|
| Search / Read user info | ✅ "Read all user information" | — | Read all user properties |
| Reset password | ✅ "Reset user passwords..." | — | User-Force-Change-Password, pwdLastSet |
| Unlock account | ❌ | ✅ | Write lockoutTime |
| Enable / Disable account | ❌ | ✅ | Write userAccountControl (Account Restrictions) |
| Create user | ❌ | ✅ | Create User child objects + Write all properties |
| Group membership | ❌ | ✅ (on Groups OU) | Write member |
| Protected-account guard | — | — | Read users and groups (default) |
| Reports | ✅ "Read all user information" | — | Read all user properties |
| OU enumeration | — | — | Inherited Read (default) |
| Password policy | — | — | Inherited Read (default) |

---

## Security

See [SECURITY.md](SECURITY.md) for the full review, including earlier remediations that were found to be
incomplete and corrected in v3.7.0 and v3.8.0.

### Summary of Controls

| Control | Implementation |
|---|---|
| Credential storage | Windows DPAPI `ProtectedData.Protect(CurrentUser)` — machine+user bound, never plaintext on disk |
| Password generation | `crypto.getRandomValues()` (renderer) and `crypto.randomInt()` (main process) — no `Math.random()` |
| Audit log | JSON-Lines at `%APPDATA%\user-creation-tool\audit.log`, hash-chained and signed, copied to the `UCTool` event log and an optional central share. AD changes stop if it cannot be written |
| Session timeout | 15-minute inactivity lock, also on Windows lock or sleep. Enforced in the main process. Time can be set by policy |
| PS child process env | 15-variable allowlist, plus the new password when setting one. Passwords are never on the command line |
| PS execution timeout | 30-second kill timeout (2 minutes for reports) |
| Error handling | AD internal structure (DN paths, error codes) stripped before display; full detail in audit log |
| No network exposure | No HTTP server or open ports. The app window cannot resolve or connect to any host. AD via local PowerShell over Kerberos |
| Renderer | Sandboxed, context-isolated, no Node.js, permissions refused |
| Executable | Signed by the internal CA (release builds), fuses set, ASAR integrity checked at start |
| Supply chain | Locked dependencies, advisory gate, CycloneDX SBOM |
| Content Security Policy | `default-src 'self'` — no external origins permitted |

### Audit Log Format

```json
{
  "ts": "2026-05-27T08:52:45.677Z",
  "action": "ACCOUNT_ENABLE",
  "target": "grace.lee",
  "result": "SUCCESS",
  "reason": "AFTER_HOURS",
  "ticket": "INC0012345",
  "mockMode": false,
  "machine": "JUMPBOX",
  "operator": "labadmin",
  "seq": 214,
  "prev": "9fcdac5d1620b531b9cf6ad7...",
  "kid": "3b1f0a7c2d9e",
  "hmac": "124d9e5bf7d5a499cdf5a85..."
}
```

**Audited actions:** `PASSWORD_RESET` · `ACCOUNT_UNLOCK` · `ACCOUNT_ENABLE` · `ACCOUNT_DISABLE` · `EXPIRY_SET` · `USER_CREATE` · `SETTING_CHANGE` · `CREDENTIAL_SAVE` · `CREDENTIAL_CLEAR` · `AUDIT_VIEW` · `AUDIT_EXPORT` · `REPORT_RUN` · `REPORT_EXPORT` · `SESSION_LOCK` · `SESSION_RESUME` · `APP_START` · `APP_STOP` · `AUDIT_VERIFY` · `AUDIT_KEY_NEW` · `POLICY_LOADED`

User searches are not audited.

**Compliance:** NIST SP 800-53 (AU-2, AU-12, IA-5(7), AC-11, SC-4) · CIS Benchmark L1 · CIS Control 8 · OWASP ASVS · ISM-0428

---

## Production Deployment

Follow [deploy/DEPLOYMENT.md](deploy/DEPLOYMENT.md). In short:

- [ ] Cyber team approval recorded (ROADMAP.md section 6)
- [ ] Signed build: `.\build.ps1 -Release -CertThumbprint <thumbprint>`
- [ ] PowerShell 7 and RSAT deployed to target computers
- [ ] ADMX imported: at least Force Production mode and Service desk contact
- [ ] Central audit: share created, or event collection set up
- [ ] AD delegation granted per the table above
- [ ] Windows clipboard history turned off by policy (it keeps copied passwords)
- [ ] `dist\deploy` packaged for Intune or SCCM, pilot group first
- [ ] Service account entered in Settings on each computer

---

## Troubleshooting

### Settings / page fails to render

Run `.\build.ps1 -Clean` — stale preload output is the most common cause.

### `window.api` undefined / "IPC bridge not available"

Same root cause. Clean build resolves it. The preload must output CJS, not ESM.

### AD operations fail in production

```powershell
Import-Module ActiveDirectory
Get-ADUser -Identity jsmith -Properties *
```

If this fails, the service account lacks AD permissions or RSAT is not installed.

### Account enable shows success but account is still disabled

The service account lacks `Write userAccountControl` (Account Restrictions) on the target OU. UCTool detects this via post-operation verification and routes to the service desk contact. Configure the custom delegation as described in [Active Directory Delegation Requirements](#active-directory-delegation-requirements).

### Create user says success but user not in ADUC

1. Press **F5** in Active Directory Users and Computers to refresh
2. Check the audit log for the exact OU — `%APPDATA%\user-creation-tool\audit.log`
3. If user does not appear after refresh, the service account may lack Create User Objects permission on that OU

### Multi-word name search returns no results

Search is partial-match per word — "Grace Lee" finds users where one field contains "Grace" AND another contains "Lee". If still no results, verify the user exists in AD by their exact sAMAccountName.

### Build fails — electron-vite errors

```powershell
.\build.ps1 -Clean
```

Check `build\build-YYYYMMDD-HHmmss.log` for the specific error. `npm ci failed` usually means `package.json` was
changed without running `npm install` to update `package-lock.json`.

### Audit Log page says the event log is not registered

Run `Register-UCToolEventLog.ps1` from the deployment package as an administrator, or reinstall. Entries wait
and are sent once it exists.

### Audit Log page shows an integrity warning

Treat it as a security event and tell the Cyber team. Compare with the `UCTool` event log or central share,
which hold independent copies.

### All changes are refused with a policy message

`HKLM\SOFTWARE\Policies\UCTool` exists but could not be read. UCTool fails closed. Check the permissions on the key.

---

## Known Issue History

| Version | Issue | Root Cause | Fix |
|---|---|---|---|
| v3.1.1 | `window.api` undefined | `"type":"module"` caused Node.js to treat CJS preload as ESM | Fixed v3.2.2 |
| v3.2.x | Settings / Create User blank | Same — preload threw before `contextBridge.exposeInMainWorld` | Fixed v3.2.2 |
| v3.3.0 | Reset Password crash | `useEffect` used but not imported from React | Fixed v3.3.1 |
| v3.4.0 | `getPasswordPolicy` missing | `electron.d.ts` not updated when method added | Fixed v3.4.1 |
| v3.5.0 | Settings crash (`setAuditPath`) | `useState` declaration not added, only `useEffect` call patched | Fixed v3.5.1 |
| v3.5.2 | Desktop icon still Electron atom | `electron-builder.config.ts` used `resolve(__dirname,...)` — `__dirname` undefined in ts-node ESM | Fixed v3.5.2 |
| v3.5.2 | Old version not removed on upgrade | Different registry GUID due to broken `productName` resolution | Fixed v3.5.4 |
| v3.5.3–4 | Taskbar disappears during install | `taskkill /f /im explorer.exe` in NSIS macro killed Windows shell | Fixed v3.5.5 |
| v3.5.6 | User search ParserError | `\\` in TS template literal became `\` in PS — backslash is not PS line continuation | Fixed v3.5.6 |
| v3.5.6–7 | Account Status blank; multi-word search error | `-WhatIf` info stream polluted JSON stdout; empty result returned nothing instead of `[]` | Fixed v3.5.8 |
| v3.5.9 | "Updated for null" toast | User with no `DisplayName` set → JSON `null` → JS string `"null"` | Fixed v3.5.9 |
| v3.6.1 | Trailing apostrophe in `Clear-ADAccountExpiration` | Regex replacement left stray `'` — PS unterminated string on accounts without expiry date | Fixed v3.6.1 |
| v3.6.2 | Mock data persists when switching to production | Pages loaded settings once on mount with no mode-change listener | Fixed v3.6.2 |
| v3.6.3 | Enable account silent false positive | `Enable-ADAccount` exits 0 even without `Write userAccountControl` permission; no post-verification | Fixed v3.6.3 |
| v3.6.4 | Dashboard fails to load | `window.api.getSettings()` called directly, bypassing `guard()` — throws if `window.api` undefined on init | Fixed v3.6.4 |
| v3.6.5 | Disable User page — React error #31 | `strengthLabel()` returns `{label,color}` object; rendered directly as JSX child instead of `.label` | Fixed v3.6.7 |
| v3.6.6 | VMO / External Auditor templates not appearing | `DEFAULT_TEMPLATES` only apply on fresh install; existing `templates.json` never received new defaults | Fixed v3.6.6 |
| v3.5.0 | Session lock never appeared | Renderer listened on `window.electron`, which the preload never exposed | Fixed v3.7.0 |
| v3.5.0 | Passwords visible on PowerShell command line | Secrets were embedded in the script text | Fixed v3.7.0 |
| v3.5.0 | Create User ignored the service account | `-Credential` was never added to `New-ADUser` | Fixed v3.7.0 |
| v3.4.0 | Accounts expired mid-morning on the last day | Expiry date sent as midnight UTC, not end of local day | Fixed v3.7.0 |
| v3.6.5 | Templates fail on second launch of a fresh install | Stray comma wrote `null` into `templates.json` | Fixed v3.7.0 |
| v3.5.0 | App contacted a Google server for dictionaries | Chromium background download; turning off spell-check in v3.7.0 did not stop it | Fixed v3.8.0 |
| v3.x | Phone number not saved on Create User | Value was prepared but never added to `New-ADUser` | Fixed v3.8.0 |
| v3.x | Failed group assignment not reported | `Add-ADGroupMember` errors were ignored | Fixed v3.8.0 |
| v3.8.0 | Build stopped at the tests on Windows | Audit write check relied on opening the file, which Windows allows even when writing fails | Fixed v3.8.1 |
| v3.2.2 | "PowerShell exited with code -4058" when PowerShell 7 is missing | The fallback to Windows PowerShell was cut off by the first attempt closing | Fixed v3.8.2 |
| v3.x | New users given `@corp.local` | Demo domain from mock mode was saved and kept in production | Fixed v3.8.2 |
| v3.8.2 | "Account Status Unavailable: Could not compare", no Enable button | A raw number was compared with a date | Fixed v3.8.3 |
