# Folio

A quiet, single-file page for saving, searching, and organizing text you copy or paste.

**No Node.js, no Python, no `npm install`, and no internet required.** Everything runs from one self-contained `.html` file inside your web browser.

---

## What You Need
- Any modern web browser (Chrome, Edge, Safari, or Firefox).
- That's it. No Node.js, no backend server, and no build step.

---

## How It Works (Under the Hood)

1. **Everything Is Bundled Into One File**
   All CSS styles, SVG icons, the variable `Inter` font, and the JavaScript app live directly inside `Folio_Fixed.html`. When you open it, your browser reads that single local file—nothing is fetched from the internet.
2. **Capturing & Saving Text**
   - **Auto-capture**: Listens for `copy` events on the page and global `Ctrl+V` / `Cmd+V` pastes outside text boxes.
   - **Paste from clipboard**: Uses your browser's built-in Clipboard API (`navigator.clipboard.readText()`) when you click the button.
   - **Duplicate check**: Trims extra spaces and bumps matching entries to the top instead of creating duplicates.
3. **Interactive Headline**
   Each letter in the hero title tracks its distance from your mouse using a spring animation and adjusts its `Inter` variable font weight (`200` to `900`) in real time (paused automatically if `prefers-reduced-motion` is enabled).

---

## How Folio Keeps Your Data Private

1. **Zero Network Requests**: Folio never connects to any server, API, or analytics service.
2. **Browser-Only Storage (`localStorage`)**: Your notes, pins, and preferences are saved locally in your browser on your own device—never in the cloud.
3. **Mask Text**: Click **Mask text** to hide every note title and body behind `••••••••••••` so nobody walking by can read your screen.
4. **Passcode Screen Lock**: Click **Lock** to set a passcode that hides your notes behind a lock screen when you step away. You can remove it anytime via **Remove passcode**.
5. **Two-Tap Clear All**: Click **Clear all** twice within 3 seconds to wipe all saved notes and any passcode from your browser.

> **Good to know:** Browser `localStorage` is stored unencrypted on your device, and the passcode protects the screen view. If you use a shared or public computer, click **Clear all** twice before leaving.

---

## Step-by-Step Setup

### Option A: Open Directly on Your Computer (Easiest)
1. Download `Folio_Fixed.html` (or clone this repo).
2. Double-click `Folio_Fixed.html` to open it in your browser.
3. Bookmark the tab so you can open it anytime.

### Option B: Host Your Own Copy on GitHub Pages
1. Rename `Folio_Fixed.html` to `index.html`.
2. Push `index.html` and `README.md` to your GitHub repo.
3. Go to **Settings → Pages**, choose **Deploy from a branch** (`main` / `(root)`), and click **Save**.
4. Open your GitHub Pages URL. Even when hosted online, every visitor's notes stay strictly inside their own browser.

---

## Step-by-Step: How to Use Folio

1. **Add text to your page**
   - Click **Paste from clipboard** to grab what you just copied.
   - Or press `Ctrl+V` (`Cmd+V` on Mac) anywhere on the page outside a text box.
   - Or type a note + optional title on the left and click **Save note** (or `Ctrl/Cmd+Enter`).
2. **Find & reuse**
   - Type in **Search saved copies...** to filter notes or titles.
   - Click **Copy** to put any entry back onto your clipboard.
   - Click **☆** to pin important notes and filter with **Pinned**.
3. **Keep it private**
   - Click **Mask text** to hide words on screen.
   - Click **Lock** to protect the view with a passcode.

---

## Included Licenses

All bundled assets remain under their original licenses inside the HTML file header:
- Tailwind CSS — MIT License
- Lucide Icons — ISC License
- Inter Variable Font — SIL Open Font License 1.1
