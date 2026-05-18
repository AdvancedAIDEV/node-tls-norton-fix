# node-tls-norton-fix

A [Claude Code](https://docs.claude.com/en/docs/claude-code) skill that diagnoses and applies the `NODE_OPTIONS=--use-system-ca` workaround when **Norton AntiVirus**'s HTTPS interception is breaking Node.js TLS on Windows.

## The problem

Norton (Norton 360, Norton AntiVirus Plus, Norton Security) implements "HTTPS scanning" by intercepting every TLS connection and re-signing it with its own root CA. Norton's CA lives in the **Windows certificate store**, so browsers, Git for Windows, PowerShell, and `curl.exe` all keep working — they read trust roots from Windows.

**Node.js does not read the Windows store by default.** It ships its own bundled Mozilla CA list, so every TLS handshake from Node fails:

```
UNABLE_TO_VERIFY_LEAF_SIGNATURE
unable to verify the first certificate
```

`npm install`, `npm audit`, `npx create-next-app`, `fetch()` from a Node script, and every other Node-over-HTTPS operation hits this. It looks like a network outage. It is not.

## The fix

Set `NODE_OPTIONS=--use-system-ca`. Node 22.5+ honors this flag and reads the Windows certificate store on startup. Norton's CA is already in there, so Node trusts it and TLS handshakes succeed.

```cmd
setx NODE_OPTIONS "--use-system-ca"
```

(Then close and reopen your terminal.)

**Trust impact:** none beyond what your browser already accepts. Norton already MITMs all HTTPS at the OS level; this flag just lets Node see the same trust roots Windows already trusts.

## What this skill does for you

This isn't documentation you have to remember — it's a Claude Code skill. Once installed, Claude reads the symptom (`UNABLE_TO_VERIFY_LEAF_SIGNATURE`, an `npm install` about to run, etc.) and applies the fix automatically:

- Prepends `NODE_OPTIONS=--use-system-ca` to Node commands that are about to fail.
- On TLS errors, recognizes Norton as the cause instead of chasing red herrings (proxy, registry, package version).
- Walks you through `setx` for a permanent fix if you'd rather do it once.
- Refuses to apply the fix on non-Node tools, non-Windows machines, or non-TLS errors — so you don't paper over a real problem.

## Install

### Option A — Add as a Claude Code marketplace (recommended)

In Claude Code CLI:

```text
/plugin marketplace add AdvancedAIDEV/node-tls-norton-fix
/plugin install node-tls-norton-fix@advancedaidev-skills
```

### Option B — Edit `~/.claude/settings.json` directly

If `/plugin` isn't available in your environment (e.g. older VSCode extension builds), add these entries to `C:\Users\<you>\.claude\settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "advancedaidev-skills": {
      "source": {
        "source": "github",
        "repo": "AdvancedAIDEV/node-tls-norton-fix"
      },
      "autoUpdate": true
    }
  },
  "enabledPlugins": {
    "node-tls-norton-fix@advancedaidev-skills": true
  }
}
```

Then reload your Claude Code session (in VSCode: `Ctrl+Shift+P` → "Developer: Reload Window").

### Option C — Drop-in user-level skill (no plugin needed)

If you'd rather skip the plugin/marketplace machinery and just install the skill file directly:

```bash
git clone https://github.com/AdvancedAIDEV/node-tls-norton-fix.git
mkdir -p ~/.claude/skills
cp -r node-tls-norton-fix/skills/node-tls-norton-fix ~/.claude/skills/
```

Or on Windows cmd:

```cmd
git clone https://github.com/AdvancedAIDEV/node-tls-norton-fix.git
mkdir "%USERPROFILE%\.claude\skills"
xcopy /E /I node-tls-norton-fix\skills\node-tls-norton-fix "%USERPROFILE%\.claude\skills\node-tls-norton-fix"
```

The skill takes effect on your next Claude Code session.

## Diagnose first, fix second

Not sure Norton is actually what's breaking your Node TLS? Run this one-liner — it prints the cert chain Node sees against the npm registry:

```bash
node -e "const t=require('tls');const s=t.connect(443,'registry.npmjs.org',{servername:'registry.npmjs.org',rejectUnauthorized:false},()=>{let c=s.getPeerCertificate(true);let d=0;while(c&&Object.keys(c).length){console.log('depth',d,'subject:',c.subject?.CN,'| issuer:',c.issuer?.CN);if(!c.issuerCertificate||c.issuerCertificate===c)break;c=c.issuerCertificate;d++;}s.end();});s.on('error',e=>console.log('error',e.message));"
```

If the leaf cert's issuer CN is `Norton Web/Mail Shield Root`, this skill applies. If it's `DigiCert`, `Let's Encrypt`, or similar, Norton is not interfering and the real cause is something else — don't apply this fix blindly.

## Compatibility

- **OS:** Windows (any version with Norton installed)
- **Node:** 22.5+ (the `--use-system-ca` flag was added in 22.5)
- **AV:** Norton 360, Norton AntiVirus Plus, Norton Security — anything that installs `CN=Norton Web/Mail Shield Root` into the Windows cert store

The same fix pattern (`--use-system-ca`) works for any TLS-intercepting AV or corporate MITM proxy on Windows (Avast, Kaspersky, BitDefender, ESET, Zscaler, Cisco Umbrella, Netskope, etc.), but this skill is calibrated to recognize and explain Norton specifically. If you're behind a different interceptor, a fork that renames the diagnosis is easy.

## License

[MIT](./LICENSE)
