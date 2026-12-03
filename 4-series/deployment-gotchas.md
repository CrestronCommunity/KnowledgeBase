# Crestron 4-Series Deployment Gotchas

> Distilled from debugging deployments on CP4 (Linux) and CP4N (Windows .NET 8).
> Each item is a mistake made, diagnosed, and confirmed fixed before being recorded here.
> Sections marked **CP4N** apply to Windows-based 4-series processors; unmarked items apply broadly.

---

## 1. Build with `dotnet build`, not `dotnet publish`

**Symptom:** PROGLOAD unzips the CPZ but prints:
```
Error: Unable to find entry point for Simpl Sharp Pro program.
```

**Cause:** Running `dotnet publish -r linux-arm64 --self-contained` produces a generic
self-contained .NET 8 executable. It has no `CrestronControlSystem` entry point, so the
Crestron runtime rejects it.

**Fix:** Use `dotnet build -c Release`. The `Crestron.SimplSharp.SDK.Program` NuGet
package includes MSBuild targets that package the output into a `.cpz` automatically,
placed in `bin/Release/net8.0/<ProjectName>.cpz`. Use that file directly — do not manually
zip the publish output.

```powershell
dotnet build src\MyProject.Host\MyProject.Host.csproj -c Release --nologo --no-incremental
# cpz is at: src\MyProject.Host\bin\Release\net8.0\MyProject.Host.cpz
```

---

## 2. C# Dev Kit ≥11.12.6 breaks `dotnet build` from VS Code terminal **[CP4N]**

**Symptom:** `dotnet build` fails with `System.Runtime 10.0.0.0 not found` when run from the VS Code integrated terminal, but succeeds from a plain PowerShell window.

**Cause:** C# Dev Kit ≥11.12.6 injects `EnableProjectDataOnBuild=true` into the integrated terminal's environment. Its build integration task requires .NET 10 SDK, but SSP projects typically target `net8.0`. The `.targets` file that sets this cannot be overridden by project `PropertyGroup` entries alone.

**Fix:** Pass the suppression flags explicitly on the `dotnet build` command:
```powershell
dotnet build src\MyProject.Host\MyProject.Host.csproj -c Release `
    -p:EnableProjectDataOnBuild=false `
    -p:_ProjectDataCanWriteOutput=false `
    --nologo --no-incremental
```

If the error reappears after a Dev Kit update, verify both flags are still present on the build line.

---

## 3. Upload the CPZ to the slot's program directory, not SFTP root

**Symptom:** PROGLOAD with `-F:filename` reports the file does not exist.
Manual `progload -p:1` (no `-F:`) reports "No LPZ/CPZ/ZIP file exists in the program
directory."

**Cause:** The SFTP root on a CP4 is the root of the Crestron virtual filesystem — it is
**not** NVRAM. Uploading to SFTP `/MyProgram.cpz` puts the file at the filesystem root,
not where PROGLOAD looks.

**Fix:** Upload to `/program0{slot}/` (e.g., `/program01/` for slot 1) and run
`PROGLOAD -P:{slot}` without `-F:`. PROGLOAD searches the slot's own directory
automatically.

```
SFTP path:      /program01/MyProject.Host.cpz
PROGLOAD cmd:   PROGLOAD -P:1
Console path:   \simpl\app01\MyProject.Host.cpz
```

---

## 4. The CP4 Linux filesystem is case-sensitive

**Symptom:** Program starts but immediately fails:
```
System.ArgumentException: The directory name '/USER/MyApp/config' does not exist.
```
or a `FileNotFoundException` on a config file that was definitely uploaded.

**Cause:** CP4 runs Linux with a case-sensitive ext4 filesystem. SFTP exposes paths in
their actual on-disk case. `/user/` and `/USER/` are different directories. Historically,
Crestron documentation used `UPPERCASE` paths (`/USER/`, `/NVRAM/`), but the actual SFTP
paths (and therefore what the application must use) are lowercase.

**Fix:** Use lowercase paths consistently in both the deploy script and any hardcoded paths
in the application.

```
SFTP creates:  /user/MyApp/config/
               /user/MyApp/webroot/
App must use:  /user/MyApp/config   ← match exactly
               /user/MyApp/webroot
