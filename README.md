# PeelSec labs

**Follow every PeelSec demo on your own computer.** This repo holds the files and setup scripts for the [PeelSec](https://www.youtube.com/@PeelSec) videos: test certificate authorities, small web apps with a bug on purpose, and a switch to fix each one.

PeelSec peels security one layer at a time: short explainers by Meni Tasa, one idea per video, every word explained.

## The labs

Each folder is one lab, with its own README that walks you through it.

### Certificates and TLS

All four are in the playlist [Certificates with OpenSSL](https://www.youtube.com/playlist?list=PLLS8NgEPSNY0).

| Lab | Video | What you get |
|---|---|---|
| [`e12-private-ca`](e12-private-ca/) | [E12: Create your own certificate authority with OpenSSL](https://youtu.be/obOPUETYzvY) | A small CA, a server and a client certificate, and local TLS and mTLS test servers |
| [`e28-csr-explained`](e28-csr-explained/) | E28: CSR explained: what a certificate request proves | A small test CA, its settings, and the keys and request for the last demo |
| [`e29-mtls-nginx`](e29-mtls-nginx/) | E29: mTLS with nginx: only your clients get in<br>E31: nginx says 400: why, and shutting out one client | A test CA, a server and five test clients, nginx run from the lab's folder on 127.0.0.1 only, a stand-in app, and a switch for each demo's nginx settings |
| [`e30-code-signing`](e30-code-signing/) | E30: How code signing works: sign your own script | A test CA, a test timestamp authority, and three test certificates |

### Web app security

| Lab | Video | What you get |
|---|---|---|
| [`e27-idor`](e27-idor/) | E27: IDOR explained: change one number, see their data | Lab Shop, a small web shop with two test users, the IDOR bug, a switch for the fix, and the test |
| [`e32-ssrf`](e32-ssrf/) | E32: SSRF explained: how a URL steals your cloud keys | Lab Shop with a picture form and a webhook that fetch a URL, four made-up inside services on 127.0.0.1 (fake cloud keys), switches for the URL check and a metadata token, and the test |
| [`saml-lab`](saml-lab/) | The SAML videos | A small identity provider (Example Corp) and an app (Expenses), with every SAML setting and the checks you can switch off to see why they matter |

### AI coding agents

| Lab | Video | What you get |
|---|---|---|
| [`e26-leaked-keys-outside-git`](e26-leaked-keys-outside-git/) | E26: AI coding agents leak API keys: where they end up | A tiny project with a fake key and two made-up customers, three real Claude Code sessions in their own test home (never your own `~/.claude`), and the video's two check commands |

## What each lab needs

| Lab | You need |
|---|---|
| E12, E28 | OpenSSL 3 or newer, and curl for E12 |
| E30 | OpenSSL 3.2 or newer |
| E29 / E31 | OpenSSL 3 or newer, nginx (1.27.2 or newer for the video's settings), curl, Python 3 |
| E27, SAML lab | Node.js 24 or newer (the SAML lab also needs `openssl`) |
| E32 | Node.js 26.10 or a later 26 |
| E26 | Claude Code 2.1.288 or newer, jq, Python 3, Mac or Linux |

**On a Mac:** the built-in `openssl` is LibreSSL, and the built-in curl fails some mTLS demos. Install both from Homebrew and put them first on your `PATH`:

```bash
brew install openssl curl
export PATH="$(brew --prefix openssl)/bin:$(brew --prefix curl)/bin:$PATH"
```

## Get the labs

Clone the whole repo:

```bash
git clone https://github.com/bukershok/peelsec-labs.git
cd peelsec-labs
```

Or download it as a ZIP: **Code → Download ZIP** at the top of this page.

Want only one lab? Clone without the files, then pick the folder:

```bash
git clone --filter=blob:none --sparse https://github.com/bukershok/peelsec-labs.git
cd peelsec-labs
git sparse-checkout set e27-idor
```

Then open that lab's README and follow it.

## Before you run anything

- **Read the script first.** Each one is short and says at the top what it makes. A bigger lab, like `saml-lab`, has its own README: read it first.
- **Run it in an empty folder.** The scripts refuse to overwrite files that are already there.
- **Test only.** Every key these scripts make is a throwaway test key with a test name (`*.localhost`, "Test Root CA"). Never use them for anything real.
- **Trust a lab CA only where its README says how.** Do it only where the README explains how the CA is limited and how to remove it, and remove it when you're done.
- **The web labs stay on your computer.** They listen only on your own computer, keep their data in memory, and use made-up users and fake secrets.

## What this repo is not

The labs show how a defense works and where it ends, on your own machine. Nothing here is a tool for testing other people's systems, and the vulnerable apps must never be deployed or copied into real code.

## License

[MIT](LICENSE). Use it, change it, share it.
