<img src="assets/favicon.svg" width="52" height="52" alt="SpeechBot logo" />

# SpeechBot

SpeechBot is a compact text-to-speech assistant that reads your text aloud with a friendly animated bot and multilingual voices from your own device. You type or paste text, choose a language and voice, and press **Speak**; you can also dictate text with the microphone, save scripts and export them. It runs entirely in the browser with HTML, CSS, vanilla JavaScript and the Web Speech API, so there is no speech backend, no analytics and no dependency to install. A hosted version is available for everyday listening, and a local server is provided for development.

**[Open SpeechBot](https://speechbot-voice-assistant.snowyspoon16.chatgpt.site)**

Use this hosted link for everyday listening. No terminal or `npm start` is needed. The hosted Site currently uses owner-only access, so your ChatGPT sign-in may be required. Localhost is only for development.

---

## Table of Contents

1. [Flow Diagram](#flow-diagram)
2. [How to Run](#how-to-run)
3. [Project Files](#project-files)
4. [Technologies Used](#technologies-used)
5. [Feature Overview](#feature-overview)
6. [Language and Browser Support](#language-and-browser-support)
7. [Your Scripts and Privacy](#your-scripts-and-privacy)
8. [Testing and Verification](#testing-and-verification)
9. [Troubleshooting](#troubleshooting)
10. [Release and Hosting](#release-and-hosting)
11. [References](#references)

---

## Flow Diagram

### Class diagram: roles and system components

```mermaid
classDiagram
    direction LR

    class User {
        +typeOrPasteText()
        +chooseLanguageAndVoice()
        +speakPauseResumeStop()
        +dictate()
        +importExportText()
        +saveScripts()
    }
    class BrowserUI {
        +index.html
        +style.css
        +BotIllustration
        +ThemeSwitch
        +ReadingView
    }
    class UIController {
        +script.js
        +dictation()
        +scriptActions()
        +keyboardShortcuts()
    }
    class SpeechCore {
        +speech-core.js
        +playbackControl()
        +textUtilities()
    }
    class SpeechSynthesisAPI {
        +speak()
        +pauseResume()
        +cancel()
        +getVoices()
    }
    class SpeechRecognitionAPI {
        +dictationInput()
    }
    class DeviceVoices {
        +BrowserVoices
        +OperatingSystemVoices
    }
    class LocalStorage {
        +up to 20 scripts
        +voiceSettings
        +draftRecovery
        +themePreference
    }
    class LocalServer {
        +scripts/
        +port 5185
    }
    class StaticBuild {
        +dist/
    }

    User --> BrowserUI : interacts
    BrowserUI --> UIController : events
    UIController --> SpeechCore : play and text tools
    SpeechCore --> SpeechSynthesisAPI : reads aloud
    SpeechSynthesisAPI --> DeviceVoices : uses
    UIController --> SpeechRecognitionAPI : dictation
    UIController --> LocalStorage : saves and restores
    LocalServer --> BrowserUI : serves in development
    StaticBuild --> BrowserUI : serves in hosting
```

### Reading flow

```mermaid
flowchart LR
    A[Type, paste, import<br/>or dictate text] --> B[Choose language<br/>and voice]
    B --> C[Adjust speed, pitch,<br/>volume and style]
    C --> D[Press Speak]
    D --> E[Browser speech engine<br/>reads with device voice]
    E --> F{Control}
    F -- Pause / Resume --> E
    F -- Stop / Restart --> D
    F -- Finished --> G[Save script or<br/>Export .txt]
```

---

## How to Run

### Option 1: Hosted link (recommended for everyday use)

Open **[SpeechBot](https://speechbot-voice-assistant.snowyspoon16.chatgpt.site)** in a modern browser. No installation, terminal or `npm start` is needed. The hosted Site currently uses owner-only access, so a ChatGPT sign-in may be required.

### Option 2: Local development (optional)

Requirements:

- **Node.js 20+**
- No dependency installation is needed.

```bash
cd SpeechBot
npm start
```

Open **http://127.0.0.1:5185**.

| Command | What it does |
| --- | --- |
| `npm start` | Starts the local server on port 5185 |
| `bash start.sh` | Alternative launcher on Ubuntu |
| `PORT=5186 npm start` | Starts on another port if 5185 is occupied |
| `npm run verify` | Checks the source and runs the 32 automated tests |
| `npm run build` | Copies public assets to `dist/` for static hosting |

Ports **3000** and **3002** are reserved for GitStack and are rejected by the launcher.

### Keyboard shortcuts

| Action | Shortcut |
| --- | --- |
| Play / pause | **Ctrl/⌘ + Enter** |
| Save script | **Ctrl/⌘ + S** |
| Stop | **Escape** |

Dialogs retain normal keyboard behavior.

---

## Project Files

Important files and what each one does:

```text
SpeechBot/
├── index.html              # Compact interface, saved scripts and dialogs
├── style.css               # Responsive layout, themes and animation
├── script.js               # UI, dictation, storage and script actions
├── speech-core.js          # Speech playback and text utilities
├── assets/
│   ├── favicon.svg         # Logo
│   └── bot.css             # Original CSS bot illustration
├── scripts/                # Local server, static build and source checks
├── tests/                  # Regression tests (32 automated tests via npm run verify)
├── dist/                   # Static output created by npm run build
├── start.sh                # Ubuntu launcher
├── package.json            # npm scripts (start, verify, build)
├── VERIFICATION.md         # Test scope and real-device checks
├── CHANGELOG.md            # Release updates
└── ORIGINAL-PROJECT.md     # Reference to the original project
```

---

## Technologies Used

- **HTML:** Defines the compact interface, saved-script list and dialogs in one page without a framework.
- **CSS:** Provides the responsive layout, dark and light themes and animation, including the original CSS-drawn bot illustration.
- **Vanilla JavaScript:** Handles the interface, dictation, storage and script actions without any framework or build dependency.
- **Web Speech API (SpeechSynthesis):** Reads text aloud using voices installed in the user's browser and operating system, including multilingual voices.
- **Web Speech API (SpeechRecognition):** Enables microphone dictation in a chosen dictation language, where the browser and device support it.
- **Browser local storage:** Keeps up to 20 scripts with voice settings, plus drafts and theme preferences, in the same browser only.
- **Node.js 20+:** Runs the small local development server, the static build script and the source checks, with no installed dependencies.
- **Automated tests:** `npm run verify` checks the source and runs 32 regression tests; `VERIFICATION.md` lists real-device checks.
- **Static hosting:** `npm run build` copies public assets to `dist/`, so the app can be deployed as plain static files.

---

## Feature Overview

| Area | What it includes |
| --- | --- |
| **Reading** | Type or paste text, choose language and voice, press **Speak**; pause, resume, stop, restart and preview a voice |
| **Speed and voice** | Quick speed buttons; **More controls** for pitch, volume, detailed speed, reading styles and dictation language |
| **Dictation** | Dictate with the microphone, or switch to Reading view |
| **Toolbar** | Import text, copy, export and save scripts |
| **Scripts** | Keep up to 20 scripts with their voice settings; drafts and theme preferences recover in the same browser |
| **Samples** | Calm, Story and বাংলা sample texts |
| **Themes** | Dark and light themes |
| **Design** | Compact screen with the bot illustration from the supplied original project; retains the features introduced in SpeechBot Studio 2.0 |

### Limits

- The editor holds **12,000 characters**.
- Import supports UTF-8 `.txt` and `.md` files up to **512 KB**, within the editor limit.
- Markdown is treated as plain text.
- Audio download is unavailable; **Export .txt** saves your words.

---

## Language and Browser Support

- Voices come from your browser and operating system.
- Bangla playback needs an installed `bn-BD` or `bn-IN` voice. Unavailable languages are labelled clearly.
- Language selection changes the reading voice; it **does not translate** text.
- Dictation, word highlighting and pause behavior depend on browser and device support.
- Some voices and recognition services need an internet connection.

---

## Your Scripts and Privacy

- Scripts stay in this browser's local storage. They are **not synchronized** between devices, profiles or addresses.
- Localhost and hosted drafts use separate storage. Export and import to move text between them.
- Clearing site data removes the workspace.
- If storage is blocked or full, SpeechBot shows **Session only**. Export important text to keep it.
- Dictation audio may be processed by your browser provider.
- SpeechBot has no speech-generation backend and no analytics.

---

## Testing and Verification

```bash
npm run verify
npm run build
```

- `verify` checks the source and runs **32 automated tests**.
- `build` copies public assets to `dist/`.
- See `VERIFICATION.md` for the test scope and real-device checks.

---

## Troubleshooting

| Problem | Solution |
| --- | --- |
| Hosted link asks me to sign in | The hosted Site currently uses owner-only access, so a ChatGPT sign-in may be required. |
| Port 5185 is occupied | Start on another port: `PORT=5186 npm start`. Ports 3000 and 3002 are reserved for GitStack and are rejected. |
| No Bangla voice available | Install a `bn-BD` or `bn-IN` voice on your device. Unavailable languages are labelled in the app. |
| Text is not translated when I change language | Expected: language selection changes only the reading voice. |
| Dictation, highlighting or pause does not work | These depend on browser and device support; try another supported browser. |
| Scripts missing after switching address or device | Storage is per browser, profile and address. Export from one place and import in the other. |
| App shows **Session only** | Browser storage is blocked or full. Export important text with **Export .txt**. |
| Cannot download audio | Audio download is unavailable. Use **Export .txt** to save your words. |

---

## Release and Hosting

- The live link points to the deployed **2.1** release.
- Pushing to your own GitHub repository does not automatically redeploy the hosted Site.
- The ZIP contains the complete source and static files.
- See [CHANGELOG.md](CHANGELOG.md) for updates and [ORIGINAL-PROJECT.md](ORIGINAL-PROJECT.md) for the original reference.

---

## References

- [Web Speech API: SpeechSynthesis](https://developer.mozilla.org/en-US/docs/Web/API/SpeechSynthesis)
- [Web Speech API: SpeechRecognition](https://developer.mozilla.org/en-US/docs/Web/API/SpeechRecognition)
- [Node.js](https://nodejs.org/en/download)
