# Wine `Wintrust.IsTrusted` Authenticode self-check — app self-kills on startup

**Status:** Fixed and confirmed working (eM Client 10.4.5674, Bottles/Wine).
**Patch:** `il-patcher --patch-wintrust-selfcheck` → neutralizes
`MailClient.Storage.Certificate.Data.DbCertificateRepository.ValidateIntegrity()`.
**Assembly touched:** `MailClient.Storage.Certificate.dll` (new to the pipeline — no prior fix
touched it).

## Symptom

A bottle that had been running fine for **weeks** suddenly stopped launching. On startup the app
opened the external browser to `https://www.emclient.com/unauthorized?...` and the process vanished
before the main window appeared. No crash dialog, no `bug.*.txt` report. The "worked, then
abruptly didn't" shape — with nothing having changed on disk in between — was the key clue (see
Root cause: a 30-day timer).

## Root cause

`DbCertificateRepository` has a **static constructor** that calls a private static
`ValidateIntegrity()`. This is a heavily obfuscated Authenticode **self-check** that runs during
`Program.InitOnBackground()` (reached via DI: `SecurityManager` ctor → `DbCertificateRepository`
ctor → its `.cctor`). It decides **entirely locally** — there is no licensing-server round trip in
the decision.

Its only success condition for a classic (non–Microsoft Store) build, after an initial branding
gate (`BrandingUtils.NotificationAppId == "MailClient"`), is:

```
if (buildFlag || Wintrust.IsTrusted(assembly.Location))   // assembly = MailClient.dll
    return;                                                // pass: do nothing
```

`Wintrust.IsTrusted` p/invokes `wintrust.dll`'s `WinVerifyTrust` to check MailClient.dll's
Authenticode signature. **On genuine Windows this returns true for eM Client's signed binary and
the method returns immediately.** 

**Under Wine it is the problem.** Wine's `wintrust` does not implement Authenticode chain
validation well enough to trust a real Microsoft-/eM-Client-signed PE, so `WinVerifyTrust`/
`IsTrusted` returns false even for an untampered, legitimately-licensed install. This is the same
class of unsupported-Win32-API gap this project already works around elsewhere (e.g.
`--patch-default-client-notimpl` for a COM call Wine answers with `NotImplementedException`). The
success branch is therefore **unreachable under Wine, independent of licensing state**.

(This project's own IL patches additionally change MailClient.dll's bytes, so even a fully-working
`Wintrust` would flag the modified DLL. But that is secondary: the Wine `wintrust` gap is the
deeper, unavoidable cause — the check is simply not satisfiable under Wine, patched or not.)

### The 30-day timer and the hard kill

When the trust branch is **not** taken, the method does **not** abort immediately. It:

1. SHA1s `MailClient.dll` (uppercase hex) — this is the `hash=` later seen in the URL, and is the
   independent hasher that earlier confused the investigation (it is **not**
   `UpdateManager.Checksum()`; spoofing that had no effect, correctly).
2. Records a **first-detection timestamp** in the certificate DB's own properties — persisted, and
   XOR-obfuscated with `0x3DA6EEEED0`. (This is the "stored flag" hypothesised early on.)
3. **Only once more than 30 days have elapsed** since that first detection does it build
   `https://www.emclient.com/unauthorized?version={0}&productname={1}&productsubname={2}&hash={3}&guid={4}&hwguid={5}[&email={6}]`,
   open it via `Process.Start(new ProcessStartInfo(url){ UseShellExecute = true })`, and then call
   `Process.GetCurrentProcess().Kill(false)` — a **hard kill**, not `Environment.Exit`.

The 30-day grace is exactly why a working Wine install runs fine for weeks and then abruptly stops
launching: the clock started the first time the app ran under Wine (trust check failing), and the
kill only engages after it expires.

### Why it evaded every earlier search

