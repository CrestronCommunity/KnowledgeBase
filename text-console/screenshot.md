# TSW Screenshot via SSH

The TSW-1070 (and similar panels) has a `screenshot` command in the text console
that saves a PNG to `/logs/screenshot/` on the panel's filesystem.

## Firmware requirement

The command was **removed in 3.002.0040** and **restored in 3.003.0015**. Check
with `ver` before attempting; upgrading to 3.003.0015+ is required if the command
is missing.

## Manual procedure

1. Navigate the panel to the screen you want to capture.
2. SSH in as an Administrator account, or open Toolbox Text Console.
3. Run:

```text
screenshot
```

4. Use Toolbox File Manager to copy the file from `/logs/screenshot/`.

> `screenshot disable` turns the feature off. Re-enabling it requires a full
> factory restore via the `restore` command.

## Automating with PuTTY (plink / psftp)

### Host key problem in batch mode

Plink's `-batch` flag refuses unknown host keys with:

```
FATAL ERROR: Cannot confirm a host key in batch mode
```

`-auto-store-sshkey` resolves this but is not reliably available across PuTTY
versions (absent in 0.84 despite being documented for ≥ 0.74). The working
alternative is `-hostkey <SHA256-fingerprint>`.

### Getting the fingerprint without triggering auth lockout

Run a probe connection with `exit` as the command. Plink prints the SHA256
fingerprint to stderr and aborts *before* attempting authentication, so there
is no lockout risk regardless of credentials.

In PowerShell 5.1, `2>$file` on a native command routes through the PS error
stream rather than the file — use `Start-Process -RedirectStandardError` for
a true OS-level redirect:

```powershell
$errFile = Join-Path $env:TEMP 'plink-probe-err.txt'
$outFile = Join-Path $env:TEMP 'plink-probe-out.txt'
Start-Process -FilePath plink `
    -ArgumentList @('-batch', '-pw', $pass, "$user@$host", 'exit') `
    -RedirectStandardError  $errFile `
    -RedirectStandardOutput $outFile `
    -NoNewWindow -Wait
$stderr = Get-Content $errFile -Raw -ErrorAction SilentlyContinue
Remove-Item $errFile, $outFile -ErrorAction SilentlyContinue

$puttyOpts = @('-batch', '-pw', $pass)
if ($stderr -match '(SHA256:[A-Za-z0-9+/=]+)') {
    $puttyOpts = @('-batch', '-hostkey', $Matches[1], '-pw', $pass)
}
# All subsequent plink/psftp calls use $puttyOpts
```

## Account lockout

Repeated failed SSH attempts lock both the user account and the source IP.
Unblock from the panel console:

```text
LISTLOCKEDUsers
REMLOCKEDUser <username>

LISTBLOCKEDips
REMBLOCKEDip <ip>
```
