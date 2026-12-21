# Friend — AI for Everyone

> **Your Cross-Platform Personal AI Assistant** — Created and developed by **Pranab Mukherjee**  
> **Web App (No Install):** [friend-web.netlify.app](https://friend-web.netlify.app) · **Downloads:** [Latest Release (`releases/latest`)](https://github.com/Pranab-dev/friend-ai/releases/latest) · **Support:** `friend.supportmail@gmail.com`

Friend started as a learning experiment in **MIT App Inventor** (`v1.01–v1.08`) and evolved into **Friend v2**—a full-stack, cross-platform AI assistant built with Python/FastAPI, PostgreSQL, multi-provider AI failover, and a unified Flutter client for Web, Android, Windows, macOS, Linux, and iOS.

*(Friend v2's source code is maintained in a private repository; this public repository hosts official multi-platform releases, checksums, and the Friend v1 archive.)*

---

## 📥 Download Friend v2

Grab the latest installers and `SHA256SUMS.txt` from **[GitHub Releases (Latest)](https://github.com/Pranab-dev/friend-ai/releases/latest)**:

| Platform | Package | Install / Run Notes |
| :--- | :--- | :--- |
| **Web (Recommended / Instant)** | [friend-web.netlify.app](https://friend-web.netlify.app) | Works in any modern browser with zero installation. On iPhone/iPad, open in Safari → **Share → Add to Home Screen**. |
| **Android** | `Friend-*-android.apk` | Sideload APK; permanently signed for in-place future updates. |
| **Windows (x64)** | `Friend-*-windows-x64-setup.exe` | Standard Inno Setup installer; updates in-place cleanly. |
| **macOS** | `Friend-*-macos.dmg` | Drag `Friend.app` to `/Applications` (see Gatekeeper note below). |
| **Linux (x86_64)** | `Friend-*-linux-x86_64.AppImage` | Portable AppImage (see permissions & mic deps below). |
| **iOS (Trial)** | `Friend-*-ios-trial-unsigned.ipa` | Unsigned sideload trial build (not on the App Store; see iOS notes below). 

## 📸 Screenshots (Friend v2)

| Main Chat | Settings (First half) |
| :---: | :---: |
| <img src="screenshots/v2-chat.png" alt="Friend v2 Main Chat" width="260" /> | <img src="screenshots/v2-settings.png" alt="Friend v2 Settings" width="260" /> |

### v1 Screenshots

| Main Chat | About Screen |
| :---: | :---: |
| <img src="screenshots/chat.jpg" alt="Friend v1 Main Chat" width="220" /> | <img src="screenshots/about.jpg" alt="Friend v1 About Screen" width="220" /> |

## ⚠️ Important Platform & Security Warnings (Read Before Installing)

Friend is an independent student-built project and **does not use paid Apple/Microsoft code-signing certificates or app store distribution yet**. Because of this, your operating system will show standard "unknown publisher" or sideload prompts. You can verify every download's integrity against **`SHA256SUMS.txt`** on the release page.

### iOS (`ios-trial-unsigned.ipa`)
- **Why Direct Tap-to-Install Fails:** This trial IPA is unsigned (no paid Apple Developer certificate), so iOS blocks installing it directly from Safari or the Files app.
- **How to Sideload:**
  1. Download `Friend-*-ios-trial-unsigned.ipa` from GitHub Releases.
  2. Sideload it with **Sideloadly** (Windows/macOS), **AltStore**, or **SideStore** using an Apple ID.
  3. On iPhone, enable **Settings → Privacy & Security → Developer Mode** (reboot if prompted), then trust the profile under **Settings → General → VPN & Device Management**.
- **7-Day Lease & Limitations:** Free Apple ID sideloads expire every **7 days** and require re-signing. Background audio, push/local notifications, and iOS system integrations are experimental in trial builds—for zero-maintenance use, prefer the Safari PWA (`Add to Home Screen`).

### Windows (`windows-x64-setup.exe`)
- **Microsoft Defender SmartScreen:** You may see *"Windows protected your PC."* Click **More info** → **Run anyway**.
- **In-Place Updates:** Future installers overwrite the existing installation automatically without duplicating the app. *(If you installed an early pre-release test build prior to `v2.0.0`, uninstall that older entry once from **Settings → Apps**.)*

### Android (`android.apk`)
- **Unknown Sources / Play Protect:** Enable *"Install unknown apps"* for your browser or file manager if prompted. If Google Play Protect warns that the app is unrecognized, tap **More details → Install anyway**.
- **Microphone Permission:** Grant microphone access when prompted to use voice input.
- **Upgrading from Early Test APKs:** If you installed an early `v2.0.0` test APK before permanent release signing was enabled, uninstall it once before installing the latest APK. All subsequent updates install in-place without logging you out.

### macOS (`macos.dmg`)
- **Gatekeeper Warning:** Because the `.app` is ad-hoc signed (not Apple-notarized), macOS may block it or show *"cannot be opened / is damaged."* After dragging `Friend.app` into `/Applications`, run this once in Terminal:
  ```bash
  xattr -cr /Applications/Friend.app && open /Applications/Friend.app
  ```
- **Hardware Note:** Verify your Mac's CPU architecture if launching on older Intel Macs; macOS builds are currently generated on GitHub's `macos-latest` runners.

### Linux (`linux-x86_64.AppImage`)
- **Make Executable:**
  ```bash
  chmod +x Friend-*-linux-x86_64.AppImage
  ./Friend-*-linux-x86_64.AppImage
  ```
  *(If FUSE is missing on minimal distros, run with `--appimage-extract-and-run`.)*
- **Voice Input Dependencies:** Native Linux audio recording requires PulseAudio/PipeWire CLI tools and `ffmpeg`:
  ```bash
  sudo apt install pulseaudio-utils ffmpeg
  ```

---

## ✨ What Friend v2 Can Do

- **Multi-Provider AI with Automatic Failover:** Routes across Groq, Gemini, NVIDIA NIM, and OpenRouter with real-time SSE token streaming, plus **Stop Generation** and **Answer Now** controls.
- **Adaptive Response Modes:** Switch between **Auto**, **Productive**, **Friendly**, and **Deep Dive** depending on whether you want casual chat or step-by-step academic/technical help.
- **Universal Voice Input:** Cross-platform speech-to-text across Web, Android, Windows, macOS, Linux, and iOS powered by backend transcription (Groq Whisper with Gemini fallback).
- **Live Web Search & Public URL Reading:** Searches the live web and reads public websites and public GitHub repositories/files with clickable source domain pills.
- **Long-Term Memory & Silent Custom Instructions:** Remembers useful context automatically (manageable anytime in Settings with an *"Updated and saved memories"* badge) alongside private per-account Custom Instructions.
- **Accounts, Guest Mode & Notifications:** Username/email login with OTP verification, permanent OTP-verified **Account Deletion**, multi-conversation **Guest Mode** (7-day auto-expiry), and an in-app broadcast notification bell (email alerts opt-in, OFF by default).
- **In-App Support Tickets:** Two-way ticket threads in **Settings → Support** with deterministic message ordering and Gmail/IMAP bridge support.
- **Adaptive Cross-Platform UI:** 4-tier responsive layout (Mobile, Tablet, Laptop, Computer), Light/Dark/System themes, Markdown rendering with per-code-block copy buttons, message regeneration, style feedback, auto-titling on first message, randomized startup prompts, and desktop keyboard shortcuts (`F2`, `Enter` / `Shift+Enter`).

---

## 🛡️ Safety, Privacy & Honest Limitations

- **Rated "For Everyone" (PG-13 Protections):** Educational and school topics are welcome; harmful, abusive, or explicit content is moderated with in-chat boundaries, warning/suspension alerts, and an in-app appeal review flow. Self-harm or crisis prompts receive supportive **Tele-MANAS (`14416`)** helpline info with zero strikes.
- **Privacy & External Processing:** Built with a DPDP Act Privacy Notice, Terms of Use, and a privacy-isolated admin console (zero access to private chats, memories, or custom instructions). However, **Friend is not zero-knowledge**—text prompts and voice audio are processed on Friend's backend and external AI/speech providers to generate responses.
- **Current Limitations:**
  - Focuses on text and voice-to-text chat—**cannot** generate images, process arbitrary file uploads, or directly control your local device/OS.
  - Can read public web pages and public GitHub repos, but **cannot** access login-walled sites, private repos, paywalls, or local private networks.
  - Response speed and availability can vary with external AI provider uptime and rate limits.

---

## 🧰 Architecture Overview (v1 vs. v2)

| Layer | Friend v1 (MIT App Inventor) | Friend v2 (Current) |
| :--- | :--- | :--- |
| **Frontend** | MIT App Inventor (Android only) | Flutter (Web PWA, Android, Windows, macOS, Linux, iOS Trial) |
| **Backend** | Client-side visual blocks | Python, FastAPI, Uvicorn (Render) |
| **Database & Memory** | Local TinyDB | PostgreSQL (Neon), SQLAlchemy, Alembic + cloud AI memory |
| **AI & Voice** | Single Gemini API + local blocks | Multi-provider LLM failover + backend Whisper/Gemini STT + live web search |
| **Auth & Safety** | Single local device | Email/OTP auth, Argon2, guest sessions, 5-tier PG-13 moderation, DPDP notice |

---

## 🗺️ Planned

- File Support (Photos, Camera, Files)
- Live sessions with Friend
- Custom user profile pictures
- Google, Microsoft, and Apple OAuth sign-in options

---

## 📦 Archive: Friend v1 (MIT App Inventor)

Friend began as a lightweight Android companion built with MIT App Inventor while learning app development (`v1.01–v1.08`). It supported basic AI chat, local TinyDB persistence, text-to-speech, microphone input, and clear-chat controls.

<details>
<summary><strong>Expand Friend v1 Downloads (v1.01–v1.08 APKs) & Screenshots</strong></summary>

### v1 APK Archive
- **v1.08** *(Final v1 release)* — [Download FRIEND_AI.apk](https://github.com/Pranab-dev/friend-ai/releases/download/v1.08/FRIEND_AI.apk)
- **v1.07** — [Download FRIEND_AI.apk](https://github.com/Pranab-dev/friend-ai/releases/download/v1.07/FRIEND_AI.apk)
- **v1.06** — [Download FRIEND_AI.apk](https://github.com/Pranab-dev/friend-ai/releases/download/v1.06/FRIEND_AI.apk)
- **v1.05** — [Download FRIEND_AI.apk](https://github.com/Pranab-dev/friend-ai/releases/download/v1.05/FRIEND_AI.apk)
- **v1.04** — [Download Friend_Ai.apk](https://github.com/Pranab-dev/friend-ai/releases/download/v1.04/Friend_Ai.apk)
- **v1.03** — [Download Friend_Ai.apk](https://github.com/Pranab-dev/friend-ai/releases/download/v1.03/Friend_Ai.apk)
- **v1.02** — [Download Friend_Ai.apk](https://github.com/Pranab-dev/friend-ai/releases/download/v1.02/Friend_Ai.apk)
- **v1.01** — [Download Friend_Ai.apk](https://github.com/Pranab-dev/friend-ai/releases/download/v1.01/Friend_Ai.apk)

### v1 Screenshots

<p align="center">
  <img src="screenshots/chat.jpg" alt="Friend v1 Main Chat" width="38%" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="screenshots/about.jpg" alt="Friend v1 About Screen" width="38%" />
</p>

<p align="center">
  <sub><strong>Left:</strong> Main Chat Screen &nbsp;&nbsp;|&nbsp;&nbsp; <strong>Right:</strong> About Screen</sub>
</p>

</details>

---

## 📜 Changelog

See [`CHANGELOG.md`](CHANGELOG.md) for historical version notes and **[Releases](https://github.com/Pranab-dev/friend-ai/releases)** for Friend v2 release notes.
