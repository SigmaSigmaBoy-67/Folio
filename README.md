---

# Folio

A quiet, offline clipboard history page—no accounts, no cloud, no setup.

---

## Start in 10 Seconds

1. Click **`Folio_Fixed.html`** above and click the **Download** button.
2. Double-click the downloaded file to open it.

That's it. It opens right in your browser—press **`Ctrl+V`** (or **`Cmd+V`** on Mac) anywhere on the page to save what you copied.

### Want Automatic Background Recording from Every App?

* **Windows (nothing to install):** Double-click **`Start-Folio-Windows.bat`**.
* **Mac / Linux:** Open Terminal in the folder and run **`node folio_bg.mjs`** (Node 18–24+) or **`./start_folio_mac_linux.sh`** (Python 3).

---

## What It Does

* **100% Offline:** Everything is bundled inside one HTML file—zero internet requests, zero tracking.
* **Fast Search & Pins:** Find past copies instantly and pin notes you reuse.
* **Screen Privacy:** Click **Mask text** to hide words behind `••••••`, or **Lock** to protect the view with a passcode.
* **Instant Wipe:** Click **Clear all** twice to erase everything.

---

## Privacy

* Nothing is ever sent over the internet.
* **Standalone mode** saves only in your browser (`localStorage`).
* **Background mode** saves only to `~/.folio/clips.json` on your computer and runs strictly on `127.0.0.1:4789` (unreachable from outside).

> **Note:** Data is stored unencrypted locally, so click **Clear all** twice if you're on a shared computer.

---

<details>
<summary><strong>Need to install Node.js or Python, host on GitHub Pages, or stop the background helper?</strong></summary>

### Install Node.js or Python 3

* **Node.js:** Download the installer from [nodejs.org](https://nodejs.org).
* **Python 3:** Download from [python.org/downloads](https://www.python.org/downloads) (Linux: `sudo apt install -y python3 xclip`).

### Stop the Background Helper

* **Terminal (`node` / `python3`):** Press **`Ctrl+C`** (or run `pkill -f folio_bg.py`).
* **Windows (`.bat`):** End **Windows PowerShell** in Task Manager (**`Ctrl+Shift+Esc`**).

### Host on GitHub Pages

Rename **`Folio_Fixed.html`** to **`index.html`**, push to **`main`**, and enable **Settings → Pages → Deploy from branch (`main`)**. Every visitor's data still stays local in their own browser.

</details>

---

## Licenses

Bundled assets inside `Folio_Fixed.html` keep their original licenses: Tailwind CSS (MIT), Lucide Icons (ISC), and Inter Variable Font (SIL OFL 1.1).

---
