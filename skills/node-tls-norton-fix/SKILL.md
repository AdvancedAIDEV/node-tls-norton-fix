---
name: node-tls-norton-fix
description: Apply the NODE_OPTIONS=--use-system-ca workaround when Norton AntiVirus's HTTPS interception is breaking Node.js TLS on Windows. USE THIS proactively on Windows machines that have Norton (any edition — Norton 360, Norton AntiVirus Plus, Norton Security) installed, before running npm install, npm ci, npm audit, npx (especially create-next-app / create-react-app / create-vite), yarn / pnpm install, or any node script that makes an HTTPS call. ALSO use immediately any time a Node-based tool on Windows fails with UNABLE_TO_VERIFY_LEAF_SIGNATURE, "unable to verify the first certificate", "self signed certificate in certificate chain", or any TLS/cert validation error — the fix takes one env var. Norton silently re-signs every HTTPS connection with its own root CA which Node ignores by default, so the symptom looks like a network failure but is actually a trust-store mismatch. Do not apply this skill to non-Node tools (git, curl, browsers — they already trust Norton via the Windows cert store), and do not apply it on non-Windows machines or on Windows machines without a TLS-intercepting AV installed.
---

# Norton TLS workaround for Node.js on Windows

## Why this exists

Norton (and a few other Windows AV products) implements **HTTPS scanning** by intercepting every TLS connection and re-signing it with Norton's own root CA. Norton's CA is installed into the **Windows certificate store**, which is why browsers, Git for Windows (Schannel), PowerShell, and `curl.exe` all keep working — they read trust roots from the Windows store.

Node.js does **not** read the Windows store by default. It ships its own bundled Mozilla root CA list, so it never sees Norton's CA, so every TLS connection appears to be signed by an untrusted authority.

Result: every `npm install`, `npm audit`, `npx create-*`, `fetch()` from a Node script, or raw `tls.connect()` against a public host fails with:

```
UNABLE_TO_VERIFY_LEAF_SIGNATURE
unable to verify the first certificate
```

This is not a network outage, not a bad package, not a registry problem, not a corporate proxy. It is a trust-store mismatch, and the fix takes one env var.

## The fix

Set `NODE_OPTIONS=--use-system-ca` so Node reads the OS certificate store on startup. Available from **Node 22.5+** — if the user is on an older Node version, an upgrade is part of the fix.

**Trust impact: zero beyond the status quo.** Norton already MITMs all HTTPS at the OS level; the browser already accepts that interception, Git already accepts it, every other Windows app already accepts it. This flag just lets Node see the same trust roots Windows already trusts. It does **not** weaken cert validation — it widens Node's trust anchor set by exactly the one CA Norton inserted.

### How to apply, by situation

**1. Permanent fix (recommended — do this once and never think about it again).** In any cmd or PowerShell window:

```cmd
setx NODE_OPTIONS "--use-system-ca"
```

`setx` writes to the user environment and takes effect for any **new** shell. Existing shells (including the one running `setx`) keep the old value. After running, close and reopen the terminal / IDE for the variable to be visible to Node.

**2. Per-shell, Git Bash:**

```bash
export NODE_OPTIONS="--use-system-ca"
```

**3. Per-shell, PowerShell:**

```powershell
$env:NODE_OPTIONS = "--use-system-ca"
```

**4. Per-shell, cmd.exe:**

```cmd
set NODE_OPTIONS=--use-system-ca
```

**5. Per-command (when you just want the next command to work):**

```bash
NODE_OPTIONS=--use-system-ca npm install
```

### When triggered before a Node network command

If the user is on Windows-with-Norton and is about to run `npm install`, `npx create-next-app`, etc. and `NODE_OPTIONS` isn't already set in the shell, prepend the env var inline to the very next Node command — don't ask, just do it. The trust impact is zero and the alternative is a confusing failure they'll have to ask you to fix anyway.

If they're about to do a series of Node commands in the same session, export it once at the top of the session instead of prepending each time.

### When triggered by an error

If a Node tool fails with `UNABLE_TO_VERIFY_LEAF_SIGNATURE` or `unable to verify the first certificate` on Windows: don't debug DNS, proxies, npm config, package versions, or the registry URL. The cause is the TLS-intercepting AV (most often Norton on the machines this skill targets), and the fix is `NODE_OPTIONS=--use-system-ca`. Confirm the symptom matches (it's a *Node* tool, not git/curl/browser), set the env var, retry.

## Confirming Norton is the actual cause

If you want to prove Norton is the interceptor before applying the fix, this one-liner prints the cert chain Node sees against the npm registry:

```bash
node -e "const t=require('tls');const s=t.connect(443,'registry.npmjs.org',{servername:'registry.npmjs.org',rejectUnauthorized:false},()=>{let c=s.getPeerCertificate(true);let d=0;while(c&&Object.keys(c).length){console.log('depth',d,'subject:',c.subject?.CN,'| issuer:',c.issuer?.CN);if(!c.issuerCertificate||c.issuerCertificate===c)break;c=c.issuerCertificate;d++;}s.end();});s.on('error',e=>console.log('error',e.message));"
```

If the leaf certificate's issuer CN is `Norton Web/Mail Shield Root` or similar, Norton is the interceptor and this skill applies. If the issuer is `DigiCert`, `Let's Encrypt`, etc., Norton is not interfering and the TLS error has a different root cause — do not apply this fix; diagnose further.

## Verifying the fix worked

After setting `NODE_OPTIONS=--use-system-ca`, this one-liner should now succeed:

```bash
NODE_OPTIONS=--use-system-ca node -e "const t=require('tls');const s=t.connect(443,'registry.npmjs.org',{servername:'registry.npmjs.org'},()=>{console.log('authorized:',s.authorized);console.log('authError:',s.authorizationError);s.end();});s.on('error',e=>console.log('error',e.message));"
```

Expected:

```
authorized: true
authError: undefined
```

If `authorized: false` still appears after the fix, then Norton's CA is somehow not in the Windows store (rare — reinstalling Norton fixes it), or `--use-system-ca` isn't being honored (verify Node version is 22.5+).

## When NOT to use this skill

- **The failing tool isn't Node.** Git, curl, browsers, .NET, Python, Go — all have their own trust stores and need different fixes. This skill is **only** for Node.
- **The error isn't a cert/TLS error.** `ECONNREFUSED`, `ENOTFOUND`, `EAI_AGAIN`, HTTP 404/403/500 — those are real network problems, not Norton.
- **The machine isn't Windows.** This skill is calibrated for Norton on Windows. On macOS / Linux, `--use-system-ca` is harmless but the root cause is almost certainly something else (Zscaler, Cisco AnyConnect, corporate Netskope, a misconfigured npm registry, etc.) and applying this fix without checking will mask the real issue.
- **The machine is Windows but has no TLS-intercepting AV.** If you can't confirm Norton (or another HTTPS-scanning product) is installed, run the diagnostic one-liner above first.
