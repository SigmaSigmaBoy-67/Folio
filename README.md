# Folio

**Folio is a quiet little notebook on your screen that remembers every word you copy.**

When you copy a word, a link, or a note anywhere on your computer, Folio catches it and keeps it safe on one clean page—just for you.

---

## Why Does Folio Need a Helper? (Like a Treehouse!)

Imagine your web browser (like Chrome, Edge, or Safari) is a **locked treehouse**.
It has walls and a roof to keep strangers on the internet from peeking at what you are doing on your computer. That is great for keeping you safe!

Because the treehouse window is locked, a normal web page cannot see when you copy a word in *another* app (like a game, a chat, or a school paper).

So Folio has a tiny, friendly **helper** that sits quietly on your own computer:
1. You copy a word in any app (`Ctrl + C` or `Cmd + C`).
2. The little helper notices it right away.
3. The helper hands it through the window straight onto your Folio page!

### Which Helper Should I Pick?
- **On Windows?** Your computer already has a built-in helper called **PowerShell**. You don't have to download anything!
- **Have Node.js?** Use the **Node.js** helper (works on Node 18, 20, 22, and 24+).
- **Have Python?** Use the **Python** helper.
- **Don't want any helper at all?** Just double-click `Folio_Fixed.html`! It still works—you just press `Ctrl + V` (or `Cmd + V` on Mac) on the page whenever you want to drop a copied word onto your list.

---

## How Folio Keeps Your Words Private

1. **No Internet Needed**: Folio never sends anything over the internet. Everything inside `Folio_Fixed.html` lives right on your own computer.
2. **Only on Your Computer**:
   - **With a helper running**: Your words are saved in one private file on your own computer (`.folio/clips.json` inside your home folder) and shown only to you at `http://127.0.0.1:4789` (which is a private address that only your computer can see).
   - **Without a helper**: Your words stay inside your browser's own memory (`localStorage`) on your screen.
3. **Mask Text (Hide Words)**: Click **Mask text** to turn all your words into little dots (`••••••••••••`) so nobody walking behind you can read your screen.
4. **Passcode Lock**: Click **Lock** to put a secret code on the page when you walk away. Nobody can see your list until you type the code again. (You can click **Remove passcode** anytime when it's unlocked.)
5. **Clear All (Big Eraser)**: Click **Clear all** two times in a row to erase every single word and your passcode right away.

> **Friendly reminder:** Your words are saved on your computer so you can read them later. If you are using someone else's computer or a school/library computer, click **Clear all** twice before you leave!

---

## What Each File in This Folder Does

- **`Folio_Fixed.html`** — The main Folio page! You can open this directly in any browser.
- **`Start-Folio-Windows.bat`** — A 1-click button for Windows that starts the helper silently in the background.
- **`folio_bg.ps1`** — The Windows PowerShell helper (runs automatically when you click `Start-Folio-Windows.bat`).
- **`folio_bg.mjs`** — The helper for Node.js (works on Node 18, 20, 22, and 24+).
- **`folio_bg.py`** — The helper for Python 3.
- **`start_folio_mac_linux.sh`** — A 1-command launcher for Mac and Linux that runs `folio_bg.py` in the background.

---

## Step-by-Step: How to Set It Up

First, download this folder from GitHub (click the green **Code** button → **Download ZIP**, then open the folder—or run `git clone https://github.com/<your-username>/folio.git`).

### Way 1: Windows (Easiest — Nothing to Download!)
1. Open the `folio` folder on your computer.
2. Double-click **`Start-Folio-Windows.bat`**.
3. Wait 1 second—your browser will open Folio at `http://127.0.0.1:4789`.
4. Look at the top-right corner: when it says **Background sync active**, you're ready!
5. Try copying a word in Notepad, Chrome, or anywhere else—it pops right onto your Folio page!

### Way 2: Using Node.js (Works on Node 18, 20, 22, 24+)
1. Open your Terminal (or Command Prompt on Windows) and check if you have Node.js:
   ```bash
   node -v