```

If the application's default config path was written as `/USER/...`, correct it:
```csharp
// Wrong
var configDir = Environment.GetEnvironmentVariable("CONFIG_DIR") ?? "/USER/MyProject/config";
// Correct
var configDir = Environment.GetEnvironmentVariable("CONFIG_DIR") ?? "/user/MyProject/config";
```

---

## 5. Do not pipe commands to SSH — use SSH_ASKPASS or PuTTY instead

**Symptom:** Deploy script runs `PROGLOAD -P:1` via SSH and exits cleanly (no error), but
`progreg` shows no programs registered. The log contains:
```
Pseudo-terminal will not be allocated because stdin is not a terminal.
```
Running `progload -p:1` manually from an interactive SSH session works immediately.

**Cause:** The CP4 SSH daemon requires a pseudo-terminal (PTY) to execute anything —
its SSH server is a Crestron console, not a Unix shell, and it does not run commands in a
non-interactive context. When SSH is invoked with stdin connected to a pipe (e.g.,
`"PROGLOAD -P:1`r`nexit" | & ssh ...`), the OS reports stdin is not a terminal, so SSH
cannot allocate a PTY and prints the warning. Without a PTY the Crestron SSH session opens
and closes silently — nothing executes.

**Fix:** Pass `PROGLOAD` as an SSH argument and handle the password non-interactively so
that stdin remains a terminal (allowing PTY allocation). Two reliable options:

**Option A — PuTTY plink (recommended):**
```powershell
# plink supplies the password via -pw; PTY allocation is handled internally
& plink -batch -pw $pass admin@192.168.1.50 "PROGLOAD -P:1"
```

**Option B — OpenSSH + SSH_ASKPASS (Windows 11 built-in OpenSSH 8.4+):**
```powershell
# Write password to a temp file; askpass script echoes it when SSH prompts
$env:SSH_ASKPASS         = 'C:\Temp\askpass.cmd'   # @echo off / type pass.txt
$env:SSH_ASKPASS_REQUIRE = 'force'
& ssh -o BatchMode=no admin@192.168.1.50 "PROGLOAD -P:1"
```

The deploy script in this repo (`scripts/deploy.ps1`) uses plink for SSH commands and
psftp for file transfers, reading the password from `dev-config/credentials.json`.

> **Note:** `SSH_ASKPASS` is unreliable for SFTP on Windows — use psftp with `-pw` for
> file transfers instead (see gotcha #8). `SSH_ASKPASS` is only used as a fallback when
> PuTTY is not installed.

```powershell
# Wrong — piping to SSH prevents PTY allocation; PROGLOAD never runs
"PROGLOAD -P:$slot`r`nexit" | & ssh $sshTarget

# Correct — pass as argument; password handled out-of-band
Invoke-Ssh "PROGLOAD -P:$slot"   # wrapper uses plink or SSH_ASKPASS
```

---

## 6. webroot must match the path derived from configDir

**Symptom:** Program starts, page loads, but all static assets return 404.

**Cause:** `CompositionRoot` derives the webroot as `Path.Combine(configDir, "..", "webroot")`.
If the deploy script uploads the webapp to a differently-named directory (e.g., `webapp`
instead of `webroot`), the `StaticFileHost` cannot find any files.

**Fix:** Upload the webapp to the directory name that `CompositionRoot` derives. Given
`configDir = /user/MyProject/config`, the webroot is `/user/MyProject/webroot`.

```powershell
# deploy.ps1
$remoteBase   = "/user/MyProject"
$remoteConfig = "$remoteBase/config"
$remoteWebapp = "$remoteBase/webroot"   # must match configDir/../webroot
```

To override the default, pass `webrootDir` explicitly to `CompositionRoot.Build()` and
set it via an environment variable or a second config value.

---

## 7. PowerShell 5.1 reads `.ps1` files as Windows-1252 — avoid non-ASCII characters

**Symptom:** Running a `.ps1` script fails with a `MissingEndCurlyBrace` or
`Unexpected token` parse error. The offending line contains a Unicode character such as
an em-dash (`—`).

**Cause:** PowerShell 5.1 reads `.ps1` files using the system code page (Windows-1252 on
most Windows installs) unless the file has a UTF-8 BOM. The UTF-8 byte sequence for `—`
is `0xE2 0x80 0x94`. In Windows-1252, `0x94` maps to `"` (U+201D RIGHT DOUBLE QUOTATION
MARK), which terminates the string literal mid-line and produces a parse error.

**Fix:** Replace all non-ASCII characters in `.ps1` files with ASCII equivalents. A
quick grep to check before committing:

```powershell
# Find any non-ASCII bytes in your scripts
Select-String -Pattern '[^\x00-\x7F]' scripts\*.ps1
```

Alternatively, save the file with a UTF-8 BOM (but most editors and git configs strip
it, so ASCII is safer).

---

## 8. psftp requires `-batch` when run from a PowerShell script

**Symptom:** SFTP upload fails with no visible error — the script prints `SFTP upload failed`
but nothing between the `Using username "admin".` line and the exception:

```
  put: 6 file(s) ...
Using username "admin".
SFTP upload failed
```

**Cause:** Without `-batch`, psftp exits non-zero silently when invoked as a child process
from PowerShell. The exact trigger varies (banner handling, interactive prompt detection,
or console-mode checks in psftp), but the result is always the same: non-zero exit, no
diagnostic output to stdout or stderr.

