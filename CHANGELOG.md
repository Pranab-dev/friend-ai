# Friend — Changelog

All notable changes to **Friend** are documented here.  
Friend v2 is a complete architectural rewrite of Friend v1 (MIT App Inventor).

---

## v2.0.0 — December 2026 (Full Rewrite & Multi-Platform Release)

### Added
- **Cross-Platform Flutter Client:** Native releases for **Android (APK)**, **Windows (x64 Installer)**, **macOS (DMG)**, **Linux (x86_64 AppImage)**, and **iOS (Trial Unsigned IPA)**, alongside the live **Web PWA** (`https://friend-web.netlify.app`).
- **iOS Trial Build & Sideload Guide:** Added automated `build-ios` GitHub Actions job producing `Friend-*-ios-trial-unsigned.ipa`, plus an in-app **Settings → Download App** sideload guide explaining unsigned install limits, 7-day free Apple ID refresh, and the Safari PWA fallback.
- **Automated CI/CD Releases:** GitHub Actions builds and publishes multi-platform binaries with `SHA256SUMS.txt` directly to `Pranab-dev/friend-ai/releases`.
- **Multi-Provider AI Routing & Streaming:** Backend routing across **Groq, Gemini, NVIDIA NIM, and OpenRouter** with automatic failover, real-time SSE token streaming, **Stop Generation**, and **Answer Now** controls.
- **Response Modes:** Switchable **Auto**, **Productive**, **Friendly**, and **Deep Dive** modes.
- **Universal Voice Input:** Cross-platform speech-to-text across Web, mobile, and desktop using PCM16 WAV capture routed to backend transcription (**Groq Whisper** with **Gemini** failover).
- **Live Web Search & Public URL Reader:** 3-tier live web search (Tavily / Brave) plus direct public website and public GitHub repository/file inspection with clickable source pills.
- **Cloud Memory & Custom Instructions:** Persistent PostgreSQL-backed long-term memory (auto-extracted with Settings management and an *"Updated and saved memories"* badge) plus private per-account silent Custom Instructions.
- **Accounts, Guest Mode & Notifications:** Username/email authentication with Argon2 hashing, refresh-token rotation, multi-provider OTP email delivery (Brevo, Mailjet, Gmail SMTP), OTP-verified permanent **Account Deletion**, multi-conversation **Guest Mode** (7-day auto-expiry), and an in-app broadcast notification bell (email alerts opt-in, OFF by default).
- **In-App Support Tickets:** Two-way support ticket threads with deterministic message ordering and Gmail/IMAP bridge support.
- **Adaptive UI & Chat Controls:** 4-tier responsive layout (Mobile, Tablet, Laptop, Computer), Light/Dark/System themes with adaptive logos, rich Markdown + syntax highlighting with per-code-block copy buttons, message regeneration, style feedback, auto-titling on first message, randomized startup prompts, and desktop shortcuts (`F2`, `Enter` / `Shift+Enter`).

### Security & Privacy
- **5-Tier PG-13 Safety Moderation:** Rated *"For Everyone"* with 13+ educational topic support, supportive **Tele-MANAS (`14416`)** crisis helpline replies (0 strikes), in-chat boundary responses, warning/suspension popups, and an in-app appeal review flow.
- **DPDP Act Compliance & Privacy-Isolated Admin Console:** Versioned Privacy Notice and Terms of Use consent, plus a 2FA-protected `/backend-admin` console with strict allowlists and zero access to private user chats, memories, or custom instructions.
- **In-Place Update Readiness:** Permanent Android release keystore (`com.pranabdev.friend`), fixed Windows Inno Setup `AppId`, and verified `ditto` + `codesign` macOS `.app` bundle packaging.

### Changed
- Migrated from MIT App Inventor client-side blocks and local `TinyDB` to **Python, FastAPI, PostgreSQL (Neon), SQLAlchemy, Alembic** (hosted on Render) and **Flutter** (Web hosted on Netlify).
- Replaced the 5-second `/backend-admin` auto-polling loop with a one-time **On Login** refresh and manual **Refresh** / **Sync Gmail Inbox** controls to reduce unnecessary Neon Postgres compute usage.
- Updated Friend's internal self-knowledge to accurately reflect v2 multi-platform availability, download links, and current limitations.

### Fixed
- Fixed support ticket thread ordering so all user replies display deterministically in `/backend-admin` alongside the original message.
- Fixed SSE terminal-event handling and native networking/microphone permissions across mobile and desktop builds.
- Fixed browser-only Web Speech API limitation so voice input works natively outside Chromium browsers.
- Fixed macOS `.app` bundle symlink/signature corruption during `.dmg` staging.

---

## Friend v1 Archive (MIT App Inventor)

### v1.08

#### Added
- Friend now has its own identity and instructions
- Error handling
- Request lock: if a request is already in progress, another cannot be sent until it finishes

#### Changed
- Friend now uses Gemini 3.5 Flash and has information up to January 2025

#### Fixed
- Messages getting cut off in `ListView`

#### Removed
- Removed Text-to-Speech (TTS) entirely from the app

### v1.07

#### Added
- Hint text in the input box
- `"Thinking..."` indicator while AI generates responses

#### Changed
- Major UI redesign
- Version information moved to the About screen

#### Removed
- Main screen logo

#### Fixed
- Minor bugs and UI issues

### v1.06

#### Added
- Empty input detection with Text-to-Speech warning
- Improved `ListView` scrolling behavior

#### Changed
- Reverted UI back to the original design
- Removed Text-to-Speech for normal AI replies

#### Experimental
- Attempted full-memory system implementation

#### Fixed
- `ListView` scrolling bugs

### v1.05

#### Added
- About App section

#### Changed
- Revamped UI design

#### Fixed
- Multiple bugs and stability issues

### v1.04

#### Changed
- Updated AI model to reduce unwanted code output in chats

#### Removed
- Code-Mode feature

#### Fixed
- Clear Chat button not functioning properly
- Major stability bugs

### v1.03

#### Added
- Greeting message on startup
- Chat memory using `TinyDB`
- Text-to-Speech support
- Clear Chat button
- Code-Mode feature

#### Changed
- Messages now displayed using `ListView` instead of Labels

#### Improved
- Chat persistence after app restart

### v1.02

#### Added
- Microphone input for improved chatting experience

#### Fixed
- Minor bugs

### v1.01

#### Initial Release
- Basic chat UI
- Default MIT App Inventor AI model
- Messages displayed using Labels
- Added `"You:"` and `"Friend:"` message identifiers
