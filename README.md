# android-cert-installer

Automates MITM CA cert installation on an emulated Android device, choosing
user-store vs. system-store strategy based on **static analysis of the target
APK** (network_security_config, cert pinning detection).

**Only for use against applications you own or are explicitly authorized to test.**

## Quick start

```bash
git clone <your-repo-url>
cd android-cert-installer
./setup.sh                          # installs system deps, SDK, AVD, venv
source .venv/bin/activate
certinstaller run samples/UnCrackable-Level1.apk
```

See `CLAUDE.md` for full project context and `PLAN.md` for the implementation
roadmap.

## Working with Claude Code

This project is structured for `claude` (Claude Code) to pick up and implement.

```bash
# Install Claude Code (one of two methods):
# 1. Native installer (recommended, no Node required):
curl -fsSL https://claude.ai/install.sh | sh

# 2. Or via npm (needs Node 18+):
npm install -g @anthropic-ai/claude-code

# Then in this directory:
claude
```

On first launch it authenticates via browser. Once inside, just say
"read PLAN.md and start on M1" — it'll pick up the context from `CLAUDE.md`
automatically.

## Scope

v1 (current): Android 14 (API 34), rooted emulator, user-store + system-store
strategies, pinning detection-only.

v2 (planned): Frida pinning bypass, more Android versions, physical device
support.

See `PLAN.md` for milestone breakdown.

## Sample APKs

Both included samples are OWASP-licensed for security testing:
- `UnCrackable-Level1.apk` — small smoke-test target
- `MASTG-Hacking-Playground` — primary TLS scenarios

Download yourself before running:

```bash
cd samples
wget https://github.com/OWASP/mastg/raw/master/Crackmes/Android/Level_01/UnCrackable-Level1.apk
# Grab the latest MASTG-Hacking-Playground from its releases page
```

## License

TBD.