A secondary consequence: if the failure causes psftp to retry authentication, the CP4
will lock the account after 3 failures (`The user account (admin) is blocked`).  Unlock
with `USERUNLOCK admin` from a Crestron Toolbox terminal.

**Fix:** Always include `-batch` in psftp options. Redirect stdout to a file and print it
on failure so the actual psftp error is visible:

```powershell
$psftpOpts = @('-batch', '-pw', $pass)

function Invoke-Sftp ([string[]] $commands) {
    $batch = Join-Path $env:TEMP 'deploy-sftp-batch.txt'
    $out   = Join-Path $env:TEMP 'deploy-sftp-out.txt'
    [IO.File]::WriteAllLines($batch, ($commands + 'bye'), [Text.Encoding]::ASCII)
    & psftp @psftpOpts user@host -b $batch > $out
    $ec = $LASTEXITCODE
    if ($ec -ne 0) {
        Write-Host "[psftp batch]:`n$([IO.File]::ReadAllText($batch))"
        if (Test-Path $out) { Write-Host "[psftp output]:`n$(Get-Content $out -Raw)" }
    }
    Remove-Item $batch, $out -ErrorAction SilentlyContinue
    return $ec
}
```

> **Note:** `-batch` suppresses psftp's interactive transfer progress display. This is
> acceptable — the script can print its own `queue:` lines before the session starts.

---

## CWS (`HttpCwsServer`) Transport **[CP4N]**

The following apply when serving a web UI from a .NET 8 SSP program via `HttpCwsServer`.

### CWS is the only viable LAN transport on CP4N

Kestrel and `HttpListener` only bind to the firmware management NIC (172.22.x.x) — the LAN NIC is in a firmware-isolated network namespace invisible to .NET. `HttpCwsServer` routes through the firmware's port-80 on the LAN NIC and is the only way to reach LAN clients.

### SSE is impossible on CWS — use long polling

CWS always adds `Content-Length` and buffers the entire response until `ProcessRequest` returns. `Flush()` does not push bytes to the client mid-request. Use long polling instead:
- `v=0` → fire `ClientConnected`, push full state, respond with first message
- `v>N` → `Monitor.Wait` until broadcast sequence > N, respond with latest state JSON or a keepalive
- Client reads an `X-State-Version` response header to determine the next `v` value

### POST requests silently dropped on .NET 8 firmware

**Symptom:** A handler registered for `POST` is never invoked (or `ctx.Response.Write` is a no-op). The response body is empty; `JSON.parse()` throws `unexpected end of data at line 1 column 1`.

**Cause:** On some .NET 8-era CP4N firmware builds, `ProcessRequest` is not called for POST requests.

**Rule:** Use `GET` or `PUT` for all CWS endpoint mutations. Do not use `POST`.

### `ctx.Response.Write()` is required for status codes and headers to take effect

Setting `ctx.Response.StatusCode` or calling `ctx.Response.AppendHeader()` has no visible effect unless `ctx.Response.Write(body, true)` is also called. Without a `Write`, CWS silently returns `200` with an empty body regardless of the status code set.

For redirects (CWS cannot reliably emit HTTP 3xx), use an HTML meta-refresh instead:
```csharp
const string html = "<!DOCTYPE html><html><head>" +
    "<meta http-equiv=\"refresh\" content=\"0;url=/cws/myapp/\">" +
    "</head></html>";
