---
layout: default
title: "Install Claude Code behind a corporate proxy"
description: "Proxy variables, custom CA certificates, verification and the host allowlist for installing and running Claude Code on a corporate network."
---

# Install Claude Code behind a corporate proxy

*By Daniel Okafor, NBT*

On a home connection, installing Claude Code is one command. On a corporate network with a proxy that inspects TLS traffic, the same command can fail in half a dozen confusing ways: HTML where a script should be, `SELF_SIGNED_CERT_IN_CHAIN`, a bare 403, or an install that works and then can't sign in. All of these have documented fixes, and they follow one order: reach the download host, trust the proxy's certificate, then let Claude Code itself through.

Everything below is from Anthropic's installation troubleshooting and enterprise network configuration pages at code.claude.com, checked on 6 December 2026.

## Step 0: what you need from IT

Ask for these up front so you only have to ask once:

1. **The proxy URL**, for example `http://proxy.example.com:8080`, and whether it needs a username and password.
2. **A PEM file with the proxy's root CA certificate**, if the proxy inspects TLS. Better still, a bundle with both the public roots and the proxy's full CA chain.
3. **An allowlist entry for the hosts below**, if traffic is filtered by domain.

Note that Claude Code doesn't support SOCKS proxies. You need an HTTP or HTTPS proxy.

## Step 1: can you reach the download host?

The installer downloads from `downloads.claude.ai`. Test it directly:

```bash
# macOS / Linux
curl -sI https://downloads.claude.ai/claude-code-releases/latest
```

```powershell
# Windows PowerShell (curl.exe, not the curl alias)
curl.exe -sI https://downloads.claude.ai/claude-code-releases/latest
```