- **Obfuscated.** All type/member/string names inside `ValidateIntegrity()` are built at runtime by
  a local `GS()` decoder (Base64 then XOR `0x42`) and reached via reflection (`assembly.GetType(GS(...)).GetMethod(GS(...)).Invoke(...)`).
  So `grep` for `unauthorized`, `www.emclient.com`, `/unauthorized`, `hash=`, `Process`, `Kill`,
  etc. finds **nothing** — the URL template and the type/method names are not literals in any
  assembly. Decoded, the key strings are: entry module `MailClient.dll`, `MailClient.BrandingUtils`,
  `System.Diagnostics.Process,netstandard`, `GetCurrentProcess`, `Start`, `Kill`, and the URL
  template above.
- **Not the app's normal URL/exit chokepoints.** The browser is opened by a **direct**
  `Process.Start`, not `UIUtils.OpenUrlInternal`; the exit is `Process...Kill`, not
  `Environment.Exit`/`UIUtils.Exit`. So instrumenting `OpenUrlInternal`/`SafeExit` logged nothing
  even though the redirect still fired, and an `AppDomain.ProcessExit` hook only ever saw a bare
  runtime-shutdown stack.

## How it was finally located

A `DOTNET_STARTUP_HOOKS` startup hook using **Harmony** to prefix-patch every
`System.Diagnostics.Process.Start` overload, logging `ProcessStartInfo.FileName` + a full managed
`Environment.StackTrace`. This is assembly- and obfuscation-agnostic: it caught the exact call with
the full chain:

```
Process.Start({ FileName="https://www.emclient.com/unauthorized?...hash=2B1A...", UseShellExecute=True })
  at MailClient.Storage.Certificate.Data.DbCertificateRepository.ValidateIntegrity()   [reflection Invoke]
  at MailClient.Storage.Certificate.Data.DbCertificateRepository..cctor()
  at MailClient.Storage.Certificate.Data.DbCertificateRepository..ctor(...)
  at MailClient.Security.SecurityManager..ctor(...)
  at ...DependencyInjection... 
  at MailClient.Program.InitOnBackground()
```

(The hook build and deploy mechanics — `Lib.Harmony` 2.3.3 net8.0, an `AssemblyResolve` shim to
load `0Harmony.dll` from the hook directory, `DOTNET_STARTUP_HOOKS` set via Bottles `bottle.yml`
`Environment_Variables` since flatpak `--env` does not propagate — are worth keeping in mind for
any future "who calls X, with what stack" question under Wine where static analysis stalls.)

## Fix

`ValidateIntegrity()` is made a **no-op** (`body = ret`). Every genuine "pass" branch inside the
method is already just `return;`, so an immediate `ret` is **exactly equivalent to the success path
the method takes on real Windows** — it disables no functional behaviour, only the Wine-unsatisfiable
trust probe and everything it would otherwise reach (the timestamp write, the URL build, the
`Process.Start`, and the `Kill`). Any stale first-detection timestamp already written to the user's
certificate DB is simply never read again, so no DB cleanup is required.

Implementation: `--patch-wintrust-selfcheck <input-dir> <output-dir>` finds
`MailClient.Storage.Certificate.Data.DbCertificateRepository::ValidateIntegrity` (static, void, no
params), clears its body/locals/handlers, and emits a single `ret`. Whole-body replace, no IL
insertion, no exception handlers — so a plain decompile ("method does nothing but return") is
sufficient verification, plus the usual re-patch guard (refuses a body that is already a bare
`ret`).

## Verification

- Decompile of the patched `MailClient.Storage.Certificate.dll`:
  `private static void ValidateIntegrity() { }`.
- Deployed to `eM Client 10 (Win8)` (Bottles) alongside the existing patched `MailClient.dll`;
  launched. 45 s later the app was alive and fully initialized — three `MailClient.exe` processes
  (main + CEF renderer + IndexerServer) — with **zero** new `unauthorized` redirects. Before the
  patch the process hard-killed itself within ~10 s.

## Not yet checked

- **eM Client 11 line.** `MailClient.Storage.Certificate.dll` / `DbCertificateRepository` likely
  carries the same self-check, but it was not inspected or patched here (no v11 install or
  `original/em-11.*` snapshot was available on the machine this was fixed on). Verify against a v11
  build before relying on it there; if present, the same `--patch-wintrust-selfcheck` flag should
  apply unmodified (it is version-agnostic — it matches by type/method shape).