ctx.Response.StatusCode  = 200;
ctx.Response.ContentType = "text/html; charset=utf-8";
ctx.Response.Write(html, true);
```

### `OutputStream.Write()` does NOT propagate Content-Type

`ctx.Response.ContentType` and `ctx.Response.AppendHeader("Content-Type", ...)` are both silently ignored when writing via `OutputStream`. Only `ctx.Response.Write(text, true)` sends the `Content-Type` header to the browser. Use `Write()` for all text responses (HTML, JS, CSS, JSON, SVG).

### 65 KB response body cap — never embed blobs in broadcast state

CWS silently truncates response bodies at approximately 65,404 bytes, sending the truncated body with a matching `Content-Length`. Any client that calls `JSON.parse()` on the response will throw, and long-poll clients that reset their version counter on parse failure will enter a permanent reconnect loop ("Connection lost" overlay).

**Rule:** Never store large blobs (base64 images, raw log strings, large arrays) in state objects that flow through the broadcast path. Serve blobs from dedicated on-demand endpoints instead.

> **Do not confuse** this with the ~65 KB SFTP per-file upload limit enforced by CP4N firmware — they are independent failure modes.

### `context.Request.Path` strips the `/cws` registration prefix

The path arrives without the `/cws` prefix. If your handler is registered as `/cws/myapp`, `context.Request.Path` will be `/myapp/...`, not `/cws/myapp/...`. Route matching must not include the registration prefix.

### `HttpCwsServer.Dispose()` must be called on program stop

`Dispose()` only unregisters the specific instance it was called on. If the program stops without calling `Dispose()`, the stale CWS registration persists and the next program load's `Register()` call returns `false` — the server silently never starts.

**Fix:** Subscribe to `ProgramStatusEventHandler(eProgramStatusEventType.Stopping)` and call `Dispose()` there.

### CWS thread pool exhaustion with multiple simultaneous clients

Each long-poll request holds a CWS worker thread for the full `MaxWaitMs` duration. CWS has a fixed, undocumented thread pool. With N simultaneous browser clients you need N concurrent threads. When the pool saturates, new requests queue behind held threads; if the client's fetch timeout fires before a thread is free, the client disconnects.

After a disconnect, all clients reset to `v=0` and reconnect simultaneously (reconnect storm), each holding a thread for the full busy-wait period — compounding pool pressure.

**Mitigations:**
- Reduce `MaxWaitMs` (less per-thread hold time, more keepalive traffic — balance against client timeout)
- Use exponential backoff with jitter on client reconnect (500ms–30s) to break lockstep storms
- Reduce per-client state payload size (e.g. screen-filtered responses) to shorten busy-wait

**Diagnostic:** Check server logs for >1 `v=0` reconnect entry per second — this indicates an active reconnect storm, not a 65 KB payload problem.

---

## Crestron Touch Panel Browser **[CP4N]**

### Panel browser caches JS bundles aggressively — physical reboot required after deploy

The Crestron touch panel browser does not honour standard cache invalidation. `location.reload()` in reconnect logic is not sufficient to pick up a newly deployed JS bundle. The panel must be **physically rebooted** after every webapp JS deploy.

**Long term:** Implement cache-busting via versioned filenames (e.g. `app.v3.js`) or add a `Cache-Control: no-store` response header on JS files so the panel always fetches fresh.

### Trailing slash matters for SPA asset resolution

CWS does not redirect `/cws/myapp` (no trailing slash) to `/cws/myapp/`. The browser preload scanner resolves relative `<link>` and `<script>` URLs using the **document URL** as base — before any JavaScript runs. Without a trailing slash, `styles/app.css` resolves one directory too high.

**Fix:** Use a meta-refresh to bounce the no-trailing-slash URL to the trailing-slash URL before the real page loads. After the bounce, the preload scanner base is correct.

Any JavaScript that derives the app base path from `location.pathname` must handle both the trailing-slash and no-trailing-slash cases. Use `(?:\/|$)` instead of `\/` at the end of the path match regex.

### SPAs serving from multiple transports must have self-contained CSS

If your program supports more than one transport (e.g. CWS for panel clients, Kestrel for desktop clients), an admin or secondary SPA must not import CSS tokens via an absolute path that only exists under one transport's URL space. The import returns 404 on the other transport and the page renders invisibly (white text on white background — only hardcoded-colour elements are visible).

**Rule:** Any secondary SPA (admin console, diagnostics page) must inline all CSS custom properties directly — do not `@import` from the main app's registered CWS path.

---

## Windows Scheduled Tasks **[CP4N]**

### Per-user Python installs are invisible when the task runs as SYSTEM

**Symptom:** A scheduled task that runs a Python script launches silently and produces no output or log — as if the script never ran.

**Cause:** Python installed per-user (`C:\Users\<name>\AppData\Local\Programs\Python\`) only adds to that user's PATH, not to the SYSTEM account's environment.

**Fix:** Search both system-wide and per-user install locations explicitly in the launcher script:
```powershell
$python = @(
    Get-ChildItem "C:\Program Files\Python3*\pythonw.exe" -ErrorAction SilentlyContinue
    Get-ChildItem "C:\Users\*\AppData\Local\Programs\Python\Python3*\pythonw.exe" -ErrorAction SilentlyContinue
) | Sort-Object FullName -Descending | Select-Object -First 1 -ExpandProperty FullName
if (-not $python) { $python = "pythonw.exe" }
```

---

## Quick Reference: CP4 SFTP Path Map

| What | SFTP path | Crestron console path |
|------|-----------|------------------------|
| Program (slot 1) | `/program01/<Name>.cpz` | `\simpl\app01\<Name>.cpz` |
| Program (slot 2) | `/program02/<Name>.cpz` | `\simpl\app02\<Name>.cpz` |
| User files | `/user/<path>` | `/user/<path>` (case-sensitive) |
| SSH authorized keys | `/user/admin/.ssh/authorized_keys` | — |

The SFTP root is the root of the Crestron virtual filesystem. `/user/` is user-writable
storage. There is no direct SFTP path to NVRAM that is useful for program loading — use
the `/program0N/` slot directories instead.
