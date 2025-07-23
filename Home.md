## 📘 IHAR — HAR Image Extractor (Final Project Wiki)

> Simple. Local. Reliable.  
> IHAR is a GUI-based tool that extracts embedded images from `.har` files exported via browser DevTools.

---

### 🛠 What It Does

IHAR parses HAR (HTTP Archive) files exported from modern browsers and extracts embedded base64-encoded image content.  
Useful for:

- Retrieving media from blocked or expired websites
- Extracting assets from dynamic content
- Offline archiving and scraping

---

### ⚙ How to Use

#### ▸ From browser:
1. Open **DevTools** (`F12` or `Ctrl+Shift+I`)
2. Go to the **Network** tab
3. Refresh the page and filter by `img`
4. Right-click anywhere → `Save all as HAR with content`

#### ▸ In IHAR:
1. Launch `extractor_gui.exe`
2. Select the exported `.har` file
3. Click `IMPORT` to extract embedded images
4. Images will be saved to the output folder

Supports `.png`, `.jpg`, `.webp`, `.avif`, and more.

---

### 🧹 Features

- 👟 Drag-and-drop GUI (PyQt6)
- 🌐 Multi-language UI (18+ locales)
- 📁 Embedded image extraction
- 🔌 Works without Python installed

---

### 🧳 Distribution

IHAR is distributed as a standalone `.exe` inside a `.zip` archive.  
You can find the latest version under [Releases](../../releases). No installation required.

---

### 📜 License

Licensed under **GNU GPLv3** — open-source, editable, redistributable.  
Please retain author credit and license if modifying.

---

### 🧑 Author

**Egorin Eugene Alexandrovich (2025)**  
Built with LLM-based code support, authored manually.  
Final version. No further development is planned.
