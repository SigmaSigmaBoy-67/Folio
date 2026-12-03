# Folio

A quiet, private page that saves everything you copy—even in the background from other apps.

---

## Why Do You Sometimes Need Python? (Explained Simply)

Imagine your web browser (like Chrome or Safari) is a **locked treehouse**. It keeps websites from peeking outside the window at the rest of your computer—which is great for keeping you safe!

Because of that locked window, a normal web page can't see when you copy a word in another app (like a game, chat, or school document).

To catch what you copy from *other* apps, Folio uses a tiny **helper** that sits quietly on your computer and hands your copied words straight to your Folio page:

- **On Windows**: Your computer already comes with its own built-in helper (**PowerShell**), so you **don't need to download Python or Node.js at all!**
- **On Mac or Linux**: The helper is written in **Python** (a free language that computers understand, like a translator). Most Macs and Linux computers already have it, and if yours doesn't, it takes 1 minute to download.
- **Do you need Node.js?** **No!** Folio does not use Node.js at all.

---

## How Folio Keeps Everything Private

1. **Zero Internet**: Folio never talks to the internet. Everything (colors, icons, font, and code) lives right inside your folder.
2. **Stays Only on Your Computer**:
   - In **Background Mode**, your copied words are saved in one private file on your own computer (`~/.folio/clips.json`) and shown only to you at `http://127.0.0.1:4789`.
   - In **Browser-Only Mode**, your words stay inside your browser's own storage.
3. **Mask Text**: Click **Mask text** to turn your words into `••••••••••••` so nobody looking at your screen can read them.
4. **Passcode Lock**: Click **Lock** to put a secret passcode on the page whenever you walk away. You can remove it anytime with **Remove passcode**.
5. **Clear All**: Click **Clear all** twice to erase everything right away.

> **Tip:** If you share a computer with other people, click **Clear all** twice before you leave.

---

## Step-by-Step Setup

### Option 1: Windows (Easiest — Nothing to Download!)
1. Unzip `folio-repo.zip`.
2. Double-click **`Start-Folio-Windows.bat`**.
3. Folio starts quietly in the background and opens in your browser.
4. Copy any word in any app—it shows up on your Folio page by itself!

**Make it start automatically when you turn on your PC (optional):**
1. Press `Win + R` on your keyboard, type `shell:startup`, and press **Enter**.
2. Right-click `Start-Folio-Windows.bat` → **Create shortcut**, and drag the shortcut into that Startup folder.

---

### Option 2: Mac or Linux (Background Auto-Record)

#### Step 1: Check if you already have Python
Open **Terminal** and type:
```bash
python3 --version
