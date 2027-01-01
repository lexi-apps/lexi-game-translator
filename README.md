<div align="center">

<img src="assets/lexi_mark.png" alt="Lexi™ logo" width="100">

# Lexi Game Translator™

**One translator across Windows, Linux / Steam Deck (Beta) & Android ARM64 APK. 18 PC engines. 5-engine on-device APK patcher. Universal Live Screen OCR. Save Editor. Smart Patch `.lexipatch`. Offline Image Studio. Local Whisper Subtitles. 13 UI languages — Free Basic forever.**

<img src="assets/cards/lexi-hero.jpg" alt="Lexi Game Translator™: your games, in your language, on Windows, Linux / Steam Deck and Android" width="100%">

[![Basic Plan](https://img.shields.io/badge/Basic-Free%20Forever-success)](https://lexiapps.dev/download/)
[![Latest release](https://img.shields.io/github/v/release/lexi-apps/lexi-game-translator)](https://github.com/lexi-apps/lexi-game-translator/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/lexi-apps/lexi-game-translator/total)](https://github.com/lexi-apps/lexi-game-translator/releases)
![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11%20%7C%20Linux%20%2F%20Steam%20Deck%20(Beta)%20%7C%20Android%20ARM64-0078D6)
[![Store](https://img.shields.io/badge/Store-lexiapps.dev%2Fstore-ff5a26)](https://lexiapps.dev/store/)
[![itch.io](https://img.shields.io/badge/itch.io-Lexi%20Apps™-FA5C5C?logo=itch.io&logoColor=white)](https://lexiapps.itch.io/lexi-game-translator)
[![Patreon](https://img.shields.io/badge/Patreon-Pro%20Monthly-F96854?logo=patreon&logoColor=white)](https://www.patreon.com/cw/LexiApps)
[![Discord](https://img.shields.io/badge/Discord-Join%20Community-5865F2?logo=discord&logoColor=white)](https://discord.gg/HN9eWThUn2)
[![Telegram](https://img.shields.io/badge/Telegram-Join%20Channel-26A5E4?logo=telegram&logoColor=white)](https://t.me/lexi_apps)
[![Website](https://img.shields.io/badge/Website-lexiapps.dev-ff5a36)](https://lexiapps.dev/lexi-game-translator/)

### [Download Lexi Game Translator™ (Windows · Linux / Steam Deck Beta · Android APK)](https://lexiapps.dev/download/)
*[GitHub Releases](https://github.com/lexi-apps/lexi-game-translator/releases/latest) · [Windows Setup](https://downloads.lexiapps.dev/Lexi-Game-Translator-Setup-latest.exe) · [Linux AppImage](https://downloads.lexiapps.dev/Lexi-Game-Translator-latest-x86_64.AppImage) · [Linux .tar.gz](https://downloads.lexiapps.dev/Lexi-Game-Translator-latest-linux-x86_64.tar.gz) · [Android ARM64 APK](https://downloads.lexiapps.dev/Lexi-Game-Translator-latest.apk)*
*[Website](https://lexiapps.dev/lexi-game-translator/) · [Steam Deck Guide](https://lexiapps.dev/steam-deck-game-translation-guide/) · [Store](https://lexiapps.dev/store/) · [itch.io](https://lexiapps.itch.io/lexi-game-translator) · [Discord](https://discord.gg/HN9eWThUn2) · [Telegram](https://t.me/lexi_apps)*

</div>

---

**Lexi Game Translator™** is a local-first translation toolkit for **Windows 10/11**, **Linux / Steam Deck (Beta)**, and **Android (`arm64-v8a`)**. Desktop and Linux feature the **Desktop UI v2 (Svelte 5)** interface and handle **18 game engines** with Autopilot bridges, automatic font patching, SHA-256 backups, **Smart Patch (`.lexipatch`)**, built-in **Save Editor** (including Steam/Proton `compatdata`), **Image Studio**, **local Whisper subtitles**, and **Android/JoiPlay & Steam Deck/Proton Ready Packs**. On Android, no PC or root is required: choose between permanent offline APK repacking for 5 engines or Universal Live Screen OCR over any game.

**Lexi Basic is free forever:** no login or daily cap required. Basic includes all 18 game engines on Windows and Linux (5-engine APK patch + Universal Live Screen OCR on Android), Smart Patch `.lexipatch` safe 1-click install/uninstall, unlimited free machine translation, offline CPU **MTranServer**, **Free Standard AI** with your own API key (encrypted local vault) or local models (`Ollama`, `LM Studio`, `llama.cpp`), spoiler-free **VNDB character import**, Anti-Cheat Safety Shield (10 systems — blocks patching on online/protected titles), and a **10-line free Lexi AI preview**.

---

## Honest Platform Scope

| Platform | Status | What Works | Honest Boundaries |
|---|---|---|---|
| **Windows 10 / 11 (`x64`)** | **Full** | All **18 engines**, **Desktop UI v2 (Svelte 5)** (PySide6 + QtWebEngine, 60-FPS Safe Graphics, K02 Kitsune icon, 8 color worlds incl. `Noir / Kitsune`, 13-language desktop `Lexi™` mascot voices) + optional loopback `--web` mode, continuous DXGI **Live Screen OCR** overlay (PP-OCRv5/Multi-ROI/Yomitan/Anki), global `Alt+Shift+E` quick line fix, **Qt LaMa HD Image Studio**, Live TTS, Save Editor & Diff, RPGM `F10` Playtest Helper, local Whisper subtitles, JoiPlay/Steam Deck packer | Full desktop feature set |
| **Linux & Steam Deck (`x86_64`)** | **Beta** | Native **AppImage** & portable **`.tar.gz`** + `launch_lexi_gaming.sh` (no Wine needed), all **18 engines**, native POSIX ELF64 **Unreal Oodle (`.so`)** support, loopback-only `--web` mode (`127.0.0.1`, **Desktop UI v2 Svelte 5**), browser **HTML5 `<canvas>` Image Studio**, Proton `compatdata` Save Editor discovery, local Ollama/LM Studio/MTranServer, BYOK, Lexi AI, and single-frame RapidOCR-v4 | Continuous DXGI Live OCR, global `Alt+Shift+E`, and Qt LaMa HD Image Studio are **Windows-only** |
| **Android (`arm64-v8a`)** | **Official APK** | Direct official sideload APK (Android 8.0+, `targetSdk 35`, 16 KB page-size aligned; no PC, no root). **Path A:** offline APK repacking for **5 engines** (Ren'Py 7/8, RPG Maker MV, RPG Maker MZ, HTML/Twine, TyranoScript/TyranoBuilder). **Path B:** **Universal Live Screen OCR** overlay for any game (Unity, Unreal, Godot, EasyRPG, JP visual novels, online/anti-cheat). Dual-mirror **Ed25519 + SHA-256 + signing-certificate-verified** auto-updater, fail-closed Android Keystore & isolated `:checkout` process, K02 Kitsune icon, `Noir / Kitsune` (8 color worlds), 13 UI languages (full RTL Arabic), talking **Lexi™** mascot, Wi-Fi QR patch receiver | **Not on Google Play yet** (direct official sideload APK). Google ML Kit v2 performs **on-device offline OCR only** (not offline translation; screenshots stay on device). Online/anti-cheat games use **Live OCR only** (never patched). Full 18-engine offline file patching is on Windows & Linux |
| **macOS** | **Not supported** | — | Not currently supported |

---

## What you get

### Official Android ARM64 APK — No PC, No Root

Play games in your language right on Android (`8.0+`, `arm64-v8a`, direct official sideload APK — not on Google Play yet):

- **Path A — Permanent Offline APK Repacking (5 engines):** Ren'Py 7/8, RPG Maker MV, RPG Maker MZ, HTML/Twine, and TyranoScript/TyranoBuilder. Extracts only scripts and cover art, streams media aligned (`4B/16KB`), applies auto font/RTL patching, and signs locally on-device with official **Google `apksig`** (`v1+v2+v3`). Translated games play offline afterward.
- **Path B — Universal Live Screen OCR Overlay:** Works over Unity (Mono/IL2CPP), Unreal, Godot, EasyRPG, Japanese visual novels, and online/anti-cheat games without modifying game files. Powered by on-device **Google ML Kit Text Recognition v2** (`Auto / Latin / JA / KO / ZH` — **offline OCR only; screenshots stay on your phone**), with a click-through floating bubble, draggable ROI, `Scan Screen` batch choice/menu scanning, thermal guard, and optional Android TTS (`0.75x–1.50x`).
- **Flexible Translation Providers:** **`Free Fast Chain`** (free online MT), **Home PC LAN `Ollama`** (QR-paired local model running on your PC), **`BYOK`** (`OpenAI / Gemini / Claude / DeepSeek / OpenRouter` stored in fail-closed Android Keystore), and optional metered **Lexi AI** cloud translation (`10` lines free to preview).
- **New `K02` Kitsune Icon & `Noir / Kitsune` Theme:** Sharp obsidian Kitsune + platinum-white `L` + amber-orange crystal mark (adaptive mipmaps + Android 13+ Material You monochrome) alongside 8 color worlds (including `Game Color Auto` and high-contrast black-orange-white `Noir / Kitsune`).
- **Interactive Talking Mascot (`Lexi™`) & Tools:** Draggable companion with 18 animations voiced across 13 languages (mute/hide toggle), Wi-Fi QR patch receiver (`CameraX` + offline `ZXing`, SHA-256 verified), Line Editor + QA, Glossary/TM, CSV/`.zip` patches, SHA-256 backups, and Save Editor & Diff (Pro).
- **Verified In-App Updates & Isolated Checkout:** Dual-mirror (`downloads.lexiapps.dev` / GitHub) updater verifies **Ed25519 + SHA-256 + signing certificate** before installing, and in-app checkout runs in an isolated `:checkout` process.

### Now on Linux & Steam Deck (Beta) — Native Local Web Mode

Translate all 18 game engines natively on Linux and SteamOS — no Wine, no Proton wrapper, and no heavy QtWebEngine dependency.

<img src="assets/linux_steamdeck_banner_en.jpg" alt="Lexi Game Translator™ Beta on Linux and Steam Deck — native AppImage and portable tar.gz across 18 engines with no Wine needed" width="100%">

- **Two native 64-bit Linux packages (`x86_64`, `glibc 2.35+`):** Grab the single-file **[AppImage](https://downloads.lexiapps.dev/Lexi-Game-Translator-latest-x86_64.AppImage)** for Ubuntu 22.04+, Linux Mint 22+, SteamOS 3, Fedora, and Arch — or the **[portable `.tar.gz`](https://downloads.lexiapps.dev/Lexi-Game-Translator-latest-linux-x86_64.tar.gz)**, which includes the Steam Deck Gaming Mode launcher script (`launch_lexi_gaming.sh`).
- **Secure loopback-only `--web` mode (Desktop UI v2 — Svelte 5):** Binds strictly to `127.0.0.1` with a one-time session token, `HttpOnly` cookie, and CSRF protection — closed to LAN and opened straight in your system browser at native 60–240 Hz (also available on Windows via `--web`).
- **Full 18-engine translation, Linux Unreal Oodle (`.so`), browser Image Studio & Proton support:** Includes fast linear scanning, translation, QA checks, per-game isolated Line Editor, Glossary, Translation Memory, `.lexipatch` export/install, automatic SHA-256 backups, Save Editor (with automatic Steam/Proton `compatdata` save discovery), native POSIX ELF64 **Unreal Oodle (`.so`)** archive support, browser **HTML5 `<canvas>` Image Studio**, BYOK cloud AI (system Secret Service keyring with encrypted `ChaCha20-Poly1305` vault fallback), local `Ollama` / `LM Studio` / `MTranServer`, optional Lexi AI usage packs, single-frame RapidOCR-v4, and Ed25519 + SHA-256 verified updates.
- **Honest platform note (Beta):** Continuous DXGI Live Screen OCR overlay, global `Alt+Shift+E` quick line fix, and Qt desktop LaMa HD Image Studio remain **Windows-only**.

### Drop it. Click once. (Autopilot, Live Bridge & Modern Engine Support)

For Unity and Unreal games, Lexi Autopilot installs and wires runtime translation bridges and font patches automatically — while simpler engines like Ren'Py and RPG Maker stay clean with zero plugin clutter.

- **Unity (Mono, IL2CPP & Unity 6):** Includes a **Unity 6 IL2CPP** safe profile, automated runtime bridge + 1-click OS font setup, **Unity Localization CSV / `StringTable`** and **Yarn Spinner** dialogue handling, plus live texture discovery for Image Studio.
- **Unreal Engine 4 & 5:** UE4SS Autopilot & Live Bridge, **Oodle & Zstd `.pak`** extraction with a 1-click Oodle DLL picker on Windows and native POSIX ELF64 `.so` support on Linux/Steam Deck, a read-only **UE 5.0–5.6 IoStore (`.utoc`/`.ucas`)** `.locres`/`.po` reader with `.sig` signature detection, and automatic `.ufont` font patching (including CJK, Korean, and Arabic).
- **Godot 3 & Godot 4:** Pure-Python Godot 4 **`OptimizedTranslation`** reader, packed/embedded single-EXE `.pck` scanning, and a non-destructive, zero-`.pck` **`override.cfg`** runtime patcher.

<img src="assets/cards/lexi-engines.jpg" alt="18 supported game engines in one translator" width="100%">

### Three clicks to play

Drop the game folder, pick your target language and translation engine, watch live progress in the modular **Desktop UI v2 (Svelte 5)** workspace with zero-freeze async tools, and launch straight from your Game Shelf.

<img src="assets/cards/lexi-ready.jpg" alt="A finished translation on the Lexi main screen, ready to play" width="100%">

### Free Standard AI, Offline CPU, AI Studio v2 & Optional Cloud Translation Usage Packs

- **Free Standard AI & Encrypted API Key Vault (Basic):** Bring your own API key (**OpenAI**, **Gemini Direct**, **Claude**, **DeepSeek**, **Groq**, **Mistral**, **OpenRouter**, **Cerebras**, **OpenCode Go**) stored encrypted in **Windows Credential Manager**, Linux **Secret Service keyring (with `ChaCha20-Poly1305` fallback)**, or fail-closed **Android Keystore** — or run offline local models (**Ollama**, **LM Studio**, built-in `llama.cpp`) from a hardware-matched catalog with upfront cost estimates and strict spending caps.
- **Offline CPU `MTranServer` & Spoiler-Free VNDB Import (Basic):** Run fast local CPU neural translation via 1-click **MTranServer** setup, and import visual novel character names and genders directly from **VNDB** with spoilers hidden.
- **AI Studio v2, Quality Refiner & Batch API (Lexi Pro™):** Adds Character Relationship/Register & Tone Matrix, Context Bible, `50%` OpenAI/Gemini Batch API support, parallel dual-lane scene routing, automatic second-pass repair, the **Quality Refiner** (flagging Register Drift, Gender Mismatch, MT-Smell, and UI Budget Overflow), and Two-Stage `Draft -> Polish`.
- **Optional Cloud Translation Usage Packs (Pay-As-You-Go, No Monthly Subscription):** Skip API keys and local GPU setup. Test **10 lines free** on your own game inside Lexi™ first. These closed-loop packs are strictly for metered cloud translation inside **Lexi Game Translator™** (non-cash, non-transferable; redeem via usage key, view remaining usage units, and add a usage pack anytime):
  - **Rates:** **`Lexi AI Fast`:** `1` usage unit / `150` chars · **`Lexi AI Quality`:** `2` usage units / `150` chars · **TM / Glossary / cached lines:** `0` usage units.
  - **One-Time Packs:** Starter `50,000` (`$4.99`) · Popular `130,000` (`$9.99`) · Studio `300,000` (`$19.99`).
  - **Official Store (Whop MoR):** [lexiapps.dev/store/#credits](https://lexiapps.dev/store/#credits) · **Secondary PayPal (itch.io):** [Starter](https://lexiapps.itch.io/lexi-ai-credits-starter) ($9.99) · [Popular](https://lexiapps.itch.io/lexi-ai-credits-popular) ($14.99) · [Studio](https://lexiapps.itch.io/lexi-ai-credits-studio) ($24.99).

<img src="assets/cards/lexi-credits.jpg" alt="Lexi AI credit packs: Starter 50,000, Popular 130,000 and Studio 300,000, twice the credits for the same price" width="100%">

### Smart Patch (`.lexipatch`), Image Studio, Save Editor & Subtitles

- **18-Engine Smart Patch `.lexipatch` & Version Migrator:** Export and install clean single-file translation patches with locked SHA-256 original backups and mismatch checks (Basic); **Lexi Pro™** adds the 4-tier **Smart Version Migrator**.
- **Text that fits its box (Ren'Py):** Translated dialogue, speaker names and choices that overflow shrink inside the game and stay readable; text that already fits is left alone. Basic fits the first 40 overflowing texts per game, **Lexi Pro™** fits them all.
- **Live Screen OCR & Quick Line Fix:** **Windows desktop** provides a continuous DXGI transparent subtitle overlay (`Alt+Shift+T/C/R/L/O`, Win32 window-lock, Magpie scaling, loopback Yomitan + Anki export, optional PP-OCRv5/RapidOCR HD) and global **`Alt+Shift+E`** in-game quick line fix. **Linux** includes single-frame RapidOCR-v4. **Android** provides its own Universal Live Screen OCR overlay with on-device Google ML Kit v2.
- **Image Localization Studio:** Translate text inside menus, title screens, signs, in-game artwork, and Unity textures. **Windows desktop** includes full Qt **LaMa HD** background removal, batch mode, and BYOK Vision LLM (VLM) reading; **Linux / `--web` & Android** include the browser **HTML5 `<canvas>` Image Studio**.
- **Built-in Save Editor & Offline Single-Player Playtest Helper:** Edit saves safely with SHA-256 backups across Ren'Py 7/8, RPG Maker (all 7 generations), Twine, Godot, and GameMaker — with automatic **Steam/Proton `compatdata`** discovery on Linux & Steam Deck. **Lexi Pro™** adds **Save Diff**, Quick Save Templates, DB-named RPG Maker Inventory Catalog, and the offline single-player **RPG Maker `F10` Playtest & Accessibility Helper** (pure JS plugin for unpacked MV/MZ localization QA; reversible via SHA-256 `plugins.js` restore).
- **Local Whisper Subtitles & Team Tools:** Translate existing `.srt`/`.vtt` subtitles (Basic). **Lexi Pro™** unlocks local `whisper.cpp` (`large-v3-turbo`) + FFmpeg batch subtitling, Fuzzy TM, bulk Regex Find & Replace, `.xlsx`/`.po` export/import, 18-engine Term Consistency Scanner, JoiPlay & Steam Deck/Proton Ready Packs, and Wi-Fi LAN QR transfer.

### See what each choice does (Windows & Linux)

**Lexi Guide** works in **Ren'Py** and **RPG Maker MV/MZ** games: right below a choice you read what it changes (for example `Trust +2`), and **F10** shows the current values. In Ren'Py games it also tells you which choice opens a scene later on, marks the one it recommends, and lists the scenes you missed. One click adds it, one click removes it; your saves are not touched. Hints are read from the game's own code, so not every choice in every game shows one. In Ren'Py games the first 15 choice screens are free, the rest is part of **Lexi Pro™**.

### Real letters, not empty boxes

Automatic font patching adds compatible fonts for Turkish and European accented Latin, Cyrillic, Greek, Vietnamese, Arabic/Hebrew, Japanese, Korean, Chinese, Thai, and Hindi so text renders cleanly instead of empty boxes.

<img src="assets/cards/lexi-fonts.jpg" alt="Before and after automatic font patch showing Japanese and Korean letters instead of empty boxes" width="100%">

### Names stay names

Character names, speaker tags, choices, event/quest references, and formatting codes stay protected.

<img src="assets/cards/lexi-names.jpg" alt="Character name Rose preserved during translation instead of being translated as a flower" width="100%">

### 13 app languages — including native right-to-left Arabic

Translate into 30+ languages and use Lexi™ itself in **13 built-in interface languages**: English, Türkçe, العربية (full RTL), Русский, 中文, 日本語, Español, Português (Brasil), Deutsch, Français, 한국어, Polski, and Bahasa Indonesia.

<img src="assets/cards/lexi-languages.jpg" alt="The 13 interface languages of Lexi, including Arabic with a right-to-left layout" width="100%">

### 8 color worlds — including Noir / Kitsune & light themes

Switch between the high-contrast **`Noir / Kitsune`** theme (obsidian black, pearl-white rim, ember orange), `Game Color (Auto)`, 5 additional accent worlds, and desktop light themes (`Paper Light` & `Daylight Light`). Run quality checks, fix flagged lines with **Retranslate Problems**, use the per-game isolated **Compact Editor** with combined file/text search, import/export CSV (or `.xlsx`/`.po` in Pro), or share a `.lexipatch` / `.zip`.

<img src="assets/cards/lexi-editor.jpg" alt="The Lexi editor with flagged lines and the original text side by side" width="100%">

### Free to start. Safe by design.

Unlimited free machine translation, offline CPU MTranServer, Free Standard AI with encrypted local API key storage or local models, automatic SHA-256 backups before writing, Anti-Cheat Safety Shield (10 systems), and built-in translation memory so game updates only translate new or changed lines.

<img src="assets/cards/lexi-safe.jpg" alt="Free translation, automatic backups, translation memory, your own AI key, offline use and anti-cheat check" width="100%">

---

## Supported Game Engines (18 PC/Linux · 5 Offline APK Patch + Universal Live OCR on Android)

| Engine Family | Supported Versions / Formats | How Lexi™ Handles It |
|---|---|---|
| **Ren'Py** | `.rpy`, compiled `.rpyc`, `.rpa` archives (7 & 8) | Native `tl/<language>/` output, official menu translations, auto font patch, language switcher, Smart Patch `.lexipatch`, **Android APK patch**, launch check after translation (Windows/Linux) |
| **RPG Maker (Modern)** | RPG Maker MV, RPG Maker MZ (`package.nw`, EVB `.exe`, external loc/YAML) | Native JSON/JS extraction & write-back, 2-phase glossary, control-code & quest protection, auto word-wrap & font patch, **Android APK patch** |
| **RPG Maker (Classic)** | RPG Maker VX Ace, VX, XP, 2000 / 2003 | Native script/map/database extraction & write-back with SHA-256 backup (Windows/Linux) |
| **Unity** | Unity Mono, IL2CPP & **Unity 6 IL2CPP** | Autopilot & Live Bridge (BepInEx runtime bridge + 1-click OS font), Localization CSV/`StringTable`, Yarn Spinner, live textures (Win/Linux); **Android Live OCR** |
| **Unreal Engine** | Unreal Engine 4 & Unreal Engine 5 (`5.0–5.6` IoStore) | UE4SS Autopilot, Oodle & Zstd `.pak` + DLL picker (Win) & native `.so` support (Linux/Steam Deck), read-only IoStore `.utoc`/`.ucas` `.locres`/`.po` reader, `.sig` check, `.ufont` patch (Win/Linux); **Android Live OCR** |
| **Godot** | Godot 3 & Godot 4 | Pure-Python `OptimizedTranslation` reader, packed/embedded `.pck` scanning, non-destructive `override.cfg` patcher (Win/Linux); **Android Live OCR** |
| **Visual Novel & Scripting** | TyranoScript / TyranoBuilder, WOLF RPG Editor, KiriKiri / KAG, QSP | Native script & scenario extraction, auto word-wrap, tag/command preservation; **TyranoScript Android APK patch** |
| **Web, Indie & Tactical** | HTML / Twine (SugarCube & Harlowe), GameMaker, SRPG Studio | Native HTML/data/JSON scanning, markup preservation, JoiPlay preflight; **HTML/Twine Android APK patch** |

---

## Plans & Payment Channels

| Plan | Price | Summary | Official Purchase Channels |
|---|---|---|---|
| **Lexi Basic** | **Free forever** | All **18 engines** on Windows & Linux (**5-engine APK patch + Universal Live Screen OCR** on Android), free MT, local `Ollama` / `LM Studio` / `llama.cpp` / `MTranServer`, BYOK, auto font patching, SHA-256 backups, Anti-Cheat Safety Shield, Save Editor, and a **10-line free Lexi AI preview**. | Free download at [lexiapps.dev/download/](https://lexiapps.dev/download/) |
| **Lexi Pro™ (10-year license)** | **$39.99 one-time** · $49.99 with `600,000` credits · $59.99 with `1,000,000` credits | Everything in Basic + **`300,000` Lexi AI credits, once**, `20%` more from every credit pack, full Lexi Guide, Ren'Py text fitting for every overflowing text, AI Studio v2, `50%` Batch API, Quality Refiner, Smart Version Migrator, Crash Detective, Live TTS, `Alt+Shift+E` (Win), Continuous Live OCR Pro (Win), LaMa HD Image Studio (Win), Save Diff, RPGM `F10` Playtest Helper, local Whisper subtitles, Fuzzy TM, `.xlsx`/`.po`, Term Consistency Scanner, JoiPlay & Steam Deck packs. **1 device = 1 license (Windows, Linux / Steam Deck Beta, OR Android).** | **Primary (Whop MoR):** [lexiapps.dev/store/#pro](https://lexiapps.dev/store/#pro)<br>**Secondary PayPal:** [itch.io](https://lexiapps.itch.io/lexi-pro-lifetime) ($44.99) · [Patreon](https://www.patreon.com/LexiApps/posts/lexi-pro-one-176639487) |
| **Lexi Pro™ (Monthly)** | **$6 / mo** | Same Pro feature set with monthly flexibility (cancel anytime; Basic stays free forever; includes **30,000** Lexi AI credits every month). **1 device = 1 license (Windows, Linux / Steam Deck Beta, OR Android).** | **Primary (Whop MoR):** [lexiapps.dev/store/#pro](https://lexiapps.dev/store/#pro)<br>**Secondary PayPal:** [Patreon](https://www.patreon.com/cw/LexiApps) |
| **Lexi Pro™ (3 or 6 months)** | **$14.99 / $24.99 one-time** *(does not renew)* | Same Pro feature set + **`150,000` / `300,000`** Lexi AI credits at once. **1 device = 1 license (Windows, Linux / Steam Deck Beta, OR Android).** | [lexiapps.dev/store/#pro](https://lexiapps.dev/store/#pro) |
| **Cloud Translation Usage Packs** *(Optional)* | **Pay-as-you-go** *(no monthly subscription)* | Closed-loop metered cloud translation inside Lexi Game Translator™ (`Fast`: **1 unit / 150 chars**, `Quality`: **2 units / 150 chars**, TM/Glossary: **0 units**). Test **10 lines free** first. Packs: Starter `50,000` (`$4.99`) · Popular `130,000` (`$9.99`) · Studio `300,000` (`$19.99`). | **Primary (Whop MoR):** [lexiapps.dev/store/#credits](https://lexiapps.dev/store/#credits)<br>**Secondary PayPal:** [Starter](https://lexiapps.itch.io/lexi-ai-credits-starter) ($9.99) · [Popular](https://lexiapps.itch.io/lexi-ai-credits-popular) ($14.99) · [Studio](https://lexiapps.itch.io/lexi-ai-credits-studio) ($24.99) |

- **3-Day Free Pro Trial:** Start an optional in-app 3-day Lexi Pro™ trial with **no card required**.
- **Authorized Merchant of Record (Whop):** Primary checkout at [lexiapps.dev/store/](https://lexiapps.dev/store/) supports Card, Apple Pay, Google Pay, Crypto, and local payment methods with instant key delivery at [`lexiapps.dev/store/thanks/`](https://lexiapps.dev/store/thanks/) (receipt lookup via `#recover`).
- **No Lock-In:** When a trial or monthly plan ends, Basic keeps working with all 18 desktop/Linux engines (5-engine APK patch + Live OCR on Android), free MT, MTranServer, and BYOK/local AI.

---

## Getting Started

### Windows (10 / 11, 64-bit)
1. **Download:** Grab the Windows installer from [lexiapps.dev/download/](https://lexiapps.dev/download/), [GitHub Releases](https://github.com/lexi-apps/lexi-game-translator/releases/latest), or the [Direct R2 Mirror](https://downloads.lexiapps.dev/Lexi-Game-Translator-Setup-latest.exe). Existing compatible installs auto-patch via a small delta update.
2. **Install & Translate:** Run the per-user installer (no admin required), drop a game folder, choose your target language and translation engine, and press **Translate**.

### Linux & Steam Deck (Beta — `x86_64`)
1. **Download:** Grab the **[AppImage](https://downloads.lexiapps.dev/Lexi-Game-Translator-latest-x86_64.AppImage)** or **[portable `.tar.gz`](https://downloads.lexiapps.dev/Lexi-Game-Translator-latest-linux-x86_64.tar.gz)**.
2. **Launch:**
   - **AppImage:** `chmod +x Lexi-Game-Translator-*.AppImage && ./Lexi-Game-Translator-*.AppImage`.
   - **Portable `.tar.gz` / Steam Deck Gaming Mode:** Extract and run `./lexi-game-translator.sh` (or `./launch_lexi_gaming.sh` for Steam Deck Gaming Mode).
3. **Translate in your browser:** Opens a secure loopback-only `127.0.0.1` session in your browser (Desktop UI v2 — Svelte 5).

### Android (`arm64-v8a`, Android 8.0+)
1. **Download:** Grab the official sideload APK (`targetSdk 35`, 16 KB aligned — not on Google Play yet) from [lexiapps.dev/download/](https://lexiapps.dev/download/) or the [Direct R2 Mirror](https://downloads.lexiapps.dev/Lexi-Game-Translator-latest.apk).
2. **Install & Choose a Path:** Allow browser installs once, open the **K02 Kitsune** icon, then either permanently repack a supported 5-engine game APK or turn on **Universal Live Screen OCR** over any game (on-device Google ML Kit v2 OCR; online/anti-cheat games use Live OCR only).

---

## Privacy & Security

- **Local-first data:** Settings, Game Shelf, translation memory, glossaries, `.lexipatch` files, and SHA-256 backups stay on your device.
- **Encrypted local key storage:** BYOK API keys and usage keys are stored via **Windows Credential Manager**, Linux **Secret Service keyring (`ChaCha20-Poly1305` fallback)**, or fail-closed **Android Keystore** — never written in plain text.
- **Loopback-only local servers:** `--web` mode and the Yomitan bridge listen strictly on `127.0.0.1` (session token + `HttpOnly` cookie + CSRF; closed to LAN).
- **On-device Android OCR:** Google ML Kit Text Recognition v2 reads game screen text directly on your phone; screenshots never leave your device.
- **Verified updates:** Windows, Linux, and Android updates are verified with **Ed25519 + SHA-256** (plus signing certificate matching on Android) across dual mirrors (`downloads.lexiapps.dev` / GitHub).
- **Windows SmartScreen note:** Because Windows releases are not code-signed yet, SmartScreen may prompt on first run. Always verify SHA-256 checksums (`SHA256SUMS.txt` & `.sig`) and download exclusively from [GitHub Releases](https://github.com/lexi-apps/lexi-game-translator/releases) or `downloads.lexiapps.dev`.

---

## Support, Policies & More from Lexi Apps™

- **Official Support:** **`hello@lexiapps.dev`** *(response within 2 business days)*
- **Legal:** [Terms](https://lexiapps.dev/lexi-game-translator/terms) · [Privacy](https://lexiapps.dev/lexi-game-translator/privacy)
- **Community & Bug Reports:** In-app **About → Report a problem** · [GitHub Issues](https://github.com/lexi-apps/lexi-game-translator/issues) · [Discord](https://discord.gg/HN9eWThUn2) · [Telegram](https://t.me/lexi_apps) · [YouTube](https://www.youtube.com/@Lexiapps)
- **Other Lexi Apps™ Tools:**
  - **[LexiDictate](https://lexiapps.dev/lexi-dictate/)** ([GitHub](https://github.com/lexi-apps/lexi-dictate)): Fast system-wide voice dictation and on-screen selection translation for Windows.
  - **[LexiFlow Studio](https://github.com/lexi-apps/LexiFlowStudio)**: Local desktop creative workflow workspace with FFmpeg stitching and subtitle tools.

---

## License

Lexi Game Translator™ is closed-source software. This repository hosts official releases, banners, and documentation.

---

<details>
<summary>🇹🇷 Türkçe Özet</summary>

### Lexi Game Translator™

**Lexi Game Translator™**, **Windows 10/11 (`x64`)**, **Linux / Steam Deck (Beta, `x86_64`)** ve **Android (`arm64-v8a`)** üzerinde çalışan yerel öncelikli bir oyun çeviri aracıdır.

- **Windows 10/11 (Tam Sürüm):** 18 oyun motoru, yeni **Masaüstü Ara Yüz v2 (Svelte 5)** (60 FPS Güvenli Grafik Kipi, **K02 Kitsune** simgesi, **`Noir / Kitsune`** dâhil 8 renk dünyası ve masaüstüne özel 13 dilli `Lexi™` maskot sesleri), isteğe bağlı yerel `--web` modu, sürekli DXGI Canlı Ekran OCR, `Alt+Shift+E` hızlı satır düzeltme, **Qt LaMa HD** Görsel Stüdyo, Live TTS, Kayıt Düzenleyici ve Fark (Save Diff), çevrim dışı tek oyunculu **RPGM `F10` Playtest Yardımcısı**, yerel Whisper altyazı ve JoiPlay/Steam Deck paketleyici (hızlı otomatik yama).
- **Linux ve Steam Deck (Beta):** Wine gerektirmeyen yerel **`AppImage`** ve taşınabilir **`.tar.gz`** + `launch_lexi_gaming.sh`; 18 oyun motoru, yerel POSIX ELF64 **Unreal Oodle (`.so`)** desteği, yalnızca `127.0.0.1`'e açık güvenli `--web` modu (**Masaüstü Ara Yüz v2**), tarayıcı içi **HTML5 `<canvas>` Görsel Stüdyo**, Steam/Proton `compatdata` keşfi ve tek kare RapidOCR-v4. *(Sürekli DXGI Canlı OCR, `Alt+Shift+E` ve Qt LaMa HD yalnızca Windows'tadır.)*
- **Android (`arm64-v8a`, Android 8.0+):** Resmî doğrudan sideload APK (`targetSdk 35`, 16 KB hizalı; **henüz Google Play'de değildir** — PC veya root gerekmez). **Yol A:** 5 motorda çevrim dışı kalıcı APK yeniden paketleme (`Ren'Py 7/8`, `RPG Maker MV/MZ`, `HTML/Twine`, `TyranoScript/TyranoBuilder`). **Yol B:** Her oyun için Evrensel Canlı Ekran OCR (cihaz içi **Google ML Kit v2 yalnızca OCR** yapar; ekran görüntüleri telefon dışına çıkmaz; çevrim içi/anti-cheat oyunlar yalnızca Canlı OCR ile okunur). Yeni K02 simge, 8 renk dünyası (`Noir / Kitsune` dâhil), 13 ara yüz dili (RTL Arapça dâhil), konuşan `Lexi™` maskot, Wi-Fi QR yama alıcısı, yalıtılmış `:checkout` ödeme süreci ve çift aynalı Ed25519 + SHA-256 + sertifika doğrulamalı güncelleyici.
- **macOS:** Henüz desteklenmemektedir.
- **Lexi Rehber (Windows ve Linux):** **Ren'Py** ve **RPG Maker MV/MZ** oyunlarında seçeneğin hemen altında neyi değiştirdiği yazar, **F10** değerleri gösterir; Ren'Py'de ileride açılan ve kaçırdığınız sahneler de görünür. İpuçları oyunun kodundan okunur, her seçenekte çıkmayabilir. Ren'Py oyunlarında ilk 15 seçim ekranı ücretsizdir, gerisi **Lexi Pro™** ile gelir.
- **Kutusuna sığan yazı (Ren'Py):** Taşan diyalog, konuşan adı ve seçenekler oyunda okunur kalacak kadar küçülür; sığan yazıya dokunulmaz. Basic'te oyun başına ilk 40 yazı, **Lexi Pro™** ile hepsi.
- **Fiyatlandırma:** **Basic süresiz ücretsizdir.** İsteğe bağlı **Lexi Pro™** uygulama içi kartsız 3 gün ücretsiz denenebilir; tek ödemeli 10 yıllık lisans **`$39.99`** (**bir kez `300.000` Lexi AI kredisi**; `$49.99` ile `600.000`, `$59.99` ile `1.000.000`), 6 ay **`$24.99`** (`300.000` kredi) ve 3 ay **`$14.99`** (`150.000` kredi) tek ödemedir, yenilenmez; Aylık **`$6/ay`** (**her ay `30.000` kredi**). **1 cihaz = 1 lisans — Windows, Linux/Steam Deck Beta VEYA Android.** İsteğe bağlı **Bulut Çeviri Kullanım Paketleri** (aylık abonelik yok, kullandıkça öde): Starter `50.000` (`$4.99`), Popular `130.000` (`$9.99`), Studio `300.000` (`$19.99`); Fast `1` birim / 150 karakter, Quality `2` birim / 150 karakter, TM/Sözlük `0` birim, `10` satır ücretsiz önizleme. Birincil mağaza: **Whop MoR** ([lexiapps.dev/store/](https://lexiapps.dev/store/)) · İkincil PayPal: [itch.io](https://lexiapps.itch.io/lexi-pro-lifetime) (10 yıllık lisans orada `$44.99`) & [Patreon](https://www.patreon.com/cw/LexiApps). İletişim: **`hello@lexiapps.dev`**.

</details>
