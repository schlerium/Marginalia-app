# Marginalia

**A calm, private PDF reader with a notes editor built in.**

Marginalia reads your PDFs, Word documents and text files, and lets you write notes right beside them. It takes the best ideas from the reading and note-taking apps you already know, and leaves out the parts you don't need: no ads, no trackers, no accounts, no subscriptions.

---

## Why Marginalia

- 🚫 **No ads, no tracking, no account.** Your files never leave your phone.
- ⚡ **Light and fast.** A single app, works offline.
- 🎨 **Looks at home.** Dark and light themes, clean typography, and a notes editor modelled on the apps you already use.
- 🧭 **Does one job well.** Read, annotate, take notes. Nothing else.

---

## Features

### Reader
| | |
|---|---|
| **Formats** | PDF, `.docx`, `.txt`, `.md` |
| **Zoom & scroll** | Pinch to zoom, smooth scrolling, page-number jump |
| **Progress** | Shows how far you are in a document and remembers your place |
| **Page sorter** | Reorder, copy, cut or delete PDF pages with a visual grid |
| **Themes** | Dark, light, or follow your phone |

### Library
- **Recent**: your last 6 files. Older copies fade to grey after 14 days.
- **Pinned**: keep important files forever, with no limit.
- **Select mode**: long-press to pin, unpin or delete several files at once.
- **Open from anywhere**: share a PDF to Marginalia from Files, WhatsApp, email and more.

### Notes
- **Write** with the **+** button, or use **Add quote to note** while reading.
- **Notebooks** group your notes. Move several at once.
- **Format sheet** with text styles, a colour wheel for text and highlights, and lists.
- **Separator lines** between paragraphs: solid, dashed, hand-drawn or double.
- **Page breaks**, images, tables and links.
- **Organise**: favourites, search, pin, lock, and a **Recently deleted** bin so nothing is lost by accident.

### Your data
- Stored on your device. Nothing is uploaded.
- Export notes and backups to **Downloads**, and restore them whenever you need.

---

## Getting started

### Android
1. Download the latest APK from the **Releases** page.
2. Install it and allow installs from this source if asked.
3. Tap **Open** and choose a file.
4. Optional: set Marginalia as your default PDF reader from the first-launch prompt.

### Build it yourself
This repo builds with GitHub Actions (see `.github/workflows/build.yml`):

```bash
cd marginalia-android
gradle assembleDebug      # debug build
gradle assembleRelease   # signed release, if keystore secrets are set
```

The APK appears in `app/build/outputs/apk/`.

---

## How it's built

- **One HTML file** (`app/src/main/assets/index.html`) contains the whole reader and notes app, including the PDF engine, so it runs offline.
- **A thin Android shell** (`MainActivity.java`) hosts the page in a WebView and handles the file picker, saving to Downloads, opening PDFs from other apps, and the back button.
- No external services, no analytics libraries.

```
marginalia-android/
├── app/src/main/
│   ├── assets/index.html          # the whole app
│   ├── java/.../MainActivity.java # Android shell
│   ├── res/                       # icons, styles, file-provider paths
│   └── AndroidManifest.xml
├── build.gradle
└── settings.gradle
```

---

## Roadmap

- Tablet-friendly layouts
- More annotation tools
- Faster handling of very large files

Suggestions are welcome. Open an issue with the feature and why it would help you read.

---

## Credits

Inspired by the reading and note-taking apps that set the bar for clean, focused design. Marginalia is an independent project and is not affiliated with any of them.

## Licence

Add your licence here (for example MIT, or "All rights reserved" if you prefer).

---

*Read more. Write in the margins. Keep your attention.*