| Result | Meaning |
|---|---|
| `HTTP/2 200` or `HTTP/1.1 200 OK` | You can reach it; skip to step 3 if the install still fails |
| `403` | Usually a proxy or filter blocking the host (or Claude Code isn't available in your region) |
| `5xx` | A temporary service problem; retry later |
| Nothing, `Could not resolve host`, or a timeout | Firewall or proxy blocking; set the proxy variables (step 2) |

## Step 2: install through the proxy

Set both proxy variables, then run the installer in the same shell:

```bash
# macOS / Linux
export HTTP_PROXY=http://proxy.example.com:8080
export HTTPS_PROXY=http://proxy.example.com:8080
curl -fsSL https://claude.ai/install.sh | bash
```

```powershell
# Windows PowerShell
$env:HTTP_PROXY = 'http://proxy.example.com:8080'
$env:HTTPS_PROXY = 'http://proxy.example.com:8080'
irm https://claude.ai/install.ps1 | iex
```

If the proxy needs authentication, put the credentials in the URL: `http://username:password@proxy.example.com:8080`. Always write the value as a full URL including `http://`.

### "The installer printed HTML" or "<!DOCTYPE html>"

Errors like `syntax error near unexpected token '<'` in Bash, `System.Xml.XmlDocument` in PowerShell or `< was unexpected at this time` in CMD all mean the same thing: the install URL returned a web page instead of the script. Often that page is your proxy's block or login page. Fix access first. If you can't, the documented alternatives are `brew install --cask claude-code` on macOS or `winget install Anthropic.ClaudeCode` on Windows. Neither updates itself by default.

## Step 3: trust the proxy's certificate

Proxies that inspect TLS re-sign traffic with their own certificate. Tools that don't trust that certificate fail with errors such as `unable to get local issuer certificate`, `unable to verify the first certificate` or `SELF_SIGNED_CERT_IN_CHAIN`.

**macOS and Linux:** the install script downloads with `curl` and then runs `claude install`. Point both at the CA file:

```bash
export CURL_CA_BUNDLE=/path/to/corporate-ca.pem
export NODE_EXTRA_CA_CERTS=/path/to/corporate-ca.pem
curl -fsSL https://claude.ai/install.sh | bash
```

If it still fails, ask IT for one file containing both the public root certificates and your proxy's full chain, and set both variables to that file.

**Windows:** the PowerShell installer downloads through .NET, which checks TLS against the Windows certificate store. Ask IT to add the proxy's CA to that store if it isn't there already, then run the normal installer. On older Windows PowerShell 5.1, if you see `Could not create SSL/TLS secure channel`, turn on TLS 1.2 first:

```powershell
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12
irm https://claude.ai/install.ps1 | iex
```

## Step 4: make the settings stick for Claude Code itself

Getting the installer through is only half of it. Claude Code makes its own HTTPS requests, so it needs the proxy and CA settings every time it runs. Exporting them in one shell isn't enough. Put them in the `env` block of `~/.claude/settings.json`:

```json
{
  "env": {
    "HTTPS_PROXY": "http://proxy.example.com:8080",
    "NO_PROXY": "localhost,127.0.0.1,.internal.example.com",
    "NODE_EXTRA_CA_CERTS": "/path/to/corporate-ca.pem"
  }
}
```

This matters especially for background agents, which run under a shared supervisor process that doesn't inherit later shells' environment. The docs say settings are the only configuration that reliably reaches every background session.

Good to know:

- By default Claude Code trusts both its bundled Mozilla CA set and your operating system's certificate store (`CLAUDE_CODE_CERT_STORE=bundled,system`). If IT has already put the proxy CA in the system store, you may not need `NODE_EXTRA_CA_CERTS` at all for the native install.
- `NO_PROXY` accepts a space- or comma-separated list. Claude Code never sends its local WebSocket connections through the proxy, so you don't need to add loopback addresses for those.
- For mutual TLS, set `CLAUDE_CODE_CLIENT_CERT` and `CLAUDE_CODE_CLIENT_KEY` (plus a passphrase variable if the key is encrypted).

## Step 5: verify before you start working

```bash
claude --debug
```

Debug output goes to `~/.claude/debug/<session-id>.txt`. Look for lines like:

```text
CA certs: Appended extra certificates from NODE_EXTRA_CA_CERTS (/etc/ssl/certs/corp-ca.pem)
```

A `Failed to read` or `Failed to load` line gives the reason it didn't work. In a session, `/status` shows the active **Proxy** (and marks an unparseable value as invalid and ignored) and the **Additional CA cert(s)** path.

## The allowlist to send IT

The hosts Claude Code needs for normal use:

| Host | Used for |
|---|---|
| `api.anthropic.com` | API requests |
| `claude.ai`, `claude.com` | claude.ai account sign-in |
| `platform.claude.com` | Console sign-in and OAuth token exchange (needed for claude.ai sign-ins too) |
| `downloads.claude.ai` | Native installer, auto-updater, plugin downloads |
| `hcaptcha.com`, `*.hcaptcha.com` | Browser check during sign-in |
| `registry.npmjs.org` | npm installs, `npx`-launched MCP servers, plugin dependencies |
| `github.com` | Plugin marketplaces |

Optional hosts include `mcp-proxy.anthropic.com` (claude.ai connectors), `raw.githubusercontent.com` (release notes) and two Datadog telemetry hosts, which you can switch off with `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`. If sign-in shows "couldn't verify your browser", the hCaptcha hosts are probably blocked.

## Troubleshooting summary

| Symptom | Most likely fix |
|---|---|
| HTML instead of a script | Proxy block page: get `downloads.claude.ai` allowed, or use Homebrew/WinGet |
| `SELF_SIGNED_CERT_IN_CHAIN` during install | `CURL_CA_BUNDLE` and `NODE_EXTRA_CA_CERTS` (macOS/Linux) or add the CA to the Windows store |
| Installs, but requests fail later | Proxy/CA variables in `~/.claude/settings.json` `env`, not just the shell |
| Background agents fail, foreground works | Same: settings, not shell exports |
| SOCKS proxy only | Not supported; ask IT for an HTTP(S) proxy |

For the standard install on a normal connection, with every OS, see our guide on how to [install Claude Code](https://www.ninjabuilder.app/install-claude-code).

Disclosure: we make Ninja Builder, a desktop app that installs and runs Claude Code for you. Behind a corporate proxy the same network rules apply, so the allowlist above is worth sending to IT either way.
