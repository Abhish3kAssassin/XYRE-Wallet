# XYRE Wallet

**Your Keys. Your XRP. Your Freedom.**


## Overview

XYRE is a self-custodial, cross-platform digital wallet built on the
XRP Ledger (XRPL), designed to make decentralised payments simple,
secure and accessible to everyday users.

XYRE operates without a centralised user database, authentication
server or third-party custodian. Users retain control of their
private keys and digital assets.

## Features

- XRP Ledger Mainnet integration.
- Self-custodial, local-first architecture.
- AES-256-GCM encrypted wallet storage.
- Password and compatible biometric/passkey authentication.
- Send and receive XRP with QR codes.
- Local contacts and payment nicknames.
- Shareable payment requests and digital receipts.
- Multi-currency balance estimates.
- Automatic wallet locking.
- Encrypted backup and recovery.
- Transaction history and payment alerts.
- Watch-only wallet mode.
- Cross-platform PWA support.
- Public HTTPS deployment through ngrok.

## Technology Stack

- React & JavaScript
- Vite
- XRP Ledger (xrpl.js)
- Web Crypto API
- WebAuthn PRF
- IndexedDB
- Node.js
- Progressive Web App (PWA)
- ngrok

## Architecture

```mermaid
flowchart TD
    A[XYRE Wallet] --> B[Local Authentication]
    B --> C[Encrypted Local Vault]
    C --> D[Local Transaction Signing]
    D --> E[XRP Ledger Mainnet]
    E --> A
```

Private keys remain on the user's device.
No centralised wallet database is required.

## Installation

Requirements: Node.js and npm.

```bash
npm install --include=optional
npm run start
```

Open `http://localhost:5173` in your browser.

### Web Deployment

Install ngrok and configure your authentication token:

```bash
ngrok config add-authtoken YOUR_TOKEN
npm run web
```

Dedicated launchers are included for Windows, macOS and Linux.

### Production Build

```bash
npm run build
```

### Testing

```bash
npm test
```

## Roadmap

- [x] XRP Mainnet integration
- [x] Encrypted self-custodial wallet
- [x] Password and passkey authentication
- [x] Consumer-friendly payments
- [x] Cross-platform web deployment
- [ ] Decentralised payment identities
- [ ] Native Android and iOS applications
- [ ] Hardware wallet integration
- [ ] Multi-signature support
- [ ] Independent security audit

## Security & Disclaimer

XYRE operates exclusively on XRP Ledger Mainnet.

This project is under active development and has not undergone
an independent security audit. Users are responsible for
protecting their recovery credentials and verifying transactions.

Avoid storing significant funds until production verification
and security auditing are complete.

XYRE is an independent project and is not affiliated with Ripple.

## Developer

**Abhishek Rahang** — Founder & Developer of XYRE Wallet.

---

> The simplicity of digital banking.
> The independence of blockchain.
> The freedom of self-custody.
