<p align="center">
  <img src="./hamza-labs-crest.png" alt="Hamza Labs" width="220" />
</p>

# Hamza Labs

**Privacy-first tools and developer utilities.**

We build open-source software focused on secure communication, developer productivity, and system diagnostics.

🌐 [hamzalabs.dev](https://hamzalabs.dev)

---

## Open Source Projects

### [Zajel](https://github.com/Hamza-Labs-Core/zajel)
**Private peer-to-peer encrypted messaging** — named after the Arabic word for "carrier pigeon."

Zajel enables secure communication between devices without trusting a central server. Messages are end-to-end encrypted with X25519 key exchange and ChaCha20-Poly1305, and the signaling server never sees message content.

- Local network auto-discovery via mDNS — no internet required
- Cross-network connections via WebRTC with QR code pairing
- File transfer support
- Cross-platform: Android, iOS, Windows, Linux, macOS
- Built with Flutter, Cloudflare Workers, and TypeScript

### [LogViewer](https://github.com/Hamza-Labs-Core/LogViewer)
**macOS log viewer and system restart analyzer** built with SwiftUI.

A native tool for browsing system logs, streaming live output, and diagnosing kernel panics on macOS.

- Browse app logs, system logs, and live log streams
- Analyze kernel panics and correlate crashes
- Filter by level, time range, process, or full-text search
- Export in plain text, JSON, or CSV
- Requires macOS 14.0+

### [Global-Context](https://github.com/Hamza-Labs-Core/Global-Context)
**Event-sourced context store for Claude Code sessions.**

Captures every hook event as immutable JSON and provides projection-based queries for context recovery across sessions.

- Append-only event store with CQRS architecture
- Per-project isolation and per-session event streams
- Five projection types for flexible context retrieval
- Progressive summarization for large sessions
- Zero external dependencies

---

## Tech Stack

`Flutter` `Swift` `TypeScript` `Dart` `Python` `Cloudflare Workers` `Node.js`

## Get Involved

All our public repositories welcome contributions. Check the individual repos for setup instructions and contribution guidelines.
