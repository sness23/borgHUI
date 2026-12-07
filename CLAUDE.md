# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

borgHUI ("Borg Human Interface") is a local Node.js conduit to the BorgIOS peer network. It runs an HTTP server on `localhost:8080` (override with `BORGHUI_PORT`). The user opens it in a browser, and the conduit signs and forwards every UI request to remote BorgIOS "cells" with the user's wallet key. The README describes it as experimental. Upstream is `github.com/bitmonky/borgHUI`.

## Commands

```bash
npm install
npm start                       # node borgHUIconduit.js — http://localhost:8080
npm test                        # node test/mailCrypto.test.js
```

- There is no build step, linter or test framework. The only test is `test/mailCrypto.test.js`, a standalone script that uses `assert` and prints `ok`/`FAIL` lines. To add a test, write another script like it.
- `BORGHUI_WALLET_PASSPHRASE` unlocks the encrypted wallet. Without it, the conduit prompts on the TTY, and with no TTY the wallet stays in plaintext with a warning.
- `BORGHUI_PORT` sets the listen port (default 8080). Browser-side URLs to the conduit are relative (`/netREQ/...`); keep them that way so any port works.
- `BORGHUI_ALLOW_UNPROTECTED_EXPORT=1` allows mnemonic export when the wallet has no passphrase.

## Architecture

Everything is flat CommonJS in the repo root. `borgHUIconduit.js` (~3.3k lines) is the entry point and hub.

### Core objects in `borgHUIconduit.js`

- **`bitMonkyWSrv`** is the HTTP server and the shared `net` object. Every subsystem gets `net` in its constructor and reaches its siblings through it: `net.portal`, `net.wallet`, `net.DStream`, `net.MStream`, `net.PTree`, `net.UI`, `net.MailUI`, `net.GjexUI`, `net.BPay` and `net.wsSoc`.
- **`bitMonkyWallet`** holds the secp256k1 key (`keys/myBMGPWallet.key`), the RSA mail keys and the wallet config (`keys/wallet.conf`). It implements most of the request handlers (`do*` methods). `sendPostRequest()` attaches a signed `borgToken` and POSTs over HTTPS to a cell, following redirects.
- **`BorgPortal`** loads `keys/borgPortalsList.dat`, a JSON list of cells (`netName` such as `shardTreeCell`, `mailTreeCell`, `ftreeFileMgrCell`, `chatOrganismCell`, `cronoTreeCell`, `borgApacheCell` and `peerMemoryCell`, each with ports and active node IPs). `selectPortal(netName)` picks a node. The list is refreshed from the network 30 seconds after startup.
- On startup the conduit syncs its clock from `cronoTreeCell`, replacing `Date` with a corrected version, and opens a WebSocket to the network (`BorgHUIWebSocket`).

### Request flow (browser → conduit)

- `GET /` serves `html/index.html`, with `<BORG_PORTAL>` filled in and `window.BORG_UI_TOKEN` injected.
- `/netREQ/msg=<urlencoded JSON>` (or a POST to `/netREQ`) goes to `handleRequest()`, a long `if (j.req == '...')` dispatch on the JSON `req` field. To add an action, add a branch there and usually a `do*` method on the wallet.
- `/netREQ/file=<id>` fetches a file from the network.
- `POST /storeRepoFileOnTree` handles multer uploads to `uploads/`, renaming each file to its sha256, then calls `doUploadFile`.
- `/borgEvents` is a Server-Sent Events stream. Push to it with `pushEvent()`.
- `/api/wallet/*` handles mnemonic restore, export and verify.
- **Security gate:** `isUIRequest()` rejects requests that the served UI did not make. It checks `Sec-Fetch-Site`, `Origin` and `Referer`. The socket layer also allows only `127.0.0.1`. Keep these checks intact on any new endpoint, because any request that gets through is signed as the user.

### Server-rendered UI pattern

The `*UI.js` modules (`FileMgrUI`, `MailUI`, `gjexUI`) are server-side classes that build HTML strings. The `*JS.js` files (`borgHUIboot.js`, `borgHUIFileSysJS.js`, `borgHUIMailSysJS.js`, `borgHUIgjexJS.js`) and `borgHUIchatSoc.js` are **browser-side scripts**, not Node modules. The conduit reads them with `fs.readFileSync`, prepends `var` declarations for injected values (for example, `startBorgBrowser`, `doRenderGjexSys` and `doRenderMailSys`), and returns `{html, js, jsID}` JSON, which the boot script evaluates in the page. Browser-side files must not `require` anything, and the globals they use come from that injected header.

### Storage subsystems

- `borgHUIstreamMgr.js` (DStream) and `borgHUImemoryMgr.js` (MStream) are near-duplicate classes. They shard files and memories across `shardTreeCell` nodes. Both set `NODE_TLS_REJECT_UNAUTHORIZED=0` because the cells use self-signed TLS. A fix in one usually needs to be made in the other as well.
- `borgHUIptreeAPI.js` talks to the payment tree. Amounts are strings with 9 decimal places (`formatAmount`).
- File versioning: `borgHUIDiff.js` computes a unified diff for text, or a stub for binary content, and the result is stored as a `BorgFileDiff` memory. The `doUpdateFileVersion`, `doGetFileLineage` and `doRestoreFileVersion` methods in the conduit walk the lineage (`computeLineageID`).
- Mail: `borgHUImailCrypto.js` seals and opens envelopes end to end (the mail cell never holds a key). It is pure and has its own test.

### Runtime directories

`keys/` (wallet and portal list), `uploads/` and `downloads/` (temporary transfer files) and `memories/` (shard cache) are written at runtime. Never commit wallet key files.
