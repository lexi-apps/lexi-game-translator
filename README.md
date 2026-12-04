<div align="center">

<img src="assets/lexi_mark.png" alt="Lexi logo" width="100">

# Lexi Game Translator

**One translator. 18 game engines. Save Editor. Live Screen OCR. Offline Image Studio. Local Whisper Subtitles. Free Standard AI included — no account and no sign-in.**

<img src="assets/cards/card-hero.png" alt="Lexi Game Translator supporting 18 game engines with automatic detection" width="100%">

[![Basic Plan](https://img.shields.io/badge/Basic-Free-success)](https://github.com/lexi-apps/lexi-renpy-translator/releases/latest)
[![Latest release](https://img.shields.io/github/v/release/lexi-apps/lexi-renpy-translator)](https://github.com/lexi-apps/lexi-renpy-translator/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/lexi-apps/lexi-renpy-translator/total)](https://github.com/lexi-apps/lexi-renpy-translator/releases)
![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11-0078D6)
[![Discord](https://img.shields.io/badge/Discord-Join%20Community-5865F2?logo=discord&logoColor=white)](https://discord.gg/HN9eWThUn2)
[![itch.io](https://img.shields.io/badge/itch.io-Lexi%20Apps-FA5C5C?logo=itch.io&logoColor=white)](https://lexiapps.itch.io/lexi-game-translator)
[![Support on Patreon](https://img.shields.io/badge/Patreon-Support%20Lexi-F96854?logo=patreon&logoColor=white)](https://www.patreon.com/cw/LexiApps)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-Support-FFDD00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/lexiapps)
[![Website](https://img.shields.io/badge/Website-lexiapps.dev-ff5a36)](https://lexiapps.dev/lexi-game-translator/)

### [⬇️ Download Lexi for Windows](https://github.com/lexi-apps/lexi-renpy-translator/releases/latest)
*Windows 10 / 11 (64-bit) · [Website](https://lexiapps.dev/lexi-game-translator/) · [itch.io](https://lexiapps.itch.io/lexi-game-translator) · [Discord](https://discord.gg/HN9eWThUn2)*

</div>

---

**Lexi Game Translator** is a native Windows desktop app that translates games across **18 game engines** into your language — complete with a built-in **Save Editor**, **Live Screen OCR** transparent overlay, offline **Image & CG Translation Studio**, **local Whisper video/audio subtitler**, and **JoiPlay Android `.zip` + Wi-Fi QR export**. Drop a game folder and Lexi detects the engine, prepares Autopilot bridges and font patches where needed, creates an automatic backup first, and translates dialogue, choices, and interface text cleanly.

**Lexi Basic is free forever:** no account, no sign-in, no daily limit, and no lock screen. Basic includes all 18 game engines, unlimited free machine translation, **Free Standard AI** with your own API key or local models, Clipboard Bridge, 0 MB Windows OCR (Scan Once), and Image Studio preview/single fast save.

<p align="center"><img src="assets/lexi_demo.gif" alt="Lexi Game Translator showcase: 18 engines, Autopilot setup, live translation, and in-game result" width="820"></p>

---

## What you get

### Drop it. Click once. (Autopilot & Live Bridge)

For Unity and Unreal games, Lexi Autopilot installs and wires BepInEx/XUnity or UE4SS bridges and font patches automatically — while simpler engines like Ren'Py and RPG Maker keep a clean interface with zero plugin clutter.

<img src="assets/cards/card-autopilot.png" alt="Autopilot and Live Bridge setup for Unity and Unreal games alongside clean UI for standard engines" width="100%">

### Three clicks to play

Drop the game folder, pick your target language and translation engine, watch live progress, and launch straight from your Game Shelf.

<img src="assets/cards/card-workflow.png" alt="Three clicks to play: drop folder, watch live translation progress, and play in your language" width="100%">

### Free Standard AI + Lexi Pro AI Studio Engine

- **Free Standard AI (Basic):** Bring your own API key (**OpenAI**, **Gemini Direct**, **Claude**, **DeepSeek**, **Groq**, **Mistral**, **OpenRouter**, **Cerebras**, **OpenCode Go**) or run local models (**Ollama**, **LM Studio**, built-in `llama.cpp`) with no daily limit, no artificial throttling, manual Thinking Mode (`Provider Default` / `Off` / `Low`), upfront cost estimates, and strict spending caps.
- **Optimized AI Studio Engine (Lexi Pro):** Adds model-adaptive prefix caching & cache warm-up, parallel scene lanes (`3×–5×` faster on multi-scene games with micro-lane coalescing), Just-in-Time Context Bible & register consistency, automatic second-pass repair for flagged lines, local server `num_ctx`/loop safeguards, a live savings card, and a 10-line Standard vs. AI Studio comparison.

### Live Screen OCR, Transparent Overlay & Offline Image Studio

- **Live Screen OCR & Clipboard Bridge:** Translate any game, emulator, or window on screen with a draggable, focus-free transparent subtitle overlay (`Alt+Shift+T/C/R/L/O`). Built-in 0 MB Windows OCR (**Scan Once**) and **Clipboard Bridge** are free in Basic; **Lexi Pro** adds hands-free continuous auto-watch with typewriter stabilization and an optional SHA-256 verified local **HD RapidOCR** pack for stylized and CJK fonts.
- **Offline Image & CG Translation Studio:** Translate text baked into menus, title screens, signs, and CGs across loose images (`.png`, `.jpg`, `.webp`, `.bmp`), Ren'Py `.rpa` archives, encrypted RPG Maker `.rpgmvp`/`.png_` & `package.nw`, SRPG `.srk`, or standalone folders. Scanning, text-block editing, live LaMa preview, single-image fast save, and byte-for-byte restore are free in Basic; **Lexi Pro** unlocks permanent **LaMa AI** background removal saves and whole-folder batch image translation (included in shareable `.zip` patches).

### Save Editor & In-Game Player Tools

- **Built-in Save Editor (Basic):** Inspect and edit saves safely with automatic SHA-256 backups and one-click restore across **Ren'Py 7/8** (zero-RCE static parser), **RPG Maker** (MV, MZ, VX Ace, VX, XP), **Twine**, **Godot**, and **GameMaker**. Also includes the free **Ren'Py Developer Console (`Shift+O`), Unlimited Rollback & Skip** unlocker.
- **Pro Player & Save Tools (Lexi Pro):** Adds 1-click **Save Diff** (compare two save slots to pinpoint changing variables), **Quick Save Templates**, a **DB-named RPG Maker Inventory Catalog**, the **RPG Maker `F10` In-Game Helper** for unpacked MV/MZ games (pure JavaScript plugin — no external `.exe` injector, reversible with SHA-256 `plugins.js` restore), and the reversible **Ren'Py Gallery / CG Unlocker**.

### Local Whisper Video/Audio Subtitles & Subtitle Protection

- **Existing `.srt` & `.vtt` Subtitles (Basic):** Translates subtitle files inside game folders (including Ren'Py `.rpa` archives) while preserving timestamps, WebVTT blocks, and `.lexi_subtitles.json` SHA-256 ownership checks so official or hand-edited subtitles are never overwritten.
- **Local Whisper + FFmpeg Subtitler (Lexi Pro):** Optional SHA-256 verified on-demand `whisper.cpp` + FFmpeg pack generates `.srt` subtitles locally on your PC from game cutscenes and audio files (`.mp4`, `.webm`, `.ogv`, `.mkv`, `.mp3`, `.ogg`, `.wav`, `.flac`) and chains straight into translation — with a hard 10-minute per-file processing timeout and zero cloud uploads.

### Smart Word-Wrap, Fuzzy TM, Regex QA & JoiPlay Android Export

- **Automatic Word-Wrap & 2-Phase RPG Maker Glossary:** Prevents long translated lines from overflowing narrow RPG Maker, Ren'Py, WOLF RPG, KiriKiri, Tyrano, and SRPG Studio textboxes; automatically extracts actor, item, skill, and map names in RPG Maker before dialogue translation so names stay consistent.
- **Fuzzy Translation Memory & Regex Find/Replace QA:** Reuses high-similarity lines across game updates (showing match percentage in the editor), supports safe bulk Regex Find & Replace with live preview, and includes an **18-engine Term Consistency Scanner** in Lexi Pro.
- **JoiPlay Android `.zip` & Local Wi-Fi QR Transfer:** Packages translated Ren'Py, RPG Maker, and HTML/Twine games into a ready-to-import Android `.zip` with optional one-time local Wi-Fi QR transfer straight to your phone.
- **Engine & Local AI Upgrades:** Unreal Engine Zstd `.pak` extraction + CJK/Korean `.ufont` patching, RPG Maker Enigma Virtual Box (`.exe`) support, Unity TextMeshPro font helper, and Ollama batch queue with AMD/Intel GPU detection.

### Real letters, not empty boxes

Automatic font patching adds compatible fonts for Turkish and European accented Latin, Cyrillic, Greek, Vietnamese, Arabic/Hebrew, Japanese, Korean, Chinese, Thai, and Hindi so text renders cleanly instead of empty boxes.

<img src="assets/cards/card-fonts.png" alt="Before and after automatic font patch showing Japanese and Korean letters instead of empty boxes" width="100%">

### Names stay names

Character names, speaker tags, choices, event/quest references, and formatting codes stay protected. A character named "Rose" stays Rose instead of turning into the word for the flower.

<img src="assets/cards/card-names.png" alt="Character name Rose preserved during translation instead of being translated as a flower" width="100%">

### 12 app languages — including native right-to-left Arabic

Translate into 30+ languages and use Lexi itself in **12 built-in interface languages**: English, Türkçe, العربية (full RTL), Русский, 中文, 日本語, Español, Português (Brasil), Deutsch, Français, 한국어, and Polski.

<img src="assets/cards/card-languages.png" alt="Same game line translated into six languages alongside native right-to-left Arabic app interface" width="100%">

### Dark or light. Fix any line.

Switch between adaptive game-cover dark themes and high-contrast light themes (`Paper Light` & `Daylight Light`), with an optional **Safe Graphics Mode** for older Windows 10 GPU drivers. Run quality checks, fix flagged lines with one-click **Retranslate Problems**, import/export CSV, or build a 1-click shareable patch `.zip`.

<img src="assets/cards/card-themes.png" alt="Dark and light themes, live quality check, line editor, CSV import/export, and 1-click patch ZIP" width="100%">

### Free to start. Safe by design.

Unlimited free machine translation, Free Standard AI with your own key or local model, automatic local backups before writing, and built-in translation memory so game updates only translate new or changed lines.

<img src="assets/cards/card-safe.png" alt="Free built-in engines, automatic backups, translation memory, and optional AI providers with cost cap" width="100%">

---

## Supported Game Engines (18)

| Engine Family | Supported Versions / Formats | How Lexi Handles It |
|---|---|---|
| **Ren'Py** | `.rpy`, compiled `.rpyc`, `.rpa` archives | Native `tl/<language>/` output, official menu translations, auto font patch, optional in-game language switcher |
| **RPG Maker (Modern)** | RPG Maker MV, RPG Maker MZ | Native JSON/JS text extraction & write-back, control-code & quest/actor-condition protection, auto font patch |
| **RPG Maker (Classic)** | RPG Maker VX Ace, VX, XP, 2000 / 2003 | Native script/map/database extraction & write-back with safe backup before write |
| **Unity** | Unity Mono & Unity IL2CPP | **Autopilot & Live Bridge** (BepInEx + XUnity), packed text extraction & auto font patch |
| **Unreal Engine** | Unreal Engine 4 & Unreal Engine 5 | **Autopilot & Live Bridge** (UE4SS), `.locres`/text handling & `.ufont` automatic font patch |
| **Godot** | Godot 3 & Godot 4 | `.pck` / resource scanning, translation write-back & tag protection |
| **Visual Novel & Scripting** | TyranoScript / TyranoBuilder, WOLF RPG Editor, KiriKiri / KAG, QSP | Native script & scenario extraction, tag/command preservation, backup before write |
| **Web, Indie & Tactical** | HTML / Twine (SugarCube & Harlowe), GameMaker, SRPG Studio | Native HTML/data/JSON string scanning, markup preservation & backup before write |

---

## The app

Lexi is a native Windows desktop app built for speed, readability, and safe local workflows.

<details>
<summary>More app screenshots (Overview, Autopilot, Quality & Editor, Light Themes, Arabic RTL)</summary>

<br>

<img src="screenshots/app-overview.png" alt="Lexi Game Translator overview screen with live preview, progress, backups, and Game Shelf" width="100%">

*Overview: live preview, adaptive game cover colors, automatic backups, and Game Shelf.*

<img src="screenshots/app-autopilot.png" alt="Lexi Autopilot screen ready for an Unreal Engine game with Live Bridge and Auto Font Patch" width="100%">

*Autopilot & Live Bridge: automated plugin setup, font patching, and one-click launch for Unity and Unreal titles.*

<img src="screenshots/app-editor.png" alt="Lexi quality check and built-in line editor with Retranslate problems and CSV import/export" width="100%">

*Quality & editing: spot broken tags or untranslated lines, retranslate problems in one click, edit in place, or export CSV.*

<img src="screenshots/app-themes.png" alt="Lexi Paper Light high-contrast light theme" width="100%">

*Light & dark themes: high-contrast Paper Light and Daylight Light alongside adaptive dark palettes.*

<img src="screenshots/app-rtl.png" alt="Lexi native right-to-left Arabic interface" width="100%">

*12 interface languages: includes full native right-to-left Arabic layout.*

</details>

---

## Plans

Choose the plan that fits your workflow:

| Plan | Price | Features & Engines | Requirements |
|---|---|---|---|
| **Basic** | **Free forever** | All **18 game engines**, Autopilot & Live Bridge, Auto Font Patch, Auto Word-Wrap, 2-phase RPG Maker glossary, **Built-in Save Editor** (SHA-256 backups, Ren'Py Dev Console/Rollback/Skip), existing `.srt`/`.vtt` subtitle translation, **Fuzzy Translation Memory & Regex QA**, **JoiPlay Android `.zip` + Wi-Fi QR**, backups, Game Shelf, CSV, patch `.zip`, unlimited free MT (Google + Edge chain; Bing/Yandex with own key), **Free Standard AI** (bring your own key for OpenAI, Gemini Direct, Claude, DeepSeek, Groq, OpenCode Go, or local Ollama / LM Studio / `llama.cpp` — no throttling, manual Thinking Mode), **0 MB Windows OCR (Scan Once)**, **Clipboard Bridge**, and **Image Studio** (scan, edit, live LaMa preview, single fast save). | None. No account, no sign-in, no daily limit. |
| **Lexi Pro (Lifetime)** | **$19.99 one-time** *(launch price)* | Everything in Basic, plus **Optimized AI Studio Engine** (model-adaptive prompt caching, parallel scene lanes, JIT Context Bible, automatic second-pass repair, local safeguards, live savings card & 10-line comparison), **hands-free continuous Live Screen OCR + local HD RapidOCR**, **full Image/CG Studio** (permanent local LaMa AI saves & batch whole-folder translation), **local Whisper + FFmpeg video/audio subtitler**, **Pro Save & Player Tools** (Save Diff, Quick Save Templates, RPG Maker DB Inventory Catalog, pure JS RPG Maker `F10` Helper, reversible Ren'Py Gallery/CG Unlocker, 18-engine Term Consistency Scanner), and hide `"Translated with Lexi"`. | One-time purchase for 1 Windows PC on [itch.io](https://lexiapps.itch.io/lexi-pro-lifetime) (instant key), [Buy Me a Coffee](https://buymeacoffee.com/lexiapps/e/603903), [Patreon Shop](https://www.patreon.com/LexiApps/posts/lexi-pro-one-176639487), or [Direct Crypto](https://lexiapps.dev/lexi-game-translator/#support) (USDT, USDC, BTC, LTC, SOL, TON & 300+ coins via NOWPayments, automatic regional pricing). |
| **Lexi Pro (Monthly)** | **$6 / mo** | Same features as Lexi Pro Lifetime with monthly flexibility. | Optional [Patreon](https://www.patreon.com/cw/LexiApps) subscription (1 PC). |
| **Lexi Supporter** | **$4 / mo** | Optional voluntary support for ongoing development (no extra features). | Optional [Patreon](https://www.patreon.com/cw/LexiApps) membership. |

### How licensing works
- **Optional 3-day trial:** Every computer can start an optional one-time 3-day trial of all Lexi Pro features from inside the app. Lexi Basic works without it.
- **One-time Lifetime activation:** Open **License → Activate** inside Lexi and paste your `LEXI-PRO-...` key (instant on [itch.io](https://lexiapps.itch.io/lexi-pro-lifetime) or [Direct Crypto](https://lexiapps.dev/lexi-game-translator/#support)), `BMAC-<order ID>` ([Buy Me a Coffee](https://buymeacoffee.com/lexiapps/e/603903)), or signed `LEXI1-...` key ([Patreon Shop](https://www.patreon.com/LexiApps/posts/lexi-pro-one-176639487)). Lexi binds it to your PC and verifies it locally offline afterward.
- **Optional Patreon Monthly:** Subscribe on [Patreon](https://www.patreon.com/cw/LexiApps), open Lexi, and click **Sign in with Patreon**. One license = one computer.
- **Lexi does not lock when a plan ends:** If your trial or monthly membership ends, Basic keeps working with all 18 engines, free machine translation, and Free Standard AI; only Lexi Pro features turn off.

---

## Getting Started

1. **Download:** Grab the latest Windows installer from the [Releases page](https://github.com/lexi-apps/lexi-renpy-translator/releases/latest).
2. **Install:** Run the installer (per-user install, no administrator permissions required).
3. **Open:** Launch Lexi and start using Basic immediately with no account or login.
4. **Drop a game folder:** Lexi automatically detects the engine, counts translatable lines, and checks your translation memory.
5. **Translate & play:** Pick your target language and engine (free MT or your own cloud/local AI), press **Translate**, and launch your game right from Lexi.

---

## Requirements

- **Operating System:** Windows 10 or Windows 11 (64-bit).
- **Internet Connection:** Required for online translation engines and update checks. Local AI (**Ollama**, **LM Studio**, built-in `llama.cpp`), local **RapidOCR**, local **LaMa ONNX**, and local **Whisper + FFmpeg** run offline on your own computer once installed.

---

## Privacy & Data

- **Your data stays on your computer:** settings, Game Shelf, translation memory, glossaries, and backups are stored locally.
- **API keys** stay in memory unless saved to the Windows Credential Manager (never written to logs or sent to Lexi Apps).
- **What leaves your computer:** only the text you choose to translate is sent directly from your PC to the engine you select (e.g., Google, Microsoft Edge, OpenAI, Gemini Direct, or your local Ollama endpoint).
- **License server:** contacted only if you start the optional trial, redeem a one-time Lifetime code, or sign in with Patreon. It stores only your machine code (one-way hash of hardware IDs), order/code hash or Patreon user ID, license dates, encrypted renewal token (Patreon only), and a salted hash of your IP address for abuse limits. No name, no email, no card details.
- **Report a problem** sends a redacted log (API keys, license key, and Windows username stripped automatically) and your message — only when you click Send.
- **No silent model downloads:** optional local packs (RapidOCR, LaMa ONNX, `llama.cpp`, Whisper + FFmpeg) are only downloaded after your explicit click and verified with SHA-256.
- **Verified updates:** update packages are checked with an Ed25519 digital signature and SHA-256 before installing. Automatic update checks can be turned off in Settings.

---

## Frequently Asked Questions

#### Is Lexi really free?
Yes. **Basic** is free forever across all 18 game engines, with no account, no sign-in, and no daily limit — including free machine translation, Free Standard AI with your own API key or local models, Clipboard Bridge, 0 MB Windows OCR (Scan Once), and Image Studio preview/single fast save.

#### Do I need Lexi Pro to use OpenAI, Gemini, Claude, or Ollama?
No. Standard AI (bring your own API key or local Ollama / LM Studio / `llama.cpp`) is free in Basic with no throttling. **Lexi Pro** adds the **Optimized AI Studio Engine** (prefix caching, parallel scene lanes, JIT Context Bible, auto second-pass repair, local safeguards, and live savings card) alongside hands-free Live Screen OCR, HD RapidOCR, and full batch LaMa Image Studio.

#### What happens when my Pro trial or monthly subscription ends?
Lexi does not lock. Basic continues working with all 18 engines, free machine translation, and Free Standard AI; only Lexi Pro features turn off.

#### Windows SmartScreen warns me when I run the installer. Is that normal?
Windows may show "Windows protected your PC" the first time you run the installer because the binary is not code-signed yet (code-signing certificates are paid). Each release includes SHA-256 checksums and is scanned on VirusTotal before publishing. Click **More info**, then **Run anyway**, and always download from the [official GitHub releases page](https://github.com/lexi-apps/lexi-renpy-translator/releases).

#### How does Lexi protect my game files?
Before writing translations, font patches, or translated images, Lexi creates an automatic local backup of the affected files so you can restore your originals in one click from the Backups panel.

#### Can I disable automatic update checks?
Yes. You can turn off automatic update checks anytime in Settings.

---

## Support & Bug Reports

- **In the app:** open **About → Report a problem** (secrets and Windows usernames are automatically redacted).
- **Discord:** join the community on [Discord](https://discord.gg/HN9eWThUn2).
- **GitHub Issues:** open an issue on [GitHub Issues](https://github.com/lexi-apps/lexi-renpy-translator/issues) with your Windows version, game engine, and translation engine.
- **Get Lexi Pro or support development:** one-time Lifetime license on [itch.io](https://lexiapps.itch.io/lexi-pro-lifetime), [Buy Me a Coffee](https://buymeacoffee.com/lexiapps/e/603903), [Patreon Shop](https://www.patreon.com/LexiApps/posts/lexi-pro-one-176639487), or [Direct Crypto (`lexiapps.dev`)](https://lexiapps.dev/lexi-game-translator/#support), or optional monthly membership on [Patreon](https://www.patreon.com/cw/LexiApps).

---

## More from Lexi Apps

- **Website:** [lexiapps.dev](https://lexiapps.dev/)
- **[Lexi Download Manager](https://lexiapps.dev/lexi-download-manager/)** ([GitHub](https://github.com/lexi-apps/lexi-download-manager)): a free multi-part download manager for Windows, with no ads and no account.
- **[LexiDictate](https://lexiapps.dev/lexi-dictate/)** ([GitHub](https://github.com/lexi-apps/lexi-dictate)): fast system-wide voice dictation and on-screen selection translation for Windows.

---

## License

Lexi Game Translator is closed-source software. The source code is not part of this repository, which hosts official releases and documentation.

---

<details>
<summary>🇹🇷 Türkçe özet</summary>

### Lexi Oyun Çevirmeni

**Lexi Oyun Çevirmeni**, **18 farklı oyun motorundaki** oyunları kendi dilinize çeviren, ayrıca her pencere için **Canlı Ekran OCR** katmanı ve çevrimdışı **Görsel / CG Çeviri Stüdyosu** sunan yerel bir Windows masaüstü uygulamasıdır (Windows 10/11, 64-bit).

#### Öne Çıkan Özellikler
- **18 Oyun Motoru:** Ren'Py, RPG Maker (2000/2003, XP, VX, VX Ace, MV, MZ), Unity (Mono ve IL2CPP), Unreal Engine 4 ve 5, Godot 3 ve 4, Tyrano, WOLF RPG, KiriKiri, QSP, HTML/Twine, GameMaker ve SRPG Studio.
- **Otopilot ve Canlı Köprü:** Unity ve Unreal oyunlarında eklenti kurulumunu ve font yamasını otomatik hazırlar; Ren'Py ve RPG Maker gibi motorlarda sade arayüz sunar.
- **Basic Süresiz Ücretsiz (Standart AI Dâhil):** Hesap, giriş veya günlük sınır olmadan ücretsiz makine çevirisi (Google + Edge zinciri; kendi anahtarınızla Bing/Yandex), **Ücretsiz Standart AI** (kendi API anahtarınızla OpenAI, Gemini Direct, Claude, DeepSeek, Groq, OpenCode Go veya yerel Ollama / LM Studio / `llama.cpp` — kısıtlamasız, elle Düşünme Modu seçimi), 0 MB Windows OCR (Tek Kare Tara), Pano Köprüsü ve Görsel Stüdyo önizleme/tekil hızlı kayıt dâhildir.
- **Kayıt Düzenleyici, Otomatik Satır Kaydırma & JoiPlay Android:** Basic'te SHA-256 yedekli **Kayıt Düzenleyici** (Ren'Py 7/8, RPG Maker, Twine, Godot, GameMaker), Ren'Py Geliştirici Konsolu/Geri Alma/Atlama açıcı, otomatik satır kaydırma, RPG Maker 2 aşamalı sözlük, Bulanık Çeviri Belleği, Regex QA, mevcut `.srt`/`.vtt` altyazı çevirisi ve **JoiPlay Android `.zip` + yerel Wi-Fi QR aktarımı** ücretsizdir.
- **Lexi Pro:** **Optimize AI Stüdyo Motoru** (model uyumlu önbellek, paralel sahne şeritleri, anlık Bağlam Özeti, otomatik 2. tur onarım, yerel model korumaları, canlı tasarruf kartı ve 10 satırlık karşılaştırma), eller serbest sürekli Canlı Ekran OCR + yerel HD RapidOCR, kalıcı LaMa AI arka plan silmeli toplu Görsel/CG Stüdyosu, yerel **Whisper + FFmpeg** video/ses altyazı üreticisi, **Pro Kayıt ve Oyun İçi Araçlar** (Kayıt Farkı, Hızlı Şablonlar, RPG Maker Envanter Kataloğu, harici `.exe` enjektörsüz saf JS RPG Maker `F10` Yardımcısı, geri alınabilir Ren'Py Galeri/CG Açıcı, 18 motor Terim Tutarlılık Tarayıcısı) ve oyun içi `"Translated with Lexi"` satırını gizleme özelliğini açar.
- **Otomatik Yedek, Font Yaması ve Güvenlik:** Yazmadan önce otomatik yerel yedek alınır; Türkçe, Kiril, Arapça/İbranice, CJK, Tayca ve Hintçe için otomatik font yaması uygulanır; karakter adları, görev/olay koşulları ve etiketler korunur.
- **12 Arayüz Dili ve Temalar:** Tam sağdan sola (RTL) Arapça dâhil 12 arayüz dili, koyu/açık temalar ve eski Windows 10 sürücüleri için isteğe bağlı **Güvenli Grafik Modu**.
- **Planlar:**
  - **Basic (Süresiz Ücretsiz):** 18 oyun motoru, ücretsiz MT, Ücretsiz Standart AI (kendi anahtarınız veya yerel model), Tek Kare OCR, Pano Köprüsü, Görsel Stüdyo önizleme/tekil kayıt, kalite editörü, CSV ve yama `.zip`.
  - **Lexi Pro Ömür Boyu ($19.99 tek seferlik lansman fiyatı):** 1 Windows PC için aboneliksiz ömür boyu lisans ([itch.io](https://lexiapps.itch.io/lexi-pro-lifetime), [Buy Me a Coffee](https://buymeacoffee.com/lexiapps/e/603903), [Patreon Shop](https://www.patreon.com/LexiApps/posts/lexi-pro-one-176639487) veya [Doğrudan Kripto](https://lexiapps.dev/tr/lexi-game-translator/#support) — otomatik bölgesel fiyatlandırmayla).
  - **Lexi Pro Aylık ($6/ay) / Lexi Supporter ($4/ay):** İsteğe bağlı [Patreon](https://www.patreon.com/cw/LexiApps) planları.
- **İsteğe bağlı 3 günlük Pro denemesi:** Her bilgisayarda bir kez uygulama içinden başlatılabilir; süre dolunca program kilitlenmez, Basic çalışmaya devam eder.

#### Hızlı Başlangıç
1. [Releases](https://github.com/lexi-apps/lexi-renpy-translator/releases/latest) sayfasından Windows kurulum dosyasını indirin.
2. Kurulumu çalıştırın (yönetici yetkisi gerekmez). Windows SmartScreen çıkarsa **Ek bilgi → Yine de çalıştır** seçeneğini kullanın.
3. Lexi'yi açın, oyun klasörünü bırakın, hedef dili ve çeviri motorunu seçip çeviriyi başlatın.

</details>

---
### Lexi Pro (Optional)
- **One-Time Lifetime (Crypto / Regional PPP):** [lexiapps.dev](https://lexiapps.dev/lexi-game-translator/#support)
- **One-Time Lifetime (itch.io):** [lexiapps.itch.io/lexi-pro-lifetime](https://lexiapps.itch.io/lexi-pro-lifetime)
- **One-Time Lifetime (Buy Me a Coffee):** [buymeacoffee.com/lexiapps](https://buymeacoffee.com/lexiapps/e/603903)
- **Monthly Membership:** [Patreon](https://www.patreon.com/cw/LexiApps)

### Links
- **Website:** [lexiapps.dev](https://lexiapps.dev/)
- **itch.io:** [lexiapps.itch.io/lexi-game-translator](https://lexiapps.itch.io/lexi-game-translator)
- **Discord:** [discord.gg/HN9eWThUn2](https://discord.gg/HN9eWThUn2)
- **Patreon:** [patreon.com/cw/LexiApps](https://www.patreon.com/cw/LexiApps)
- **Buy Me a Coffee:** [buymeacoffee.com/lexiapps](https://buymeacoffee.com/lexiapps)
