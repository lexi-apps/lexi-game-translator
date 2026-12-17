<div align="center">

<img src="assets/lexi_mark.png" alt="Lexi logo" width="100">

# Lexi Game Translator™

**One translator. 18 game engines. Windows & Linux / Steam Deck (Beta). Smart Patch `.lexipatch`. Save Editor. Live Screen OCR. Offline Image Studio. Local Whisper Subtitles. Free Standard AI & offline CPU MTranServer included — no account and no sign-in.**

<img src="assets/cards/card-hero.png" alt="Lexi Game Translator supporting 18 game engines with automatic detection" width="100%">

[![Basic Plan](https://img.shields.io/badge/Basic-Free-success)](https://github.com/lexi-apps/lexi-game-translator/releases/latest)
[![Latest release](https://img.shields.io/github/v/release/lexi-apps/lexi-game-translator)](https://github.com/lexi-apps/lexi-game-translator/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/lexi-apps/lexi-game-translator/total)](https://github.com/lexi-apps/lexi-game-translator/releases)
![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11%20%7C%20Linux%20%2F%20Steam%20Deck%20(Beta)-0078D6)
[![Discord](https://img.shields.io/badge/Discord-Join%20Community-5865F2?logo=discord&logoColor=white)](https://discord.gg/HN9eWThUn2)
[![Telegram](https://img.shields.io/badge/Telegram-Join%20Channel-26A5E4?logo=telegram&logoColor=white)](https://t.me/lexi_apps)
[![itch.io](https://img.shields.io/badge/itch.io-Lexi%20Apps-FA5C5C?logo=itch.io&logoColor=white)](https://lexiapps.itch.io/lexi-game-translator)
[![Support on Patreon](https://img.shields.io/badge/Patreon-Support%20Lexi-F96854?logo=patreon&logoColor=white)](https://www.patreon.com/cw/LexiApps)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-Support-FFDD00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/lexiapps)
[![Website](https://img.shields.io/badge/Website-lexiapps.dev-ff5a36)](https://lexiapps.dev/lexi-game-translator/)

### [⬇️ Download Lexi for Windows & Linux / Steam Deck (Beta)](https://github.com/lexi-apps/lexi-game-translator/releases/latest)
*Windows 10/11 (64-bit) & Linux / Steam Deck (Beta) · [Windows Direct Mirror](https://downloads.lexiapps.dev/Lexi-Game-Translator-Setup-latest.exe) · [Linux AppImage](https://downloads.lexiapps.dev/Lexi-Game-Translator-latest-x86_64.AppImage) · [Linux .tar.gz](https://downloads.lexiapps.dev/Lexi-Game-Translator-latest-linux-x86_64.tar.gz)*
*[Website](https://lexiapps.dev/lexi-game-translator/) · [itch.io](https://lexiapps.itch.io/lexi-game-translator) · [Discord](https://discord.gg/HN9eWThUn2) · [Telegram](https://t.me/lexi_apps)*

</div>

---

**Lexi Game Translator™** is a local-first desktop app for **Windows** and **Linux / Steam Deck (Beta)** that translates games across **18 game engines** into your language — complete with **Smart Patch (`.lexipatch`)** sharing & installation, a built-in **Save Editor** (including Steam/Proton `compatdata` detection), **Live Screen OCR** transparent overlay with Yomitan/Anki support (Windows desktop), offline **Image & CG Translation Studio**, **local Whisper audio/video/ASMR subtitler**, and **Android/JoiPlay & Steam Deck/Proton Ready Packs**. Drop a game folder and Lexi detects the engine, prepares Autopilot bridges and font patches where needed, creates an automatic backup first, and translates dialogue, choices, and interface text cleanly.

**Lexi Basic is free forever:** no account, no sign-in, no daily limit, and no lock screen. Basic includes all 18 game engines, Smart Patch `.lexipatch` safe 1-click install/uninstall, unlimited free machine translation, offline CPU **MTranServer**, **Free Standard AI** with your own API key (saved in the Persistent Encrypted API Key Vault) or local models, spoiler-free **VNDB character import**, Clipboard Bridge, 0 MB Windows OCR (Scan Once) + Yomitan/Anki export, and Image Studio editing/preview/single fast save.

<p align="center"><img src="assets/lexi_demo.gif" alt="Lexi Game Translator showcase: 18 engines, Autopilot setup, live translation, and in-game result" width="820"></p>

---

## What you get

### Now on Linux & Steam Deck (Beta) — Native Local Web Mode

Translate all 18 game engines natively on Linux and SteamOS — no Wine, no Proton wrapper, and no heavy QtWebEngine dependency.

<img src="assets/linux_steamdeck_banner_en.jpg" alt="Lexi Game Translator Beta now on Linux and Steam Deck — translate 18 game engines natively with a single AppImage, no Wine needed" width="100%">

- **Two native 64-bit Linux packages (`x86_64`, glibc 2.35+):** Grab the single-file **[AppImage](https://downloads.lexiapps.dev/Lexi-Game-Translator-latest-x86_64.AppImage)** (~65 MB) for Ubuntu 22.04+, Linux Mint 21+, SteamOS 3+, Fedora, and Arch — or the **[portable `.tar.gz`](https://downloads.lexiapps.dev/Lexi-Game-Translator-latest-linux-x86_64.tar.gz)** (~68 MB), which also includes a 1-click Steam Deck Gaming Mode launcher script (`Add-to-Steam-Gaming-Mode.sh`).
- **Secure loopback-only `--web` mode:** Launches a local server bound strictly to `127.0.0.1` with a per-session secret token and opens right in your system browser (also available on Windows via `--web`).
- **Full 18-engine translation & Proton support:** Native scanning, translation, QA checks, Line Editor, Glossary, Translation Memory, `.lexipatch` export/install, automatic SHA-256 backups, Save Editor (with automatic Steam/Proton `compatdata` save discovery), BYOK cloud AI (via system Secret Service keyring with encrypted `ChaCha20-Poly1305` vault fallback), local `Ollama` / `LM Studio` / `MTranServer`, Lexi AI Credits, and Ed25519 + SHA-256 verified updates.
- **Honest platform note (Beta):** Windows desktop screen-capture overlays (continuous transparent Live Screen OCR overlay, global hotkeys, and Qt desktop Image Studio rendering) are Windows desktop features and are safely disabled in Linux `--web` mode.

### Drop it. Click once. (Autopilot, Live Bridge & Modern Engine Support)

For Unity and Unreal games, Lexi Autopilot installs and wires BepInEx/XUnity or UE4SS bridges and font patches automatically — while simpler engines like Ren'Py and RPG Maker keep a clean interface with zero plugin clutter.

- **Unity (Mono, IL2CPP & Unity 6):** Includes a **Unity 6 IL2CPP** safe profile, updated **XUnity AutoTranslator** + 1-click OS font setup, **Unity Localization CSV / `StringTable`** and **Yarn Spinner** dialogue handling, plus **XUnity Texture** discovery for Image Studio.
- **Unreal Engine 4 & 5:** UE4SS Autopilot & Live Bridge, **Oodle & Zstd `.pak`** extraction with a 1-click Oodle DLL picker, a read-only **UE 5.0–5.6 IoStore (`.utoc`/`.ucas`)** `.locres`/`.po` reader with `.sig` signature detection, and automatic `.ufont` font patching (including CJK, Korean, and Arabic).
- **Godot 3 & Godot 4:** Pure-Python Godot 4 **`OptimizedTranslation`** reader, packed/embedded single-EXE `.pck` scanning, and a non-destructive, zero-`.pck` **`override.cfg`** runtime patcher.

<img src="assets/cards/card-autopilot.png" alt="Autopilot and Live Bridge setup for Unity and Unreal games alongside clean UI for standard engines" width="100%">

### Three clicks to play

Drop the game folder, pick your target language and translation engine, watch live progress, and launch straight from your Game Shelf.

<img src="assets/cards/card-workflow.png" alt="Three clicks to play: drop folder, watch live translation progress, and play in your language" width="100%">

### Free Standard AI, Offline CPU, AI Studio Engine & Optional Lexi AI Credits

- **Free Standard AI & Persistent Encrypted API Key Vault (Basic):** Bring your own API key (**OpenAI**, **Gemini Direct**, **Claude**, **DeepSeek**, **Groq**, **Mistral**, **OpenRouter**, **Cerebras**, **OpenCode Go**) stored encrypted per-preset in **Windows Credential Manager** on Windows or the **system Secret Service keyring (with encrypted `ChaCha20-Poly1305` vault fallback)** on Linux, or run offline local models (**Ollama**, **LM Studio**, built-in `llama.cpp`) from a **15-model hardware-matched catalog** with no daily limit, no artificial throttling, manual Thinking Mode (`Provider Default` / `Off` / `Low`), upfront cost estimates, and strict spending caps.
- **Offline CPU `MTranServer` & Spoiler-Free VNDB Import (Basic):** Run fast local CPU neural translation via 1-click **MTranServer** setup, and import visual novel character names and genders directly from **VNDB** with spoilers hidden so names and pronouns stay consistent.
- **Optimized AI Studio Engine, Quality Refiner & Two-Stage Pipeline (Lexi Pro):** Adds model-adaptive prefix caching & cache warm-up, parallel scene lanes (`3×–5×` faster on multi-scene games with micro-lane coalescing), Just-in-Time Context Bible, automatic second-pass repair, local server `num_ctx`/loop safeguards, a live savings card, the **Quality Refiner** (detecting **Register Drift**, **Gender Mismatch**, **MT-Smell**, and **UI Budget Overflow** — Basic includes a 5-sample preview), and the **Two-Stage `Draft -> Polish`** pipeline that drafts fast for free and polishes only selected or flagged lines with high-quality AI.
- **Optional Pay-As-You-Go Lexi AI Credits (`Lexi AI Fast` & `Lexi AI Quality`):** For players who want 1-click AI translation without managing their own API keys or local models. Test **10 lines free** on your own game inside Lexi before spending anything. Top up on demand via **[Lexi Store (Crypto / All Packs)](https://lexiapps.dev/store/#credits)**, **[itch.io](https://lexiapps.itch.io/lexi-ai-credits-starter)**, or **[Buy Me a Coffee](https://buymeacoffee.com/lexiapps/extras)** (no subscription needed, credits never expire). Basic free machine translation, MTranServer, and Free Standard BYOK/Ollama remain free forever and unlimited.

### Smart Patch (`.lexipatch`) & Cross-Version Migration

- **18-Engine Smart Patch `.lexipatch` (Basic):** Export and share clean single-file translation patches across all 18 engines. Safe 1-click install and uninstall with a locked SHA-256 original backup and automatic game version-mismatch protection.
- **4-Tier Smart Version Migrator (Lexi Pro):** When a game updates, migrate your existing `.lexipatch` or translation onto the new game version automatically across four matching tiers so you only translate genuinely new lines.

### Live Screen OCR, Yomitan/Anki Bridge & Offline Image Studio

- **Live Screen OCR & Clipboard Bridge (Windows Desktop):** Translate any game, emulator, or window with a draggable, focus-free transparent subtitle overlay (`Alt+Shift+T/C/R/L/O`) featuring **Win32 window-lock** and **Magpie** scaling support. Built-in 0 MB Windows OCR (**Scan Once**), **Clipboard Bridge**, a local **`127.0.0.1` loopback Yomitan HTML+SSE bridge**, and **1-click Anki `.tsv`/`.csv` export** are free in Basic; **Lexi Pro** adds hands-free continuous auto-watch with typewriter stabilization, **3-box Multi-ROI** capture, and an optional SHA-256 verified local **HD RapidOCR** pack for stylized and CJK fonts.
- **Offline Image & CG Translation Studio:** Translate text baked into menus, title screens, signs, CGs, and **Unity XUnity Textures** across loose images (`.png`, `.jpg`, `.webp`, `.bmp`), Ren'Py `.rpa` archives, encrypted RPG Maker `.rpgmvp`/`.png_` & `package.nw`, SRPG `.srk`, or standalone folders. **`1–9` quick style presets**, text-box **merge/split**, **mask dilate**, live LaMa preview, single-image fast save, and byte-for-byte restore are free in Basic; **Lexi Pro** unlocks permanent **LaMa AI** background removal saves, whole-folder batch translation, and single-image **BYOK Vision LLM (VLM)** reading with your own API key (never consumes Lexi AI Credits).

### Save Editor & In-Game Player Tools

- **Built-in Save Editor (Basic):** Inspect and edit saves safely with automatic SHA-256 backups and one-click restore across **Ren'Py 7/8** (zero-RCE static parser), **RPG Maker** (MV, MZ, VX Ace, VX, XP, 2000/2003), **Twine**, **Godot**, and **GameMaker** — including automatic **Steam/Proton `compatdata`** save discovery on Linux & Steam Deck. Includes the free **Ren'Py Developer Console (`Shift+O`), Unlimited Rollback & Skip** unlocker.
- **Pro Player & Save Tools (Lexi Pro):** Adds 1-click **Save Diff** (compare two save slots to pinpoint changing variables), **Quick Save Templates**, a **DB-named RPG Maker Inventory Catalog**, the **RPG Maker `F10` In-Game Helper** for unpacked MV/MZ games (pure JavaScript plugin — no external `.exe` injector, reversible with SHA-256 `plugins.js` restore), and the reversible **Ren'Py Gallery / CG Unlocker**.

### Local Whisper Audio/Video/ASMR Subtitles & Subtitle Protection

- **Existing `.srt` & `.vtt` Subtitles (Basic):** Translates subtitle files inside game folders (including Ren'Py `.rpa` archives) while preserving timestamps, WebVTT blocks, and `.lexi_subtitles.json` SHA-256 ownership checks so official or hand-edited subtitles are never overwritten.
- **Local Whisper + FFmpeg Subtitler (Lexi Pro):** Optional SHA-256 verified on-demand `whisper.cpp` (**`large-v3-turbo`**) + FFmpeg pack generates `.srt` subtitles locally on your PC from game cutscenes, audio clips, and ASMR tracks (`.mp4`, `.webm`, `.ogv`, `.mkv`, `.mp3`, `.ogg`, `.wav`, `.flac`) with automatic long-file chunking, whole-folder batch queueing, and zero cloud uploads.

### Built-in Line Editor, Team Export & Portable Ready Packs

- **Line Editor & Quality Checks (Basic & Pro):** Live **dialogue-box overflow** gauge with **portrait width toggle**, automatic word-wrap, a **Context & Speaker** neighbor panel, keyboard shortcuts (`Ctrl+Enter`, `Ctrl+Shift+Enter`, `Alt+Up/Down`), inline **Alternative Suggestions**, 2-phase RPG Maker glossary, and one-click **Retranslate Problems** (all free in Basic). **Lexi Pro** adds **Fuzzy Translation Memory**, safe bulk **Regex Find & Replace**, **Team `.xlsx` & Gettext `.po` export/import**, and an **18-engine Term Consistency Scanner**.
- **Android / JoiPlay & Steam Deck / Proton Ready Packs:** Read-only **Android/JoiPlay & Steam Deck/Proton preflight audits** (case-sensitivity & font checks) are free in Basic; **Lexi Pro** unlocks **JoiPlay `.zip`** packaging, **Steam Deck / Proton Ready Pack `.zip`** (`WINEDLLOVERRIDES` launch config + OFL font bundling), and optional one-time local **Wi-Fi LAN QR** transfer straight to your handheld or phone.
- **Friend Invite Rewards:** Share your in-app invite code to earn free Lexi Pro days — every 3 invited friends grant `+1` day, `+1` extra day once all 3 activate, plus `+1` day for each invited friend (up to 5 days per 30 days).

### Real letters, not empty boxes

Automatic font patching adds compatible fonts for Turkish and European accented Latin, Cyrillic, Greek, Vietnamese, Arabic/Hebrew, Japanese, Korean, Chinese, Thai, and Hindi so text renders cleanly instead of empty boxes.

<img src="assets/cards/card-fonts.png" alt="Before and after automatic font patch showing Japanese and Korean letters instead of empty boxes" width="100%">

### Names stay names

Character names, speaker tags, choices, event/quest references, and formatting codes stay protected. A character named "Rose" stays Rose instead of turning into the word for the flower.

<img src="assets/cards/card-names.png" alt="Character name Rose preserved during translation instead of being translated as a flower" width="100%">

### 13 app languages — including native right-to-left Arabic

Translate into 30+ languages and use Lexi itself in **13 built-in interface languages**: English, Türkçe, العربية (full RTL), Русский, 中文, 日本語, Español, Português (Brasil), Deutsch, Français, 한국어, Polski, and **Bahasa Indonesia**.

<img src="assets/cards/card-languages.png" alt="Same game line translated into six languages alongside native right-to-left Arabic app interface and 13 interface language badges" width="100%">

### Dark or light. Fix any line.

Switch between adaptive game-cover dark themes and high-contrast light themes (`Paper Light` & `Daylight Light`), with an optional **Safe Graphics Mode** for older Windows 10 GPU drivers. Run quality checks, fix flagged lines with one-click **Retranslate Problems**, import/export CSV (or `.xlsx`/`.po` in Pro), or export a 1-click shareable `.lexipatch` / `.zip`.

<img src="assets/cards/card-themes.png" alt="Dark and light themes, live quality check, line editor, CSV import/export, and 1-click patch export" width="100%">

### Free to start. Safe by design.

Unlimited free machine translation, offline CPU MTranServer, Free Standard AI with encrypted local API key storage or local models, automatic local backups before writing, and built-in translation memory so game updates only translate new or changed lines.

<img src="assets/cards/card-safe.png" alt="Free built-in engines, automatic backups, translation memory, and optional AI providers with cost cap" width="100%">

---

## Supported Game Engines (18)

| Engine Family | Supported Versions / Formats | How Lexi Handles It |
|---|---|---|
| **Ren'Py** | `.rpy`, compiled `.rpyc`, `.rpa` archives | Native `tl/<language>/` output, official menu translations, auto font patch, optional in-game language switcher, Smart Patch `.lexipatch` |
| **RPG Maker (Modern)** | RPG Maker MV, RPG Maker MZ (`package.nw`, EVB `.exe`, external loc/YAML) | Native JSON/JS text extraction & write-back, 2-phase glossary, control-code & quest/actor-condition protection, auto word-wrap & font patch |
| **RPG Maker (Classic)** | RPG Maker VX Ace, VX, XP, 2000 / 2003 | Native script/map/database extraction & write-back with safe backup before write |
| **Unity** | Unity Mono, IL2CPP & **Unity 6 IL2CPP** | **Autopilot & Live Bridge** (BepInEx + XUnity + 1-click OS font), Unity Localization CSV/`StringTable`, **Yarn Spinner**, XUnity Textures |
| **Unreal Engine** | Unreal Engine 4 & Unreal Engine 5 (`5.0–5.6` IoStore) | **Autopilot & Live Bridge** (UE4SS), Oodle & Zstd `.pak` + DLL picker, read-only IoStore `.utoc`/`.ucas` `.locres`/`.po` reader, `.sig` check, `.ufont` auto font patch |
| **Godot** | Godot 3 & Godot 4 | Pure-Python `OptimizedTranslation` reader, packed/embedded single-EXE `.pck` scanning, non-destructive zero-`.pck` `override.cfg` runtime patcher, tag protection |
| **Visual Novel & Scripting** | TyranoScript / TyranoBuilder, WOLF RPG Editor, KiriKiri / KAG, QSP | Native script & scenario extraction, auto word-wrap, tag/command preservation, backup before write |
| **Web, Indie & Tactical** | HTML / Twine (SugarCube & Harlowe), GameMaker, SRPG Studio | Native HTML/data/JSON string scanning, markup preservation, JoiPlay/Android preflight & backup before write |

---

## The app

Lexi is a local-first desktop app built for speed, readability, and safe workflows on both Windows and Linux / Steam Deck (Beta).

<details>
<summary>More app screenshots (Overview, Autopilot, Quality & Editor, Light Themes, Arabic RTL)</summary>

<br>

<img src="screenshots/app-overview.png" alt="Lexi Game Translator overview screen with live preview, progress, backups, and Game Shelf" width="100%">

*Overview: live preview, adaptive game cover colors, automatic backups, and Game Shelf.*

<img src="screenshots/app-autopilot.png" alt="Lexi Autopilot screen ready for an Unreal Engine game with Live Bridge and Auto Font Patch" width="100%">

*Autopilot & Live Bridge: automated plugin setup, font patching, and one-click launch for Unity and Unreal titles.*

<img src="screenshots/app-editor.png" alt="Lexi quality check and built-in line editor with Retranslate problems and CSV import/export" width="100%">

*Quality & editing: spot broken tags or untranslated lines, check dialogue-box overflow, retranslate problems in one click, edit in place, or export CSV / `.xlsx` / `.po`.*

<img src="screenshots/app-themes.png" alt="Lexi Paper Light high-contrast light theme" width="100%">

*Light & dark themes: high-contrast Paper Light and Daylight Light alongside adaptive dark palettes.*

<img src="screenshots/app-rtl.png" alt="Lexi native right-to-left Arabic interface" width="100%">

*13 interface languages: includes full native right-to-left Arabic layout and Bahasa Indonesia.*

</details>

---

## Plans

Choose the plan that fits your workflow:

| Plan | Price | Features & Engines | Requirements |
|---|---|---|---|
| **Basic** | **Free forever** | All **18 game engines** (incl. Unity 6/Localization/Yarn, Unreal Oodle & IoStore reader, Godot 3/4 packed `.pck` & `override.cfg`), Autopilot & Live Bridge, **Smart Patch `.lexipatch`** 1-click install/uninstall + locked SHA-256 backup, Auto Font Patch & Word-Wrap, 2-phase RPG Maker glossary, **Built-in Save Editor** (SHA-256 backups, Steam/Proton `compatdata` detection, Ren'Py Dev Console/Rollback/Skip), existing `.srt`/`.vtt` subtitles, **Line Editor & QA** (overflow preview, portrait toggle, context panel, shortcuts, inline suggestions, 5-sample Quality Refiner preview), **Android/JoiPlay & Steam Deck/Proton read-only preflight audit**, unlimited free MT (Google + Edge; Bing/Yandex with own key), **offline CPU MTranServer**, **spoiler-free VNDB character import**, **Free Standard AI** (encrypted API Key Vault on Windows & Linux + 15-model local AI catalog for Ollama / LM Studio / `llama.cpp`), **Live OCR** (Windows desktop: 0 MB Windows OCR Scan Once, Win32 window-lock/Magpie, Clipboard Bridge, loopback Yomitan + 1-click Anki), and **Image Studio** (`1–9` presets, merge/split, mask dilate, live LaMa preview, single fast save). | None. No account, no sign-in, no daily limit. |
| **Lexi Pro (Lifetime)** | **$19.99 one-time** *(launch price)* | Everything in Basic, plus **+10,000 bonus Lexi AI Credits**, **Optimized AI Studio Engine** (prefix caching, parallel scene lanes, JIT Context Bible, auto second-pass repair, local safeguards, live savings card), **Quality Refiner** (full Register Drift, Gender Mismatch, MT-Smell & UI Budget Overflow filtering) & **Two-Stage `Draft -> Polish`**, **4-tier Smart Version Migrator** for `.lexipatch`, **hands-free continuous Live OCR + 3-box Multi-ROI + local HD RapidOCR** (Windows desktop), **full Image/CG Studio** (permanent local LaMa AI saves, whole-folder batch, BYOK Vision LLM reading), **local Whisper (`large-v3-turbo`) + FFmpeg batch audio/video/ASMR subtitler**, **Fuzzy Translation Memory**, **Regex Find & Replace**, **Team `.xlsx` & `.po` export/import**, **JoiPlay & Steam Deck / Proton Ready Packs + LAN QR**, **Pro Save & Player Tools** (Save Diff, Quick Save Templates, RPG Maker DB Inventory Catalog, pure JS RPG Maker `F10` Helper, reversible Ren'Py Gallery/CG Unlocker, 18-engine Term Consistency Scanner), and hide `"Translated with Lexi"`. | One-time purchase for 1 PC (Windows or Linux) on [itch.io](https://lexiapps.itch.io/lexi-pro-lifetime) (instant key), [Buy Me a Coffee](https://buymeacoffee.com/lexiapps/e/603903), [Patreon Shop](https://www.patreon.com/LexiApps/posts/lexi-pro-one-176639487), or [Direct Crypto](https://lexiapps.dev/store/#pro) (USDT, USDC, BTC, LTC, SOL, TON & 300+ coins via NOWPayments, automatic regional pricing). |
| **Lexi Pro (Monthly)** | **$6 / mo** | Same features as Lexi Pro Lifetime with monthly flexibility. | Optional [Patreon](https://www.patreon.com/cw/LexiApps) subscription (1 PC). |
| **Lexi Supporter** | **$4 / mo** | Optional voluntary support for ongoing development (no extra features). | Optional [Patreon](https://www.patreon.com/cw/LexiApps) membership. |
| **Lexi AI Credits** *(Optional Add-On)* | **Pay-as-you-go** | Optional 1-click **`Lexi AI Fast`** and **`Lexi AI Quality`** translation without configuring your own API keys or local models (10 lines free to test first; credits never expire). Works with both Basic and Lexi Pro. | Optional top-up via [Lexi Store (Crypto)](https://lexiapps.dev/store/#credits), [itch.io](https://lexiapps.itch.io/lexi-ai-credits-starter), or [Buy Me a Coffee](https://buymeacoffee.com/lexiapps/extras). No subscription required. |

### How licensing works
- **Optional 3-day trial & friend invites:** Every computer can start an optional one-time 3-day trial of all Lexi Pro features from inside the app, or earn bonus Lexi Pro days via in-app friend invite codes. Lexi Basic works without either.
- **One-time Lifetime activation:** Open **License → Activate** inside Lexi and paste your `LEXI-PRO-...` key (instant on [itch.io](https://lexiapps.itch.io/lexi-pro-lifetime) or [Direct Crypto](https://lexiapps.dev/store/#pro)), `BMAC-<order ID>` ([Buy Me a Coffee](https://buymeacoffee.com/lexiapps/e/603903)), or signed `LEXI1-...` key ([Patreon Shop](https://www.patreon.com/LexiApps/posts/lexi-pro-one-176639487)). Lexi binds it to your PC (Windows or Linux) and verifies it locally offline afterward.
- **Optional Patreon Monthly:** Subscribe on [Patreon](https://www.patreon.com/cw/LexiApps), open Lexi, and click **Sign in with Patreon**. One license = one computer.
- **Lexi does not lock when a plan ends:** If your trial or monthly membership ends, Basic keeps working with all 18 engines, free machine translation, MTranServer, and Free Standard AI; only Lexi Pro features turn off.

---

## Getting Started

### Windows (10 / 11, 64-bit)
1. **Download:** Grab the latest Windows installer from the [Releases page](https://github.com/lexi-apps/lexi-game-translator/releases/latest) or the [Direct Mirror](https://downloads.lexiapps.dev/Lexi-Game-Translator-Setup-latest.exe).
2. **Install:** Run the installer (per-user install, no administrator permissions required).
3. **Open:** Launch Lexi and start using Basic immediately with no account or login.
4. **Drop a game folder:** Lexi automatically detects the engine, counts translatable lines, and checks your translation memory.
5. **Translate & play:** Pick your target language and engine (free MT, offline CPU MTranServer, your own cloud/local AI, or optional Lexi AI Credits), press **Translate**, and launch your game right from Lexi.

### Linux & Steam Deck (Beta — 64-bit x86_64)
1. **Download:** Grab the **[AppImage](https://downloads.lexiapps.dev/Lexi-Game-Translator-latest-x86_64.AppImage)** or **[portable `.tar.gz`](https://downloads.lexiapps.dev/Lexi-Game-Translator-latest-linux-x86_64.tar.gz)** from [GitHub Releases](https://github.com/lexi-apps/lexi-game-translator/releases/latest) or the Direct Mirrors above.
2. **Launch:**
   - **AppImage:** `chmod +x Lexi-Game-Translator-*.AppImage && ./Lexi-Game-Translator-*.AppImage` (or mark *Executable* in your file manager and double-click).
   - **Portable `.tar.gz` (or Steam Deck Gaming Mode):** Extract the archive and run `./lexi-game-translator.sh`. On Steam Deck Desktop Mode, run `./Add-to-Steam-Gaming-Mode.sh` if you want to launch Lexi directly from Steam Gaming Mode.
3. **Translate in your browser:** Lexi opens automatically in your browser on a secure local `127.0.0.1` session. Pick any Linux or Steam/Proton game folder, choose your language and engine, and press **Translate**.

---

## Requirements

- **Windows:** Windows 10 or Windows 11 (64-bit).
- **Linux / Steam Deck (Beta):** 64-bit `x86_64` Linux with `glibc 2.35+` (Ubuntu 22.04+, Linux Mint 21+, SteamOS 3+, Fedora, Arch, etc.) and any modern web browser (Firefox, Chrome/Chromium, Brave, Edge). No Wine or QtWebEngine required.
- **Internet Connection:** Required for online translation engines, VNDB lookups, optional Lexi AI Credits, and update checks. Local AI (**Ollama**, **LM Studio**, built-in `llama.cpp`), offline CPU **MTranServer**, local **RapidOCR**, local **LaMa ONNX**, and local **Whisper + FFmpeg** run offline on your own computer once installed.

---

## Privacy & Data

- **Your data stays on your computer:** settings, Game Shelf, translation memory, glossaries, `.lexipatch` snapshots, and save/game backups are stored locally.
- **Persistent Encrypted API Key Vault:** Your cloud API keys and optional Lexi AI Credit wallet token are encrypted and stored locally per-preset in **Windows Credential Manager** on Windows, or in the **system Secret Service keyring (with an encrypted `ChaCha20-Poly1305` vault fallback)** on Linux — never written to plain-text config files, logs, or sent to Lexi Apps.
- **Secure loopback-only `--web` mode:** On Linux/Steam Deck (and optional Windows `--web` mode), the local web server binds strictly to `127.0.0.1` with a per-session secret token and is never exposed to your LAN or the internet.
- **What leaves your computer:** By default, only the text you choose to translate is sent directly from your PC to the engine you select (e.g., Google, Microsoft Edge, OpenAI, Gemini Direct, or your local Ollama / MTranServer endpoint).
- **Optional Lexi AI Credits relay:** Contacted **only** when you explicitly select `Lexi AI Fast` or `Lexi AI Quality`. The Lexi relay processes the translation request and deducts credits without collecting personal data (no name, no email, no payment card data — top-ups are redeemed from itch.io, Buy Me a Coffee, or Crypto).
- **Loopback-only Yomitan bridge:** The live Yomitan HTML+SSE bridge listens exclusively on `127.0.0.1` on your local machine and is not exposed to your network.
- **BYOK-only Image Studio VLM:** Vision LLM text reading in Image Studio runs only on explicit user action with your own API key sent directly to your chosen provider — images are never sent to Lexi servers and never use Lexi AI Credits.
- **License & invite server:** Contacted only if you start the optional trial, redeem a one-time Lifetime code, sign in with Patreon, or use friend invite codes. It stores only your machine code (one-way hash of hardware IDs), order/code hash or Patreon user ID, license dates, encrypted renewal token (Patreon only), and a salted hash of your IP address for abuse limits. No name, no email, no card details.
- **Report a problem** sends a redacted log (API keys, wallet/license keys, and Windows/Linux usernames stripped automatically) and your message — only when you click Send.
- **No silent model downloads:** optional local packs (`MTranServer`, RapidOCR, LaMa ONNX, `llama.cpp`, Whisper + FFmpeg) are only downloaded after your explicit click and verified with SHA-256.
- **Verified updates:** Windows and Linux update packages are checked with an Ed25519 digital signature and SHA-256 before installing. Automatic update checks can be turned off in Settings.

---

## Frequently Asked Questions

#### Is Lexi really free?
Yes. **Basic** is free forever across all 18 game engines on both Windows and Linux / Steam Deck (Beta), with no account, no sign-in, and no daily limit — including free machine translation, offline CPU MTranServer, Free Standard AI with your own API key or local models, Smart Patch `.lexipatch` install/uninstall, Save Editor, Clipboard Bridge, 0 MB Windows OCR (Scan Once) + Yomitan/Anki export, and Image Studio editing/preview/single fast save.

#### Does Lexi run on Linux and Steam Deck?
Yes — **Linux & Steam Deck (Beta)** is available natively as a single-file `.AppImage` (~65 MB) and a portable `.tar.gz` (~68 MB) with a Steam Deck Gaming Mode launcher script. It runs in secure loopback-only `--web` mode right in your browser (no Wine needed) with full 18-engine translation, Save Editor (including Steam/Proton `compatdata`), QA, Line Editor, Glossary, local/cloud AI, Lexi AI Credits, and verified updates. Windows desktop screen overlays (Live Screen OCR transparent overlay, global hotkeys, and Qt desktop Image Studio rendering) remain Windows desktop features and are safely disabled in Linux `--web` mode.

#### Do I need Lexi Pro or Lexi AI Credits to use OpenAI, Gemini, Claude, or Ollama?
No. Standard AI (bring your own API key stored in the encrypted local vault, or run local Ollama / LM Studio / `llama.cpp`) is free in Basic with no throttling. **Lexi Pro** adds the **Optimized AI Studio Engine**, Quality Refiner, Two-Stage `Draft -> Polish`, Smart Version Migrator, hands-free Multi-ROI HD Live OCR (Windows), full batch LaMa Image Studio, local Whisper subtitles, and Team `.xlsx`/`.po` export. **Lexi AI Credits** are completely optional if you prefer not to manage your own API keys.

#### What happens when my Pro trial or monthly subscription ends?
Lexi does not lock. Basic continues working with all 18 engines, free machine translation, MTranServer, and Free Standard AI; only Lexi Pro features turn off.

#### Windows SmartScreen warns me when I run the installer. Is that normal?
Windows may show "Windows protected your PC" the first time you run the installer because the binary is not code-signed yet (code-signing certificates are paid). Each release includes SHA-256 checksums and is checked before publishing. Click **More info**, then **Run anyway**, and always download from the [official GitHub releases page](https://github.com/lexi-apps/lexi-game-translator/releases) or official `downloads.lexiapps.dev` direct mirrors.

#### How does Lexi protect my game files?
Before writing translations, font patches, `.lexipatch` packages, save edits, or translated images, Lexi creates an automatic local SHA-256 backup of the affected files so you can restore your originals in one click from the Backups panel.

#### Can I disable automatic update checks?
Yes. You can turn off automatic update checks anytime in Settings.

---

## Support & Bug Reports

- **In the app:** open **About → Report a problem** (secrets and OS usernames are automatically redacted).
- **Discord:** join the community on [Discord](https://discord.gg/HN9eWThUn2).
- **Telegram:** follow updates on [Telegram](https://t.me/lexi_apps).
- **GitHub Issues:** open an issue on [GitHub Issues](https://github.com/lexi-apps/lexi-game-translator/issues) with your OS (Windows or Linux distro / SteamOS), game engine, and translation engine.
- **Get Lexi Pro or support development:** one-time Lifetime license on [itch.io](https://lexiapps.itch.io/lexi-pro-lifetime), [Buy Me a Coffee](https://buymeacoffee.com/lexiapps/e/603903), [Patreon Shop](https://www.patreon.com/LexiApps/posts/lexi-pro-one-176639487), or [Direct Crypto (`lexiapps.dev`)](https://lexiapps.dev/store/#pro), or optional monthly membership on [Patreon](https://www.patreon.com/cw/LexiApps).

---

## More from Lexi Apps™

- **Website:** [lexiapps.dev](https://lexiapps.dev/)
- **[Lexi Download Manager](https://lexiapps.dev/lexi-download-manager/)** ([GitHub](https://github.com/lexi-apps/lexi-download-manager)): a free multi-part download manager for Windows, with no ads and no account.
- **[LexiDictate](https://lexiapps.dev/lexi-dictate/)** ([GitHub](https://github.com/lexi-apps/lexi-dictate)): fast system-wide voice dictation and on-screen selection translation for Windows.
- **[LexiFlow Studio](https://github.com/lexi-apps/LexiFlowStudio)**: local multi-account desktop workspace for Google Flow with FFmpeg stitching and subtitle tools.

---

## License

Lexi Game Translator™ is closed-source software. The source code is not part of this repository, which hosts official releases and documentation.

---

<details>
<summary>🇹🇷 Türkçe özet</summary>

### Lexi Oyun Çevirmeni™

**Lexi Oyun Çevirmeni™**, **Windows 10/11 (64-bit)** ile **Linux / Steam Deck (Beta)** üzerinde **18 farklı oyun motorundaki** oyunları kendi dilinize çeviren; **Akıllı Yama (`.lexipatch`)**, **Kayıt Düzenleyici** (Steam/Proton `compatdata` algılama dâhil), **Canlı Ekran OCR** (Windows masaüstü, Yomitan/Anki destekli), çevrimdışı **Görsel / CG Çeviri Stüdyosu**, **yerel Whisper ses/video/ASMR altyazı aracı** ve **Android/JoiPlay ile Steam Deck/Proton Hazır Paketleri** sunan yerel öncelikli bir masaüstü uygulamasıdır.

#### Öne Çıkan Özellikler
- **Linux & Steam Deck (Beta) Yerel Çalışma:** Wine veya QtWebEngine gerektirmeden tek dosya **`.AppImage`** (~65 MB) veya Steam Deck Oyun Modu betikli taşınabilir **`.tar.gz`** (~68 MB) paketi; yalnızca yerel `127.0.0.1` üzerinde oturum anahtarıyla çalışan güvenli **`--web`** tarayıcı arayüzü (tüm 18 motor çevirisi, Kayıt Düzenleyici, QA, Satır Düzenleyici, Sözlük, yerel/bulut AI, Lexi AI Kredisi ve Ed25519 + SHA-256 doğrulamalı güncellemeler dâhil; Canlı Ekran OCR katmanı ve genel kısayollar Windows masaüstü özelliğidir).
- **18 Oyun Motoru ve Modern Destek:** Ren'Py, RPG Maker (2000/2003, XP, VX, VX Ace, MV, MZ), Unity (Mono, IL2CPP, **Unity 6 IL2CPP** güvenli profili, Unity Localization CSV/`StringTable`, **Yarn Spinner**, XUnity Doku tarama ve tek tıkla OS yazı tipi), Unreal Engine 4 ve 5 (UE4SS Otopilot, Oodle ve Zstd `.pak` + DLL seçici, salt-okunur **UE 5.0–5.6 IoStore `.utoc`/`.ucas`** `.locres`/`.po` okuyucu + `.sig` denetimi, `.ufont` otomatik yazı tipi yaması), Godot 3 ve 4 (`OptimizedTranslation`, gömülü/paketli `.pck` tarama + `.pck` dosyasına dokunmayan `override.cfg` yaması), Tyrano, WOLF RPG, KiriKiri, QSP, HTML/Twine, GameMaker ve SRPG Studio.
- **Basic Süresiz Ücretsiz (Standart AI ve MTranServer Dâhil):** Hesap, giriş veya günlük sınır olmadan ücretsiz makine çevirisi (Google + Edge; kendi anahtarınızla Bing/Yandex), çevrimdışı CPU **MTranServer**, sürpriz bozanları gizleyen **VNDB karakter aktarıcı**, **Ücretsiz Standart AI** (Windows Kimlik Bilgisi Yöneticisi veya Linux Secret Service + şifreli `ChaCha20-Poly1305` kasa yedeğiyle kendi anahtarınız ya da 15 modelli yerel **Ollama / LM Studio / `llama.cpp`** kataloğu — kısıtlamasız), **Akıllı Yama `.lexipatch`** tek tıkla kur/kaldır + kilitli SHA-256 yedek + sürüm uyuşmazlığı koruması, 0 MB Windows OCR (Tek Kare Tara) + Win32 pencere kilidi/Magpie + Pano Köprüsü + `127.0.0.1` yerel Yomitan köprüsü & tek tıkla Anki `.tsv`/`.csv`, ve Görsel Stüdyosu (`1–9` stil ön ayarları, kutu birleştirme/bölme, maske genişletme, canlı LaMa önizleme, tekil hızlı kayıt) ücretsizdir.
- **Kayıt Düzenleyici, Satır Düzenleyici ve Ön Denetim:** Basic'te SHA-256 yedekli **Kayıt Düzenleyici** (Ren'Py 7/8 sıfır-RCE, RPG Maker, Twine, Godot, GameMaker), Ren'Py Geliştirici Konsolu/Geri Alma/Atlama açıcı, canlı kutu taşması ve portre göstergeli **Satır Düzenleyici** (bağlam/konuşmacı paneli, kısayollar, satır içi alternatif öneriler, otomatik satır kaydırma), RPG Maker 2 aşamalı sözlük, mevcut `.srt`/`.vtt` altyazı çevirisi, salt-okunur **Android/JoiPlay ve Steam Deck/Proton ön denetimi** ile arkadaş davet ödülleri yer alır.
- **Lexi Pro:** **Optimize AI Stüdyo Motoru** (model uyumlu önbellek, paralel sahne şeritleri, anlık Bağlam Özeti, otomatik 2. tur onarım, canlı tasarruf kartı), **Kalite İyileştirici** (Hitap Sapması, Cinsiyet Uyuşmazlığı, Makine Çeviri Kalıbı, Kutu Taşması — Basic'te 5 örnek önizleme) ve **İki Aşamalı `Taslak -> Cila`** akışı, **4 katmanlı Akıllı Sürüm Göçü** (`.lexipatch`), eller serbest sürekli **3 kutulu Çoklu-ROI Canlı OCR** + yerel HD RapidOCR (Windows), kalıcı LaMa AI arka plan silmeli toplu Görsel Stüdyosu + kendi anahtarınızla tek görsel **BYOK VLM** okuma, yerel **Whisper (`large-v3-turbo`) + FFmpeg** klasör toplu video/ses/ASMR altyazı aracı, **Bulanık Çeviri Belleği**, toplu **Regex Bul/Değiştir**, ekip çalışması için **`.xlsx` ve `.po` dışa/içe aktarım**, **JoiPlay ve Steam Deck/Proton Hazır Paketleri (`WINEDLLOVERRIDES`, OFL yazı tipi) + LAN QR**, **Pro Kayıt ve Oyun İçi Araçlar** (Kayıt Farkı, Hızlı Şablonlar, RPG Maker Envanter Kataloğu, harici `.exe` enjektörsüz saf JS RPG Maker `F10` Yardımcısı, geri alınabilir Ren'Py Galeri/CG Açıcı, 18 motor Terim Tutarlılık Tarayıcısı) ve `"Translated with Lexi"` satırını gizleme özelliğini açar.
- **İsteğe Bağlı Lexi AI Kredisi (`Lexi AI Fast` ve `Lexi AI Quality`):** Kendi API anahtarını veya yerel modelini kurmak istemeyenler için aboneliksiz, kullandıkça öde seçenek (10 satır ücretsiz deneme, süresi dolmayan krediler; [Lexi Mağaza](https://lexiapps.dev/store/#credits), [itch.io](https://lexiapps.itch.io/lexi-ai-credits-starter) veya [Buy Me a Coffee](https://buymeacoffee.com/lexiapps/extras) ile bakiye yükleme; Basic ücretsiz motorlar ve kendi anahtarınızla Standart AI süresiz ücretsiz kalır).
- **13 Arayüz Dili ve Temalar:** Tam sağdan sola (RTL) Arapça ve **Bahasa Indonesia** dâhil 13 arayüz dili, koyu/açık temalar ve eski Windows 10 sürücüleri için isteğe bağlı **Güvenli Grafik Modu**.
- **Planlar:**
  - **Basic (Süresiz Ücretsiz):** 18 oyun motoru (Windows & Linux/Steam Deck Beta), ücretsiz MT, MTranServer, Ücretsiz Standart AI (şifreli anahtar kasası veya yerel model), `.lexipatch` kur/kaldır, Kayıt Düzenleyici, Tek Kare OCR + Yomitan/Anki (Windows), Pano Köprüsü, Görsel Stüdyo önizleme/tekil kayıt, satır düzenleyici, Android/JoiPlay ve Steam Deck/Proton ön denetimi.
  - **Lexi Pro Ömür Boyu ($19.99 tek seferlik lansman fiyatı):** 1 bilgisayar (Windows veya Linux) için aboneliksiz ömür boyu lisans + **10.000 hediye Lexi AI Kredisi** ([itch.io](https://lexiapps.itch.io/lexi-pro-lifetime), [Buy Me a Coffee](https://buymeacoffee.com/lexiapps/e/603903), [Patreon Shop](https://www.patreon.com/LexiApps/posts/lexi-pro-one-176639487) veya [Doğrudan Kripto](https://lexiapps.dev/store/#pro) — otomatik bölgesel fiyatlandırmayla).
  - **Lexi Pro Aylık ($6/ay) / Lexi Supporter ($4/ay):** İsteğe bağlı [Patreon](https://www.patreon.com/cw/LexiApps) planları.
- **İsteğe bağlı 3 günlük Pro denemesi:** Her bilgisayarda bir kez uygulama içinden başlatılabilir; süre dolunca program kilitlenmez, Basic çalışmaya devam eder.

#### Hızlı Başlangıç
1. **Windows:** [Releases](https://github.com/lexi-apps/lexi-game-translator/releases/latest) sayfasından veya [Doğrudan İndirme](https://downloads.lexiapps.dev/Lexi-Game-Translator-Setup-latest.exe) bağlantısından kurulum dosyasını indirin (yönetici yetkisi gerekmez; Windows SmartScreen çıkarsa **Ek bilgi → Yine de çalıştır** seçin).
2. **Linux / Steam Deck (Beta):** [AppImage](https://downloads.lexiapps.dev/Lexi-Game-Translator-latest-x86_64.AppImage) dosyasını çalıştırılabilir yapıp açın (`chmod +x ... && ./...`) veya [`.tar.gz`](https://downloads.lexiapps.dev/Lexi-Game-Translator-latest-linux-x86_64.tar.gz) arşivini çıkarıp `./lexi-game-translator.sh` ile başlatın (Steam Deck Oyun Modu için `./Add-to-Steam-Gaming-Mode.sh`).
3. Lexi'yi açın, oyun klasörünü bırakın, hedef dili ve çeviri motorunu seçip çeviriyi başlatın.

</details>

---

### Lexi Pro (Optional)
- **One-Time Lifetime (Crypto / Regional PPP):** [lexiapps.dev/store/#pro](https://lexiapps.dev/store/#pro)
- **One-Time Lifetime (itch.io):** [lexiapps.itch.io/lexi-pro-lifetime](https://lexiapps.itch.io/lexi-pro-lifetime)
- **One-Time Lifetime (Buy Me a Coffee):** [buymeacoffee.com/lexiapps](https://buymeacoffee.com/lexiapps/e/603903)
- **Monthly Membership:** [Patreon](https://www.patreon.com/cw/LexiApps)

### Links
- **Website:** [lexiapps.dev](https://lexiapps.dev/)
- **itch.io:** [lexiapps.itch.io/lexi-game-translator](https://lexiapps.itch.io/lexi-game-translator)
- **Discord:** [discord.gg/HN9eWThUn2](https://discord.gg/HN9eWThUn2)
- **Telegram:** [t.me/lexi_apps](https://t.me/lexi_apps)
- **Patreon:** [patreon.com/cw/LexiApps](https://www.patreon.com/cw/LexiApps)
- **Buy Me a Coffee:** [buymeacoffee.com/lexiapps](https://buymeacoffee.com/lexiapps)
